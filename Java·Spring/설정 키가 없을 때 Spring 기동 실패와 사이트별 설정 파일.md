# 설정 키가 없을 때 Spring 기동 실패와 사이트별 설정 파일

> 분류: Java·Spring · 최근 갱신: 2026-12-11

## 한 줄 요약
기본값 없이 읽는 설정 키나 필수로 주입받는 bean을 추가하면, 그 기능을 쓰지 않는 설치처도 설정이 없으면 기동이 실패할 수 있다. 기본값·지연 생성·선택 주입을 두고, 설정 파일을 따로 쓰는 설치처를 릴리즈 전달 사항에 적는다.

## 내용
- `@Value("${key}")`나 `@Scheduled(cron = "${key}")`는 키가 없으면 자리표시자를 풀지 못해 컨텍스트 기동이 실패한다(무시 설정이 없을 때). 기능을 쓰는지와 관계없다.
- 값이 빈 문자열인 것과 키가 없는 것은 다르다. URL이 비어 있으면 기능을 끄도록 짰더라도 키 자체는 있어야 한다.
- cron은 빈 값이면 잘못된 식이 된다. 끄려면 `-`를 쓴다(Spring 5.1 이상).
- **기본은 꺼 두고 쓰는 곳만 켜는 스케줄러**: `@Scheduled(cron = "${cron.fileSync:-}")`처럼 자리표시자의 기본값을 `-`로 주면, 설정 파일에 키가 아예 없어도 스케줄러가 등록되지 않은 채 정상 기동된다. 쓰는 설치처만 키에 주기를 넣고 재기동하면 된다. 설정 파일이 자리표시자 처리 대상(`PropertySourcesPlaceholderConfigurer` 등)에 들어 있어야 한다.
  - 대안인 "스케줄러는 늘 돌고 설정이 비어 있으면 건너뛰기"와 비교하면, 매 주기 깨어나는 비용(서버 선출 호출, DB 조회, 대기)이 전혀 없다는 점이 다르다.
- war 안의 설정은 새 war를 올리면 같이 바뀌지만, 설치처가 자기 설정 파일로 덮어쓰면 새 키·새 bean·새 트랜잭션 포인트컷이 빠진다. 포인트컷은 오류 없이 빠져(트랜잭션만 안 걸림) 더 늦게 드러난다.
- 전달할 때 "파일에 커밋돼 있다"와 "DB·서버에 실행·반영됐다"를 구분해 쓴다. 패치 스크립트가 확정된 뒤 추가된 문장은, 먼저 받아 간 설치처에 빠져 있다.

## 핵심 코드
```java
// 키가 없어도 기동되게: 기본값을 준다
@Value("${search.queue.url:}")
private String queueUrl;

@Scheduled(cron = "${cron.queueFlush:-}")   // "-" 는 실행 안 함
public void flush() {
    if (queueUrl.isEmpty()) return;          // 비어 있으면 기능 꺼짐
}
```

```java
// 선택 기능의 bean은 없어도 되게 주입
@Autowired
private ObjectProvider<DataSource> queueDataSource;
```

```sql
-- 설치처 DB에 이미 반영됐는지 확인 (MySQL / Oracle)
SELECT COLUMN_NAME FROM information_schema.COLUMNS
 WHERE TABLE_SCHEMA = DATABASE() AND TABLE_NAME = 'orders' AND COLUMN_NAME = 'search_flag';
SELECT COLUMN_NAME FROM USER_TAB_COLUMNS
 WHERE TABLE_NAME = 'ORDERS' AND COLUMN_NAME = 'SEARCH_FLAG';
```

## 주의할 점
- 위 `ObjectProvider<DataSource>`는 같은 타입이 여럿이면 `@Qualifier`로 이름을 함께 정한다.
- 기본값을 둘지, 빠지면 바로 실패하게 할지는 선택이다. 꼭 필요한 값(업무 DB 접속 등)은 실패하게 두는 편이 낫다.
- 키를 실제로 빼고 기동해 봐야 확정된다.

## 참고
- Spring Framework 문서: `@Value`, `@Scheduled`, `ObjectProvider`
- 관련 노트: [Spring에 선택적 두 번째 데이터소스 추가하기](Spring에 선택적 두 번째 데이터소스 추가하기.md)
