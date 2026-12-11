# 헤드리스 claude -p 실행의 진행 표시·앱 목록 넣기·비용 표시

> 분류: Claude Code · 최근 갱신: 2026-12-10

## 한 줄 요약
`claude -p`로 돌리는 백그라운드 세션은 앱 목록에도 안 나오고 작업 목록 도구도 없으므로, 답 글 속 약속된 진행 줄을 스트림에서 읽어 진행을 표시하고, 끝난 세션은 `claude --desktop --resume`으로 앱에 넣는다. 결과의 비용 값은 구독 사용 시 실제 청구액이 아니다.

## 내용
- **앱 목록에 안 나오는 이유**: 헤드리스 세션(`claude -p --session-id <id>`)도 대화 기록 파일은 프로젝트 기록 폴더에 남아 터미널 `claude --resume <id>`로는 열리지만, 데스크톱 앱 사이드바에는 앱이 만든 세션만 보인다. `claude --desktop --resume <id>`로 앱에 넣을 수 있다. 출력을 받아오는 자식 프로세스로 실행하면 거부되어, 새(최소화된) 콘솔 창에서 띄웠다.
- **같은 세션에 두 프로세스가 쓰지 않게**: 실행기가 이어 쓰는 중인 세션에 앱에서 말을 걸면 두 프로세스가 같은 기록에 쓴다. 단계가 끝난 뒤에만 연다. 앱의 마지막 활동 시각은 바깥 프로세스가 이어 써도 갱신되지 않았다.
- **진행 표시**: 헤드리스 실행에는 앱의 작업 목록(plan) 도구가 없다. 그래서
  1. 계획 단계 답의 `## 계획` 번호 목록을 세부 작업으로 저장하고(번호 하나 = 세부 작업 하나로 쓰게 안내),
  2. 실행 지시문에 `[단계 3/7 시작] 제목`, `[단계 3/7 끝]`, `[단계 추가] 제목` 같은 줄을 쓰게 하고,
  3. 실행기가 `--output-format stream-json` 출력을 읽으며 정규식으로 반영한다. 도구 호출을 늘리지 않아 비용이 거의 없다.
  - 모델이 줄을 빠뜨리는 경우를 대비해, 끝 줄이 없으면 다음 단계 시작 때 끝남 처리, 실행 종료 때 진행 중 단계를 끝남 처리, 한 번도 안 나온 단계는 대기로 둔다. 같은 제목 추가는 한 번만, 개수 상한을 둔다.
- **병렬 단계**: 계획에서 서로 파일이 겹치지 않는 단계에 `(병렬 A)` 같은 묶음 표시를 하게 하고, 승인 시 "병렬"을 고르면 개발 세션이 한 응답에서 단계마다 서브에이전트를 동시에 띄우게 지시한다. 실행기 프로세스를 여러 개로 늘리는 것보다 바꿀 곳이 적다.
- **비용 값의 의미**: 결과 JSON의 `total_cost_usd`는 토큰 수에 API 공시 단가를 곱한 환산값이고, 구독(Pro/Max) 로그인으로 돌 때도 채워진다. 실제 청구는 구독으로 되며, 이 값은 사용 한도를 얼마나 썼는지 가늠하는 지표다. 환경 변수에 `ANTHROPIC_API_KEY`가 있으면 CLI가 그 키를 먼저 써서 API 종량 청구로 바뀐다. `--max-budget-usd`도 이 환산값 기준으로 실행을 멈추는 장치다.
- **알림 빈틈**: 완료 알림을 Stop 훅에 걸어 두면, 예산 상한·프로세스 오류로 끊긴 실행은 Stop 훅이 안 불려 알림이 빠질 수 있다. 실행기가 종료 코드를 보고 직접 알림을 남겨야 한다.
- **API 시간 초과**: 첫 요청부터 응답이 없으면 CLI가 재시도(여러 번) 후 `Request timed out`(종료 코드 1)로 끝난다. 작업 내용 문제가 아니므로 그대로 다시 시도하면 된다.

## 핵심 코드
실행기(Node) — 진행 줄 읽기
```javascript
const { spawn } = require('child_process');
const p = spawn('claude', ['-p', prompt, '--session-id', sessionId,
  '--output-format', 'stream-json', '--verbose', '--max-budget-usd', '3'], { cwd });
const MARK = /\[단계 (\d+)\/(\d+) (시작|끝)\]\s*(.*)|\[단계 추가\]\s*(.+)/g;
let buf = '';
p.stdout.on('data', d => {
  buf += d; let i;
  while ((i = buf.indexOf('\n')) >= 0) {
    const ev = JSON.parse(buf.slice(0, i)); buf = buf.slice(i + 1);
    if (ev.type === 'assistant') for (const c of ev.message.content)
      if (c.type === 'text') for (const m of c.text.matchAll(MARK)) applyMark(m); // 상태 갱신
    if (ev.type === 'result') saveCost(ev.total_cost_usd);   // 환산 금액
  }
});
```

끝난 세션을 앱 목록에 넣기(Windows, 새 최소화 창)
```powershell
Start-Process -WindowStyle Minimized cmd -ArgumentList '/c', "claude --desktop --resume $sessionId"
```

실행 지시문에 넣는 규칙(예)
```text
각 계획 단계를 시작할 때 "[단계 N/M 시작] 제목", 끝낼 때 "[단계 N/M 끝]" 한 줄을 답 글에 쓴다.
계획에 없던 일이 생기면 "[단계 추가] 제목" 한 줄을 쓰고 이어서 진행 줄을 쓴다.
```

## 주의할 점
- 모델이 진행 줄을 빠짐없이 쓰는지는 보장되지 않으므로 누락 처리 규칙을 반드시 둔다.
- 실행 중 대시보드 서버를 재기동하면 자식 실행이 끊겨 실패가 된다. 재기동 스크립트는 실행 중 작업이 있으면 거부하게 만든다.
- 가드 훅으로 쓰기 범위를 제한한 세션은 허용 범위 밖 파일을 임시 폴더 사본·패치로만 남길 수 있다. 반영 단계를 사람 몫으로 분명히 적는다.

## 참고
- Claude Code 문서: "Run Claude Code programmatically"(headless, `--output-format stream-json`), CLI reference(`--resume`, `--max-budget-usd`)
- [대화 기록(jsonl)으로 작업 관제 대시보드와 헤드리스 실행기 만들기](대화 기록(jsonl)으로 작업 관제 대시보드와 헤드리스 실행기 만들기.md)
