# HMAC 서명 토큰으로 서버 간 호출 인증하기

> 분류: 인증·보안 · 최근 갱신: 2026-12-02

## 한 줄 요약
외부 운영 시스템이 우리 서버를 부를 때는 "암호화된 ID를 복호화되면 통과"나 "관리자 세션을 발급해 화면으로 보내기" 대신, 서명(HMAC 또는 비대칭 서명)+만료+대상+일회성을 검증하고 필요한 데이터만 돌려준다.

## 내용
### 흔한 위험 패턴
- **인증 없는 연동 입구가 관리자 세션을 발급**: 로그인 검사 제외 경로에서 계정을 하드코딩해 로그인 쿠키를 만들고 관리자 화면으로 리다이렉트한다. 누구든 그 URL을 GET 하면 최고관리자 세션을 얻는다. 요청자 신원이 아예 없어서 "권한 확인 추가"로는 막을 수 없다. 먼저 "호출자가 신뢰된 시스템임을 증명"하게 해야 한다.
- **AES 복호화를 인증으로 씀**: 고정 IV 대칭키로 암호화한 ID를 받아 "복호화되면 통과"시키면, 키가 저장소나 설정 파일에 평문으로 있을 때 공격자가 원하는 ID로 토큰을 직접 만든다. 암호화는 내용을 숨길 뿐 변조·발신자를 증명하지 못한다.
- **세션 바꿔치기 테스트 도구**: 관리자가 "다른 사용자로 기안해 보기"를 위해 자기 세션을 지우고 대상 사용자 쿠키를 발급했다가, 창을 닫을 때 관리자 세션으로 되돌리는 API를 둔다. 되돌리는 API가 요청자를 확인하지 않으면 로그인한 아무나 관리자 세션을 얻고, 중간에 실패하면 관리자가 다른 사용자인 채로 갇힌다. "테스트용"이라는 의도와 무관하게 배포본에 들어가면 실제 취약점이다.

### HMAC이란
- `HMAC = 해시함수(비밀키, 메시지)` (예: HmacSHA256). 같은 키·메시지면 항상 같은 값, 한 글자만 바뀌어도 완전히 다른 값, 키를 모르면 올바른 값을 못 만든다.
- 보내는 쪽은 `메시지 + HMAC`을 보내고, 받는 쪽은 같은 키로 다시 계산해 같으면 "변조 안 됨, 키를 가진 쪽이 보냄"으로 판정한다.
- 내용을 숨기지는 않는다. 숨김과 검증이 모두 필요하면 AES-GCM처럼 무결성 검증이 포함된 암호화를 쓰거나 서명과 암호화를 함께 건다.

### 받는 쪽 검증 순서
1. **서명**: payload를 다시 HMAC 해서 상수시간 비교. 통과해야 아래 필드를 믿고 읽는다.
2. **만료(exp·발급 시각)**: 유효기간은 짧게(30초~수 분).
3. **대상(aud·테넌트)**: 토큰의 대상이 지금 요청이 들어온 서버·테넌트와 같은지. 없으면 A사용 토큰을 B사 서버에 재사용한다.
4. **일회성(nonce·jti)**: 이미 쓴 값이면 거부. 서버가 여러 대면 소비 기록은 메모리가 아니라 DB나 공유 캐시에 둔다.
5. **발급자·키 ID(iss·kid)**: 연동별로 키를 나누고 교체를 쉽게.
6. **범위(scope)**: "모듈 사용량 조회만"처럼 용도를 제한해 전권을 주지 않는다.

### 대칭(HMAC)과 비대칭 서명
| | 키 | 장점 | 단점 |
|---|---|---|---|
| HMAC | 양쪽이 같은 비밀키 공유 | 단순·빠름 | 한쪽 유출로 위조 가능, 받는 쪽도 토큰을 만들 수 있음 |
| RSA·ECDSA 서명 | 보내는 쪽 개인키, 받는 쪽 공개키 | 받는 서버가 뚫려도 위조 불가, 공개키는 여러 서버에 뿌려도 됨 | 키 쌍 관리가 조금 복잡 |

받는 서버가 여러 고객사에 흩어져 있으면 비대칭이 맞고, 급한 완화로는 HMAC+만료+IP 제한만으로도 "복호화되면 통과"보다 훨씬 낫다.

### 세션 바꿔치기 대신
- 테스트 결과(성공 여부, 만든 문서 ID, 열 화면 URL)를 JSON으로 돌려주고 관리자 세션은 건드리지 않는다.
- 꼭 그 사용자 화면으로 봐야 하면, 관리자 요청을 확인한 뒤 그 화면 한 번만 여는 짧은 수명의 서명 토큰을 발급해 새 창을 연다. 되돌리기 API 자체가 필요 없어진다.

## 핵심 코드
### 보내는 쪽: 토큰 만들기 (Java)
```java
// payload: 발급자, 대상 테넌트, 범위, 만료, nonce
String payload = "iss=ops&aud=" + tenantId + "&scope=usage.read"
        + "&exp=" + (System.currentTimeMillis() / 1000 + 60)
        + "&nonce=" + UUID.randomUUID();
Mac mac = Mac.getInstance("HmacSHA256");
mac.init(new SecretKeySpec(secretBytes, "HmacSHA256"));   // 키는 비밀 저장소에서 읽는다
String sig = Base64.getUrlEncoder().withoutPadding()
        .encodeToString(mac.doFinal(payload.getBytes(StandardCharsets.UTF_8)));
String token = Base64.getUrlEncoder().withoutPadding()
        .encodeToString(payload.getBytes(StandardCharsets.UTF_8)) + "." + sig;
// 요청 헤더 X-Signed-Token: token
```

### 받는 쪽: 검증 순서대로
```java
String[] parts = token.split("\\.");
byte[] payloadBytes = Base64.getUrlDecoder().decode(parts[0]);
byte[] expected = hmac(secretBytes, payloadBytes);
byte[] actual = Base64.getUrlDecoder().decode(parts[1]);
if (!MessageDigest.isEqual(expected, actual)) throw new UnauthorizedException(); // 1 서명(상수시간)

Map<String, String> p = parseQuery(new String(payloadBytes, StandardCharsets.UTF_8));
if (Long.parseLong(p.get("exp")) < System.currentTimeMillis() / 1000) throw new UnauthorizedException(); // 2 만료
if (!tenantOf(request.getServerName()).equals(p.get("aud"))) throw new UnauthorizedException();         // 3 대상
if (!"ops".equals(p.get("iss")) || !"usage.read".equals(p.get("scope"))) throw new ForbiddenException(); // 5·6
if (!nonceStore.markUsedIfAbsent(p.get("nonce"), 120)) throw new UnauthorizedException();              // 4 일회성
return usageService.findUsage(p.get("aud"));   // 세션을 만들지 않고 데이터만 반환
```

### 일회성 기록 (서버 여러 대)
```sql
CREATE TABLE used_nonce (
  nonce      VARCHAR(64) PRIMARY KEY,   -- 유니크 제약으로 두 서버 동시 사용도 한 번만 성공
  expires_at TIMESTAMP NOT NULL
);
-- INSERT 성공 = 처음 사용, 중복 키 오류 = 재전송. 만료 행은 주기적으로 삭제
```

## 주의할 점
- 비밀키·개인키를 저장소나 평문 설정 파일에 두지 않는다. 연동·사이트별로 키를 나누고 주기적으로 교체한다.
- 서명 비교는 `equals`가 아니라 상수시간 비교(`MessageDigest.isEqual`)로 한다.
- 서명만 확인하면 재전송·다른 대상 재사용이 남는다. 만료·대상·일회성을 함께 본다.
- 연동 입구를 막거나 바꾸면 그 입구를 쓰던 상대 시스템이 끊기므로 사용 여부를 먼저 확인한다.
- 화면이 호출하던 API를 막으면 화면 쪽 오류 콜백이 없을 때 에러 없이 기능만 조용히 멈춘다.

## 참고
- RFC 2104 (HMAC), RFC 7519 (JWT 클레임 iss·aud·exp·jti)
- [URL의 ID 파라미터 숨기기와 서명 링크 토큰](URL의 ID 파라미터 숨기기와 서명 링크 토큰.md)
- [데스크톱 앱과 웹 시스템 SSO 연동 방향(암호화 ID 입구와 URL 스킴)](데스크톱 앱과 웹 시스템 SSO 연동 방향(암호화 ID 입구와 URL 스킴).md)
