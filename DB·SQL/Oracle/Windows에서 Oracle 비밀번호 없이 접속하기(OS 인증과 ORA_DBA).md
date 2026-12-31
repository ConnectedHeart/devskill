# Windows에서 Oracle 비밀번호 없이 접속하기(OS 인증과 ORA_DBA)

> 분류: DB·SQL / Oracle · 최근 갱신: 2026-12-30

## 한 줄 요약
Windows에 설치한 Oracle은 설치한 사용자를 `ORA_DBA` 그룹에 넣는다. 이 그룹이면 비밀번호 없이 `sqlplus / as sysdba`로 붙고, 관리자 승인 창 없이 DB 서비스를 켜고 끌 수 있다.

## 내용
- **OS 인증**: 비밀번호 대신 Windows 로그인을 확인한다. DB가 있는 그 PC에서만 통하고, 다른 서버의 DB에는 이 방법으로 접속할 수 없다.
- **서비스 제어**: Windows 서비스는 보통 관리자 권한이 있어야 켜지만, Oracle 서비스는 `ORA_DBA` 그룹에 시작·중지 권한이 있을 수 있다. 스크립트가 무조건 관리자 권한을 요청하면 불필요한 승인 창이 뜬다. 시작 유형(자동·수동)을 바꾸는 일은 관리자 권한이 필요하다.
- **일반 계정 비밀번호를 모를 때**: 시험 DB라면 sysdba로 들어가 임의의 새 비밀번호를 걸고 쓴다. 기존 비밀번호를 알 필요가 없다. 값은 환경 변수로만 넘긴다.
- **메모리**: 21c XE를 쉬게 두었을 때 실제 RAM은 약 0.4GB, 확보한 메모리는 약 2.1GB였다. 시험이 끝나면 끄는 편이 낫다.

## 핵심 코드
```powershell
# 내가 ORA_DBA 그룹인지 확인
whoami /groups | Select-String 'ORA_DBA'

# 비밀번호 없이 접속 (DB가 있는 PC에서만)
sqlplus / as sysdba

# 관리자 권한 없이 켜고 끄기 (서비스 이름은 SID에 따라 다르다)
Start-Service OracleServiceXE
Stop-Service OracleServiceXE
```
```sql
-- 끄기 전에: 사용 중인 세션이 있는지 확인
SELECT USERNAME, PROGRAM, MACHINE, STATUS
  FROM V$SESSION
 WHERE TYPE = 'USER' AND USERNAME IS NOT NULL;

-- 시험 계정에 새 비밀번호 걸기 (PDB 안에서)
ALTER SESSION SET CONTAINER = XEPDB1;
ALTER USER test_user IDENTIFIED BY "<임의 값>";
```

## 주의할 점
- `sysdba`는 모든 데이터를 바꾸거나 지울 수 있다. 내 계정으로 도는 프로그램은 모두 같은 권한을 쓸 수 있으므로, 이런 DB에는 실제 데이터를 넣지 않는다.
- 공유 PC나 서버에서는 `ORA_DBA` 그룹에 누가 있는지 점검한다.
- 세션 조회에는 지금 접속한 자기 자신도 나온다.
- 여러 작업이 한 DB를 같이 쓰면 "내가 켠 것만 끈다"는 규칙 때문에 아무도 끄지 않게 된다. 세션이 없으면 누가 켰든 끄는 규칙이 낫다.

## 참고
- Oracle Database 문서: Administrator's Reference for Microsoft Windows(운영 체제 인증)
- [로컬 개발용 Oracle 버전 고르기(12c 문법과 JDBC 드라이버)](로컬 개발용 Oracle 버전 고르기(12c 문법과 JDBC 드라이버).md)
- [Oracle 접속 오류로 서비스명과 계정 문제 구분(ORA-12514·01017)](Oracle 접속 오류로 서비스명과 계정 문제 구분(ORA-12514·01017).md)
