# 여러 컨테이너가 올라간 리눅스 VM 재부팅 절차

> 분류: 기타 · 최근 갱신: 2026-11-30

## 한 줄 요약
앱 서버와 DB가 든 Docker 컨테이너 여러 개가 오래(수백 일) 떠 있어 메모리·swap이 꽉 찬 VM을 재부팅할 때의 순서와 함정. 재부팅 전에 현재 상태를 파일로 기록하고, DB를 정상 종료한 뒤 컨테이너를 멈추고 재부팅하며, 재부팅 뒤 바뀔 수 있는 컨테이너 IP와 초기화되는 `/etc/hosts`를 미리 챙긴다.

## 내용
### 순서
1. **현재 상태 기록**(아래). 재부팅 후 비교·복구의 기준이 된다.
2. 각 컨테이너 안의 **DB를 먼저 정상 종료**(Oracle `shutdown immediate`, MariaDB `mysqladmin shutdown`, PostgreSQL은 컨테이너 stop). 앱(JVM 등)을 먼저 내려 DB 연결을 끊은 뒤 DB를 내려야 처리 중 작업이 안 끊긴다.
3. `docker stop -t 120 <컨테이너들>` → `docker ps`가 비었는지 확인 → `sudo reboot`.
4. 재부팅 뒤 자동 기동 안 되는 것만 `docker start`, DB·앱 기동과 화면 확인.

### 재부팅 전에 꼭 기록·확인할 것
- **떠 있는 컨테이너 목록**을 파일로 남긴다. 재부팅 뒤 `docker ps -a`에는 예전부터 꺼져 있던 컨테이너도 섞여 나와, 무엇을 다시 켜야 하는지 구분이 안 된다. "오래전부터 꺼져 있던 컨테이너"는 켜지 않는다.
- **`autoremove`(= `--rm`)**: `true`면 `docker stop` 하는 순간 컨테이너가 삭제되고 볼륨 밖 데이터(컨테이너 안 DB 포함)를 잃는다. 하나라도 `true`면 중단한다.
- **restart 정책**: `always`/`unless-stopped`는 재부팅 뒤 자동으로 뜨고, `no`는 직접 `docker start` 해야 한다. 그래서 stop한 뒤 재부팅 전에 `systemctl restart docker`를 하면 `always` 컨테이너가 다시 떠 버린다.
- **docker 자동 시작**: `systemctl is-enabled docker`가 `enabled`여야 재부팅 때 docker와 그 안 컨테이너가 자동으로 뜬다.
- **컨테이너 IP(172.17.0.x)**: 재부팅 뒤 켜진 순서대로 재배정돼 바뀔 수 있다. 이 IP를 직접 적어 둔 설정이 있으면 접속 오류가 난다. 설정 파일에서 미리 검색하고, 중요하면 원하는 순서로 하나씩 켜 IP를 고정한다.
- **컨테이너 안 `/etc/hosts`**: 손으로 추가한 줄은 컨테이너가 다시 뜰 때 Docker가 파일을 새로 만들어 사라진다. 재부팅 뒤 다시 등록하거나, 컨테이너 기동 스크립트(`/etc/rc.d/*`)에 "없으면 추가" 줄을 넣는다.

### 함정
- **DB 프로세스 찾기**: Oracle XE는 프로세스 이름(`comm`)이 `ora_pmon_xe`인데 명령줄(`args`)에는 `xe_pmon_XE`로 나온다. `args`에서 `ora_pmon`을 찾으면 늘 빈 값이라 "DB가 꺼졌다"고 오판한다. `docker top <c> -eo pid,comm`으로 **`comm`에서** 찾는다.
- **systemd 컨테이너**(`/sbin/init`로 뜨는 것)는 `docker stop -t 120`에도 종료 신호 처리가 안 맞으면 120초 뒤 강제 종료(exit 137)된다. `StopSignal`이 `SIGRTMIN+3`이면 systemd 정상 종료가 요청되지만, 어느 쪽이든 **DB는 그 전에 손으로 정상 종료**해 둬야 안전하다.
- **오래된 VM(수백 일)**은 재부팅 시 파일 시스템 검사 등으로 부팅이 길어질 수 있다(실제 30분 사례). 재부팅 명령 뒤 ssh가 안 되면 끝난 게 아니라 부팅 중일 수 있으니, **가상화 호스트 콘솔**(Hyper-V 관리자 등)로 화면을 먼저 보고 강제 Reset 여부를 판단한다. 재부팅 전에 인프라 담당자 연락과 sudo 권한(`sudo -l`에 `reboot`·`ALL`)을 반드시 확인한다. 같은 호스트의 다른 VM을 건드리거나 호스트 자체를 재시작하지 않는다.

## 핵심 코드
```bash
# 1) 재부팅 전 상태 기록 (홈 폴더에; /tmp는 재부팅 때 비워짐)
docker ps --format '{{.Names}}' > ~/running_before.txt
docker inspect -f '{{.Name}} restart={{.HostConfig.RestartPolicy.Name}} autoremove={{.HostConfig.AutoRemove}}' $(docker ps -q) | tee ~/inspect_before.txt
docker inspect -f '{{.Name}} stop={{.Config.StopSignal}}' $(docker ps -q)
systemctl is-enabled docker
# DB 프로세스는 comm으로 찾는다 (args의 ora_pmon은 빈 값)
for c in $(cat ~/running_before.txt); do echo "$c: $(docker top $c -eo pid,comm | awk '$2 ~ /^ora_pmon|^mariadbd|^mysqld|^postgres/ {print $2}' | sort -u | tr '\n' ' ')"; done | tee ~/db_before.txt
# 컨테이너 안 hosts 백업, 컨테이너 IP 기록
for c in $(cat ~/running_before.txt); do echo "== $c"; docker exec $c cat /etc/hosts; done > ~/hosts_before.txt
docker inspect -f '{{.Name}} {{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' $(docker ps -q)
```

```bash
# 2) DB 정상 종료 → 컨테이너 중지 → 재부팅
#  (Oracle 컨테이너 안에서)
#  export ORACLE_SID=XE; export ORACLE_HOME=...; sqlplus / as sysdba <<< $'shutdown immediate\nexit'
docker stop -t 120 $(cat ~/running_before.txt)
docker ps                      # 비어 있어야 함
sudo reboot
```

```bash
# 3) 재부팅 뒤: 자동 기동 안 되는 것만, IP 순서가 중요하면 하나씩
docker start <컨테이너A>; docker start <컨테이너B>
# 컨테이너 hosts 재등록 (없을 때만)
docker exec -u root <컨테이너> sh -c "grep -q 'myhost.example.com' /etc/hosts || echo '<호스트 IP> myhost.example.com' >> /etc/hosts"
```

## 주의할 점
- 백업·기록 파일은 홈 폴더(`~`)에 둔다. `/tmp`는 재부팅 때 비워진다.
- 설정값(`-Xmx` 등)을 손으로 고칠 때는 **소유자를 먼저 확인**한다. 다른 계정으로 `sed -i` 하면 파일 소유자가 바뀐다.
- 중단 범위를 사용자·담당자에게 공지하고, 작업 중 배포·재기동을 하지 말아 달라고 안내한다(그 사이 상태가 달라지면 기록·수정이 어긋난다).

## 참고
- Docker 문서: `docker inspect`, restart policies, `docker stop` 신호 처리
- Oracle/MariaDB/PostgreSQL 각 정상 종료 방법
