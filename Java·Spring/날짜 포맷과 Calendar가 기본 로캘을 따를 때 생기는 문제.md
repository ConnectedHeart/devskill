# 날짜 포맷과 Calendar가 기본 로캘을 따를 때 생기는 문제

> 분류: Java·Spring · 최근 갱신: 2026-12-02

## 한 줄 요약
문서번호·파일명처럼 기계가 읽는 날짜 문자열을 `SimpleDateFormat`·`String.format`·`Calendar.getInstance()`로 만들면 서버 기본 로캘에 따라 숫자 글자나 달력 연도가 바뀐다. `Locale.ROOT`와 명시한 시간대를 쓰고, 회계연도처럼 기준 시각이 설정에 따라 다른 값은 화면과 같은 메소드로 구한다.

## 내용
- **숫자 글자**: 숫자 체계 확장이 붙은 로캘(예: `th-TH-u-nu-thai`)은 숫자를 그 지역 숫자 글자로 찍는다. `new SimpleDateFormat("yyMMdd")`나 `String.format("%02d", m)`이 `2026`이 아닌 다른 글자를 낼 수 있다.
- **달력 체계**: `Calendar.getInstance()`는 기본 로캘이 `th-TH`면 불기(BuddhistCalendar, 서기+543), `ja-JP-u-ca-japanese`면 일본 연호 달력을 돌려준다. `get(Calendar.YEAR)`이 2569 같은 값이 된다.
- **시간대**: `Calendar.getInstance()`·`new Date()` 포맷은 서버 기본 시간대(UTC로 도는 서버가 많음)를 쓴다. 한국 기준 연도·날짜가 필요한데 UTC로 계산하면 1월 1일 0~9시에 전년도가 나온다.
- **회계연도**: 시작 달 옵션(예: 3월 시작)과 기준 시간대 설정이 있으면, 같은 문서번호 서식이라도 화면(웹)과 다른 경로(모바일·API)가 따로 계산하면 결과가 갈린다. 한 메소드로 모아 모든 경로가 부르게 한다.
- 서식에 해당 예약어가 있을 때만 설정을 읽고 한 번만 계산하면 불필요한 조회도 줄어든다.

## 핵심 코드
```java
// 기계가 읽는 문자열: 로캘 고정 + 시간대 명시
ZoneId seoul = ZoneId.of("Asia/Seoul");
String ymd = DateTimeFormatter.ofPattern("yyMMdd", Locale.ROOT)
        .format(ZonedDateTime.now(seoul));

// Calendar를 꼭 써야 하면 로캘까지 지정 (불기·연호 달력 방지)
Calendar cal = Calendar.getInstance(TimeZone.getTimeZone(seoul), Locale.ROOT);
int year = cal.get(Calendar.YEAR);

// 숫자 포맷도 로캘 고정
String mm = String.format(Locale.ROOT, "%02d", cal.get(Calendar.MONTH) + 1);
```
```java
// 회계연도: 기준 시간대와 시작 달을 설정에서 받아 한 곳에서 계산
int fiscalYear(ZoneId zone, int startMonth, Clock clock) {
    LocalDate today = LocalDate.now(clock.withZone(zone));
    return today.getMonthValue() >= startMonth ? today.getYear() : today.getYear() - 1;
}
```
```java
// 테스트: 기본 로캘을 바꿔 가며 같은 결과인지, 경계 시각을 고정해 회계연도를 확인
for (String tag : new String[]{"hi-IN", "th-TH", "th-TH-u-nu-thai", "ja-JP-u-ca-japanese"}) {
    Locale.setDefault(Locale.forLanguageTag(tag));
    // 3월 시작 회계연도, 한국 시간 3월 1일 00:30 → 2027
    assertEquals("2027-27", formatDocNo("{yyyy}-{yy}", fixedClock("2027-03-01T00:30+09:00")));
}
```

## 주의할 점
- "실행한 날 기준"으로 짠 테스트는 특정 달에만 의미가 있다(예: 3월 시작 옵션을 무시해도 3~12월에는 통과). 시각을 고정한 경계 케이스(전날 23:59, 시작일 00:00, UTC/KST 차이 구간)로 쓴다.
- 일부러 틀리게 고친 사본(달력 연도 사용, 항상 UTC, 로캘 미지정)으로 테스트가 실제로 실패하는지 확인해야 테스트를 믿을 수 있다.
- 기본 로캘을 바꾸는 테스트는 끝나면 원래 값으로 되돌린다.

## 참고
- Java 문서: `Locale.ROOT`, `java.time.format.DateTimeFormatter`, `Calendar.getInstance(TimeZone, Locale)`, Unicode 로캘 확장(`-u-nu-`, `-u-ca-`)
- [시간대 오프셋 형식 불일치로 생기는 기간 판정 오류](../기타/시간대 오프셋 형식 불일치로 생기는 기간 판정 오류.md)
