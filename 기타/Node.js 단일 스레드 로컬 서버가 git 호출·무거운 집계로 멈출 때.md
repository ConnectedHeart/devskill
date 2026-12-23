# Node.js 단일 스레드 로컬 서버가 git 호출·무거운 집계로 멈출 때

> 분류: 기타 · 최근 갱신: 2026-12-22

## 한 줄 요약
요청을 한 번에 하나씩 처리하는 Node 서버에서 항목마다 git 같은 자식 프로세스를 동기로 띄우거나 쓰지 않는 집계를 주기적으로 돌리면, 상관없는 요청(없는 주소까지)도 수 초씩 밀린다. 저장소당 한 번 호출·결과 기억·요청 합치기·필요한 것만 계산으로 푼다.

## 내용
- **알아보는 법**: 아무 일도 안 하는 API(404 주소)도 2~4초 걸리면 이벤트 루프가 막힌 것이다. `node --inspect`로 잠깐 CPU 프로파일을 떠 어느 함수가 시간을 쓰는지 본다(끝나면 디버그 포트를 닫는다).
- **흔한 원인**
  - 목록 항목마다 `git rev-parse`·`git cherry`·`git remote`를 따로 실행(한 화면에 수백 번). Windows에서는 프로세스 생성 자체가 비싸고 백신 검사까지 붙어 한 번에 수백 ms가 될 수 있다.
  - 5초마다 폴링하는 API가 화면에 필요한 숫자 두 개를 위해 수천 건 집계 함수를 통째로 호출.
  - 창을 열 때마다 원격 브랜치 수백 개를 날짜순 정렬하는 git 실행.
  - 주기 수집이 없는 폴더를 매번 열어 예외를 내거나, 바뀌지 않은 파일마다 DB 쓰기 잠금을 잡음.
- **고치는 순서**
  1. 저장소마다 한 번: `git for-each-ref`로 모든 브랜치·원격 해시를 한 번에 읽는다.
  2. 입력이 그대로면 재사용: 브랜치 끝 해시·기준 해시가 같으면 이전 판정 결과를 쓴다. 바뀌지 않는 값(끝난 작업의 커밋 시각)은 처음 한 번만.
  3. 동시 요청 합치기: 진행 중인 계산 Promise를 공유한다. 쓰기 동작 뒤에는 기억을 비운다.
  4. 짧은 TTL 기억: 브랜치 목록처럼 자주 안 바뀌는 것은 1분 기억, 원격 가져오기 뒤 즉시 비움.
  5. 화면은 먼저 그리고 느린 목록은 도착하면 채운다.
  6. 폴링 API는 필요한 값만 세는 가벼운 경로(`lite` 옵션)를 쓴다.
  7. 상세 화면의 변경 비교(diff)처럼 무거운 git은 본문 API에서 떼어 별도 요청으로 받고, 비동기로 실행한다. 열려 있는 상세 화면 하나가 5초마다 동기 diff를 돌리면 다른 화면까지 모두 밀린다.
  8. 오래 걸리는 목록은 마지막 결과를 먼저 돌려주고 뒤에서 갱신한다. 서버를 켠 뒤 첫 계산은 미리 해 둔다.
- **브랜치 수보다 실행 횟수**: ref 1,000여 개를 `for-each-ref`로 읽는 시간(0.17초)은 `git --version`(0.16초)과 거의 같았다. 줄일 것은 git 실행 횟수다. git 폴더인지는 `.git`이 있는지로 확인하면 git을 띄우지 않아도 된다.
- **고쳤는데 그대로 느리면** 서버가 옛 코드로 돌고 있는지 본다. 프로세스 시작 시각과 파일 수정 시각을 비교한다.
- **효과 확인**: 화면 시간과 함께, 빈 요청을 계속 보내 최대 지연을 잰다. 한 사례에서 동기 diff를 떼어 낸 뒤 2.9초에서 0.35초로 줄었다.
- **줄이지 말아야 할 것**: 파일 상태(stat) 확인 1,500번은 수십 ms라 괜찮다. "최근 파일만 보기"처럼 날짜로 거르면 오래 쉬다 이어 쓴 파일을 놓친다. 크기 비교로 충분하다.

## 핵심 코드
```javascript
// 1) 저장소당 git 한 번으로 모든 ref 해시
const { execFileSync } = require('child_process');
function refMap(repo) {
  const out = execFileSync('git', ['-C', repo, 'for-each-ref', '--format=%(refname) %(objectname)'], { encoding: 'utf8' });
  return new Map(out.trim().split('\n').map(l => l.split(' ')));
}
```

```javascript
// 2) 입력 해시가 같으면 판정 재사용, 3) 동시 요청은 한 번 계산 공유
const memo = new Map();             // key: branch, value: { tip, base, result }
let inflight = null;
function listOnce(compute) {
  if (!inflight) inflight = compute().finally(() => { inflight = null; });
  return inflight;
}
function judge(branch, tip, base, fn) {
  const m = memo.get(branch);
  if (m && m.tip === tip && m.base === base) return m.result;
  const result = fn();
  memo.set(branch, { tip, base, result });
  return result;
}
```

```javascript
// 4) 바뀐 파일만 잠금: 오프셋 표를 한 번 읽고 크기 비교
const offsets = new Map(db.prepare('SELECT path, offset FROM file_offsets').all().map(r => [r.path, r.offset]));
for (const f of files) {
  const size = fs.statSync(f).size;
  if (offsets.get(f) === size) continue;      // 안 바뀜: 잠금 없이 통과
  db.exec('BEGIN IMMEDIATE'); /* 다시 확인 후 새 줄만 읽기 */ db.exec('COMMIT');
}
```

```javascript
// 5) 무거운 git은 비동기로, 마지막 결과를 먼저 돌려주고 뒤에서 갱신
const { execFile } = require('child_process');
const { promisify } = require('util');
const run = promisify(execFile);
const cache = new Map();            // key -> { at, value, pending }
async function diffStat(dir, ttl = 10000) {
  const c = cache.get(dir) || {};
  if (!c.pending && (!c.at || Date.now() - c.at > ttl)) {
    c.pending = run('git', ['-C', dir, 'diff', '--stat'], { maxBuffer: 1 << 24 })
      .then(r => { c.value = r.stdout; c.at = Date.now(); return c.value; })
      .finally(() => { c.pending = null; });
    cache.set(dir, c);
  }
  if (c.value === undefined) return c.pending;       // 첫 요청만 기다린다
  if (c.pending) c.pending.catch(() => {});          // 뒤에서 갱신, 실패해도 옛 값 유지
  return c.value;
}
```

## 주의할 점
- 기억(캐시)은 쓰기 동작(반영·push·삭제) 뒤 반드시 비운다. 안 그러면 방금 한 일이 목록에 안 보인다.
- 고친 뒤에는 이전 결과와 목록 내용이 같은지(건수·항목) 대조한다.
- 실행 중 작업이 있는 서버를 재기동하면 그 작업이 끊긴다. 측정은 DB 사본으로 띄운 임시 서버에서 하고, 본 서버 반영은 쉬는 때 한다.
- 근본적으로는 무거운 일을 `worker_threads`나 비동기 `execFile`로 옮기는 방법도 있다.

## 참고
- Node.js 문서: Don't Block the Event Loop, `--inspect`·`--cpu-prof`
- git for-each-ref
