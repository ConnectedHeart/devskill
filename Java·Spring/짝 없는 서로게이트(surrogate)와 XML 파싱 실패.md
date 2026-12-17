# 짝 없는 서로게이트(surrogate)와 XML 파싱 실패

> 분류: Java·Spring · 최근 갱신: 2026-12-16

## 한 줄 요약
Java 문자열에서 이모지 같은 큰 번호 글자는 char 두 칸(서로게이트 쌍)으로 저장되는데, 한쪽만 남은 "짝 없는 서로게이트"는 XML에서 허용되지 않는 글자라 문서 전체 파싱이 실패한다.

## 내용
- **왜 두 칸인가**: Java `char`는 16비트라 U+0000~U+FFFF만 담는다. 한글·영문·흔한 한자는 한 칸이면 된다. 😀(U+1F600)처럼 U+10000 이상인 글자는 앞쪽 칸(high surrogate, `\uD800`~`\uDBFF`)과 뒤쪽 칸(low surrogate, `\uDC00`~`\uDFFF`) 두 칸을 한 쌍으로 쓴다. 예: 😀 = `😀`.
- **짝이 깨지는 경우**: 글자 수가 아니라 칸 수로 자를 때. `"가😀".substring(0, 2)`는 `"가" + \uD83D`만 남는다. `length()`도 칸 수를 센다.
- **XML과의 관계**: 반쪽 칸은 XML 1.0의 허용 문자에 들지 않는다. 목록 전체를 XML 문자열로 만든 뒤 파서로 다시 읽는 구조라면, 한 행에만 반쪽 칸이 있어도 **파싱 전체가 실패**해 목록이 통째로 빈다.
- **DB에서 읽은 값에는 잘 안 생기는 이유**: DB에는 UTF-8 등 바이트로 저장되고, JDBC 드라이버가 바이트를 문자열로 바꿀 때는 늘 완전한 쌍을 만든다. 깨진 바이트는 반쪽 대신 `U+FFFD`(�)로 바뀐다. MySQL·MariaDB의 utf8 계열은 반쪽 칸 저장을 "Incorrect string value" 오류로 거부한다. 그래서 주로 **Java 안에서 자른 문자열**에서 생긴다.
- 화면에는 `?`나 깨진 네모로 보인다.

## 핵심 코드
```java
// 글자(코드 포인트) 단위로 안전하게 자르기
static String safeCut(String s, int maxChars) {
    if (s.codePointCount(0, s.length()) <= maxChars) return s;
    int end = s.offsetByCodePoints(0, maxChars);
    return s.substring(0, end);
}
```

```java
// XML에 넣기 전 짝 없는 서로게이트·허용 안 되는 제어 문자 제거
static String xmlSafe(String s) {
    StringBuilder sb = new StringBuilder(s.length());
    for (int i = 0; i < s.length(); ) {
        int cp = s.codePointAt(i);
        boolean lone = Character.isSurrogate(s.charAt(i)) && Character.charCount(cp) == 1;
        boolean ok = cp == 0x9 || cp == 0xA || cp == 0xD
                  || (cp >= 0x20 && cp <= 0xD7FF) || (cp >= 0xE000 && cp <= 0xFFFD)
                  || (cp >= 0x10000 && cp <= 0x10FFFF);
        if (ok && !lone) sb.appendCodePoint(cp);
        i += Character.charCount(cp);
    }
    return sb.toString();
}
```

## 주의할 점
- XML 파서를 거치던 코드를 문자열 직접 조립으로 바꾸면, 예전에는 "0건"이던 오류 상황에서 행이 보이는 식으로 결과가 달라질 수 있다. 응답이 바이트 단위로 같아야 하는 리팩터링이면 이런 경계 사례를 일부러 시험한다.
- 글자 수 제한(제목 길이 등)을 `length()`로 검사하면 이모지 한 글자가 2로 센다.

## 참고
- XML 1.0 명세 2.2 Characters
- Java SE API 문서: `Character.isSurrogate`, `String.codePointCount`, `String.offsetByCodePoints`
