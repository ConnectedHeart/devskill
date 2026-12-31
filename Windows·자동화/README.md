# Windows·자동화

> [전체 분류](../README.md)

- [작업 스케줄러로 스크립트 자동 실행](작업 스케줄러로 스크립트 자동 실행.md) — UAC 없이 관리자 스크립트 실행, idle 감지, 창 없는 실행, 작업 잠시 끄기·다시 켜기
- [예약 재시작과 전원 설정](예약 재시작과 전원 설정.md) — shutdown /g와 ARSO, 절전 방지 powercfg
- [PowerShell과 Git Bash 사용 시 주의점](PowerShell과 Git Bash 사용 시 주의점.md) — curl 별칭, CRLF 변환, 스크립트 인코딩, 1건 배열, 안쪽 스크립트 exit 코드가 바깥 powershell 프로세스로 안 넘어옴(exit $LASTEXITCODE), 실행 정책 Process 범위, 사용자 환경 변수 상속, 함수·별칭 충돌, properties \u 이스케이프, 폴더 이동 막힘
- [PowerShell 기초 문법(Java 개발자용)](PowerShell 기초 문법(Java 개발자용).md) — 변수 스코프, 단어 연산자, @ 기호, 객체 파이프, cmdlet 호출, 경로 명령, 리스닝 포트와 프로세스 보기 파이프라인 예
- [PowerShell GUI 도구에서 외부 프로세스 출력 실시간 표시](PowerShell GUI 도구에서 외부 프로세스 출력 실시간 표시.md) — 창 없는 실행과 출력 리다이렉트, DoEvents, 프로세스 트리 종료, exe로 감싸도 소스가 보이는 이유
- [HTML 파일을 작업 표시줄에 앱처럼 고정하기](HTML 파일을 작업 표시줄에 앱처럼 고정하기.md) — chrome --app 바로가기, PowerShell로 .lnk·아이콘 지정, 고정은 수동, 아이콘 캐시
- [netsh Wi-Fi 전환 배치 파일을 다른 PC에 나눠 줄 때](netsh Wi-Fi 전환 배치 파일을 다른 PC에 나눠 줄 때.md) — 고정 IP 충돌, %~dp0 상대 경로, PC 전용 바로가기·어댑터 이름, 평문 비밀번호 XML, 재시도 없는 연결, UTF-8 배치 한글 깨짐, DHCP 복귀
- [작업 표시줄 아이콘에 계단식 메뉴 붙이기](작업 표시줄 아이콘에 계단식 메뉴 붙이기.md) — Windows 11에서 없어진 도구 모음, 기본 csc.exe로 WinForms 빌드, 폴더 구조를 메뉴로(번호 순서·구분선), 고정과 .gitignore, 배율 다른 모니터에서 메뉴가 화면 밖에 뜸(Per-Monitor DPI), 입력 공유로 여러 번 실행·토글, 포커스 잃은 뒤 연 창 앞으로 가져오기
- [시작프로그램을 꺼도 다시 켜지는 앱 정리](시작프로그램을 꺼도 다시 켜지는 앱 정리.md) — Run·StartupApproved·시작 폴더·스토어 앱 StartupTask, 앱 자체 "로그인 시 열기"가 등록을 되살리는 이유와 순서
- [개발용 Tomcat을 스크립트로 띄우고 준비 확인하기](개발용 Tomcat을 스크립트로 띄우고 준비 확인하기.md) — catalina run 전경 실행으로 명령이 안 끝나는 이유, 백그라운드 기동과 페이지 200 판정, 동시 기동 잠금, 최근 사용 중이면 종료 거부(헬스체크 제외), 접근 로그 buffered=false, 기동 시간 나누기·리소스 캐시·jar 스캔 제외와 실측
- [창 없이 띄운 프로세스가 느려지는 이유(EcoQoS 전력 제한)](창 없이 띄운 프로세스가 느려지는 이유(EcoQoS 전력 제한).md) — 창 없는 자바가 3~4배 느린 원인, 작업 관리자 "전원 제한" 열, powercfg /powerthrottling과 SetProcessInformation으로 풀기, 성능 측정 때 주의
- [cmd 창에 UTF-8 파일을 찍을 때 한글 깨짐(type 대신 node)](cmd 창에 UTF-8 파일을 찍을 때 한글 깨짐(type 대신 node).md) — type의 바이트 출력과 새 콘솔 코드페이지, node로 UTF-8 읽어 출력·실패 시 type, 새 창으로 비교 시험
- [강제 종료해도 끝나지 않는 프로세스가 포트를 잡고 있을 때](강제 종료해도 끝나지 않는 프로세스가 포트를 잡고 있을 때.md) — 스레드 1개만 남는 종료 중 멈춤 구분, taskkill의 no running instance 뜻, 다른 포트로 우회, 시스템 종료 대신 다시 시작, 포트 열림만 보는 상태 판정의 함정
- [C 드라이브 용량 확보(임시 폴더·설치 파일·최대 절전)](C 드라이브 용량 확보(임시 폴더·설치 파일·최대 절전).md) — 폴더별 크기 재기, 도구 임시 폴더는 오래된 하위 폴더만, 사본 삭제 전 미커밋·원격 확인, worktree는 remove로, WinSxS 정리·powercfg /h off, 되돌릴 수 없는 삭제 주의
