# StringBuilder와 StringBuffer 차이

> 분류: Java·Spring · 최근 갱신: 2026-12-16

## 한 줄 요약
둘은 메소드와 쓰는 법이 같고, StringBuffer만 모든 메소드에 `synchronized`가 걸려 있다. 문자열 조립은 거의 항상 지역 변수라서 StringBuilder를 쓴다.

## 내용
| 항목 | StringBuilder | StringBuffer |
|---|---|---|
| 도입 | Java 5 | Java 1.0 |
| 동기화 | 없음 | 모든 메소드에 `synchronized` |
| 속도 | 빠름 | 단일 스레드에서 조금 느림 |
| 쓰는 곳 | 메소드 안 지역 변수로 문자열 조립(대부분) | 여러 스레드가 같은 인스턴스에 동시에 쓰는 드문 경우 |

- **StringBuffer가 실제로 필요한 경우가 드문 이유**
  1. 메소드 안에서 `new`로 만든 지역 변수는 다른 스레드와 공유되지 않으니 동기화 비용만 든다.
  2. 메소드 하나하나만 원자적이다. `sb.append(a).append(b)` 사이에 다른 스레드가 끼어들 수 있어, 여러 스레드가 한 버퍼에 쓰는 구조라면 결국 바깥에 락을 따로 건다.
  3. 싱글턴 빈 필드에 버퍼를 두는 설계 자체를 피해야 한다(요청끼리 섞이고, 서버 여러 대면 공유도 안 된다).
- **`+` 연결과의 관계**: 한 줄짜리 `"a" + b + "c"`는 컴파일러가 알아서 최적화하므로 그대로 써도 된다. 문제는 **반복문 안 `+=`**로, 반복마다 새 버퍼와 새 문자열이 생긴다.
- 기존 코드의 StringBuffer는 동작에 문제가 없으니 일부러 바꿀 필요는 없다. 새 코드부터 StringBuilder를 쓴다.

## 핵심 코드
```java
// 반복문 안 += 대신 루프 밖에서 하나 만들어 append
StringBuilder sb = new StringBuilder(1024);   // 최종 크기를 대략 알면 초기 용량 지정
for (String name : names) {
    sb.append(name).append(',');
}
String csv = sb.toString();
```

```java
// 구분자로 잇기만 하면 이쪽이 더 간단 (Java 8)
String csv1 = String.join(",", names);

StringJoiner joiner = new StringJoiner(",", "[", "]");
names.forEach(joiner::add);
String csv2 = joiner.toString();
```

## 주의할 점
- StringBuffer를 쓴다고 스레드 안전한 "로직"이 되지는 않는다. 여러 append를 하나로 묶어야 하면 별도 동기화가 필요하다.
- 아주 큰 문자열을 만들면 버퍼가 커질 때마다 배열을 두 배로 복사한다. 결과를 통째로 메모리에 들고 있는 설계 자체가 문제일 수 있다([OOM이 난 요청과 원인 요청 구분하기와 대량 목록 응답 메모리 줄이기](OOM이 난 요청과 원인 요청 구분하기와 대량 목록 응답 메모리 줄이기.md)).

## 참고
- Java SE API 문서: `java.lang.StringBuilder`, `java.lang.StringBuffer`, `java.util.StringJoiner`
