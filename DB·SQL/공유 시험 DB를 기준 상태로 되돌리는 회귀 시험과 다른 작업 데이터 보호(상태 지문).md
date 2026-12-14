# 공유 시험 DB를 기준 상태로 되돌리는 회귀 시험과 다른 작업 데이터 보호(상태 지문)

> 분류: DB·SQL · 최근 갱신: 2026-12-11

## 한 줄 요약
회귀 시험이 시작·끝에 시험 DB를 기준본으로 되돌리게 만들면, 같은 DB에 다른 작업이 넣어 둔 준비 데이터까지 "오염"으로 보고 지운다. 회귀 시험이 DB에 쓸 때마다 DB 상태 요약값(지문)을 잠금 파일에 남겨 두면, 다음 실행이 "끊긴 내 실행의 흔적"과 "그 뒤에 누가 쓴 데이터"를 구분해 후자는 지우지 않고 멈출 수 있다.

## 내용
### 어떻게 지워지나
- 쓰기 회귀 시험은 매번 같은 조건에서 돌도록 기준본 스키마를 따로 두고, 시작할 때와 끝날 때 시험 DB를 기준본으로 되돌린다. 열 구성이 바뀐 테이블은 DROP 후 기준본으로 다시 만들고, 행만 바뀐 테이블은 기준 행으로 덮어쓴다.
- 다른 작업(예: 새 기능 시험)이 같은 시험 DB에 열을 추가하고 데이터를 넣은 뒤, 검증 절차대로 회귀 시험을 돌리면 그 열과 데이터가 모두 사라진다. 누가 잘못한 것이 아니라 두 단계의 순서가 맞지 않은 것이다.
- 회귀 시험끼리 겹치지 않게 하는 잠금 파일은 이 경우를 막지 못한다. 직접 넣은 데이터는 잠금과 무관하게 들어오기 때문이다.

### 1단계: 다르면 지우지 말고 멈추기
- 시작할 때 기준과 다른 것을 나눠 본다.
  - 로그인 기록처럼 누가 접속만 해도 생기는 테이블만 다르면 → 되돌리고 진행.
  - 일반 테이블 행, 열 추가, 새 테이블, 트리거가 다르면 → "다른 작업의 데이터가 있음"으로 멈추고 어떤 테이블이 다른지 알려 준다. 그 작업이 끝나면 사람이 되돌림 명령을 실행한 뒤 다시 돌린다.
- 남는 문제: 회귀 실행이 중간에 죽어 잠금 파일이 남은 경우에는 "내 실행이 남긴 중간 상태"이므로 되돌려야 하는데, 그 사이에 누가 데이터를 넣었는지 알 수 없다.

### 2단계: 상태 지문으로 구분하기
- 회귀 시험이 DB에 쓸 때마다(시작, 요청 하나하나, 준비 SQL, 초기화 직후) 그 순간의 DB 상태 요약값을 잠금 파일에 적는다. 지문에는 테이블 내용 체크섬, 열 구성, 트리거 목록을 넣고, 로그인 기록 테이블은 뺀다.
- 다음 실행이 남은 잠금 파일을 보면 마지막 지문과 지금 DB 지문을 비교한다.
  - 같음 → 끊긴 실행이 남긴 그대로 → 되돌리고 진행.
  - 다름 → 그 뒤에 누가 썼음 → 지우지 않고 멈추고, 몇 시 이후 어느 테이블이 바뀌었는지 알려 준다.
  - 지문이 없음(옛 실행) 또는 애매함(쓴 직후 지문을 적기 전에 끊김) → 지우지 않는 쪽을 택해 멈춘다. 되돌림 명령 한 번이면 풀린다.
- 비용: 지문 계산에 시작·준비 SQL마다 약 0.7초가 더 들었고 요청마다 드는 시간은 거의 없었다(가벼운 시험 DB 기준).

### 더 근본적인 방법
- 작업(또는 서버 포트)마다 시험 DB 스키마를 따로 둔다. 같은 DB 프로그램 안에서 기준본 스키마를 복제해 쓰면 메모리는 거의 늘지 않는다. 그러면 서로의 데이터를 지울 일이 없다.

## 핵심 코드
지문 만들기(MySQL·MariaDB, Node + mysql2)
```javascript
const crypto = require('crypto');
async function fingerprint(conn, schema, skip = ['login_log']) {
  const [tables] = await conn.query(
    `SELECT table_name AS t FROM information_schema.tables
      WHERE table_schema = ? AND table_type = 'BASE TABLE' ORDER BY table_name`, [schema]);
  const names = tables.map(r => r.t).filter(t => !skip.includes(t));
  const [sums] = await conn.query(`CHECKSUM TABLE ${names.map(t => `\`${schema}\`.\`${t}\``).join(',')}`);
  const [cols] = await conn.query(
    `SELECT table_name, column_name, column_type, is_nullable, column_default
       FROM information_schema.columns WHERE table_schema = ? ORDER BY table_name, ordinal_position`, [schema]);
  const [trg] = await conn.query(
    `SELECT trigger_name, action_statement FROM information_schema.triggers
      WHERE trigger_schema = ? ORDER BY trigger_name`, [schema]);
  return crypto.createHash('sha256').update(JSON.stringify([sums, cols, trg])).digest('hex');
}
```

시작할 때 판정
```javascript
const lock = readLock();                        // { pid, fp, at } 또는 null
const now = await fingerprint(conn, 'test_db');
if (lock && !isAlive(lock.pid)) {               // 끊긴 실행이 남긴 잠금
  if (lock.fp && lock.fp === now) await restoreBase();          // 내 흔적뿐 → 되돌림
  else throw new Error(`DB_DIRTY: ${lock.at} 이후 다른 쓰기 있음. 확인 후 되돌린 뒤 다시 실행`);
} else if (await diffExceptLoginTables()) {
  throw new Error('DB_DIRTY: 다른 작업의 준비 데이터가 있음');
}
writeLock({ pid: process.pid, fp: await fingerprint(conn, 'test_db'), at: new Date().toISOString() });
// 이후 DB에 쓸 때마다 writeLock(...)으로 지문을 갱신한다
```

포트별 스키마 복제(기준본에서)
```bash
mysqldump --no-data --routines --triggers base_db | mysql test_db_18085
mysqldump --no-create-info --skip-triggers base_db | mysql test_db_18085   # 트리거는 위에서 이미 만듦
```

## 주의할 점
- `CHECKSUM TABLE`은 큰 테이블에서 느리다. 시험 DB처럼 작은 DB에 맞는 방법이다.
- 지문 비교가 같다고 해서 중간에 누가 썼다가 원래대로 돌려놓은 경우까지 구분하지는 못한다. 그 경우는 되돌려도 잃는 것이 없다.
- 직접 준비 데이터를 넣어 시험하는 작업은 회귀 시험 전에 끝내거나, 회귀 시험 뒤에 준비 SQL을 다시 넣는다는 규칙을 문서에 같이 적어 둔다.

## 참고
- MySQL 문서: `CHECKSUM TABLE`, `INFORMATION_SCHEMA.COLUMNS`, `INFORMATION_SCHEMA.TRIGGERS`
- 관련 노트: [DB 변경 스크립트를 단계별 자동 롤백으로 실행하기](DB 변경 스크립트를 단계별 자동 롤백으로 실행하기.md)
