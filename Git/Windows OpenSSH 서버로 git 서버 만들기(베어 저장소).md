# Windows OpenSSH 서버로 git 서버 만들기(베어 저장소)

> 분류: Git · 최근 갱신: 2026-12-10

## 한 줄 요약
Windows 기본 OpenSSH 서버에 기본 셸을 Git Bash로 바꾸고 베어 저장소를 만들면, 별도 프로그램 없이 `ssh://` 주소로 clone·push하는 git 서버가 된다.

## 내용
- **구성**: 서버 PC에 OpenSSH 서버(sshd)와 Git을 두고, 저장소는 `git init --bare`로 만든다. 클라이언트는 SSH 공개키로 접속해 `git clone ssh://계정@서버/C:/git/<이름>.git`으로 쓴다. 웹 화면이나 권한 관리가 필요하면 Gitea 같은 도구가 낫고([Windows PC에 Gitea로 git 서버 띄우기](Windows PC에 Gitea로 git 서버 띄우기.md)), 몇 사람이 저장소만 주고받을 때는 이 방식이 가장 가볍다.
- **기본 셸을 바꿔야 하는 이유**: 클라이언트 git은 서버에 `git-upload-pack '/C:/git/x.git'`처럼 작은따옴표로 감싼 명령을 보낸다. Windows sshd의 기본 셸(cmd)은 작은따옴표를 따옴표로 처리하지 못해 clone·push가 실패한다. 레지스트리 `HKLM\SOFTWARE\OpenSSH`의 `DefaultShell`을 Git Bash(`bash.exe`)로 바꾸면 따옴표 처리와 git 명령 PATH 문제가 함께 풀린다.
- **공개키 위치가 계정 종류에 따라 다르다**: 관리자 그룹 계정은 사용자 폴더의 `authorized_keys`를 읽지 않고 `C:\ProgramData\ssh\administrators_authorized_keys`를 읽는다. 이 파일은 상속을 끄고 Administrators·SYSTEM만 권한을 가져야 하며, 아니면 무시되어 계속 비밀번호를 묻는다. 일반 계정은 `~\.ssh\authorized_keys`.
- **베어 저장소**: 작업 트리 없이 `.git` 안의 내용(HEAD, config, objects, refs)만 폴더 자체에 있다. 일반 저장소의 체크아웃된 브랜치로 push하면 서버의 작업 파일과 어긋나므로 git이 `refusing to update checked out branch`로 거부한다. 서버 저장소는 아무도 그 자리에서 수정하지 않으므로 베어로 만든다. 폴더 이름 끝에 `.git`을 붙이는 것이 관례다. GUI 도구(Git GUI 등)의 "새 저장소"는 일반 저장소만 만들어서 베어 저장소는 명령 한 줄이 필요하다.
- **GUI로 하는 방법**: 설정 → 시스템 → 선택적 기능 → OpenSSH 서버 추가, `services.msc`에서 OpenSSH SSH Server 자동 시작, `wf.msc`에서 TCP 22 인바운드 확인, `regedit`로 `DefaultShell` 추가, 관리자 권한 메모장으로 키 파일 편집 후 속성 → 보안 → 고급에서 상속 끄기.

## 핵심 코드
서버(관리자 PowerShell) — Git 설치 경로는 PC에 맞게 바꾼다.
```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd; Set-Service sshd -StartupType Automatic
New-NetFirewallRule -Name sshd -DisplayName "OpenSSH Server" -Protocol TCP -LocalPort 22 -Direction Inbound -Action Allow
# 기본 셸을 Git Bash로
New-ItemProperty -Path "HKLM:\SOFTWARE\OpenSSH" -Name DefaultShell -Value "C:\Program Files\Git\bin\bash.exe" -PropertyType String -Force
```

공개키 등록(관리자 계정)과 비밀번호 로그인 막기
```powershell
Add-Content C:\ProgramData\ssh\administrators_authorized_keys "<클라이언트의 id_ed25519.pub 내용>"
icacls "C:\ProgramData\ssh\administrators_authorized_keys" /inheritance:r /grant "Administrators:F" /grant "SYSTEM:F"
# C:\ProgramData\ssh\sshd_config 에서: PasswordAuthentication no
Restart-Service sshd
```

저장소 만들기와 클라이언트 사용
```bash
git init --bare C:/git/myproject.git                         # 서버
git clone ssh://user@<서버 주소>/C:/git/myproject.git          # 클라이언트
git remote add origin ssh://user@<서버 주소>/C:/git/myproject.git   # 기존 저장소 연결
git push -u origin main
```

## 주의할 점
- 방화벽 규칙 명령은 같은 이름 규칙이 이미 있으면 오류가 나는데 무시해도 된다.
- 비밀번호 로그인을 끄기 전에 키 접속이 되는지 먼저 확인한다(`ssh user@<서버 주소>`).
- 여러 사람이 push하면 저장소 폴더의 NTFS 권한이 사용자마다 쓰기 가능해야 한다.
- 실제 설치 시험은 하지 않고 정리한 절차다.

## 참고
- Microsoft Learn: "Get started with OpenSSH for Windows", "OpenSSH Server configuration for Windows"(DefaultShell)
- Pro Git: "Git on the Server - Getting Git on a Server"
- [SSH 공개키 인증과 비대화형 실행 옵션](../네트워크/SSH 공개키 인증과 비대화형 실행 옵션.md)
