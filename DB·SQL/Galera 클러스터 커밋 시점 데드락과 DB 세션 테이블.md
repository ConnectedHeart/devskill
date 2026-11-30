# Galera 클러스터 커밋 시점 데드락과 DB 세션 테이블

> 분류: DB·SQL · 최근 갱신: 2026-11-27

## 한 줄 요약
`JDBC commit failed`와 함께 `Deadlock found`가 커밋 시점에 나면 단일 InnoDB 교착이 아니라 Galera 같은 다중 마스터 클러스터의 인증 충돌일 가능성이 크다. 로그인 세션을 DB 테이블에 두는 앱에서는 노드 간 복제 지연·시각 차이가 "방금 로그인했는데 세션 없음·만료"로 나타나 로그인 직후 튕김과 세션 삭제 충돌이 연쇄로 생긴다.

## 내용
### 커밋 시점 데드락의 의미
- 단일 MariaDB/MySQL(InnoDB)의 교착은 문장을 실행하는 도중 잠금을 기다리다 난다. 커밋 순간에는 나지 않는다.
- Galera는 커밋할 때 쓰기 집합을 다른 노드에 보내 인증(certification)하고, 다른 노드에서 같은 행을 먼저 고쳤으면 늦은 쪽을 교착(1213)으로 되돌린다. 그래서 "커밋 실패 + Deadlock"이 특정 시각부터 갑자기 생기면 앱이 여러 노드에 나눠 쓰기 시작했거나 다른 노드로 붙게 된 신호다(DB 프록시·VIP 변경 등).

### DB 세션 테이블에서 생기는 연쇄
1. 로그인 요청이 노드 A에 세션 행을 만들고 커밋한다.
2. 바로 이어진 화면 요청들이 노드 B에서 그 행을 읽는데, 복제가 늦으면 행이 없고(NPE 등) 노드 시계가 어긋나면 "마지막 접근 시각"이 오래돼 만료로 판정된다.
3. 앱이 그 세션을 지우고 쿠키를 비운다. 같은 사용자의 동시 요청 여러 개가 같은 행을 지우려다 노드 간 커밋 충돌이 난다.
4. 나머지 요청은 모두 로그인 화면으로 리다이렉트된다(프레임·포틀릿 수만큼 "로그인 페이지 여러 번 요청").
- SSO 자동 로그인처럼 "세션을 못 읽으면 기존 세션을 지우고 새로 만드는" 경로가 있으면 증상을 키운다.

### 세션 테이블을 비우면 해결될까
- 꼬인 행이 원인이면 해결되지만, 복제 지연·시계 차이가 원인이면 새 세션도 똑같이 튕긴다. 먼저 노드별 시각·클러스터 상태를 비교한다.
- 비울 때 전원이 로그아웃되고, 같은 세션을 참조하는 다른 기능(모바일, 외부 연동 토큰)도 끊긴다. Galera에서 TRUNCATE는 DDL이라 클러스터 전체를 잠깐 멈추므로 DELETE를 쓴다.

## 핵심 코드
```sql
-- 노드마다 각각 실행해 비교
SELECT UTC_TIMESTAMP();
SHOW STATUS LIKE 'wsrep_cluster_size';
SHOW STATUS LIKE 'wsrep_local_state_comment';   -- Synced 여야 함
SHOW STATUS LIKE 'wsrep_local_recv_queue';      -- 0에 가까워야 함
SHOW STATUS LIKE 'wsrep_local_cert_failures';   -- 커밋 인증 실패 누적
```
```sql
-- 세션 테이블 정리 (사용자가 적은 시간에)
DELETE FROM user_session;                          -- 전원 로그아웃
-- 또는 오래된 행만
DELETE FROM user_session
 WHERE last_access_time < DATE_SUB(UTC_TIMESTAMP(), INTERVAL 120 MINUTE);
```
```java
// 세션 삭제를 여러 요청이 동시에 할 때: 없는 행 삭제는 0건으로 넘어가고,
// 교착(1213)은 한 번 재시도하거나 무시해도 되는 정리 작업으로 다룬다
try {
    sessionDao.deleteById(sessionId);
} catch (DeadlockLoserDataAccessException e) {
    log.warn("session delete conflict, ignored: {}", sessionId);
}
```

## 주의할 점
- 쓰기를 한 노드로만 보내도록(프록시의 단일 쓰기 노드 설정) 구성하면 인증 충돌이 크게 줄어든다.
- 로그만으로는 복제 지연인지 시계 차이인지 확정할 수 없다. 노드 상태와 NTP 동기화를 함께 본다.
- 운영 DB 정리는 담당자가 실행한다.

## 참고
- Galera Cluster 문서: Certification-Based Replication, wsrep status variables
- MariaDB: Galera Cluster Known Limitations(TRUNCATE·DDL, 교착 오류 1213)
