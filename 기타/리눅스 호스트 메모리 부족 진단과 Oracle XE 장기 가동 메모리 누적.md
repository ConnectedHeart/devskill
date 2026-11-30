# 리눅스 호스트 메모리 부족 진단과 Oracle XE 장기 가동 메모리 누적

> 분류: 기타 · 최근 갱신: 2026-11-27

## 한 줄 요약
컨테이너 여러 개가 올라간 리눅스 서버가 느릴 때는 available·swap·Committed_AS로 "서버 전체" 부족인지 먼저 보고, 프로세스별로는 RSS가 아니라 PSS+swap으로 범인을 찾는다. Oracle XE가 1년 가까이 재기동되지 않으면 잡 코디네이터(`ora_cjq0_*`) 같은 백그라운드 프로세스가 커져 ORA-04036(PGA 한도 초과)이 나기 쉽다.

## 내용
### 서버 전체가 부족한지 판정
- `free -m`의 available이 전체의 10% 안팎이고 swap이 100%면 부족이 확실하다. `/proc/meminfo`의 Committed_AS(프로세스들이 약속받은 메모리)가 CommitLimit보다 2배 넘게 크면 과다 약속 상태다.
- `vmstat 1`의 si/so가 지금 0이면 "지금 이 순간 swap이 오가지는 않음"이고, 바쁜 시간에만 몰리는 경우가 많다. OOM 기록(`dmesg`)이 없어도 이미 느려질 수 있다.
- `docker stats`의 LIMIT가 호스트 전체 메모리와 같으면 컨테이너별 제한이 없는 것이다. 이때는 "컨테이너 메모리 부족"이 아니라 "서버 메모리를 컨테이너들이 나눠 쓰다 바닥남"이 정확한 표현이다.

### 프로세스별 범인 찾기
- DB처럼 공유 메모리(SGA 등)를 쓰는 프로세스는 RSS에 공유분이 프로세스마다 겹쳐 잡혀 과대 표시된다. `/proc/<pid>/smaps_rollup`의 Pss(공유분을 나눠 센 값)와 `/proc/<pid>/status`의 VmSwap을 더해 본다.
- 종류별(DB 백그라운드·DB 세션·JVM·기타)로 합치면 "앱 쿼리 처리보다 DB 관리 프로세스가 몇 배 많이 쓴다" 같은 이상이 바로 보인다.

### Oracle 백그라운드 프로세스와 ORA-04036
- 이름은 `ora_<종류>_<SID>`. `cjq0`는 Job Queue Coordinator로, DB 안 예약 작업(DBMS_SCHEDULER·DBMS_JOB) 시각이 되면 작업 프로세스(`j000`…)를 띄우는 cron 같은 역할이라 보통 수십 MB다. `smon`은 복구·정리, `mmon`은 성능 통계 수집.
- 여러 인스턴스에서 같은 프로세스가 똑같이 커졌다면 특정 쿼리보다 장기 가동 누적(누수)으로 보는 편이 자연스럽다. 이 메모리는 인스턴스 재기동으로 비워진다.
- `ORA-04036: PGA memory used by the instance exceeds PGA_AGGREGATE_LIMIT`는 인스턴스 PGA 합계가 한도를 넘어 실행 중인 세션을 강제로 끊은 것이다. 백그라운드가 PGA를 많이 먹고 있으면 평소 쿼리도 걸린다. alert log(`$ORACLE_BASE/diag/rdbms/<db>/<SID>/trace/alert_<SID>.log`)에서 날짜별로 센다.
- 같은 시기 앱에 JDBC `Protocol violation` 같은 드라이버 오류가 섞이면, DB 응답 지연 탓인지 오래된 드라이버 탓인지는 재기동 후 재현 여부로 가른다.

### 재기동 순서
- DB만 재기동하면 앱 커넥션 풀이 끊긴 연결을 한동안 빌려준다. 풀이 유휴 검사(testWhileIdle)만 하고 대여 시 검사(testOnBorrow)를 하지 않으면 특히 그렇다. 그래서 DB 재기동 → WAS 재시작 순서로 한다.
- 재기동은 메모리를 비울 뿐이고, 호스트 하나에 DB·컨테이너가 과하게 몰린 구조라면 다시 차오른다. 재기동 후 하루·일주일 뒤 같은 점검으로 증가 속도를 재 둔다.

## 핵심 코드
```bash
# 1) 서버 전체
free -m
grep -E 'MemAvailable|SwapFree|Committed_AS|CommitLimit' /proc/meminfo
docker stats --no-stream        # LIMIT가 호스트 전체면 컨테이너 제한 없음
```
```bash
# 2) 컨테이너 안 프로세스별 PSS·swap 상위 (KB)
docker exec <컨테이너> sh -c 'for p in /proc/[0-9]*; do
  n=$(awk "/^Name:/{print \$2}" $p/status 2>/dev/null)
  s=$(awk "/^VmSwap:/{print \$2}" $p/status 2>/dev/null)
  q=$(awk "/^Pss:/{print \$2}" $p/smaps_rollup 2>/dev/null)
  echo "${q:-0} ${s:-0} $n ${p#/proc/}"; done | sort -n -r | head -15'
```
```bash
# 3) Oracle XE 재기동 (컨테이너 안, oracle 계정)
docker exec -it -u oracle <컨테이너> bash
export ORACLE_HOME=<oracle home> ORACLE_SID=XE PATH=$ORACLE_HOME/bin:$PATH
sqlplus / as sysdba
```
```sql
shutdown immediate
startup
show pdbs                                   -- PDB가 READ WRITE인지
alter pluggable database <PDB> open;        -- MOUNTED면
alter pluggable database <PDB> save state;  -- 다음 기동 때 자동으로 열림
```
```bash
grep -c 'ORA-04036' $ORACLE_BASE/diag/rdbms/xe/XE/trace/alert_XE.log
lsnrctl status
```

## 주의할 점
- `shutdown immediate`가 메모리 부족으로 오래 걸리면 기다렸다가 안 될 때만 `shutdown abort` 후 `startup`(다음 기동 때 자동 복구).
- `job_queue_processes`를 0으로 내렸다 되돌려 잡 코디네이터만 다시 띄우는 방법도 있지만 DBA 권한이 필요하고 버전별로 동작을 확인해야 한다.
- 운영 서버 재기동과 컨테이너 정리는 서버 담당자의 결정 사항이다.

## 참고
- Oracle Database Reference: PGA_AGGREGATE_LIMIT, Background Processes(CJQn)
- Linux `proc(5)`: /proc/meminfo, smaps_rollup
