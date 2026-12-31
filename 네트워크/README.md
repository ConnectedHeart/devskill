# 네트워크

> [전체 분류](../README.md)

- [LDAP 연결 끊김 원인 구분](LDAP 연결 끊김 원인 구분.md) — 오류 메시지별 의미, TTL 비교로 끊은 주체 찾기, 출발지 IP 등록제 디렉터리와 NAT 후 IP·기존 등록 재사용·이중화 서버
- [SSH 공개키 인증과 비대화형 실행 옵션](SSH 공개키 인증과 비대화형 실행 옵션.md) — ssh-copy-id와 Windows 대체 명령, BatchMode 등 -o 옵션, 종료 코드 255와 오류 구분
- [SSH 로컬 포트 포워딩(-L)으로 막힌 포트에 접속하기](SSH 로컬 포트 포워딩(-L)으로 막힌 포트에 접속하기.md) — 22번만 열린 서버의 웹·DB 접속, -L 네 칸의 뜻과 -N·ExitOnForwardFailure, hosts와 터널의 역할 차이, 로컬 포트 고르기, 터널 전용 키 제한
- [WAF 웹 애플리케이션 방화벽과 오탐 대응](WAF 웹 애플리케이션 방화벽과 오탐 대응.md) — L7 검사와 룰셋, 정상 입력 403 오탐 증상, 서버 로그에 요청이 없으면 의심, 예외 등록·인코딩
- [HTTP Range 요청과 206 응답(미디어 재생 프록시)](HTTP Range 요청과 206 응답(미디어 재생 프록시).md) — audio 태그의 구간 요청, iOS Safari 206 필수, 2단 프록시에서 상태코드·Content-Range 전달, RestTemplate 대신 직접 스트림 중계, 탭 즉시 재생, 직접 만든 내려받기 컨트롤러에서 재생 위치를 못 옮기는 이유
- [SSH config Host 별칭과 hosts 파일의 차이](SSH config Host 별칭과 hosts 파일의 차이.md) — git 원격의 짧은 호스트명 정체, SSH만 해석되어 ping은 안 됨, ssh -G 확인, IP로 접속하면 별칭 블록의 ssh-rsa 허용이 빠져 no matching host key type
- [URL·쿼리 문자열 길이 제한(브라우저와 서버별)](URL·쿼리 문자열 길이 제한(브라우저와 서버별).md) — 브라우저 2MB와 서버별 기본값(Tomcat·Apache·nginx 8KB, IIS 쿼리 2,048자), 인코딩·이중 인코딩 길이 증가, returnUrl 붙일 때 상한과 대안 경로
- [닫힌 로컬 포트 연결이 2초씩 걸리는 문제와 받자마자 끊는 싱크 포트](닫힌 로컬 포트 연결이 2초씩 걸리는 문제와 받자마자 끊는 싱크 포트.md) — 시험 환경 알림 발송 실패마다 약 2초 대기, refused와 reset 차이, 시험 동안 RST로 끊는 별도 프로세스, 다른 방법과 비교, 측정 코드
- [서버가 닫은 keep-alive 연결을 다시 써서 생기는 거짓 실패](서버가 닫은 keep-alive 연결을 다시 써서 생기는 거짓 실패.md) — 떠 있는 서버를 꺼진 것으로 판정하는 이유, ECONNREFUSED·ECONNRESET·시간 초과 구분, 상태 확인은 새 연결로(Node agent: false), 재시도는 GET만

## 웹소켓
- [WebSocket 기본 개념과 Java·브라우저 문법](웹소켓/WebSocket 기본 개념과 Java·브라우저 문법.md) — HTTP와 차이, 핸드셰이크·세션·프레임·ping/pong 용어, JSR-356 생명주기 어노테이션, 연결별 인스턴스와 Spring 빈, Configurator 쿠키·Origin, 동기·비동기 전송, 브라우저 API, STOMP·SockJS 관계
- [WebSocket 종료 코드로 끊긴 구간 찾기](웹소켓/WebSocket 종료 코드로 끊긴 구간 찾기.md) — RFC 6455 종료 코드, 다단 중계에서 코드·사유 설계, 1회용 티켓, 프록시 Upgrade·유휴 타임아웃
- [L4·L7 로드밸런서와 WebSocket 설정 요청](웹소켓/L4·L7 로드밸런서와 WebSocket 설정 요청.md) — L4와 Nginx(L7·stream) 차이, Upgrade·유휴 타임아웃·최대 연결 시간·아웃바운드, ping 주기, 트래픽 추정, SockJS 폴백
- [실시간 변경 알림 대신 제출 시 버전 검사](웹소켓/실시간 변경 알림 대신 제출 시 버전 검사.md) — 웹소켓 알림이 맞지 않는 경우(정확성·인메모리 브로커·새로고침 손실), 낙관적 잠금, 수정 시각을 바꾸는 변경 확인, 시간대·형식 맞추기, opener 없는 팝업
