# 대화 기록(jsonl)으로 작업 관제 대시보드와 헤드리스 실행기 만들기

> 분류: Claude Code · 최근 갱신: 2026-12-09

## 한 줄 요약
Claude Code가 이미 남기는 대화 기록(`~/.claude/projects/*/*.jsonl`)과 세션 파일만 읽어도 요청·계획 단계·요약·고친 파일·토큰을 모은 작업 대시보드를 LLM 토큰 없이 만들 수 있다. 작업을 먼저 등록하고 `claude -p`로 계획→승인→개발을 돌리는 실행기를 붙이면 "작업 중심" 관리가 된다.

## 내용
### 데이터 원천
- 대화 jsonl: 사람 요청 원문, 도구 호출(실행 명령·Edit/Write 경로), 응답별 `usage`(입력·캐시 생성·캐시 읽기·출력), 모델, 계획·요약 도구 호출 내용. 서브에이전트 기록도 같은 폴더 아래에 따로 있다.
- 열린 세션 파일(`~/.claude/sessions/*.json`)에 세션 제목과 busy·idle 상태가 있다.
- 저장소는 Node 22+ 내장 SQLite(`node:sqlite`) 파일 하나면 충분하다. FTS5 전문 검색이 한글에서도 동작했다. 2개월 반 치 약 2GB를 처음 다 읽는 데 11초, 이후 증분 읽기는 수십 ms.

### 원본 보존
- Claude Code는 기본 설정에서 오래된(기본 30일) 대화 파일을 지울 수 있다. `settings.json`의 `cleanupPeriodDays`로 보관 기간을 늘린다(1년이면 수 GB~10GB 수준).
- 수집 DB를 처음부터 다시 만들 때(rebuild)는 먼저 백업하고, **원본 파일이 남은 세션만** 지우고 다시 모은다. 원본이 지워진 세션까지 지우면 기록을 잃는다.

### 수집할 때 함정
- "사람 요청 = 새 턴"으로 세면 빠지는 것: 다른 세션이 띄운 곁가지 세션(첫 요청이 시스템 알림 태그로 시작), 예약 작업 실행. 이들을 턴으로 세지 않으면 토큰이 어느 작업에도 안 붙는다.
- 반대로 하루 뒤 들어온 알림에 답한 응답이 앞 턴의 마지막 응답이 되면 턴 시간이 수십 시간으로 부풀어진다. 응답 간격이 일정 시간(예: 30분)을 넘으면 토큰만 더하고 시간은 늘리지 않는다.
- 토큰은 응답 id(message.id)마다 한 번만 센다(같은 응답이 여러 줄로 기록됨). 서브에이전트 토큰은 그 시각의 부모 턴에 붙인다. 도구 시간은 병렬 호출 겹침을 한 번만 센다.
- 포크한 세션은 원래 대화가 복사되어 같은 요청이 두 번 나온다.
- 셸 명령으로 파일을 고치면 Edit/Write 기록에 안 남는다. 작업 폴더의 변경은 시작 시점 파일 목록·수정 시각을 남겨 비교하거나 git 기준점 diff로 잡는다.
- 시험 결과를 작업에 붙일 때 시간 창을 넓게 잡으면(예: 3시간) 다른 세션이 돌린 결과가 붙는다. 결과 직전 짧은 창(30분) 안에서 그 작업이 실행한 시험 명령으로 연결한다.
- "검증됨" 같은 상태는 모델의 말이 아니라 시험 결과 파일(증거)로만 정한다. 증거가 고친 파일을 덮지 않으면 "없음", 검증 뒤 다시 고쳤으면 "낡음".

### 작업 중심 구조
- 세션을 먼저 보고 작업을 짐작해 묶으면 한계가 있다. 이슈 트래커·에이전트 칸반 도구들처럼 **작업(ID)이 먼저, 세션·브랜치·커밋·결과는 작업에 붙는 실행 기록**으로 둔다. 상태는 작업 기준(할 일→진행→결정 대기→검증 대기→완료), 완료는 사람 확인이나 증거로.
- 자동으로 못 붙인 활동은 "분류 대기함"에 모아 한 번에 정리한다.

### 헤드리스 실행기
- 대시보드 서버가 `claude -p`를 백그라운드로 띄운다. 계획 단계는 읽기 전용 권한 모드, 사람이 승인하면 같은 세션을 이어(`--resume`) 개발 단계를 돌린다. 개발은 별도 git worktree에서.
- 단계마다 `--max-budget-usd` 상한을 준다. 이 값은 토큰을 모델 단가로 환산한 금액이라 구독 사용이면 실제 결제가 아니다. 토큰 기준 상한이 필요하면 실행기가 기록의 usage를 세다가 멈춘다.
- 읽기 전용 모드여도 임시 폴더 쓰기 등은 막히지 않을 수 있어, 실행기 세션 전용 가드 훅(push·비밀 파일·작업 폴더 밖 쓰기 차단)을 따로 둔다.
- 사람 관문은 두 번: 계획 승인, 결과 확인 후 커밋 버튼. push·배포는 실행기가 하지 않는다.
- 작업 트리를 지운 뒤에도 결과를 보려면 변경 목록과 diff 스냅숏을 DB에 저장한다. 지운 트리의 커밋은 별도 ref에 보관해 두면 되살릴 수 있다.
- 짧은 작업도 계획+개발+커밋에 $1~2 수준(환산)이 든다.

## 핵심 코드
```javascript
// 대화 기록에서 응답별 토큰을 한 번씩 합치기 (node 22+)
const fs = require('fs'), path = require('path'), os = require('os');
const { DatabaseSync } = require('node:sqlite');
const db = new DatabaseSync(path.join(os.homedir(), '.claude/dash/dash.db'));
db.exec(`CREATE TABLE IF NOT EXISTS usage(msg_id TEXT PRIMARY KEY, session TEXT, ts TEXT,
         input INT, cache_create INT, cache_read INT, output INT, model TEXT)`);
const ins = db.prepare(`INSERT OR IGNORE INTO usage VALUES(?,?,?,?,?,?,?,?)`);
function ingest(file) {
  for (const line of fs.readFileSync(file, 'utf8').split('\n')) {
    if (!line) continue;
    const r = JSON.parse(line), m = r.message;
    if (r.type !== 'assistant' || !m || !m.usage) continue;
    const u = m.usage;
    ins.run(m.id, r.sessionId, r.timestamp, u.input_tokens || 0,
            u.cache_creation_input_tokens || 0, u.cache_read_input_tokens || 0,
            u.output_tokens || 0, m.model || '');           // msg_id 중복은 무시
  }
}
```

```sql
-- 한글 전문 검색 (SQLite FTS5)
CREATE VIRTUAL TABLE IF NOT EXISTS req_fts USING fts5(text, tokenize='unicode61');
SELECT rowid, snippet(req_fts, 0, '[', ']', '…', 10) FROM req_fts WHERE req_fts MATCH '"부재자"';
```

```bash
# 계획(읽기 전용) → 승인 뒤 같은 세션 이어서 개발
claude -p "작업 T-0001 계획을 세워라: ..." --session-id "$SID" \
  --permission-mode plan --max-budget-usd 3 --output-format json > plan.json
claude -p "승인됨. 계획대로 구현하고 검증하라." --resume "$SID" \
  --max-budget-usd 15 --output-format json > dev.json
```

```json
// ~/.claude/settings.json — 원본 대화 파일 보관 기간(일)
{ "cleanupPeriodDays": 365 }
```

## 주의할 점
- 대시보드 서버는 `127.0.0.1`에만 열고, Host 헤더 확인·쓰기 요청 헤더 요구·폴더 밖 파일 읽기 차단을 둔다.
- 대화 기록에는 비밀값이 섞일 수 있으니 외부로 내보내거나 공유 저장소에 올리지 않는다.
- 실행 중에 대시보드 서버를 다시 켜면 띄운 백그라운드 실행이 끊길 수 있다.
- 기록 형식은 버전에 따라 바뀔 수 있으므로 수집기에 자체 시험과 "다른 방법으로 합계를 내 대조"하는 명령을 둔다.

## 참고
- Claude Code 문서: Settings(cleanupPeriodDays), CLI reference(`-p`, `--resume`, `--permission-mode`, `--max-budget-usd`, `--output-format`)
- SQLite FTS5 문서, Node.js `node:sqlite`
- 관련 노트: [긴 세션·서브에이전트의 토큰 사용과 세션 나누기](긴 세션·서브에이전트의 토큰 사용과 세션 나누기.md)
