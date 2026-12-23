# CROSS JOIN으로 그룹마다 같은 행 넣기

> 분류: DB·SQL · 최근 갱신: 2026-12-22

## 한 줄 요약
`CROSS JOIN`은 두 집합의 행을 조건 없이 모두 짝지어 `A 행 수 × B 행 수`를 만든다. "회사마다 똑같은 설정 7줄 넣기"처럼 모든 조합이 필요한 INSERT에 알맞다.

## 내용
- **다른 조인과 차이**: `INNER JOIN`은 `ON`에 맞는 행만 짝짓고, `CROSS JOIN`은 `ON` 없이 전부 짝짓는다. `FROM A, B`에 조인 조건이 없는 것과 같다.
- **쓰는 곳**
  - 날짜 × 부서로 빈 틀을 만들고 실적을 `LEFT JOIN`해 0건인 날도 보이기
  - 전체 건수 같은 한 행짜리 값을 모든 행에 붙이기
  - 테넌트·회사 목록 × 고정 설정 행으로 초기 데이터 넣기. 그룹 ID를 DB에서 읽으므로 설치처마다 SQL을 고치지 않아도 된다.
- **재실행 대비**: `NOT EXISTS`로 이미 있는 것을 건너뛴다. 검사 단위에 주의한다. 그룹 단위로 검사하면 일부만 들어간 그룹의 빠진 줄은 채워지지 않는다. 줄까지 채우려면 행 단위 키로 검사한다.

## 핵심 코드
```sql
-- MySQL: 그룹마다 고정 행 넣기, 이미 있는 줄은 건너뜀
INSERT INTO list_columns (tenant_id, list_code, seq, label)
SELECT T.tenant_id, 'L01', V.seq, V.label
FROM (SELECT DISTINCT tenant_id FROM list_columns WHERE list_code = 'L00') T
CROSS JOIN (
  SELECT 1 AS seq, 'No' AS label
  UNION ALL SELECT 2, 'Title'
  UNION ALL SELECT 3, 'Writer'
) V
WHERE NOT EXISTS (
  SELECT 1 FROM list_columns X
  WHERE X.tenant_id = T.tenant_id AND X.list_code = 'L01'
    AND X.seq = V.seq          -- 이 줄을 빼면 그룹 단위로 건너뛴다
);
```

```sql
-- Oracle(23ai 이전): FROM 없는 SELECT가 안 되므로 DUAL을 붙인다
CROSS JOIN (
  SELECT 1 AS seq, 'No' AS label FROM DUAL
  UNION ALL SELECT 2, 'Title' FROM DUAL
) V
```

## 주의할 점
- 양쪽이 모두 크면 행이 폭증한다(1만 × 1만 = 1억). 한쪽이 몇 줄로 고정일 때 쓴다.
- 한쪽이 0건이면 결과도 0건이다. 그룹 목록을 뽑는 기준 행이 없는 설치처에는 아무것도 들어가지 않는다.
- MySQL은 `CROSS JOIN`에 `ON`을 붙여도 `INNER JOIN`처럼 동작하지만, Oracle에서는 문법 오류다.
- 넣기 전에 SELECT 부분만 먼저 돌려 행 수가 "그룹 수 × 고정 행 수"인지 확인한다.

## 참고
- MySQL Reference Manual: JOIN Clause
