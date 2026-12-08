# Oracle 문자 집합 혼합 오류(ORA-12704)와 COALESCE·NVL·UNION ALL

> 분류: DB·SQL / Oracle · 최근 갱신: 2026-12-07

## 한 줄 요약
Oracle에서 CHAR·VARCHAR2 계열과 NCHAR·NVARCHAR2 계열 값을 한 열로 합치면(UNION ALL, COALESCE, CASE) ORA-12704가 난다. 같은 쿼리가 DDL대로 만든 DB에서는 되고 실제 운영 DB에서만 깨지는 경우가 많으므로, 실제 컬럼 타입을 조회하고 `TO_CHAR`·`NVL`·`EXISTS`로 섞이지 않게 쓴다.

## 내용
### 왜 사이트마다 다르게 깨지나
- 저장소 DDL에는 VARCHAR2인데, 이관·수작업으로 만든 운영 DB에는 같은 컬럼이 NVARCHAR2·NCHAR인 경우가 있다. 한 테이블만 N 타입이면 그 테이블과 합치는 쿼리만 깨진다.
- 단일 테이블 조회나 단순 비교(`=`)는 Oracle이 암묵 변환해 주므로 대개 통과한다. 문제는 **결과 타입을 하나로 정해야 하는 곳**이다.

### 오류가 나는 곳과 고치는 법
| 구조 | 증상 | 고치는 법 |
|---|---|---|
| `SELECT a.col … UNION ALL SELECT b.col …` (한쪽 N 타입) | ORA-12704 | 양쪽을 `TO_CHAR(col)`로 감싸 같은 계열로 맞춤 |
| `COALESCE(a.col, b.col)` | ORA-12704 | `NVL(a.col, b.col)` — NVL은 둘째 값을 첫째 값의 타입으로 변환 |
| `x IN (SELECT … WHERE t.k = 바깥.k UNION ALL SELECT … WHERE t2.k = 바깥.k)` | 출력 열을 맞춰도 ORA-12704 | `EXISTS (…) OR EXISTS (…)`로 바꿈 |

- 셋째 경우가 까다롭다. Oracle은 IN 서브쿼리를 조인으로 풀면서 **상관 조건에 쓰인 컬럼(k)까지 UNION 결과 열로 만든다**. 그래서 SELECT 목록의 컬럼을 `TO_CHAR`·`TO_NCHAR`로 맞춰도, 두 갈래의 상관 컬럼 타입이 다르면 계속 실패한다. EXISTS는 UNION이 없어 섞일 일이 없다.

### COALESCE와 NVL 차이
| | COALESCE | NVL |
|---|---|---|
| 표준 | SQL 표준(MySQL에도 있음) | Oracle 계열 전용(MySQL은 `IFNULL`) |
| 인자 | 2개 이상 | 정확히 2개 |
| 결과 타입 | 인자들이 같은 계열이어야 함 | 첫 인자 타입으로 맞춤 |
| 계산 | 단락 평가(앞이 NULL 아니면 뒤 계산 안 함) | 두 인자 모두 계산(둘째가 서브쿼리면 비용) |

- `COALESCE(a, TO_NCHAR(b))`처럼 한쪽을 명시 변환하는 방법도 있지만, 특정 DB의 타입을 코드에 박게 되어 DDL대로인 DB에서는 결과 타입이 바뀐다. 첫 컬럼 타입을 따르는 NVL이 어느 스키마에서도 안전하다.

### TO_CHAR로 감싸면 인덱스를 못 쓰나
- 못 쓰게 되는 것은 **조건에 쓰인 인덱스 컬럼**을 감쌀 때다(`WHERE TO_CHAR(col) = :x`).
- SELECT 출력 열, 조건의 값 쪽(`col = TO_CHAR(:x)`), IN 서브쿼리가 돌려주는 값을 감싸는 것은 인덱스 사용과 무관하다.
- 오히려 VARCHAR2 컬럼과 NVARCHAR2 값을 비교하면 Oracle이 VARCHAR2 쪽(컬럼)을 변환해 인덱스를 잃을 수 있다. 값 쪽을 먼저 맞춰 두는 편이 낫다.

### 운영 DB에서 안전하게 확인하기
- 실제 컬럼 타입은 `ALL_TAB_COLUMNS`로 본다.
- 쿼리를 `SELECT * FROM (<쿼리>) T WHERE 1=0`으로 감싸면 데이터 행을 읽지 않고 구문·타입 오류만 확인할 수 있다(읽기 전용 계정으로).
- 함정: `SELECT COUNT(*) FROM (<쿼리>)`로 감싸면 옵티마이저가 쓰지 않는 열을 잘라내 ORA-12704가 숨는다. 열 전체를 남기는 `SELECT *` 래퍼를 쓴다.
- 원인 좁히기는 한 번에 한 식만 바꾼 변형(갈래 하나만, 상관 조건 없이, 식 하나만 상수로)을 여러 개 만들어 같이 돌린다.

## 핵심 코드
```sql
-- 1) 실제 타입 확인: N 타입이 섞였는지
SELECT table_name, column_name, data_type
  FROM all_tab_columns
 WHERE owner = :owner
   AND table_name IN ('ORDERS', 'ORDERS_ARCHIVE')
   AND data_type IN ('CHAR', 'VARCHAR2', 'NCHAR', 'NVARCHAR2', 'NCLOB')
 ORDER BY table_name, column_name;
```
```sql
-- 2) 데이터 없이 구문·타입만 검사 (COUNT 래퍼는 열을 잘라내 오류를 숨김)
SELECT * FROM (
  SELECT o.order_id, o.status FROM orders o
  UNION ALL
  SELECT a.order_id, a.status FROM orders_archive a
) t WHERE 1 = 0;
```
```sql
-- 3) UNION ALL 양쪽 타입 맞추기
SELECT TO_CHAR(o.status) status FROM orders o
UNION ALL
SELECT TO_CHAR(a.status) status FROM orders_archive a;

-- 4) COALESCE → NVL (첫 인자 타입을 따름)
SELECT NVL(i.category_id, s.category_id) category_id
  FROM saved_items s LEFT JOIN items i ON i.item_id = s.item_id;
```
```sql
-- 5) 상관 조건이 있는 IN (… UNION ALL …) → EXISTS OR EXISTS
-- 전: 상관 컬럼(company_id) 타입이 두 테이블에서 다르면 실패
--   AND f.group_id IN (SELECT group_id FROM group_members WHERE company_id = f.company_id AND dept_id = :deptId
--                      UNION ALL
--                      SELECT group_id FROM groups WHERE company_id = f.company_id AND scope = 'ALL')
AND (
      EXISTS (SELECT 1 FROM group_members m
               WHERE m.company_id = f.company_id AND m.group_id = f.group_id AND m.dept_id = :deptId)
   OR EXISTS (SELECT 1 FROM groups g
               WHERE g.company_id = f.company_id AND g.group_id = f.group_id AND g.scope = 'ALL')
)
```

## 주의할 점
- 고칠 때 Oracle·Tibero 판만 바꾸고 MySQL 판은 그대로 둘 수 있다(MySQL은 이 문제가 없음). 바꾼 DB와 안 바꾼 DB를 기록해 둔다.
- 같은 구조의 다른 쿼리(목록·상세·건수)도 함께 찾아 검사한다. 건수 쿼리만 통과했다고 목록 쿼리가 안전한 것은 아니다.
- 지금 통과한 쿼리도 나중에 CASE·COALESCE·UNION으로 N 타입 컬럼과 VARCHAR2 컬럼을 섞으면 같은 오류가 난다.

## 참고
- Oracle Database SQL Language Reference: Data Type Comparison Rules, NVL, COALESCE
- [DB별 SQL에서 조용히 틀리는 조건식 패턴](../DB별 SQL에서 조용히 틀리는 조건식 패턴.md)
- [인덱스를 타는 조건과 온라인 인덱스 추가(INPLACE·LOCK=NONE)](../인덱스를 타는 조건과 온라인 인덱스 추가(INPLACE·LOCK=NONE).md)
