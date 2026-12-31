# 코드와 DB 구조가 어긋나 나는 오류(설치 SQL·업데이트 SQL·뷰)

> 분류: DB·SQL · 최근 갱신: 2026-12-30

## 한 줄 요약
프로그램을 배포해도 테이블과 뷰는 바뀌지 않는다. 컬럼을 쓰는 쿼리만 먼저 들어가거나 설치 SQL과 업데이트 SQL 중 한쪽만 고치면, 특정 설치처에서만 저장·조회가 실패한다.

## 내용
### 어긋나는 대표 경로
| 경로 | 결과 |
|---|---|
| 업데이트 SQL에만 컬럼 추가 | 기존 사이트는 정상, **새로 설치한 곳**만 실패 |
| 설치 SQL에만 추가 | 새 설치는 정상, **기존 사이트**만 실패 |
| 개발 DB에 직접 추가하고 파일에 안 적음 | 개발에서는 되고 다른 곳은 모두 실패 |
| DB 종류별 파일 중 하나만 수정 | 그 DB를 쓰는 곳만 실패 |
| 기능은 빼고 쿼리 수정만 다른 브랜치로 옮김 | 그 브랜치에서 갈라진 제품만 실패 |
| 뷰 정의를 바꾸고 업데이트 SQL에 안 넣음 | 오류 없이 **옛 결과**가 나옴 |

마지막 뷰의 경우가 가장 늦게 발견된다. 컬럼이 없으면 `Unknown column`이나 ORA-00904로 바로 드러나지만, 옛 뷰는 줄이 중복되는 식으로 조용히 틀린다.

### 원인 좁히기
1. 서버 로그에서 `Unknown column`, `doesn't exist`, ORA-00904, ORA-00942를 찾는다.
2. 저장소 이력이 아니라 **그 DB의 딕셔너리**를 조회한다. 저장소로는 운영 DB에 컬럼이 있는지 알 수 없다.
3. 컬럼 이름으로 전체 브랜치의 이력을 찾는다. 한 브랜치만 보면 다른 계열에서 먼저 만든 기능을 놓친다.

### 컬럼을 추가할까, 쿼리에서 뺄까
- 그 컬럼에 값을 저장하고 읽는 코드가 있으면 **컬럼을 추가**한다.
- 쿼리에 이름만 있고 값을 넘기거나 쓰는 코드가 없으면 **쿼리에서 뺀다**. DB 변경 없이 끝나고, 컬럼이 있는 DB에서도 동작한다.

### 막는 방법
- 컬럼·뷰를 바꾸면 설치 SQL과 업데이트 SQL을 같은 커밋에 넣는다. DB 종류별 파일도 함께 고친다.
- 가끔 설치 SQL만으로 빈 DB를 만들어 주요 저장 기능을 돌려 본다. 오래된 개발 DB로는 이 누락이 드러나지 않는다.
- INSERT에는 컬럼 이름을 적는다. 이름 없이 값만 넣으면 컬럼이 하나 늘어난 DB에서 개수가 맞지 않아 실패한다.

## 핵심 코드
```sql
-- MySQL: 컬럼이 있는지와 형식 확인
SELECT COLUMN_NAME, COLUMN_TYPE
  FROM INFORMATION_SCHEMA.COLUMNS
 WHERE TABLE_SCHEMA = DATABASE()
   AND LOWER(TABLE_NAME) = 'orders'
   AND COLUMN_NAME IN ('received_date', 'sender_name');
```
```sql
-- Oracle: 테이블은 있는데 컬럼이 없는 경우까지 한 번에 확인
SELECT T.TABLE_NAME, NVL(C.COLUMN_NAME, '없음') AS COL, C.DATA_TYPE
  FROM ALL_TABLES T
  LEFT JOIN ALL_TAB_COLUMNS C
    ON C.OWNER = T.OWNER AND C.TABLE_NAME = T.TABLE_NAME
   AND C.COLUMN_NAME = 'RECEIVED_DATE'
 WHERE T.OWNER = :owner AND T.TABLE_NAME IN ('ORDERS', 'ORDERS_TEMP');
```
```sql
-- 뷰가 새 정의인지 확인: 새 정의에만 있는 글자를 찾는다. 바꾸기 전 결과는 저장해 둔다
SHOW CREATE VIEW v_orders;                                   -- MySQL
SELECT TEXT FROM ALL_VIEWS WHERE VIEW_NAME = 'V_ORDERS';     -- Oracle
```
```bash
# 컬럼을 처음 쓴 커밋을 모든 브랜치에서 찾기
git log --all --reverse --date=short --format='%ad %h %an %s' -S'received_date' -- '*.xml' '*.sql'
```

## 주의할 점
- 설치 SQL에서 문장 하나만 골라 실행할 때 바로 위의 `DROP TABLE`을 함께 실행하지 않는다. 운영 담당자에게 전달할 때도 이 점을 적는다.
- 업데이트 SQL은 이미 적용된 DB에서 "이미 있음" 오류가 날 수 있다. 먼저 조회하고 없는 것만 추가한다.
- 뷰를 바꿀 때 접속 문자셋이 다르면 상수의 콜레이션이 달라져 조회 오류가 날 수 있다.
- 시험 DB에 임시로 컬럼을 넣을 때도 형식과 길이를 실제 DB에 맞춘다.

## 참고
- [MariaDB 뷰 DEFINER 계정과 콜레이션 오류(1449·1267)](MariaDB 뷰 DEFINER 계정과 콜레이션 오류(1449·1267).md)
- [DB 변경 스크립트를 단계별 자동 롤백으로 실행하기](DB 변경 스크립트를 단계별 자동 롤백으로 실행하기.md)
