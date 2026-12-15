# Claude 구독과 API 요금 구분과 사용량 확인

> 분류: Claude Code · 최근 갱신: 2026-12-14

## 한 줄 요약
Claude 구독(Pro·Max 등)과 API(Console 종량제)는 가입·결제·청구서가 따로다. Claude Code가 구독으로 도는지 API 키로 도는지는 환경 변수로 갈리고, 금액은 각각 다른 화면에서 확인한다.

## 내용
- **구독**: claude.ai 요금제. 토큰별 요금이 아니라 사용 한도가 있다. 한도를 넘어도 계속 쓰게 하는 **추가 사용량(Extra usage)**을 켜 두면 넘은 만큼 따로 청구된다.
- **API**: Console(platform.claude.com)에서 따로 가입하고 충전해 쓰는 종량제.
- **API 요금이 생기는 경우**
  1. `ANTHROPIC_API_KEY`(또는 인증 토큰 변수)가 설정돼 있으면 구독으로 로그인해 있어도 Claude Code가 그 키로 호출해 API 쪽에 과금된다.
  2. 구독의 추가 사용량을 켠 경우.
  3. 직접 만든 프로그램이 API 키로 호출한 경우.
- **확인 위치**

| 확인할 것 | 위치 |
|---|---|
| 구독 한도 사용량, 추가 사용량 켜짐·금액 | claude.ai → 설정 → 사용량 |
| API 잔액·결제 내역, 기간별 금액 | Console → Billing / Cost |
| 지금 세션의 추정치 | 터미널에서 `claude` 실행 후 `/cost`, `/usage` |
| 일별 추정 합계 | 로컬 대화 기록을 읽는 도구(예: `npx ccusage daily`) |

- 세션 명령과 로컬 기록 집계는 추정치다. 실제 청구 금액은 Console·claude.ai 화면 기준이다.
- 데스크톱 앱의 메시지 창에서는 `/cost`·`/usage` 같은 터미널 대화상자가 열리지 않을 수 있어 터미널에서 실행한다.
- Console에 로그인했을 때 조직을 새로 만들라는 첫 가입 화면이 나오면 API 계정이 없는 것이다.
- 다른 회사 AI 도구(예: 교차 리뷰에 쓰는 다른 CLI) 비용은 그 회사 쪽 청구라 위 화면에 나오지 않는다.

## 핵심 코드
### 1) API 키 환경 변수가 어디에도 없는지 확인 (PowerShell)
```powershell
foreach ($scope in 'Process','User','Machine') {
  foreach ($name in 'ANTHROPIC_API_KEY','ANTHROPIC_AUTH_TOKEN') {
    $v = [Environment]::GetEnvironmentVariable($name, $scope)
    "{0,-8} {1,-22} {2}" -f $scope, $name, ($(if ($v) { 'SET' } else { '-' }))   # 값은 출력하지 않음
  }
}
```

### 2) 세션·일별 사용량
```bash
claude            # 실행 후 /cost (세션 토큰·추정 금액), /usage (구독 한도)
npx ccusage daily # 로컬 기록으로 계산한 일별 추정치 (외부 패키지를 내려받아 실행)
```

## 주의할 점
- 키 확인 스크립트에서 값 자체를 출력하지 않는다. 있는지만 본다.
- 헤드리스 실행 결과에 나오는 비용 값은 구독으로 돌 때도 환산 금액으로 표시될 수 있다. 관련: [헤드리스 claude -p 실행의 진행 표시·앱 목록 넣기·비용 표시](헤드리스 claude -p 실행의 진행 표시·앱 목록 넣기·비용 표시.md)

## 참고
- Claude Code 공식 문서: Costs, Authentication
- Anthropic Console 도움말: Billing
