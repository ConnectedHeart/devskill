# 클로드 지식 내용

Claude와 작업하면서 알게 된 기술 지식을 분류별·주제별로 정리한 노트입니다. 특정 회사나 프로젝트에 한정된 내용은 빼고, 다른 곳에서도 쓸 수 있는 내용만 담습니다.

- 구조: `<대분류>/<주제명>.md` 또는 `<대분류>/<중분류>/<주제명>.md`. 중분류는 한 대분류 안에서 좁은 주제의 노트가 여럿일 때만 만든다 (예: `네트워크/웹소켓/`). 목차에서는 `## 대분류` 아래 `### 중분류`로 묶는다.
- 같은 주제는 한 파일에 계속 보탭니다.

## Git
- [git bundle 생성과 병합](Git/git bundle 생성과 병합.md) — 저장소를 파일 하나로 옮기는 방법, FETCH_HEAD로 병합하는 이유, --no-ff, 갈라진 브랜치만 merge-base 이후로 담기, commit-tree 이력 없는 스냅샷, 체크아웃 브랜치 fetch 거부, 원격 추적 이름으로 받기, 번들을 원격에 올릴 때 force 대신 확인 후 일반 push·force-with-lease, 해시만 다른 로컬 브랜치를 cherry 확인 후 reset --keep, 대소문자만 다른 원격 브랜치, 릴리즈 브랜치 하나만 담아 복원·fsck·분할 zip 해시로 검증
- [cherry-pick 충돌 해결과 검증](Git/cherry-pick 충돌 해결과 검증.md) — 선행 커밋 찾기와 순서, 충돌이 많은 이유 3가지, 선행 커밋 필요와 옆줄 겹침 구분, worktree·merge-tree 시험, 연속 작업 묶음 중간 시점 결함, push 전 rebase --onto로 하나 빼기, 공백만 다른 충돌, 블록 이동과 안쪽 수정이 부딪힌 충돌, 검증 절차
- [git stash 적용 충돌 알아보기와 오래된 stash 정리](Git/git stash 적용 충돌 알아보기와 오래된 stash 정리.md) — Stashed changes 표시와 MERGE_HEAD 부재, reflog로 stash 경위 추적, HEAD 쪽 해결, 보관 후 drop
- [브랜치 간 미반영 커밋 찾기(작성자·커미터·patch-id)](Git/브랜치 간 미반영 커밋 찾기(작성자·커미터·patch-id).md) — 작성일·커밋일과 --since, 작성자·커미터 차이, 여러 표기 매핑, 역병합 구조에서 --cherry-pick이 짝을 못 찾는 이유
- [병합 커밋에서 사라진 코드 찾기](Git/병합 커밋에서 사라진 코드 찾기.md) — 같은 부모를 재병합해 비교, 지워짐 판정 기준, 복구와 이력 맞추기, 옮긴 조건의 옛 줄이 되살아나는 경우, 충돌 해결 실수 모양(두 벌 정의·중복 열·CDATA 뒤 찌꺼기), diff -w M^1 M 점검과 중복 ID 검사
- [git commit --fixup과 autosquash](Git/git commit --fixup과 autosquash.md) — 뒤에 커밋이 쌓인 뒤 예전 커밋 고치기, amend와의 차이, 푸시 전에만 쓰는 이유
- [푸시된 브랜치에서 커밋 빼서 다른 브랜치로 옮기기](Git/푸시된 브랜치에서 커밋 빼서 다른 브랜치로 옮기기.md) — force-push 대신 revert, 최신 순 revert, 함께 빼야 할 커밋·다른 저장소 영향, 빠지는 정의의 호출처 확인, worktree 작업과 긴 경로 오류, 보관 태그 1개+제거 커밋 1개와 revert의 revert로 복원, 의존 커밋 세 유형
- [format-patch와 am으로 커밋 옮기기와 적용 전 검증](Git/format-patch와 am으로 커밋 옮기기와 적용 전 검증.md) — git am·apply·cherry-pick 비교, --cherry-pick으로 안 넘어간 커밋 찾기, 패치 생성, am --keep-non-patch로 [태그] 유지, am abort·skip·continue·quit 차이, 받는 쪽에 앞선 패치가 있어 생기는 충돌과 푸는 방향, 커밋 제목 파일명, 선행 패치 순서, 임시 인덱스로 apply --cached --check, 일부 패치 제외 적용, 멈췄을 때 abort·3way·skip, -3 원리와 fake ancestor, 멈춘 상태 읽기, conflictStyle diff3, 적용 스크립트 사전 검사, PowerShell 글롭 미전개, 빠진 패치 번호, stash 후 적용
- [git 한글 경로 깨짐과 스테이징 후 삭제된 파일](Git/git 한글 경로 깨짐과 스테이징 후 삭제된 파일.md) — core.quotepath, 터미널 인코딩, 인덱스에서 되살리기와 rm --cached, restore --staged
- [Windows PC에 Gitea로 git 서버 띄우기](Git/Windows PC에 Gitea로 git 서버 띄우기.md) — 공유 방식 비교, 위험한 기본값 막기, ROOT_URL과 이름 해석, 방화벽 허용 규칙을 먼저 넣는 이유(취소=차단 규칙), 팀·협업자 권한, safe.bareRepository 상속으로 push 404, 첫 clone OAuth 멈춤, 쓰기 권한 없는 push 403, OAuth 토큰 만료로 한 번만 실패
- [git 병합(3-way merge)과 리버트·체리픽이 섞일 때 결과](Git/git 병합(3-way merge)과 리버트·체리픽이 섞일 때 결과.md) — 공통 조상·양 끝 비교 규칙표, 넣고 뺀 변경의 상쇄, 리버트가 반대 브랜치로 넘어가는 조건, 리버트된 커밋 체리픽 실수, 작업트리에 잡힌 브랜치
- [패치가 이미 들어갔는지 내용으로 판정하기(apply --check -R)](Git/패치가 이미 들어갔는지 내용으로 판정하기(apply --check -R).md) — 제목 대조의 한계, 거꾸로·그대로 적용 시험으로 있음·없음·일부 다름 판정, 임시 인덱스로 다른 커밋 기준 시험, 여러 시점 비교, 묶음 순서 시험 적용과 겹치는 수정 빼기, 상대가 다른 파일에서 이미 고친 경우, 이미 들어간 패치를 다시 커밋해 지운 코드가 되살아나는 경우
- [Windows OpenSSH 서버로 git 서버 만들기(베어 저장소)](Git/Windows OpenSSH 서버로 git 서버 만들기(베어 저장소).md) — 설치·자동 시작·방화벽, cmd가 작은따옴표를 못 풀어 clone 실패해 DefaultShell을 Git Bash로, 관리자 계정 administrators_authorized_keys와 권한, 베어 저장소와 checked out branch push 거부, GUI 절차

## 인증·보안
- [Keycloak audience(aud)와 azp 검증](인증·보안/Keycloak audience(aud)와 azp 검증.md) — aud·azp의 의미, Audience 매퍼 추가, API 서버 검증과 적용 순서
- [1회용 코드 SSO와 refresh token 로테이션](인증·보안/1회용 코드 SSO와 refresh token 로테이션.md) — 토큰을 브라우저로 내보내지 않는 SSO 흐름, 오류 위치 구분, 기존 로그인 세션 대신 전용 세션 발급, 로테이션 충돌
- [Keycloak 토큰 클레임(jti·sid·sub)과 로그아웃 범위](인증·보안/Keycloak 토큰 클레임(jti·sid·sub)과 로그아웃 범위.md) — 재발급 시 바뀌는 값, 세션 단위 로그아웃, 자체 검증 서버의 틈, 앱 로그아웃에 OIDC 로그아웃 붙이기와 응답별 처리
- [토큰 보관 위치와 재발급 기준](인증·보안/토큰 보관 위치와 재발급 기준.md) — 메모리·쿠키·세션·DB 비교, 수명 절반 기준, 토큰 응답 캐시 금지, 쿠키 공유 범위
- [Bearer 토큰과 세션 ID를 API 인증에 쓸 때의 차이](인증·보안/Bearer 토큰과 세션 ID를 API 인증에 쓸 때의 차이.md) — Authorization 헤더, invalid_grant 구분, 세션 ID 유출 범위, 전용 불투명 토큰
- [서버 간 호출 401 원인 좁히기와 로그 설계](인증·보안/서버 간 호출 401 원인 좁히기와 로그 설계.md) — 되묻는 호출 유무로 거부 지점 가르기, 401과 403 구분, 헤더 이름 목록으로 위치 불일치 찾기, access 로그에 없으면 WAS 미도달, trace id, 비밀 값 로그 금지, GUID와 UUID
- [JWT 구조와 서명 검증 조건](인증·보안/JWT 구조와 서명 검증 조건.md) — 암호화가 아닌 서명, 디코딩 방법, iss·exp·aud·JWKS 검증과 401 점검 순서
- [LDAP bind로 AD 비밀번호 확인하기](인증·보안/LDAP bind로 AD 비밀번호 확인하기.md) — simple bind 판정, 비밀번호 동기화 패턴, 빈 비밀번호·인증서 검증·장애 처리 주의
- [비밀번호로 토큰을 발급하는 API를 추가할 때 점검할 것](인증·보안/비밀번호로 토큰을 발급하는 API를 추가할 때 점검할 것.md) — 세션 기반 토큰 수명, 옮길 보안 검사, 실패 로그, 평문 전송과 쿼리스트링 금지
- [클라이언트가 만들 수 있는 값으로 권한을 판정할 때의 구멍](인증·보안/클라이언트가 만들 수 있는 값으로 권한을 판정할 때의 구멍.md) — 난독화 토큰 접두어 위조, X-Forwarded-For 조작과 구분자 주입, 서버 저장 속성·서명·접속 IP 비교, 예외 계정 허용 시 점검, 식별자만으로 로그인시키는 연동 입구와 접속 기록 적재, 브라우저가 강제하는 Sec-Fetch-Site·Sec-Fetch-User로 주소창 직접 호출과 iframe 임베드 구분
- [화면 제한과 서버 측 접근 확인(IDOR)](인증·보안/화면 제한과 서버 측 접근 확인(IDOR).md) — 화면 숨김은 보안이 아님, ID로 데이터를 꺼내는 API만 확인 필요, 저장 전 대상의 소유 판정, 클라이언트가 보낸 값 신뢰 금지, 권한은 ID로·파일은 경로로 고르는 다운로드와 ID+순번 방식, 흩어진 판정의 구멍(1단계만 판정·통과 플래그·못 찾으면 통과·경로별 조합·관리자 API)과 판정 통일·전수조사 요령
- [URL의 ID 파라미터 숨기기와 서명 링크 토큰](인증·보안/URL의 ID 파라미터 숨기기와 서명 링크 토큰.md) — 사용자 본인에게는 숨길 수 없는 이유, 목표별 방법(POST·replaceState·토큰), DB 저장 토큰과 HMAC 서명 토큰 비교, ID까지 숨기는 AES-GCM 토큰(IV·AAD 용도·키ID·JDK AES-256 정책), 새로고침·메일 링크·후속 요청 한계
- [인증 실패 응답 문구와 거부 사유 로그](인증·보안/인증 실패 응답 문구와 거부 사유 로그.md) — 판정 기준·설정 상태를 흘리는 문구, code 유지·message만 일반화, request 속성으로 사유 전달, 값 없는 사유 로그와 로그 위조 방지
- [Keycloak client credentials(Service accounts)로 사용자 없이 토큰 받기](인증·보안/Keycloak client credentials(Service accounts)로 사용자 없이 토큰 받기.md) — grant 방식 비교, DB 해시·만료 refresh token을 배치에 못 쓰는 이유, Service accounts 옵션과 service-account 계정 권한 인정, secret 무게 증가, 응답 ID 접미사 안전하게 떼기
- [숨은 iframe으로 다른 시스템 SSO 입구를 먼저 호출하기](인증·보안/숨은 iframe으로 다른 시스템 SSO 입구를 먼저 호출하기.md) — 서버가 부르면 안 되는 이유, HttpOnly 토큰 넘기기, 클릭 때 선호출, onload 조용함·상한으로 끝 판정, 늦은 iframe 제거, 프레임 탈출과 sandbox, returnUrl 방식과 무한 루프 방지, 토큰 인코딩
- [DB 계정 비밀번호 해시가 노출되는 조회와 대신 쓸 조회](인증·보안/DB 계정 비밀번호 해시가 노출되는 조회와 대신 쓸 조회.md) — SHOW GRANTS·SHOW CREATE USER·mysql.user의 해시, information_schema 권한 조회, 새었을 때 찾기·가리기·변경·노출 범위 줄이기, 지침만으로는 못 막는 점
- [요청 값을 URL·파일 경로로 쓰는 서버 기능의 구멍(정적 파일 직접 접근·SSRF·경로 조작)](인증·보안/요청 값을 URL·파일 경로로 쓰는 서버 기능의 구멍(정적 파일 직접 접근·SSRF·경로 조작).md) — ID 숨기기가 대책이 아닌 이유, 판정 건너뛰는 요청 플래그·쿠키 속성, default-servlet-handler로 업로드 파일이 로그인 없이 받아짐, new URL(요청값)의 file://·내부망 SSRF, 파일명 ../ 경로 조작, 검사 대상 밖 경로 통과 규칙, 본문 그림을 서버가 읽는 기능, 이어 붙인 주소에 파라미터가 끼어드는 문제
- [데스크톱 앱과 웹 시스템 SSO 연동 방향(암호화 ID 입구와 URL 스킴)](인증·보안/데스크톱 앱과 웹 시스템 SSO 연동 방향(암호화 ID 입구와 URL 스킴).md) — 앱→웹·웹→앱 방향 구분, 비밀번호 없이 복호화만으로 로그인하는 입구의 재전송·무결성·키 유출 점검, 사용자 정의 URL 스킴으로 앱 실행과 등록, 지금 브라우저에서 안 되는 ActiveX
- [HMAC 서명 토큰으로 서버 간 호출 인증하기](인증·보안/HMAC 서명 토큰으로 서버 간 호출 인증하기.md) — 관리자 세션을 발급하는 연동 입구·AES 복호화 인증·세션 바꿔치기 테스트 도구의 위험, HMAC 원리, 서명→만료→대상→일회성→발급자→범위 검증 순서, 대칭·비대칭 서명 비교, nonce 유니크 제약

## Java·Spring
- [synchronized와 잠금 객체 나누기(lock striping)](Java·Spring/synchronized와 잠금 객체 나누기(lock striping).md) — 잠금 객체의 의미, 키 해시로 N개 잠금 고르기, JVM 한계
- [Spring 트랜잭션 전파와 자동 커밋](Java·Spring/Spring 트랜잭션 전파와 자동 커밋.md) — 트랜잭션 매니저와 커넥션 풀의 역할, REQUIRES_NEW가 필요한 경우, 정리 작업을 트랜잭션 밖으로, 클래스 이름을 박은 포인트컷이 사라지면 전체 트랜잭션이 꺼지는 함정, 트랜잭션 밖 LAST_INSERT_ID·CURRVAL이 다른 커넥션에서 도는 문제, 포인트컷 확대 시 UnexpectedRollbackException·외부 호출 중 커넥션 점유
- [외부 API 판정 결과의 로컬 캐시 설계](Java·Spring/외부 API 판정 결과의 로컬 캐시 설계.md) — 성공·실패 캐시, 실패 캐시 만료마다 생기는 주기적 멈춤과 refreshAfterWrite 백그라운드 갱신, request 속성과의 역할 구분, 다중 서버 한계
- [Future로 외부 호출 전체 시간 제한하기](Java·Spring/Future로 외부 호출 전체 시간 제한하기.md) — connect/read 타임아웃의 빈틈, ExecutionException 벗기기, cancel의 한계
- [RestTemplate JSON 호출의 숫자 타입과 타임아웃](Java·Spring/RestTemplate JSON 호출의 숫자 타입과 타임아웃.md) — Gson·json-simple·Jackson의 타입 차이, 전용 RestTemplate
- [코드 점검에서 자주 나오는 결함 패턴](Java·Spring/코드 점검에서 자주 나오는 결함 패턴.md) — 순회 중 삭제, 예외 삼킴, 확장자 판별, 프록시를 거치지 않는 내부 호출, 문자열 == 비교, null 확인 순서, 단위 계산 인덱스, 루프 안 파라미터 재대입과 초기값 없는 선언, 래퍼의 인자 전달 누락, 기본값 if 블록에 갇힌 검사(괄호 위치), 검증 뒤 return 누락
- [RequestBody와 요청 파라미터(getParameterNames)의 차이](Java·Spring/RequestBody와 요청 파라미터(getParameterNames)의 차이.md) — JSON 본문과 쿼리스트링·폼의 구분, 엄격한 파라미터 인터셉터, 쿼리스트링 비밀번호 로그
- [의존성 제거 후 다른 라이브러리 클래스 import로 깨지는 컴파일](Java·Spring/의존성 제거 후 다른 라이브러리 클래스 import로 깨지는 컴파일.md) — Tomcat Base64 import, Commons Codec·java.util.Base64로 교체
- [iBATIS SqlMap 사용 시 주의점](Java·Spring/iBATIS SqlMap 사용 시 주의점.md) — resultClass 없는 select는 null, Map 키 대소문자와 DB별 매퍼 한쪽 누락·기계적 대조, 들어올 수 없는 값과 비교해 죽은 isEqual 블록, CDATA 안 주석, isNotEmpty 기본값, IN 절 1000개 분할, 동적 갈래마다 결과 열이 달라 실행 순서에 따라 실패(remapResults·열 맞추기)
- [목록 행마다 서비스를 부르는 N+1과 쪽 단위 일괄 조회](Java·Spring/목록 행마다 서비스를 부르는 N+1과 쪽 단위 일괄 조회.md) — 행 수에 비례하는 시간으로 알아보기, 트랜잭션 AOP·커넥션 검증 왕복, ID 모아 IN 조회 후 Map, 판정 조건·기본값 유지, 칸마다 같은 설정값 읽기, 트리 노드별 확인 요청을 일괄 요청으로, 일괄 조회가 기대는 인덱스와 패치 누락
- [JVM 힙 상한(-Xms·-Xmx)과 개발 PC 메모리 부족](Java·Spring/JVM 힙 상한(-Xms·-Xmx)과 개발 PC 메모리 부족.md) — 기본 힙 RAM 1/4, GC 폭주 증상, IDE와 WAS 옵션 구분·적용 확인, 합계 계산, 빠른 시작과 커널 가동 시간, Electron 다중 프로세스, Maven surefire forkCount=1C로 테스트 JVM 메모리 부족, 운영 서버에서 Full GC 후 Old 사용량으로 -Xmx 정하기(jcmd GC.run·jstat)와 -Xms 함께 낮추기
- [요청 중 만든 임시 파일 정리](Java·Spring/요청 중 만든 임시 파일 정리.md) — finally에서 삭제, 확장자가 아닌 플래그로 판단, 스케줄러 정리 대상 확인, 동시 요청 파일명
- [파일 API를 S3 오브젝트 스토리지로 감쌀 때 달라지는 동작](Java·Spring/파일 API를 S3 오브젝트 스토리지로 감쌀 때 달라지는 동작.md) — 폴더 없는 키 구조, exists·listFiles prefix·renameTo 비원자성, new File·경로 전달 연동이 깨지는 이유, 범위 GET 스트리밍, 범위 GET 없을 때 skip 후 구간 복사, 리뷰용 grep
- [서블릿 필터 URL 패턴과 한글 파일명 깨짐](Java·Spring/서블릿 필터 URL 패턴과 한글 파일명 깨짐.md) — *.do에만 걸린 인코딩 필터, 확장자 없는 주소의 multipart 깨짐, {id:.+} 경로 변수가 확장자를 먹는 문제
- [Spring에 선택적 두 번째 데이터소스 추가하기](Java·Spring/Spring에 선택적 두 번째 데이터소스 추가하기.md) — JNDI와 properties 직접 연결, 빈 기본값·lazy-init·autowire-candidate로 기동 유지, URL 없으면 기존 경로, DB 종류 메타데이터 판별, 트랜잭션 밖 직접 JDBC
- [HttpClient 커넥션 풀 크기와 자기 서버 호출 교착](Java·Spring/HttpClient 커넥션 풀 크기와 자기 서버 호출 교착.md) — 생성 방식별 기본 풀(5·2·무제한), 싱글톤화로 생기는 병목, 동시 호출 수로 크기 정하기, maxThreads 40% 이내 이유, 풀 대기 상한, 공유 쿠키 저장소·시스템 프로퍼티 누락, 같은 풀 다른 타임아웃, 팩토리 값이 설정 키를 이기는 실제 타임아웃, 긴 기본 읽기 타임아웃을 물려받는 외부 호출, 남은 new RestTemplate 찾기, 쿠키 미저장 뒤 상대 서버 세션 증가
- [Spring 정적 리소스 캐시 헤더(cache-period)와 버전 쿼리](Java·Spring/Spring 정적 리소스 캐시 헤더(cache-period)와 버전 쿼리.md) — Cache-Control 없는 정적 파일, cache-period와 VersionResourceResolver, 버전 없는 참조 찾기, 측정 데이터(메모리 캐시·1회 측정) 읽는 법
- [반복 일정 전개 조회에서 기간 밖 반복 건너뛰기](Java·Spring/반복 일정 전개 조회에서 기간 밖 반복 건너뛰기.md) — 기간과 무관하게 펼치는 구조의 N+1, 종료 방식별 건너뛰기 조건과 근거, 메소드 지역 메모, 응답 바이트 비교·번갈아 측정·Com_select로 쿼리 수 세기
- [Spring @ResponseBody String 응답 한글 깨짐과 produces](Java·Spring/Spring @ResponseBody String 응답 한글 깨짐과 produces.md) — StringHttpMessageConverter 기본 ISO-8859-1, 요청만 맞추는 인코딩 필터, 매핑별 produces와 전역 컨버터 비교, 406 조건
- [스레드 덤프 연속으로 응답 지연 지점 찾기](Java·Spring/스레드 덤프 연속으로 응답 지연 지점 찾기.md) — 느린 요청 고르기, 1초 간격 jstack 비교, connect·read 대기 구분, 닿지 않는 외부 서버 대기를 측정에서 빼기
- [짧은 유효기간 읽기 캐시와 변경 시 비우기](Java·Spring/짧은 유효기간 읽기 캐시와 변경 시 비우기.md) — 호출 1회 Map·작업 1건 Map·서버 TTL 캐시 범위 고르기, 읽기 전용·짧은 만료·변경 지점 evict·끄는 스위치, 판정 메소드 안에서만 쓰기, Caffeine 예제와 테스트 항목, 작업 1건 범위 권한 조회 재사용(null 위임 오버로드·인자 전부 key·containsKey·checked 예외 Loader)
- [싱글턴 빈 필드에 사용자별 상태를 두면 생기는 문제](Java·Spring/싱글턴 빈 필드에 사용자별 상태를 두면 생기는 문제.md) — 동시 요청이 필드를 덮어써 남의 데이터가 섞임, OAuth 흐름 객체를 필드에 두면 다른 서버 콜백 실패, 실패 시 이전 사람 객체 재사용, 지역 변수로 바꾸기
- [DB 작업 큐를 스케줄러로 처리할 때 막히는 지점](Java·Spring/DB 작업 큐를 스케줄러로 처리할 때 막히는 지점.md) — 한 건 예외로 전체 실패와 수신자·채널별 격리, 재기동 ING 고착, @Scheduled 겹침 없음으로 생기는 지연, 느린 메일이 인앱 알림을 붙잡는 이유(트랜잭션 하나), 조건부 선점·하트비트·메일 묶음 발송
- [JSP에서 서버 값을 JavaScript 문자열에 넣을 때 이스케이프](Java·Spring/JSP에서 서버 값을 JavaScript 문자열에 넣을 때 이스케이프.md) — c:out을 JS 문자열에 넣으면 &amp;가 값에 남는 이유, spring:escapeBody javaScriptEscape, 넣는 위치별 이스케이프, 모델에 없는 이름은 빈 값
- [web.xml security-constraint로 http를 https로 리다이렉트하기](Java·Spring/web.xml security-constraint로 http를 https로 리다이렉트하기.md) — transport-guarantee CONFIDENTIAL, 목적지 포트는 WAS redirectPort, URL 패턴 범위, 철자 오류의 WAS별 차이, 앞단 TLS 종료 시 반복 리다이렉트
- [OpenAPI 문서 화면(Scalar·Swagger UI) 노출 제어와 명세 JSON 보기](Java·Spring/OpenAPI 문서 화면(Scalar·Swagger UI) 노출 제어와 명세 JSON 보기.md) — 화면과 명세 경로의 역할, 설정값으로 따로 막기와 기본값, 재기동, CDN 의존과 Swagger UI 대체, 명세 받기·Postman Import, 브라우저·Notepad++ JSON 보기
- [폐쇄망 빌드용 Maven 로컬 저장소 파일 골라 보내기](Java·Spring/폐쇄망 빌드용 Maven 로컬 저장소 파일 골라 보내기.md) — 변경 전·후 빌드 차이로 새 파일만 모으기, 전이 의존성과 첫 빌드 플러그인, _remote.repositories 제외, mvn -o 검증
- [Maven 없이 JUnit만 따로 컴파일해 실행하기](Java·Spring/Maven 없이 JUnit만 따로 컴파일해 실행하기.md) — 서버가 읽는 출력 폴더를 건드리지 않는 이유, 별도 폴더 javac와 JUnitCore, 바뀐 파일로 테스트 고르기, 일부러 깨뜨려 확인
- [설정 키가 없을 때 Spring 기동 실패와 사이트별 설정 파일](Java·Spring/설정 키가 없을 때 Spring 기동 실패와 사이트별 설정 파일.md) — 기본값 없는 @Value·@Scheduled, 빈 값과 키 없음의 차이, 설정 파일을 덮어쓰는 설치처에서 빠지는 bean·포인트컷, 커밋됨과 실행됨 구분, cron 기본값 `-`로 기본 꺼짐 스케줄러(매 주기 깨어나 건너뛰기와 비교)
- [JNI jar와 네이티브 라이브러리(UnsatisfiedLinkError)](Java·Spring/JNI jar와 네이티브 라이브러리(UnsatisfiedLinkError).md) — jar는 다리일 뿐인 구조, OS별 파일 이름과 java.library.path, 오류 메시지로 단계 구분, 개발 PC용 모듈 따로 받기
- [목록 API 경계값 입력으로 나는 500 막기(음수 쪽 번호·빈 검색 XML)](Java·Spring/목록 API 경계값 입력으로 나는 500 막기(음수 쪽 번호·빈 검색 XML).md) — "0이면 1"만으로 새는 음수 페이징, 범위 밖 쪽의 음수 남은 행, null 검색 조건 NPE, 실패 때 빈 Document를 돌려주는 파서 도우미, 빈 목록·실패 응답으로 계약 안에서 처리, Infinity 등 잘못 저장된 한 건이 목록 전체를 막는 경우
- [StringBuilder와 StringBuffer 차이](Java·Spring/StringBuilder와 StringBuffer 차이.md) — 동기화 유무, StringBuffer가 드물게 필요한 이유(메소드 단위 원자성 한계), 반복문 += 대신 append·초기 용량, String.join·StringJoiner
- [짝 없는 서로게이트(surrogate)와 XML 파싱 실패](Java·Spring/짝 없는 서로게이트(surrogate)와 XML 파싱 실패.md) — char 두 칸 쌍, 칸 단위 자르기로 반쪽이 남는 경우, 한 행 때문에 XML 전체 파싱 실패, DB에서 읽은 값엔 드문 이유, 코드 포인트 단위 자르기·XML 허용 문자 거르기
- [OOM이 난 요청과 원인 요청 구분하기와 대량 목록 응답 메모리 줄이기](Java·Spring/OOM이 난 요청과 원인 요청 구분하기와 대량 목록 응답 메모리 줄이기.md) — 터진 자리≠원인, 로그 공백 대신 5분 단위 처리 시간 분포, 페이징 없는 전체 조회+문자열→DOM→문자열 복사, 값 직접 쓰기와 바이트 비교, skip/max로 상한+1 읽기, 호출처 확인 후 상한 범위 좁히기
- [날짜 포맷과 Calendar가 기본 로캘을 따를 때 생기는 문제](Java·Spring/날짜 포맷과 Calendar가 기본 로캘을 따를 때 생기는 문제.md) — 지역 숫자 글자·불기·연호 달력, Locale.ROOT와 시간대 명시, 회계연도 한 곳에서 계산, 고정 시각 경계 테스트와 틀린 사본 확인
- [XML 같은 태그를 전체 순번으로 읽을 때 한 칸 밀리는 버그](Java·Spring/XML 같은 태그를 전체 순번으로 읽을 때 한 칸 밀리는 버그.md) — getElementsByTagName이 상위 항목의 같은 태그까지 세는 이유, 값이 모두 같으면 안 드러남, 하위 요소 안에서 읽기, 서로 다른 값으로 시험

## DB·SQL
- [AUTO_INCREMENT가 건너뛰며 증가하는 이유](DB·SQL/AUTO_INCREMENT가 건너뛰며 증가하는 이유.md) — auto_increment_increment와 Galera, LAST_INSERT_ID와 MAX의 차이, DDL에 따라온 덤프 시작값
- [SELECT FOR UPDATE로 다중 서버 중복 갱신 막기](DB·SQL/SELECT FOR UPDATE로 다중 서버 중복 갱신 막기.md) — 행 잠금 후 재판정, JVM 잠금과 함께 쓰는 이유, 대표 행 하나를 잠가 범위 재계산을 하나씩 돌리기, REPEATABLE READ에서 잠근 뒤 읽는 이유, 긴 잠금의 대가와 조건부 UPDATE 대안, 멈췄을 때 열린 트랜잭션 조회
- [시각 컬럼 타입 선택(epoch millis와 날짜 타입)](DB·SQL/시각 컬럼 타입 선택(epoch millis와 날짜 타입).md) — 타임존 위험, UTC 기록 컬럼, MySQL·Oracle 컬럼 타입 변경 차이
- [PostgreSQL 개요와 MySQL·Oracle 문법 차이](DB·SQL/PostgreSQL 개요와 MySQL·Oracle 문법 차이.md) — 특징, 문법 비교표, 식별자 소문자화와 엄격한 형변환
- [DB별 SQL에서 조용히 틀리는 조건식 패턴](DB·SQL/DB별 SQL에서 조용히 틀리는 조건식 패턴.md) — Oracle || 와 - 우선순위, MySQL IN 안의 OR, BETWEEN 인자 순서, 날짜에 숫자 빼기, 시각 붙은 날짜 = 비교, ORDER BY 없는 순서 의존, Oracle 빈 문자열=NULL(= '' 항상 거짓·NOT NULL에 ORA-01407)·문자 집합 혼합 ORA-12704·따옴표 없는 별칭 대문자 반환·TO_DATE 형식 길이 ORA-01830
- [MySQL 조인 컬럼 문자셋 불일치로 인덱스를 못 쓰는 문제](DB·SQL/MySQL 조인 컬럼 문자셋 불일치로 인덱스를 못 쓰는 문제.md) — utf8mb4·utf8 조인의 EXPLAIN 증상, 상수 조건이 상대 테이블로 안 넘어가는 경우와 EXISTS·조건 명시 우회, 앱 연결 콜레이션으로 재기, CONVERT 변형으로 미리 재기, 콜레이션까지 맞춘 ALTER 생성, 데이터 있을 때 잠금·인덱스 길이·사전 점검, 변환 후 통계와 ANALYZE
- [페이징 목록 쿼리가 느린 원인과 개선 측정](DB·SQL/페이징 목록 쿼리가 느린 원인과 개선 측정.md) — 쓰지 않는 1:N 조인과 DISTINCT, 카운트 중복, 계산값 정렬, 인덱스를 고르지 않는 경우, STRAIGHT_JOIN 실험, 2단계 페이징 위험, TEXT 둘째 정렬 열을 첫째 열 경계로 좁히기, 뒤쪽 쪽 역순 읽기와 동률 보조키, 넓은 GROUP BY를 상관 서브쿼리로, 건수 = 전체 − 제외, SHOW EXPLAIN, 결과 해시로 전후 비교
- [답글 트리 정렬(경로 문자열)과 인덱스](DB·SQL/답글 트리 정렬(경로 문자열)과 인덱스.md) — 경로 문자열로 트리 순서가 나오는 원리, TEXT·CLOB 정렬 불가, VARCHAR 변환 길이·인덱스 한도·내림차순 인덱스 버전, 정렬 열 추가와 설정값으로 읽기만 나누기, 원글 단위 쪽 나누기와 WITH RECURSIVE
- [JDBC batch와 다건 INSERT, 일부 실패 처리](DB·SQL/JDBC batch와 다건 INSERT, 일부 실패 처리.md) — 세 방식의 왕복·실패 동작, 드라이버별 batch 효과(rewriteBatchedStatements, 프로시저), 문장 단위 롤백과 커밋 한 번, 반으로 나눠 재시도, Oracle INSERT ALL 시퀀스 문제, 다건 프로시저 요청
- [MariaDB 뷰 DEFINER 계정과 콜레이션 오류(1449·1267)](DB·SQL/MariaDB 뷰 DEFINER 계정과 콜레이션 오류(1449·1267).md) — 계정 이름 대소문자, 잠긴 DEFINER 계정 추가, 뷰 상수가 만들 때 콜레이션으로 저장되는 문제와 재현, 직접 측정 때 1267이 빠른 결과로 보이는 함정, 예외 변환기 null로 NPE만 보이는 경우
- [인덱스를 타는 조건과 온라인 인덱스 추가(INPLACE·LOCK=NONE)](DB·SQL/인덱스를 타는 조건과 온라인 인덱스 추가(INPLACE·LOCK=NONE).md) — 함수로 감싼 컬럼을 범위 조건으로, 문자 컬럼과 숫자 비교(암묵적 형변환)·파생 테이블 조인 형 맞추기, UNION과 UNION ALL, 경계값 대량 대조, 용도별 복합 인덱스와 잠금 범위, 온라인 DDL 옵션의 안전장치 역할, 메타데이터 잠금, Galera TOI, 긴 문자 컬럼 접두 인덱스(3072바이트 한도), MySQL ADD KEY와 CREATE INDEX·Oracle 문법과 ORA-00955·01408, 함수 인덱스 사전 점검
- [MariaDB 버퍼 풀 크기를 재시작 없이 줄이기](DB·SQL/MariaDB 버퍼 풀 크기를 재시작 없이 줄이기.md) — SET GLOBAL로 바로 축소, 실제 캐시 사용량으로 크기 정하기, 동적·정적 변수 구분, 설정 파일 유지
- [부모가 사라진 고아 행 찾기와 백업 후 정리](DB·SQL/부모가 사라진 고아 행 찾기와 백업 후 정리.md) — 한 항목만 500·NPE로 나타나는 증상, LEFT JOIN으로 찾기, 딸린 테이블 행 수·역참조 확인, INSERT 백업과 한 트랜잭션 삭제, 코드 null 검사
- [WITH RECURSIVE로 상위 계층 따라 올라가기](DB·SQL/WITH RECURSIVE로 상위 계층 따라 올라가기.md) — 재귀 CTE 동작 순서, 조건이 맞는 동안 부모로 올라가 멈춘 행 고르기, 루트 아래까지 경로 문자열, 순환·자기 참조·끊긴 부모 대비, 롤백으로 가정 시나리오 시험
- [SQL에 DB 이름(스키마 접두어)을 박아 둘 때 생기는 문제](DB·SQL/SQL에 DB 이름(스키마 접두어)을 박아 둘 때 생기는 문제.md) — 복제 스키마로 띄우면 일부만 원래 DB를 읽는 증상, FK가 다른 스키마를 가리킴, Linux 대소문자 구분, 찾기·고치기·FK 확인 쿼리
- [max+1 ID를 시퀀스·AUTO_INCREMENT로 바꾸기](DB·SQL/max+1 ID를 시퀀스·AUTO_INCREMENT로 바꾸기.md) — max+1이 겹치는 이유와 synchronized 한계, 방법 비교, selectKey pre(Oracle)·post(MySQL), 부모 먼저 넣고 받은 번호로 자식, FK 때문에 FOREIGN_KEY_CHECKS·Oracle 시작값 PL/SQL, 저장 중단→SQL→전체 배포 순서와 롤링 배포 위험
- [DELETE 후 INSERT 동시 실행 시 InnoDB 교착(FK 검사 잠금)](DB·SQL/DELETE 후 INSERT 동시 실행 시 InnoDB 교착(FK 검사 잠금).md) — 재저장 교착 증상, 인덱스 추가로 오히려 늘어난 이유, FK 검사 공유 간격 잠금과 끝 자리 INSERT, 해결 방법 비교, 트랜잭션 바깥 전체 재시도
- [화면 표시 이름과 검색 조건 컬럼 맞추기(경로 이름·띄어쓰기 무시)](DB·SQL/화면 표시 이름과 검색 조건 컬럼 맞추기(경로 이름·띄어쓰기 무시).md) — 보이는 이름으로 검색이 안 되는 원인, 표시 컬럼 OR 추가와 기존 비교 유지, 공백 무시 비교, 이력 테이블은 코드로 현재 마스터 조회, 통합 검색에 없는 컬럼, AND/OR 괄호 누락
- [DB 변경 스크립트를 단계별 자동 롤백으로 실행하기](DB·SQL/DB 변경 스크립트를 단계별 자동 롤백으로 실행하기.md) — DDL 암묵적 커밋, 존재 확인·실행 전 값 기록·역순 되돌리기, 없는 부모 키 FK 실패, AUTO_INCREMENT에 0 넣기와 NO_AUTO_VALUE_ON_ZERO, EXPLAIN UPDATE
- [Galera 클러스터 커밋 시점 데드락과 DB 세션 테이블](DB·SQL/Galera 클러스터 커밋 시점 데드락과 DB 세션 테이블.md) — 커밋 때 나는 Deadlock은 노드 간 인증 충돌, 복제 지연·시계 차이로 갓 만든 세션이 없음·만료로 읽혀 로그인 직후 튕김, 동시 세션 삭제 충돌, wsrep 상태 비교, 세션 테이블 비우기의 효과와 TRUNCATE 대신 DELETE
- [논리 삭제 플래그를 뷰에서 거를 때 자식 데이터 조회가 깨지는 문제](DB·SQL/논리 삭제 플래그를 뷰에서 거를 때 자식 데이터 조회가 깨지는 문제.md) — 부모 삭제 검사를 우회하면 생기는 일, INNER JOIN 뷰로 상세 0건·get(0) 오류, 목록엔 보이고 열면 깨짐, 상태 칸과 삭제 칸 구분, 선택 목록과 기존 조회 분리, 사용 여부 칸을 따로 두는 설계(뷰엔 열만·새 선택 쿼리에만 조건·서버 차단·자식 상태로 삭제/중지/거부 판정과 행 잠금·조건부 UPDATE·덤프 끝 뷰 재정의)
- [공유 시험 DB를 기준 상태로 되돌리는 회귀 시험과 다른 작업 데이터 보호(상태 지문)](DB·SQL/공유 시험 DB를 기준 상태로 되돌리는 회귀 시험과 다른 작업 데이터 보호(상태 지문).md) — 기준본 되돌리기가 남의 준비 데이터를 지우는 이유, 다르면 멈추기, 쓸 때마다 지문을 잠금 파일에 남겨 끊긴 실행 흔적과 이후 쓰기 구분, 작업별 스키마 복제
- [CROSS JOIN으로 그룹마다 같은 행 넣기](DB·SQL/CROSS JOIN으로 그룹마다 같은 행 넣기.md) — 모든 조합을 만드는 원리와 쓰는 곳, 회사·테넌트마다 고정 설정 행 INSERT, NOT EXISTS 검사 단위, Oracle DUAL 차이
- [여러 문서가 파일 하나를 함께 쓸 때의 저장 구조(불변 행과 ID 참조)](DB·SQL/여러 문서가 파일 하나를 함께 쓸 때의 저장 구조(불변 행과 ID 참조).md) — 완료 때 파일 행을 옮기면 나중 문서에서 파일이 빠지는 이유, 옮기지도 고치지도 않는 전용 테이블, 지금 보는 문서로 권한 판정, 파일 ID 위조 검사, 모두 검사 후 저장·거부는 예외로, 참조 없는 파일을 잠그고 정리

### Oracle
- [Oracle DB 링크와 원격 객체 존재 확인](DB·SQL/Oracle/Oracle DB 링크와 원격 객체 존재 확인.md) — 링크 존재·접속·원격 객체·읽기 권한 단계별 확인, 단계별 ORA 오류 의미, 시노님, 링크 세션 닫기
- [Oracle 접속 오류로 서비스명과 계정 문제 구분(ORA-12514·01017)](DB·SQL/Oracle/Oracle 접속 오류로 서비스명과 계정 문제 구분(ORA-12514·01017).md) — 단계별 오류 의미, CDB 서비스명으로 붙으면 PDB 계정이 01017, 서비스명·SID URL 형식, 연속 시도로 계정 잠김 주의
- [로컬 개발용 Oracle 버전 고르기(12c 문법과 JDBC 드라이버)](DB·SQL/Oracle/로컬 개발용 Oracle 버전 고르기(12c 문법과 JDBC 드라이버).md) — 12c·12.2 전용 문법 찾기, 서버와 같은 버전을 고르는 이유, 글자 비교와 실제 실행의 차이, 드라이버 세대와 ORA-28040, 21c XE·23ai Free 한도, PDB 접속과 수동 시작
- [PL-SQL 패키지 명세·본문과 프로시저 시그니처](DB·SQL/Oracle/PL-SQL 패키지 명세·본문과 프로시저 시그니처.md) — 스펙·바디(선언부·구현부), 블록의 선언부·실행부·예외처리부, 시그니처·형식/실제 파라미터 용어, user_arguments 조회

## 네트워크
- [LDAP 연결 끊김 원인 구분](네트워크/LDAP 연결 끊김 원인 구분.md) — 오류 메시지별 의미, TTL 비교로 끊은 주체 찾기, 출발지 IP 등록제 디렉터리와 NAT 후 IP·기존 등록 재사용·이중화 서버
- [SSH 공개키 인증과 비대화형 실행 옵션](네트워크/SSH 공개키 인증과 비대화형 실행 옵션.md) — ssh-copy-id와 Windows 대체 명령, BatchMode 등 -o 옵션, 종료 코드 255와 오류 구분
- [WAF 웹 애플리케이션 방화벽과 오탐 대응](네트워크/WAF 웹 애플리케이션 방화벽과 오탐 대응.md) — L7 검사와 룰셋, 정상 입력 403 오탐 증상, 서버 로그에 요청이 없으면 의심, 예외 등록·인코딩
- [HTTP Range 요청과 206 응답(미디어 재생 프록시)](네트워크/HTTP Range 요청과 206 응답(미디어 재생 프록시).md) — audio 태그의 구간 요청, iOS Safari 206 필수, 2단 프록시에서 상태코드·Content-Range 전달, RestTemplate 대신 직접 스트림 중계, 탭 즉시 재생, 직접 만든 내려받기 컨트롤러에서 재생 위치를 못 옮기는 이유
- [SSH config Host 별칭과 hosts 파일의 차이](네트워크/SSH config Host 별칭과 hosts 파일의 차이.md) — git 원격의 짧은 호스트명 정체, SSH만 해석되어 ping은 안 됨, ssh -G 확인, IP로 접속하면 별칭 블록의 ssh-rsa 허용이 빠져 no matching host key type
- [URL·쿼리 문자열 길이 제한(브라우저와 서버별)](네트워크/URL·쿼리 문자열 길이 제한(브라우저와 서버별).md) — 브라우저 2MB와 서버별 기본값(Tomcat·Apache·nginx 8KB, IIS 쿼리 2,048자), 인코딩·이중 인코딩 길이 증가, returnUrl 붙일 때 상한과 대안 경로
- [닫힌 로컬 포트 연결이 2초씩 걸리는 문제와 받자마자 끊는 싱크 포트](네트워크/닫힌 로컬 포트 연결이 2초씩 걸리는 문제와 받자마자 끊는 싱크 포트.md) — 시험 환경 알림 발송 실패마다 약 2초 대기, refused와 reset 차이, 시험 동안 RST로 끊는 별도 프로세스, 다른 방법과 비교, 측정 코드
- [서버가 닫은 keep-alive 연결을 다시 써서 생기는 거짓 실패](네트워크/서버가 닫은 keep-alive 연결을 다시 써서 생기는 거짓 실패.md) — 떠 있는 서버를 꺼진 것으로 판정하는 이유, ECONNREFUSED·ECONNRESET·시간 초과 구분, 상태 확인은 새 연결로(Node agent: false), 재시도는 GET만

### 웹소켓
- [WebSocket 기본 개념과 Java·브라우저 문법](네트워크/웹소켓/WebSocket 기본 개념과 Java·브라우저 문법.md) — HTTP와 차이, 핸드셰이크·세션·프레임·ping/pong 용어, JSR-356 생명주기 어노테이션, 연결별 인스턴스와 Spring 빈, Configurator 쿠키·Origin, 동기·비동기 전송, 브라우저 API, STOMP·SockJS 관계
- [WebSocket 종료 코드로 끊긴 구간 찾기](네트워크/웹소켓/WebSocket 종료 코드로 끊긴 구간 찾기.md) — RFC 6455 종료 코드, 다단 중계에서 코드·사유 설계, 1회용 티켓, 프록시 Upgrade·유휴 타임아웃
- [L4·L7 로드밸런서와 WebSocket 설정 요청](네트워크/웹소켓/L4·L7 로드밸런서와 WebSocket 설정 요청.md) — L4와 Nginx(L7·stream) 차이, Upgrade·유휴 타임아웃·최대 연결 시간·아웃바운드, ping 주기, 트래픽 추정, SockJS 폴백
- [실시간 변경 알림 대신 제출 시 버전 검사](네트워크/웹소켓/실시간 변경 알림 대신 제출 시 버전 검사.md) — 웹소켓 알림이 맞지 않는 경우(정확성·인메모리 브로커·새로고침 손실), 낙관적 잠금, 수정 시각을 바꾸는 변경 확인, 시간대·형식 맞추기, opener 없는 팝업

## Windows·자동화
- [작업 스케줄러로 스크립트 자동 실행](Windows·자동화/작업 스케줄러로 스크립트 자동 실행.md) — UAC 없이 관리자 스크립트 실행, idle 감지, 창 없는 실행, 작업 잠시 끄기·다시 켜기
- [예약 재시작과 전원 설정](Windows·자동화/예약 재시작과 전원 설정.md) — shutdown /g와 ARSO, 절전 방지 powercfg
- [PowerShell과 Git Bash 사용 시 주의점](Windows·자동화/PowerShell과 Git Bash 사용 시 주의점.md) — curl 별칭, CRLF 변환, 스크립트 인코딩, 1건 배열, 안쪽 스크립트 exit 코드가 바깥 powershell 프로세스로 안 넘어옴(exit $LASTEXITCODE), 실행 정책 Process 범위, 사용자 환경 변수 상속, 함수·별칭 충돌, properties \u 이스케이프, 폴더 이동 막힘
- [PowerShell 기초 문법(Java 개발자용)](Windows·자동화/PowerShell 기초 문법(Java 개발자용).md) — 변수 스코프, 단어 연산자, @ 기호, 객체 파이프, cmdlet 호출, 경로 명령, 리스닝 포트와 프로세스 보기 파이프라인 예
- [PowerShell GUI 도구에서 외부 프로세스 출력 실시간 표시](Windows·자동화/PowerShell GUI 도구에서 외부 프로세스 출력 실시간 표시.md) — 창 없는 실행과 출력 리다이렉트, DoEvents, 프로세스 트리 종료, exe로 감싸도 소스가 보이는 이유
- [HTML 파일을 작업 표시줄에 앱처럼 고정하기](Windows·자동화/HTML 파일을 작업 표시줄에 앱처럼 고정하기.md) — chrome --app 바로가기, PowerShell로 .lnk·아이콘 지정, 고정은 수동, 아이콘 캐시
- [netsh Wi-Fi 전환 배치 파일을 다른 PC에 나눠 줄 때](Windows·자동화/netsh Wi-Fi 전환 배치 파일을 다른 PC에 나눠 줄 때.md) — 고정 IP 충돌, %~dp0 상대 경로, PC 전용 바로가기·어댑터 이름, 평문 비밀번호 XML, 재시도 없는 연결, UTF-8 배치 한글 깨짐, DHCP 복귀
- [작업 표시줄 아이콘에 계단식 메뉴 붙이기](Windows·자동화/작업 표시줄 아이콘에 계단식 메뉴 붙이기.md) — Windows 11에서 없어진 도구 모음, 기본 csc.exe로 WinForms 빌드, 폴더 구조를 메뉴로(번호 순서·구분선), 고정과 .gitignore, 배율 다른 모니터에서 메뉴가 화면 밖에 뜸(Per-Monitor DPI), 입력 공유로 여러 번 실행·토글, 포커스 잃은 뒤 연 창 앞으로 가져오기
- [시작프로그램을 꺼도 다시 켜지는 앱 정리](Windows·자동화/시작프로그램을 꺼도 다시 켜지는 앱 정리.md) — Run·StartupApproved·시작 폴더·스토어 앱 StartupTask, 앱 자체 "로그인 시 열기"가 등록을 되살리는 이유와 순서
- [개발용 Tomcat을 스크립트로 띄우고 준비 확인하기](Windows·자동화/개발용 Tomcat을 스크립트로 띄우고 준비 확인하기.md) — catalina run 전경 실행으로 명령이 안 끝나는 이유, 백그라운드 기동과 페이지 200 판정, 동시 기동 잠금, 최근 사용 중이면 종료 거부(헬스체크 제외), 접근 로그 buffered=false, 기동 시간 나누기·리소스 캐시·jar 스캔 제외
- [cmd 창에 UTF-8 파일을 찍을 때 한글 깨짐(type 대신 node)](Windows·자동화/cmd 창에 UTF-8 파일을 찍을 때 한글 깨짐(type 대신 node).md) — type의 바이트 출력과 새 콘솔 코드페이지, node로 UTF-8 읽어 출력·실패 시 type, 새 창으로 비교 시험
- [C 드라이브 용량 확보(임시 폴더·설치 파일·최대 절전)](Windows·자동화/C 드라이브 용량 확보(임시 폴더·설치 파일·최대 절전).md) — 폴더별 크기 재기, 도구 임시 폴더는 오래된 하위 폴더만, 사본 삭제 전 미커밋·원격 확인, worktree는 remove로, WinSxS 정리·powercfg /h off, 되돌릴 수 없는 삭제 주의

## Claude Code
- [Remote Control로 휴대폰에서 이어 쓰기](Claude Code/Remote Control로 휴대폰에서 이어 쓰기.md) — 동작 구조, 켜는 방법, 끊기는 조건, 다른 기기에 세션 제목이 보이는 이유
- [하네스 엔지니어링 개념](Claude Code/하네스 엔지니어링 개념.md) — 모델을 뺀 나머지 전부, 에이전트 루프·도구·컨텍스트·메모리·가드레일·피드백 루프, 지침 파일과 스킬 나누기, 사용자 규칙과 AI 관리 문서 분리·변경 감지, 승인 후 동기화, 규칙 충돌 검사, 부작용 있는 래퍼는 기본값을 안전하게
- [지침과 지식 노트를 로딩 시점에 맞게 배치하기](Claude Code/지침과 지식 노트를 로딩 시점에 맞게 배치하기.md) — 기능별 로딩 시점, rules의 paths 지정 노트, 남길 것과 뺄 것, 로드 확인 방법, CLAUDE.md·AGENTS.md에 디렉터리 구조·일반론을 넣지 않는 기준("지우면 실수하는가"), 진행 기록 대신 남은 일·결정·함정만, 늘어난 지침 분량 재고 줄이기(작업 종류별 합계, 조건부 절 분리, 전용 내용 이동, 중복·충돌 정리)
- [권한 규칙으로 특정 명령만 자동 허용하기](Claude Code/권한 규칙으로 특정 명령만 자동 허용하기.md) — ask가 allow보다 우선, 입력 검사 래퍼만 allow, 자동 허용을 거둘 때의 함정, 지침 파일 보호의 빈틈, 자동 모드에서도 ask가 묻는 이유, 파일 이름 포함 ask를 쓰기 형태로 좁히기, 끝의 *가 실행 인자·POST까지 통과시키는 문제, 헤드리스 실행은 묻지 않고 거절(훅 allow로 못 넘음)·--permission-prompt-tool로 바깥 화면 승인, 앱으로 넘긴 세션은 앱 권한 모드, 도구 폴더 settings.local.json
- [Claude 구독과 API 요금 구분과 사용량 확인](Claude Code/Claude 구독과 API 요금 구분과 사용량 확인.md) — 구독·API 결제 분리, API 키 환경 변수·추가 사용량으로 생기는 과금, 확인 화면표, /cost·/usage와 로컬 집계는 추정치, 키 존재만 보는 스크립트
- [MCP 서버 도입 판단과 Serena(jdtls)](Claude Code/MCP 서버 도입 판단과 Serena(jdtls).md) — MCP 장점, 망 분리 환경에서 안 맞는 이유, 로컬 DB 읽기 전용 조건, jdtls·Serena와 grep 비교
- [훅(hook) 작성 요령](Claude Code/훅(hook) 작성 요령.md) — 빠르게 끝내는 방법, 훅 출력이 컨텍스트로 들어가는 점, SubagentStart/Stop과 Stop 훅에 끊기는 백그라운드 서브에이전트, PowerShell 5.1 입력 인코딩(CP949)으로 JSON 해석 실패, 도구 호출마다 도는 훅의 비용 줄이기(동기 훅 하나·백그라운드 기록·작은 상태 파일)
- [예약 작업 무인 실행과 권한 규칙](Claude Code/예약 작업 무인 실행과 권한 규칙.md) — 고정 스크립트와 좁은 허용 규칙, 놓친 날 보충 장치의 구멍(UserPromptSubmit 훅으로 무인 세션 구분), 권한 요청 대기로 멈춘 실행, 목차 기반 요약, 훅 시간 초과 때 "확인함" 표시만 남는 순서 문제와 캐시, 무인 실행에서 멈춘 호출 유형(상위 폴더 검색·이름의 ~·허용된 스크립트)
- [로컬 환경 전환 불가 메시지](Claude Code/로컬 환경 전환 불가 메시지.md) — 메시지가 나오는 경우, + 버튼 세션은 실제로 로컬 실행, 재시작·폴더 재지정·정책 확인 순서
- [Agent Skills SKILL.md 위치(Claude Code와 Codex)](Claude Code/Agent Skills SKILL.md 위치(Claude Code와 Codex).md) — SKILL.md 표준, .claude/skills와 .agents/skills 차이, AGENTS.md에 핵심 규칙 두기, 규칙·절차 분리 기준, CLAUDE.md import, 폴더 링크, Codex에 빠지는 것(경로별 노트·훅·읽기 차단)과 전역 지침·신뢰 경로·info/exclude, codex.cmd
- [커밋 메시지 Co-Authored-By 줄 끄기(attribution 설정)](Claude Code/커밋 메시지 Co-Authored-By 줄 끄기(attribution 설정).md) — settings.json attribution 항목, 적용 범위, push 전 커밋 메시지에서 줄 빼기와 diff 확인
- [Claude Code 세션에서 Codex CLI로 교차 리뷰하기](Claude Code/Claude Code 세션에서 Codex CLI로 교차 리뷰하기.md) — 바깥 스크립트 방식의 문제(훅·비밀 diff·read-only 한계), 세션 안 스킬 절차와 판정표, 고른 diff만 보내기, "PASS까지" 반복이 끝나지 않는 이유와 일반 흐름 밖 지적을 거르는 반영 기준, 결과 없이 사라진 리뷰 창 판정, 과정 보이게 하기, Windows 실행 정책·샌드박스 전역 설치 함정
- [한 계정으로 여러 PC에서 Claude Code 쓰기](Claude Code/한 계정으로 여러 PC에서 Claude Code 쓰기.md) — PC별 인증, 공유 사용량 한도, PC마다 따로인 기록·설정, 약관
- [Claude 데스크톱 앱 메모리 사용량과 세션 보관](Claude Code/Claude 데스크톱 앱 메모리 사용량과 세션 보관.md) — 세션 프로세스·렌더러·터미널 탭별 크기, 보관이 하는 일(탭 속 서버도 종료), 오래된 세션은 메모리 무관, 쉬는 세션 프로세스와 Remote Control, 안 쓴 세션 자동 보관, 코드 모드 세션의 보관 도구 거부·부모 세션 보관 주의, 줄이는 순서
- [git worktree로 Claude Code 세션 나눠 쓰기](Claude Code/git worktree로 Claude Code 세션 나눠 쓰기.md) — 트리 세션이 받는 지침·메모리·훅, 무시 파일 복사, 폴더별 신뢰, 병렬 수 정하기, 지우기 전 확인과 ref 보관, 트리끼리 공유되는 것과 겹치는 수정 원칙, merge-tree로 미리 충돌 보기, 자리 모자랄 때 트리만 지우고 브랜치 남기기, DB는 공용인데 업로드 폴더가 트리마다 따로일 때 폴더 연결
- [팀 지침 배포본 설치 때 기존 설정과의 충돌 처리](Claude Code/팀 지침 배포본 설치 때 기존 설정과의 충돌 처리.md) — 배포본에서 뺄 개인 환경 내용, 파일 종류별 덮어쓰기·합치기·보존, deny→ask→allow 우선, 설치/업데이트 판정·후보 많을 때·추적 중 파일 git rm --cached 주의, 빈·기존 파일 시험 저장소로 시험
- [Claude in Chrome 확장 설치와 쓰는 법](Claude Code/Claude in Chrome 확장 설치와 쓰는 법.md) — 설치·로그인은 사용자가 직접, 세션 연결 확인과 전용 탭 그룹, 채팅에서 시키기와 옆 패널의 차이, 사용자 로그인 상태 재사용, 하지 않는 것
- [Claude Code 코드 모드(Code Mode) 켜기와 제약](Claude Code/Claude Code 코드 모드(Code Mode) 켜기와 제약.md) — 도구 호출을 JS로 묶는 실험 기능, CLI 전용(앱·IDE 불가), 환경변수·settings.json env, isn't available 원인(로그인 만료), auto 모드가 코드를 실행 전 1회만 검사, 대화 중엔 못 끄고 새 세션부터, 함께 꺼지는 기능, 세션 이동 제약, 토큰이 줄어드는 경우와 아닌 경우
- [Claude Code 사고 예산 키워드(ultrathink·think)](Claude Code/Claude Code 사고 예산 키워드(ultrathink·think).md) — 메시지에 넣는 키워드(슬래시 아님), think~ultrathink 단계, 그 메시지 한 번만 적용, effort 설정·멀티 에이전트와 차이, 쓸 때와 안 쓸 때
- [긴 세션·서브에이전트의 토큰 사용과 세션 나누기](Claude Code/긴 세션·서브에이전트의 토큰 사용과 세션 나누기.md) — 호출마다 대화 전체가 다시 실리는 구조와 실측 규모, 월별 사용량 증가를 호출 수·컨텍스트 구간·작업 단계로 나눠 원인 찾기(세션 기록 집계 스크립트), 인계 노트로 세션 나누기, 서브에이전트 범위·상한·가벼운 모델, 큰 출력은 파일로, 서브에이전트는 부모의 옛 지침을 받음
- [반복 검증 단계를 스크립트·훅으로 옮기기와 서브에이전트 쓸 곳](Claude Code/반복 검증 단계를 스크립트·훅으로 옮기기와 서브에이전트 쓸 곳.md) — 결정론적 단계를 한 방 실행기로(판정 몇 줄·종료 코드 3종), PostToolUse 표시+Stop 훅 한 번만 막기와 빈틈, 검토형은 맞고 원인 분석은 안 맞는 서브에이전트, 지시문 상한 문장이 maxTurns를 이기는 문제, 호출 경로 추출 프로그램, JSON 케이스 재현 틀
- [대화 기록(jsonl)으로 작업 관제 대시보드와 헤드리스 실행기 만들기](Claude Code/대화 기록(jsonl)으로 작업 관제 대시보드와 헤드리스 실행기 만들기.md) — jsonl·세션 파일 수집, node:sqlite와 한글 FTS5, cleanupPeriodDays와 rebuild 보존, 곁가지·예약 세션 턴 누락과 턴 시간 부풀음, 응답 id별 토큰, 증거로만 "검증됨", 작업 중심 구조, claude -p 계획→resume 개발·--max-budget-usd·가드 훅
- [헤드리스 다단계 실행기의 토큰·대기 시간 줄이기](Claude Code/헤드리스 다단계 실행기의 토큰·대기 시간 줄이기.md) — 캐시 쓰기가 절반인 계획 단계, 단계별 지침 분리·읽기 단계 --strict-mcp-config·탐색 요령, 재작업 때 대화 크기·쉰 시간으로 새 세션, 사소 반영은 재리뷰 생략, 도중엔 바뀐 시험만, 작업 공간 자리 자동 회수, git 전역 옵션을 건너뛰는 가드 판정
- [헤드리스 claude -p 실행의 진행 표시·앱 목록 넣기·비용 표시](Claude Code/헤드리스 claude -p 실행의 진행 표시·앱 목록 넣기·비용 표시.md) — claude --desktop --resume로 앱에 넣기, 답 글 진행 줄을 stream-json에서 읽기와 누락 처리, 병렬 묶음 표시, total_cost_usd는 환산값·API 키가 있으면 종량 청구, Stop 훅 알림 빈틈, API 시간 초과, --resume 실행 비용은 누적값이라 증분으로 저장, apiKeySource와 요금 확인 위치, --fork-session plan 모드로 실행 중 작업에 묻기, 단계 경계 새 세션·자동 압축 창, cmd /k 창이 안 닫힘, 앱에 넣은 세션이 통제 밖에서 도는 문제, 결과 뒤 안 끝나는 프로세스 정리·빈 결과 글 덮어쓰기 막기, 부모 세션 환경 변수 상속, 헤드리스에서 ask 명령 거절

## 기타
- [JavaScript var 스코프와 중첩 루프 버그](기타/JavaScript var 스코프와 중첩 루프 버그.md) — 함수 스코프로 루프 변수가 공유되는 원인과 증상, 수정 방법
- [Docker 컨테이너 파일을 호스트로 꺼내기](기타/Docker 컨테이너 파일을 호스트로 꺼내기.md) — docker cp 후 SFTP로 받기, 볼륨 마운트 경로 확인
- [앱·사이트 사용 제한 프로그램의 구현 방식과 한계](기타/앱·사이트 사용 제한 프로그램의 구현 방식과 한계.md) — Windows 프로세스 감시, 설정 파일 잠금·레지스트리 사본으로 초기화 우회 막기, Android 접근성 서비스, 기본 제공 기능과 비교
- [iframe src 변경과 브라우저 방문 기록](기타/iframe src 변경과 브라우저 방문 기록.md) — 뒤로가기를 여러 번 눌러야 하는 원인, location.replace, history.length로 추적
- [외부 검색엔진 연동과 검색 결과 권한 필터링](기타/외부 검색엔진 연동과 검색 결과 권한 필터링.md) — 색인용 뷰, 트리거 증분 색인, 권한 색인과 접근 식별자 목록 대조
- [톰캣 폴더 교체 배포 스크립트 설계](기타/톰캣 폴더 교체 배포 스크립트 설계.md) — 준비·교체 분리, 준비 완료 표시 파일, mkdir 잠금, ps -o 함정, 기동 확인과 되돌리기, JSP 컴파일 캐시(work) 삭제, pgrep -f 범위 좁히기, 비어 있는 외부 환경변수 경로, 늦게 내려가는 톰캣
- [목록 화면에서 선택 행과 전역 변수가 어긋나는 버그](기타/목록 화면에서 선택 행과 전역 변수가 어긋나는 버그.md) — 체크박스·Ctrl 클릭이 변수를 갱신하지 않아 다른 항목이 처리되는 원인, 행 안 드롭다운이 선택 행을 고치는 경우, 마우스로는 안 나고 키보드·selectOption에서만 나는 이유, 수정과 재현 요령
- [외부 응답을 화면에 넣는 방식(텍스트 노드와 innerHTML)](기타/외부 응답을 화면에 넣는 방식(텍스트 노드와 innerHTML).md) — 태그가 글자로 보이는 이유, 컨트롤 노출, data-* 속성과 경로별 필터
- [nohup으로 jar 백그라운드 실행과 java 옵션 순서](기타/nohup으로 jar 백그라운드 실행과 java 옵션 순서.md) — -D·-cp는 -jar 앞에, -jar이면 -cp 무시, nohup 출력 처리와 기동 로그
- [HWP·PDF 문서에서 텍스트 뽑기](기타/HWP·PDF 문서에서 텍스트 뽑기.md) — hwplib·pyhwp, pdftotext의 한글 CID 글꼴(poppler-data) 누락, 서식 본문만 뽑기(셀 필드·누름틀 CLICK_HERE·안내 문구만이면 빈 본문), 확장자와 실제 형식 불일치, 추출 결과의 한계
- [날짜 기준 전송 배치의 재전송 설계](기타/날짜 기준 전송 배치의 재전송 설계.md) — 이력 날짜의 의미 맞추기, 행 없으면 생성, 서버 검증, 전송 플래그 되돌리기, 날짜 계산 한 곳에서, 갱신 키 유지
- [파일 경로만 넘기는 서버 간 연동과 공유 저장소](기타/파일 경로만 넘기는 서버 간 연동과 공유 저장소.md) — 공유가 깨지면 200 + 빈 결과, 마운트·기준 경로·권한 확인, 로컬 개발 서버의 구조적 한계
- [ps STAT 값(Ss+)과 남아 있는 tail -F 프로세스](기타/ps STAT 값(Ss+)과 남아 있는 tail -F 프로세스.md) — STAT 문자 의미, SSH로 띄운 tail이 세션 리더가 되는 이유, grep에 걸리는 로그 경로
- [리눅스 호스트 메모리 부족 진단과 Oracle XE 장기 가동 메모리 누적](기타/리눅스 호스트 메모리 부족 진단과 Oracle XE 장기 가동 메모리 누적.md) — available·swap·Committed_AS로 서버 전체 판정, docker stats LIMIT 읽기, RSS 대신 PSS+swap, ora_cjq0 잡 코디네이터 비대와 ORA-04036, alert log, DB 재기동 후 WAS 재시작(testOnBorrow 없는 풀)
- [docker exec 창을 닫아도 컨테이너 안 프로세스가 남는 이유](기타/docker exec 창을 닫아도 컨테이너 안 프로세스가 남는 이유.md) — -t 가상 터미널과 containerd-shim, 신호가 전달되지 않는 구조, -i와 EOF 감시로 tail 정리, ServerAliveInterval
- [여러 컨테이너가 올라간 리눅스 VM 재부팅 절차](기타/여러 컨테이너가 올라간 리눅스 VM 재부팅 절차.md) — 상태 기록·autoremove·restart 정책·docker enabled, DB 먼저 정상 종료, 재부팅 뒤 컨테이너 IP 재배정과 /etc/hosts 초기화, Oracle 프로세스는 comm으로 찾기(args는 xe_pmon), systemd 컨테이너 강제 종료, 오래된 VM 부팅 지연과 Hyper-V 콘솔 확인
- [브라우저 마이크 녹음 기능을 붙일 때 확인할 것](기타/브라우저 마이크 녹음 기능을 붙일 때 확인할 것.md) — https 보안 컨텍스트, 앱 웹뷰 권한, 화면 이탈 시 마이크 해제, 다단 WebSocket 중계와 단기 티켓, 프록시 Upgrade·고정 세션
- [시간대 오프셋 형식 불일치로 생기는 기간 판정 오류](기타/시간대 오프셋 형식 불일치로 생기는 기간 판정 오류.md) — 형식이 다르면 조용히 UTC 반환, 시차만큼 기간 밖 판정, 정규화와 대조 테스트, 같은 함수의 다른 호출 경로 점검, 404·403으로 나타나는 경우
- [Chrome unload 이벤트 폐지와 Permissions policy 경고](기타/Chrome unload 이벤트 폐지와 Permissions policy 경고.md) — 경고의 의미, 라이브러리 출처 찾기, pagehide·visibilitychange·sendBeacon 대체, 팝업을 닫아도 부모 목록이 안 바뀔 때 콜백을 직접 부르고 닫기
- [audio 태그로 mp4 재생과 MIME 타입](기타/audio 태그로 mp4 재생과 MIME 타입.md) — audio/mp4 값, 206 응답, 코덱별 재생 차이, 허용 목록 한 곳 관리, 전사 서버 지원·용량
- [외부 API가 빈 응답을 줄 때 원인 가르기](기타/외부 API가 빈 응답을 줄 때 원인 가르기.md) — 공통 실패 안내의 원인 분리, 테스트 요청의 실제 재현 여부, 응답 시간 단서, 입력 조합 표, 화면 값과 저장 값 차이
- [화면 안내 메시지 설계(토스트와 알림창, 중복 알림)](기타/화면 안내 메시지 설계(토스트와 알림창, 중복 알림).md) — 성공은 토스트·실패는 알림창, 하위 함수는 결과만 반환, 결과 확인 후 상태 변경, 일괄 처리 안내
- [window.open 창 이름 재사용과 opener](기타/window.open 창 이름 재사용과 opener.md) — 같은 이름 창 재로드로 입력 내용 소실, 고정 이름 보조 창의 opener, 새 탭·위젯 창의 opener 없음과 postMessage 열기 요청, 비동기 뒤 팝업 차단과 빈 창 먼저 열기, 이름 붙은 target으로 링크를 한 창에 모을 때 rel=noopener가 매번 새 창을 띄우는 이유, noopener가 null을 돌려줘 차단 판정 불가, 새 창 안 rel=noreferrer 링크로 Referer 빼기, 허용 출처 판정과 origin "null", window.open 재정의가 about:blank를 404로 만드는 문제
- [목록과 건수를 따로 요청할 때 응답 순서 버그](기타/목록과 건수를 따로 요청할 때 응답 순서 버그.md) — 순서가 뒤집히는 이유, 페이지 번호 소실·이전 건수 사용·재사용 파라미터에 남은 플래그, readyState 확인, route 지연으로 재현
- [jQuery Mobile 화면에서 무거운 라이브러리 지연 로드](기타/jQuery Mobile 화면에서 무거운 라이브러리 지연 로드.md) — AJAX 이동이 head를 버리는 점, 활성 페이지 범위 선택자, 안 쓰는 의존 파일 찾기, 1회 로드·진행 중 공유·script 태그 방식(CSP)·타임아웃, 나간 뒤 그리지 않기
- [개발자 도구로 iframe 화면 이동 시간 재기](기타/개발자 도구로 iframe 화면 이동 시간 재기.md) — Finish가 안 나오는 이유, End Time 정렬·Performance 스크린샷과 설정·읽는 법, 프레임 넘는 콘솔 스니펫, 일반 사용자용 측정 북마클릿(요청 추적·DOM 정지·주기 조회 제외), 측정 도구 타당성 교차 검증, Playwright, access log %D
- [Playwright 화면 자동화에서 자주 막히는 지점](기타/Playwright 화면 자동화에서 자주 막히는 지점.md) — 숫자로 시작하는 id 선택자, window.event 핸들러와 실제 클릭, 다시 그려지는 목록, 확인 창 골라 답하기, 대기 시간, 건별 예외와 정리, 네트워크 재연결, 셸로 넣은 정규식 깨짐
- [Redmine REST API로 일감 추출·검색·일괄 변경](기타/Redmine REST API로 일감 추출·검색·일괄 변경.md) — 상세·첨부 받기, 화면 필터 그대로 쓰는 검색과 100건 한도, 워크플로 무시·422와 재조회 확인, seen 값을 넣은 오프라인 변경 요청 파일, 다른 Redmine 복제의 한계와 단방향 동기화 규칙, 이름 맞추기·신규→모든 상태 워크플로, 권한 없으면 일반 댓글로 올라가는 비공개 댓글, 프로젝트 설정 API 가능 범위와 반자동 생성
- [정적 HTML에서 로컬 폴더 읽기(File System Access API)](기타/정적 HTML에서 로컬 폴더 읽기(File System Access API).md) — file:// 페이지의 한계, showDirectoryPicker 재귀 읽기, 핸들 IndexedDB 저장과 다시 허용, webkitdirectory 대체, 최신본만 남기기·새 항목 표시
- [달력 화면의 중복 동기 요청 없애기와 받은 응답 재사용](기타/달력 화면의 중복 동기 요청 없애기와 받은 응답 재사용.md) — 인자 대신 DOM에서 기간을 읽어 생기는 같은 요청 2회, 첫 응답으로 바로 그리기, 같은 달 클릭은 요청 0회, 지연 콜백이 다른 화면을 읽는 버그
- [MIDI 악보와 음원 재생을 맞춰 현재 음표 표시하기](기타/MIDI 악보와 음원 재생을 맞춰 현재 음표 표시하기.md) — mp3 자동 채보가 어려운 이유, tick→초 시각표, 카운트인과 피치 비교로 시작 오프셋 맞추기, 템포 흔들리는 녹음 한계, 재생 마디 기준 페이지 넘김, 반주+녹음 지연 보정
- [정적 웹앱을 GitHub Pages PWA로 배포하고 홈 화면에 추가하기](기타/정적 웹앱을 GitHub Pages PWA로 배포하고 홈 화면에 추가하기.md) — Pages 무료 한도·약관, manifest·서비스 워커 오프라인, iOS 홈 화면 앱 저장소 분리, 웹뷰 APK와 한글 경로 Gradle 실패·JDK 17, APK 재배포 없는 웹뷰 앱 자동 갱신, 설정 닫을 때 한 번 다시 그리기·인앱 브라우저 높이·가로 끌기, 스토어 비용
- [프레임 화면 로딩 순서와 동기 XHR(onload 대신 DOMContentLoaded)](기타/프레임 화면 로딩 순서와 동기 XHR(onload 대신 DOMContentLoaded).md) — 앞 단계가 끝나야 시작하는 순서, 목록 조회를 문서 준비 시점에, 같은 출처 프레임의 메인 스레드 공유, 공용 트리 동기 확인을 일괄 결과로 대신하기, 프레임 미리 띄우기 위험, access log %t는 응답 끝난 시각
- [판정 전 버튼 노출과 로딩 중 비활성 표시](기타/판정 전 버튼 노출과 로딩 중 비활성 표시.md) — 로딩 중 기본 버튼 클릭과 역할별 판정의 경쟁 상태, 숨김 대신 흐림·클릭 막기, 성공·실패 양쪽에서 풀기, 키보드 접근
- [같은 AJAX 요청이 겹칠 때 합치기(진행 중 표시와 변경 세대)](기타/같은 AJAX 요청이 겹칠 때 합치기(진행 중 표시와 변경 세대).md) — 여러 시점 호출이 쌓여 생기는 중복, inFlight·dirtyGen으로 한 번만+변경 뒤 재조회, 초기화 호출 무시, 출발 시점별 실측(뒤로 미루면 오히려 느림), 보이는 시간과 끝난 시간 따로 재기
- [웹 문서 편집기의 대용량 리소스 로딩 지연과 캐시(wasm·서비스 워커)](기타/웹 문서 편집기의 대용량 리소스 로딩 지연과 캐시(wasm·서비스 워커).md) — 단계별 측정으로 몫 나누기, no-cache·304 없음, 입력용 모듈 늦게 불러오기, 편집기 재사용, 서버 캐시 설정, 서비스 워커 조건(HTTPS·버전·정적만·끄는 스위치·opaque)
- [보기 화면에서 contenteditable 막기(속성 제거와 false)](기타/보기 화면에서 contenteditable 막기(속성 제거와 false).md) — 저장본에 남은 편집 속성, 보기 화면에서 막아 과거 문서까지 해결, false가 재저장·재사용에 남기는 흔적, 저장 API 권한 확인
- [성능 측정값이 튈 때 측정 밖 부하 가려내기](기타/성능 측정값이 튈 때 측정 밖 부하 가려내기.md) — 한 회차만 튀는 모양, 접근 로그와 사건 기록 시각 대조, 공용 서버·DB·메모리 간섭, 망 전환 감시 후 재측정, 원래 평균을 남기는 보고
- [XML 응답의 빈 요소와 firstChild.nodeValue 오류](기타/XML 응답의 빈 요소와 firstChild.nodeValue 오류.md) — 빈 요소의 firstChild null, CDATA 채우기가 새 응답 경로에서 빠질 때 트리가 멈추는 증상, 원인 좁히기, 클라이언트·서버 수정
- [Google Calendar freebusy로 다른 사람 바쁜 시간 표시하기](기타/Google Calendar freebusy로 다른 사람 바쁜 시간 표시하기.md) — 남의 구글 일정 보는 방법 비교, events.list보다 가벼운 이유, Workspace·개인 Gmail 차이, 병렬 호출·짧은 타임아웃·별도 요청 덧칠, 시간 칸 경계(끝 미포함·초 단위·한 자리 월일)
- [수식 트리 후위 순회와 후위 표기식](기타/수식 트리 후위 순회와 후위 표기식.md) — 왼→오→자신 방문, 예제 트리 풀이, 스택으로 검증
- [주기 실행 스케줄러로 미리 알림 보내기(시간 오차와 값 의미 바꾸기)](기타/주기 실행 스케줄러로 미리 알림 보내기(시간 오차와 값 의미 바꾸기).md) — 창 방식 오차와 주기 줄이기, 저장된 값의 뜻을 바꿀 때 1회 변환·기본값·롤백, 파생 행 부모 키 실수와 보정 SQL, 경우표로 발송 시각 시험, 설정 행 없는 사용자에게 LEFT JOIN·COALESCE 기본값, 늦게 시작한 실행의 건너뜀, 한 값을 다중 선택으로 늘리기(자식 테이블·기존 칸 최솟값·마지막 알림 때 완료·ID+리드타임 키)
- [웹 한글 편집기에 HTML 삽입 시 태그별 글꼴 적용](기타/웹 한글 편집기에 HTML 삽입 시 태그별 글꼴 적용.md) — p·div·span만 글꼴 반영, li·td·th·h·pre 안 글자는 굴림, span·p로 감싸 정규화, 본문 글꼴은 처음 글자에서 읽기, Ctrl+V 표 붙여넣기를 편집기 틀 paste 이벤트로 먼저 받아 폭 정리·가로채는 범위, 외부 HTML 삽입 때 살균·그림 자리 표시 후 따로 넣기(속도)·평문 \r·같은 출처 전제
- [여러 비동기 응답을 모아 한 번 보내기와 화면 이탈·bfcache 처리](기타/여러 비동기 응답을 모아 한 번 보내기와 화면 이탈·bfcache 처리.md) — 영역별 완료 후 1회 전송, 조회 시작 기준 상한 타이머, 회차 번호로 늦은 응답 제외, beforeunload·pagehide 차단, pageshow persisted 복원, 행마다 값 초기화
- [리눅스 셸 자동 로그아웃(TMOUT) 끄기](기타/리눅스 셸 자동 로그아웃(TMOUT) 끄기.md) — 세션·계정별 적용, readonly로 잠긴 경우, SSH·방화벽 유휴 제한과 keepalive
- [정적 JS 파일 속 JSP 태그와 IE 전용 오류 속성(e.description)](기타/정적 JS 파일 속 JSP 태그와 IE 전용 오류 속성(e.description).md) — .js에서는 서버 태그가 치환되지 않음, 모든 언어 파일의 JS 변수로 교체, alert(e.description)이 "undefined"만 띄우는 이유, 조건부로 그린 요소를 무조건 만지는 onload, 결과값을 안 보는 확인 창 콜백, 쿼리 붙은 GET 가로채기
- [응답 시작이 늦은 다운로드와 호출 쪽 제한 시간](기타/응답 시작이 늦은 다운로드와 호출 쪽 제한 시간.md) — 오류 뒤에 파일이 저장되는 이유, 먼저 답하고 계속 받기, 재클릭·동시 요청과 사본 이름, 늦은 실패 안내
- [async 외부 스크립트가 창 load를 붙잡는 문제와 load 뒤 지연 삽입](기타/async 외부 스크립트가 창 load를 붙잡는 문제와 load 뒤 지연 삽입.md) — async도 load 이벤트는 미룸, 방화벽 DROP·REJECT 지연 차이, 대기열 스텁, load 뒤 script 요소 추가, 새로고침·bfcache에서 쌓이지 않는 이유
- [탭 전환 중 늦게 온 응답이 새 화면을 덮어쓰는 문제(화면 번호 검사)](기타/탭 전환 중 늦게 온 응답이 새 화면을 덮어쓰는 문제(화면 번호 검사).md) — 늦은 응답의 본문 덮어쓰기, 아무도 끄지 않는 새로 고침 타이머, 사용자 동작까지 막는 바쁨 플래그, 라우팅 세대 번호 검사, 연타 재현법
- [AI 오케스트레이션과 LangGraph(쿠버네티스와의 차이·잘 쓰는 법)](기타/AI 오케스트레이션과 LangGraph(쿠버네티스와의 차이·잘 쓰는 법).md) — 오케스트레이터·워커와 4가지 패턴, 애플리케이션 층과 인프라 층, 워크플로 우선·상태·체크포인트·interrupt·상한·평가, CLI와 GUI 나눠 쓰기, 개발 보조용으로 과한 경우
- [여러 모니터에서 window.open 창을 지금 모니터 가운데에 띄우기](기타/여러 모니터에서 window.open 창을 지금 모니터 가운데에 띄우기.md) — availWidth만 쓰면 주 모니터 기준이 되는 이유, availLeft·availTop 더하기, 계산 크기와 실제 창 크기 한 함수로, 특성 문자열을 4번째 인자로 넘겨 무시되는 실수, 보조 모니터 흉내 시험
- [소프트맥스와 e·로그·기울기가 쓰이는 이유](기타/소프트맥스와 e·로그·기울기가 쓰이는 이유.md) — 거듭제곱·합 나누기·로그·기울기·평균 빼기·중요도 비율의 이유, 개념이 생긴 배경, e 공식(복리·72의 법칙·반감기), 수치 안정 softmax와 온도
- [앞 script 블록의 비동기 콜백이 뒤 블록 함수를 부를 때 나는 not defined](기타/앞 script 블록의 비동기 콜백이 뒤 블록 함수를 부를 때 나는 not defined.md) — 블록 단위 끌어올림, 요청을 앞당기면 빠른 응답에서만 나는 경합, 멈춘 콜백이 화면 그리기까지 막음, 정의 위치 옮기기와 지연 재현
- [Node.js 단일 스레드 로컬 서버가 git 호출·무거운 집계로 멈출 때](기타/Node.js 단일 스레드 로컬 서버가 git 호출·무거운 집계로 멈출 때.md) — 404 주소도 느리면 이벤트 루프 막힘, 항목마다 git 실행·폴링 API의 통째 집계, for-each-ref 한 번·해시 같으면 재사용·요청 합치기·짧은 TTL, 날짜 거르기 대신 크기 비교, 바뀐 파일만 잠금, 무거운 diff는 비동기·별도 요청으로 떼기
- [개인 도구를 배포판으로 나누기(넣는 목록·플러그인 팩·금지어 검사)](기타/개인 도구를 배포판으로 나누기(넣는 목록·플러그인 팩·금지어 검사).md) — 한 벌 코드에서 뽑기, allowlist, 있으면 등록하는 팩, PC별 값은 홈 설정, 금지어 검사·첫 설치 흉내 시험, 자동 뽑기·수동 내보내기, user_version 스키마 갱신
- [Safari에서 video 첫 프레임과 재생 버튼이 안 보이는 문제](기타/Safari에서 video 첫 프레임과 재생 버튼이 안 보이는 문제.md) — #t=0.1 미디어 조각, 스스로 닫는 video 태그가 뒤 요소를 삼키는 이유, 겹친 버튼 z-index
- [iframe 스크립트가 부모 문서보다 먼저 실행될 때](기타/iframe 스크립트가 부모 문서보다 먼저 실행될 때.md) — 부모 뒤쪽 요소가 null이라 초기화가 멈추는 증상, readyState·DOMContentLoaded 대기열, 참조 다시 찾기, 부모를 늦춰 재현
- [종일 일정을 UTC로 저장하면 다른 시간대에서 이틀로 보이는 문제](기타/종일 일정을 UTC로 저장하면 다른 시간대에서 이틀로 보이는 문제.md) — 종일은 시각이 아닌 날짜, DATE로 저장, 가장 가까운 UTC 자정 반올림과 한계

### 화면 배치
- [HTML select 펼친 목록에 CSS가 안 먹는 이유](기타/화면 배치/HTML select 펼친 목록에 CSS가 안 먹는 이유.md) — 네이티브 옵션 목록, jQuery Mobile 자체 목록, 둥근 팝업에서 글자 잘림
- [끼워 넣은 span이 주변 글꼴을 따르지 않는 이유](기타/화면 배치/끼워 넣은 span이 주변 글꼴을 따르지 않는 이유.md) — 태그 전역 CSS가 상속을 막는 원리, 표시 클래스에만 inherit
- [가로 메뉴 넘침 처리(폭을 재서 검색창 줄이고 메뉴 숨기기)](기타/화면 배치/가로 메뉴 넘침 처리(폭을 재서 검색창 줄이고 메뉴 숨기기).md) — absolute 입력창 겹침 원인, 넘친 메뉴가 표시 없이 사라지는 문제, 드래그 패널에서 미디어쿼리 대신 실측, 축소→숨김→… 단계, 여백 포함 측정, ResizeObserver·rAF, 오른쪽 아이콘을 요소째 "…" 목록으로 옮기기·항상 남길 아이콘·두 맞추기 코드 충돌, flex 탭 줄에서 한글 탭이 한 글자씩 세로로 쌓이는 이유(flex-shrink·min-content)와 가로 슬라이드 탭
- [좌우 분할 목록·미리보기 레이아웃의 폭 계산 버그](기타/화면 배치/좌우 분할 목록·미리보기 레이아웃의 폭 계산 버그.md) — 프레임 폭 기준 0px 숨김, px 고정 폭과 스크롤바로 아랫줄 밀림, 따로 반올림한 폭의 빈 공간, 높이 여분 스크롤, catch가 삼킨 오타·빈 목록, 좁아져도 최소 폭 기준 유지와 가로 스크롤(body overflow·부모 min-width·드래그 막대), 측정 스니펫
- [드래그 경계 막대가 옆 영역에 가려 잡히지 않는 문제와 고정 높이 헤더의 줄바꿈 잘림](기타/화면 배치/드래그 경계 막대가 옆 영역에 가려 잡히지 않는 문제와 고정 높이 헤더의 줄바꿈 잘림.md) — ::before로 넓힌 잡는 영역이 옆 패널 위치 지정 요소에 가려짐, z-index와 새 쌓임 맥락으로 가두기, 옆 패널 폭 상한, float 묶음이 둘째 줄로 떨어져 잘림, 헤더 폭 기준 단계 축소
- [인쇄할 때 열마다 쌓은 표가 쪽 경계에서 어긋나는 문제(break-inside)](기타/화면 배치/인쇄할 때 열마다 쌓은 표가 쪽 경계에서 어긋나는 문제(break-inside).md) — 열마다 작은 표를 쌓은 격자의 쪽 분할 차이, 내용 든 칸만 통째로 넘어가 줄 밀림, 확대 캡처로 용지·여백 조합 확인, break-inside avoid와 1쪽 끝 빈 공간
- [컨테이너 쿼리로 좁은 위젯 배치 바꾸기와 Chart.js 범례 옮기기](기타/화면 배치/컨테이너 쿼리로 좁은 위젯 배치 바꾸기와 Chart.js 범례 옮기기.md) — 창 폭이 아닌 위젯 폭으로 판단, container-type과 @container, 옛 브라우저는 원래 모양, 공유 옵션 객체 복사, 그래프 폭에 따라 범례 위·축 글자 줄이기·onResize, 서버 없이 폭별 측정
- [드래그 정렬 라이브러리가 터치 스크롤을 막는 문제(touch-action)](기타/화면 배치/드래그 정렬 라이브러리가 터치 스크롤을 막는 문제(touch-action).md) — 손잡이를 못 찾으면 항목 전체가 손잡이, 빈 틀 먼저 그린 뒤 격자 생성 타이밍, 기본 touch-action none, 항목은 auto·손잡이만 none, 손잡이 안 동영상 컨트롤이 안 눌릴 때 전파 끊기, 슬라이더와 겹칠 때 쌓임 맥락 나누기
- [슬라이더(Swiper)가 칸 폭 변화를 못 따라가 이미지가 밀리는 문제](기타/화면 배치/슬라이더(Swiper)가 칸 폭 변화를 못 따라가 이미지가 밀리는 문제.md) — 만들 때와 창 크기 변경 때만 재는 구조, observer·observeParents, 폭 바꾼 직후 update()
- [더블클릭할 때 주변 글자가 선택되는 문제(user-select)](기타/화면 배치/더블클릭할 때 주변 글자가 선택되는 문제(user-select).md) — -webkit- 접두어, 메뉴 범위만 none·입력칸은 text
- [HTML을 못 바꿀 때 flex order로 표시 순서 정하기](기타/화면 배치/HTML을 못 바꿀 때 flex order로 표시 순서 정하기.md) — float 순서 의존, order와 min-width 0 줄임표, 인라인 고정 높이가 CSS를 이기는 점
- [트리 노드를 flex로 바꾸면 하위 목록이 옆에 붙는 문제(flex-wrap)](기타/화면 배치/트리 노드를 flex로 바꾸면 하위 목록이 옆에 붙는 문제(flex-wrap).md) — 노드 안의 하위 영역도 flex 항목이 되는 이유, 펼쳤을 때만 드러남, flex-wrap과 flex-basis 100%, 줄만 flex로 감싸기
