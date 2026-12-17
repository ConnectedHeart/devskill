# OOM이 난 요청과 원인 요청 구분하기와 대량 목록 응답 메모리 줄이기

> 분류: Java·Spring · 최근 갱신: 2026-12-16

## 한 줄 요약
OutOfMemoryError가 찍힌 요청이 원인이라는 보장은 없으니 요청 처리 시간 분포로 서버가 무너진 시점을 찾고, 페이징 없이 전부 읽어 문자열→XML DOM→문자열로 여러 번 복사하는 목록 API는 값을 바로 써서 복사를 없애고 건수 상한을 건다.

## 내용
### 1. 서버 전체가 멈췄을 때 증상
- 가벼운 요청(로그인 사용자 조회 등)까지 수 초~수십 초, 로그가 한동안 안 찍힘, 로그 시각이 거꾸로 찍힌 줄 → 한 쿼리가 느린 것이 아니라 JVM 전체가 GC로 멈춘 모양이다.
- OOM 스택은 **그 순간 메모리를 요청한 스레드**에 찍힌다. 정적 파일 요청에서도 같이 날 수 있다. 터진 자리 ≠ 원인.

### 2. 원인 요청 찾기
- **로그 공백으로 멈춤을 세면 틀린다**: 요청이 없어서 생긴 공백이 섞인다.
- 접근 로그의 처리 시간으로 **5분 단위 요청 수·중간값·95%·최대**를 집계해, 정상에서 무너지는 시점을 찾고 그 직전에 들어와 끝나지 않은 요청을 본다. 같은 요청이 다시 들어올 때 또 멈추면 거의 확정이다.
- 같은 API라도 조건(전체 조회 vs 범위 지정)별로 건수·시간을 비교한다. 작은 조건은 1~2초에 끝나고 큰 조건만 끝나지 않으면 건수 문제다.

### 3. 메모리를 크게 쓰는 목록 응답 구조
- 조건에 맞는 행을 **페이징 없이 전부** 읽음 → 행마다 XML 문자열 조립 → 전체 문자열을 **DOM으로 파싱** → 다시 문자열로. 같은 데이터가 리스트·문자열·DOM·문자열로 여러 벌 동시에 있다(DOM이 가장 크다).
- 행마다 코드값 이름을 구하는 쿼리까지 부르면 N+1로 시간도 늘어난다([목록 행마다 서비스를 부르는 N+1과 쪽 단위 일괄 조회](목록 행마다 서비스를 부르는 N+1과 쪽 단위 일괄 조회.md)).

### 4. 고치는 순서
- **A. 응답은 그대로, 복사 줄이기**: VO에서 값을 바로 읽어 최종 문자열만 만든다. 기존 경로가 값을 바꾸던 규칙(null·"null"→빈 값, 제어 문자 삭제, 줄바꿈 정규화, 이스케이프)을 코드로 확인해 똑같이 재현하고, 전후 응답을 **바이트 단위로 비교**한다. 코드값 이름은 요청 안 지역 Map으로 재사용(서버에 상태를 두지 않음).
- **B. 상한**: DB별 LIMIT·ROWNUM을 매퍼에 넣지 않아도, 조회 API의 `skip/max` 인자로 "상한+1"건까지만 읽으면 넘었는지 알 수 있다. 넘으면 응답에 표시 속성을 붙이고 화면에 "범위를 좁히세요"를 띄운다.
- **상한은 호출처를 다 본 뒤 건다**: 같은 서비스를 쓰는 화면이 여럿이면, 상한 밖으로 밀린 "미리 선택된 행" 대신 첫 행이 자동 선택되는 식의 부작용이 생긴다. 문제가 된 조건(전체 조회)에만 거는 편이 안전하다.

## 핵심 코드
```java
// B. 상한+1건만 읽기 (iBATIS 2 SqlMapClient — skip/max로 읽기 중단, 매퍼 수정 불필요)
int limit = 3000;   // 설정값으로 두는 편이 좋다
List<ItemVO> rows = sqlMapClient.queryForList("item.findByDept", param, 0, limit + 1);
boolean limited = rows.size() > limit;
if (limited) rows = rows.subList(0, limit);
```

```java
// A. DOM 없이 값을 바로 써서 응답 만들기 + 코드 이름은 요청 안 Map으로 재사용
Map<String, String> codeNames = new HashMap<>();
StringBuilder xml = new StringBuilder(rows.size() * 256);
xml.append(limited ? "<items truncated=\"true\">" : "<items>");
for (ItemVO r : rows) {
    String typeName = codeNames.computeIfAbsent(r.getTypeCode(), codeService::findName);
    xml.append("<item><name>").append(escapeXml(clean(r.getName())))
       .append("</name><type>").append(escapeXml(typeName)).append("</type></item>");
}
xml.append("</items>");
```

```bash
# GC 상태 보기 (JDK가 있는 서버)
jstat -gcutil <pid> 1000 10    # Old(O) 영역이 계속 9x%면 힙 부족
```

## 주의할 점
- `computeIfAbsent`의 로더가 null을 돌려주면 저장되지 않으니, 이름이 없는 코드가 많으면 빈 문자열로 바꿔 넣는다.
- 기존 경로를 바꾸면 오류 상황(파싱 실패로 0건 등)의 결과가 달라질 수 있다([짝 없는 서로게이트(surrogate)와 XML 파싱 실패](짝 없는 서로게이트(surrogate)와 XML 파싱 실패.md)).
- 일부 JDBC 드라이버는 기본 설정에서 결과를 미리 모두 받아 두므로, 상한 없이 큰 조회를 하면 쿼리 단계에서 이미 메모리를 쓴다.
- 컨테이너가 JRE만 있으면 jmap·jcmd가 없어 힙 덤프를 못 뜰 수 있다. 미리 `-XX:+HeapDumpOnOutOfMemoryError`를 걸어 두면 원인 확정이 쉽다.

## 참고
- Oracle 문서: Troubleshooting Guide — Understand the OutOfMemoryError Exception
- [JVM 힙 상한(-Xms·-Xmx)과 개발 PC 메모리 부족](JVM 힙 상한(-Xms·-Xmx)과 개발 PC 메모리 부족.md)
