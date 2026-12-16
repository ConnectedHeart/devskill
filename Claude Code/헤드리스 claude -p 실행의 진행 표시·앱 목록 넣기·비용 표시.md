# 헤드리스 claude -p 실행의 진행 표시·앱 목록 넣기·비용 표시

> 분류: Claude Code · 최근 갱신: 2026-12-15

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
- **이어 간 실행의 비용은 누적값이다**: `--resume`이나 `--fork-session`으로 같은 대화를 이어 가면, 결과의 `total_cost_usd`(와 `modelUsage`)는 이번 실행 몫이 아니라 그 대화의 지난 비용까지 합친 값으로 나왔다(대화 기록에 남은 누적 비용을 되살려 더하는 것으로 보임). 실행기가 단계마다 이 값을 그대로 더하면 실제의 몇 배로 부풀려진다(관찰 사례: 기록 약 $380, 실제 약 $94). 세션별로 직전 누적값을 저장해 두고 빼서 증분만 기록한다. 지난 기록을 고칠 때는 DB를 먼저 백업하고 실행 출력으로 다시 계산한다.
- **구독인지 API 종량인지 확인**: 결과 JSON의 `apiKeySource`가 `none`이면 로그인 계정(구독)으로 돈 것이다. API 요금은 Claude Console의 Usage·Cost·Billing 화면에서, 구독 한도는 claude.ai 설정의 사용량 화면에서 본다.
- **실행 중인 작업에 읽기 전용으로 묻기**: 실행 중인 세션에 직접 말을 걸면 두 프로세스가 같은 기록에 쓴다. `claude -p --resume <세션> --fork-session --permission-mode plan`으로 대화를 복제해 물으면 원래 실행은 그대로 계속 돈다. 대화가 길고 캐시가 식었으면 한 번에 몇 달러가 들 수 있어(관찰: 51만 토큰 대화 약 $2.8, 캐시가 살아 있으면 약 $0.45), 기록 요약만 넣고 도구 없이 묻는 가벼운 방식을 기본으로 두는 편이 낫다. 복제본에는 원래 실행의 백그라운드 명령이 멈춘 것처럼 보이므로 그 점을 질문 글에 알려 준다.
- **긴 실행의 컨텍스트 줄이기**: 계획→질문→개발→커밋을 한 대화로 이어 가면 개발 단계가 계획 때 읽은 내용을 안고 시작하고, 긴 개발 실행 하나에서 컨텍스트가 수십만 토큰까지 커진다. 단계 경계에서 대화가 일정 크기(예: 8만 토큰)를 넘으면 인계 글(요청, 계획 전문, 질문·답, 앞 단계 결과, 바뀐 파일)을 넣은 새 세션으로 시작하고, 세부 작업이 많으면 몇 개씩 묶어 새 세션으로 돌린다. 안전장치로 `CLAUDE_CODE_AUTO_COMPACT_WINDOW=200000`을 주면 한 세션이 그 근처까지 커질 때 자동 압축이 일어났다(관찰한 버전 기준). `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`는 기준 창이 커서 효과가 없었다.
- **별도 콘솔 창이 안 닫힘**: 헤드리스 세션에는 앱 터미널 탭 도구가 없어 외부 CLI를 새 콘솔로 띄우게 되는데, `cmd.exe /k`로 띄우면 명령이 끝나도 창이 남는다. `/c`로 띄우거나, 끝난 뒤 몇 초 기다렸다 닫는 감싸기 배치를 정해 두고 지시문에 그 방식만 쓰라고 적는다.
- **알림 빈틈**: 완료 알림을 Stop 훅에 걸어 두면, 예산 상한·프로세스 오류로 끊긴 실행은 Stop 훅이 안 불려 알림이 빠질 수 있다. 실행기가 종료 코드를 보고 직접 알림을 남겨야 한다.
- **앱 목록에 넣은 세션은 통제 밖에서 돌 수 있다**: `claude --desktop --resume`으로 앱에 넣은 세션은 앱에 살아 있는 프로세스로 남는다. 다른 세션이 그 세션에 메시지를 보내면 실행기와 상관없이 턴이 돌고, 그 턴은 실행기의 기록·예산·동시 실행 수·가드 어디에도 잡히지 않는다. 일괄 통제가 필요하면 자동으로 앱에 넣지 말고(사용자가 누를 때만), 추가 요청은 실행기의 "다시 열기"로만 받는다.
- **결과를 낸 뒤 프로세스가 안 끝나는 경우**: 세션이 백그라운드 명령(예: 오래 걸리는 `git log -S`)을 남긴 채 답을 끝내면 `result` 이벤트는 왔는데 프로세스가 종료되지 않아 실행기가 계속 기다린다. `result`를 받은 뒤 정해 둔 시간(예: 60초) 안에 끝나지 않으면 결과로 마무리하고 프로세스 트리를 끈다. 지시문에도 "오래 걸리는 명령을 백그라운드에 남긴 채 답을 끝내지 않는다"를 넣는다.
- **빈 결과 글로 이전 결과를 덮지 않기**: 실행이 결과 글 없이 끝날 수 있다. 실행기가 그 빈 글로 이전 결과(검토 기록 등)를 덮어쓰면 다음 판정이 틀어지므로, 비어 있으면 이전 글을 그대로 두고 실패로 멈춰 다시 시도하게 한다.
- **부모 세션 환경 변수 상속**: 실행기를 Claude 세션 안에서 켜면 그 세션의 ID 같은 환경 변수가 자식에 상속된다. 이 값으로 잠금 주인 등을 정하면 엉뚱한 세션 소유로 잡히므로, 실행기가 쓰는 식별자는 고정 규칙(`runner-<작업>`)으로 직접 정한다.
- **헤드리스에서 ask 규칙 명령은 항상 거절**: `-p` 세션에서 권한 규칙이 ask인 명령은 묻지 못하고 자동 거절되며, PreToolUse 훅이 허락해도 넘지 못했다. 그런 단계는 세션이 질문으로 남기고 멈추게 하고, 사람이 화면에서 승인하면 실행기가 직접 실행한다.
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

이어 간 실행의 비용을 증분으로 저장
```javascript
// lastCum: 세션별 마지막 누적 비용을 저장해 두는 Map(또는 DB 칸)
function runCost(sessionId, result) {
  const cum = result.total_cost_usd || 0;          // --resume 이면 대화 전체 누적값
  const prev = lastCum.get(sessionId) || 0;
  lastCum.set(sessionId, cum);
  return Math.max(0, cum - prev);                  // 이번 실행 몫만 작업 비용에 더한다
}
```

실행 중인 세션에 읽기 전용으로 묻기, 자동 압축 걸기
```bash
# 원래 실행은 그대로 두고 대화를 복제해 묻는다(쓰기 도구는 가드 훅으로도 막는다)
claude -p "지금 어디까지 했고 왜 오래 걸리는지 요약해 줘" \
  --resume "$SESSION_ID" --fork-session --permission-mode plan --output-format json

# 실행마다 자동 압축 기준을 준다
CLAUDE_CODE_AUTO_COMPACT_WINDOW=200000 claude -p "$PROMPT" --resume "$SESSION_ID"
```

결과 뒤 멈춘 프로세스 정리, 빈 결과 막기
```javascript
// ev.type === 'result' 를 받으면 유예 타이머를 건다
const GRACE_MS = Number(process.env.RESULT_GRACE_MS || 60000);
let resultEv = null, stallTimer = null;
function onResult(ev) {
  resultEv = ev;
  stallTimer = setTimeout(() => {
    logEvent('result-stall');
    killTree(p.pid);                 // Windows: taskkill /T /F /PID <pid>
    finish(resultEv);                // 받은 결과로 마무리
  }, GRACE_MS);
}
p.on('exit', () => { clearTimeout(stallTimer); if (resultEv) finish(resultEv); });

function finish(ev) {
  if (!ev.result || !ev.result.trim()) {  // 빈 결과 글: 이전 글을 덮지 않는다
    return markFailed('결과 글 없이 끝남 - 이전 결과는 그대로 둠');
  }
  saveResult(ev.result);
}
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
