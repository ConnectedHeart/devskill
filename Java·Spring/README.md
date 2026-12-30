# Java·Spring

> [전체 분류](../README.md)

- [synchronized와 잠금 객체 나누기(lock striping)](synchronized와 잠금 객체 나누기(lock striping).md) — 잠금 객체의 의미, 키 해시로 N개 잠금 고르기, JVM 한계
- [Spring 트랜잭션 전파와 자동 커밋](Spring 트랜잭션 전파와 자동 커밋.md) — 트랜잭션 매니저와 커넥션 풀의 역할, REQUIRES_NEW가 필요한 경우, 정리 작업을 트랜잭션 밖으로, 클래스 이름을 박은 포인트컷이 사라지면 전체 트랜잭션이 꺼지는 함정, 트랜잭션 밖 LAST_INSERT_ID·CURRVAL이 다른 커넥션에서 도는 문제, 포인트컷 확대 시 UnexpectedRollbackException·외부 호출 중 커넥션 점유
- [외부 API 판정 결과의 로컬 캐시 설계](외부 API 판정 결과의 로컬 캐시 설계.md) — 성공·실패 캐시, 실패 캐시 만료마다 생기는 주기적 멈춤과 refreshAfterWrite 백그라운드 갱신, request 속성과의 역할 구분, 다중 서버 한계
- [Future로 외부 호출 전체 시간 제한하기](Future로 외부 호출 전체 시간 제한하기.md) — connect/read 타임아웃의 빈틈, ExecutionException 벗기기, cancel의 한계
- [RestTemplate JSON 호출의 숫자 타입과 타임아웃](RestTemplate JSON 호출의 숫자 타입과 타임아웃.md) — Gson·json-simple·Jackson의 타입 차이, 전용 RestTemplate
- [코드 점검에서 자주 나오는 결함 패턴](코드 점검에서 자주 나오는 결함 패턴.md) — 순회 중 삭제, 예외 삼킴, 확장자 판별, 프록시를 거치지 않는 내부 호출, 문자열 == 비교, null 확인 순서, 단위 계산 인덱스, 루프 안 파라미터 재대입과 초기값 없는 선언, 래퍼의 인자 전달 누락, 기본값 if 블록에 갇힌 검사(괄호 위치), 검증 뒤 return 누락
- [RequestBody와 요청 파라미터(getParameterNames)의 차이](RequestBody와 요청 파라미터(getParameterNames)의 차이.md) — JSON 본문과 쿼리스트링·폼의 구분, 엄격한 파라미터 인터셉터, 쿼리스트링 비밀번호 로그
- [의존성 제거 후 다른 라이브러리 클래스 import로 깨지는 컴파일](의존성 제거 후 다른 라이브러리 클래스 import로 깨지는 컴파일.md) — Tomcat Base64 import, Commons Codec·java.util.Base64로 교체
- [iBATIS SqlMap 사용 시 주의점](iBATIS SqlMap 사용 시 주의점.md) — resultClass 없는 select는 null, 밑줄 컬럼이 자동 매핑되지 않아 int가 0으로 남는 문제와 별칭, Map 키 대소문자와 DB별 매퍼 한쪽 누락·기계적 대조, 들어올 수 없는 값과 비교해 죽은 isEqual 블록, CDATA 안 주석, isNotEmpty 기본값, IN 절 1000개 분할, 동적 갈래마다 결과 열이 달라 실행 순서에 따라 실패(remapResults·열 맞추기)
- [목록 행마다 서비스를 부르는 N+1과 쪽 단위 일괄 조회](목록 행마다 서비스를 부르는 N+1과 쪽 단위 일괄 조회.md) — 행 수에 비례하는 시간으로 알아보기, 트랜잭션 AOP·커넥션 검증 왕복, ID 모아 IN 조회 후 Map, 판정 조건·기본값 유지, 칸마다 같은 설정값 읽기, 트리 노드별 확인 요청을 일괄 요청으로, 일괄 조회가 기대는 인덱스와 패치 누락
- [JVM 힙 상한(-Xms·-Xmx)과 개발 PC 메모리 부족](JVM 힙 상한(-Xms·-Xmx)과 개발 PC 메모리 부족.md) — 기본 힙 RAM 1/4, GC 폭주 증상, IDE와 WAS 옵션 구분·적용 확인, 합계 계산, 빠른 시작과 커널 가동 시간, Electron 다중 프로세스, Maven surefire forkCount=1C로 테스트 JVM 메모리 부족, 운영 서버에서 Full GC 후 Old 사용량으로 -Xmx 정하기(jcmd GC.run·jstat)와 -Xms 함께 낮추기
- [요청 중 만든 임시 파일 정리](요청 중 만든 임시 파일 정리.md) — finally에서 삭제, 확장자가 아닌 플래그로 판단, 스케줄러 정리 대상 확인, 동시 요청 파일명
- [파일 API를 S3 오브젝트 스토리지로 감쌀 때 달라지는 동작](파일 API를 S3 오브젝트 스토리지로 감쌀 때 달라지는 동작.md) — 폴더 없는 키 구조, exists·listFiles prefix·renameTo 비원자성, new File·경로 전달 연동이 깨지는 이유, 범위 GET 스트리밍, 범위 GET 없을 때 skip 후 구간 복사, 리뷰용 grep
- [서블릿 필터 URL 패턴과 한글 파일명 깨짐](서블릿 필터 URL 패턴과 한글 파일명 깨짐.md) — *.do에만 걸린 인코딩 필터, 확장자 없는 주소의 multipart 깨짐, {id:.+} 경로 변수가 확장자를 먹는 문제
- [Spring에 선택적 두 번째 데이터소스 추가하기](Spring에 선택적 두 번째 데이터소스 추가하기.md) — JNDI와 properties 직접 연결, 빈 기본값·lazy-init·autowire-candidate로 기동 유지, URL 없으면 기존 경로, DB 종류 메타데이터 판별, 트랜잭션 밖 직접 JDBC
- [HttpClient 커넥션 풀 크기와 자기 서버 호출 교착](HttpClient 커넥션 풀 크기와 자기 서버 호출 교착.md) — 생성 방식별 기본 풀(5·2·무제한), 싱글톤화로 생기는 병목, 동시 호출 수로 크기 정하기, maxThreads 40% 이내 이유, 풀 대기 상한, 공유 쿠키 저장소·시스템 프로퍼티 누락, 같은 풀 다른 타임아웃, 팩토리 값이 설정 키를 이기는 실제 타임아웃, 긴 기본 읽기 타임아웃을 물려받는 외부 호출, 남은 new RestTemplate 찾기, 쿠키 미저장 뒤 상대 서버 세션 증가
- [Spring 정적 리소스 캐시 헤더(cache-period)와 버전 쿼리](Spring 정적 리소스 캐시 헤더(cache-period)와 버전 쿼리.md) — Cache-Control 없는 정적 파일, cache-period와 VersionResourceResolver, 버전 없는 참조 찾기, 측정 데이터(메모리 캐시·1회 측정) 읽는 법
- [반복 일정 전개 조회에서 기간 밖 반복 건너뛰기](반복 일정 전개 조회에서 기간 밖 반복 건너뛰기.md) — 기간과 무관하게 펼치는 구조의 N+1, 종료 방식별 건너뛰기 조건과 근거, 메소드 지역 메모, 응답 바이트 비교·번갈아 측정·Com_select로 쿼리 수 세기
- [Spring @ResponseBody String 응답 한글 깨짐과 produces](Spring @ResponseBody String 응답 한글 깨짐과 produces.md) — StringHttpMessageConverter 기본 ISO-8859-1, 요청만 맞추는 인코딩 필터, 매핑별 produces와 전역 컨버터 비교, 406 조건
- [스레드 덤프 연속으로 응답 지연 지점 찾기](스레드 덤프 연속으로 응답 지연 지점 찾기.md) — 느린 요청 고르기, 1초 간격 jstack 비교, connect·read 대기 구분, 닿지 않는 외부 서버 대기를 측정에서 빼기
- [짧은 유효기간 읽기 캐시와 변경 시 비우기](짧은 유효기간 읽기 캐시와 변경 시 비우기.md) — 호출 1회 Map·작업 1건 Map·서버 TTL 캐시 범위 고르기, 읽기 전용·짧은 만료·변경 지점 evict·끄는 스위치, 판정 메소드 안에서만 쓰기, Caffeine 예제와 테스트 항목, 작업 1건 범위 권한 조회 재사용(null 위임 오버로드·인자 전부 key·containsKey·checked 예외 Loader)
- [싱글턴 빈 필드에 사용자별 상태를 두면 생기는 문제](싱글턴 빈 필드에 사용자별 상태를 두면 생기는 문제.md) — 동시 요청이 필드를 덮어써 남의 데이터가 섞임, OAuth 흐름 객체를 필드에 두면 다른 서버 콜백 실패, 실패 시 이전 사람 객체 재사용, 지역 변수로 바꾸기
- [DB 작업 큐를 스케줄러로 처리할 때 막히는 지점](DB 작업 큐를 스케줄러로 처리할 때 막히는 지점.md) — 한 건 예외로 전체 실패와 수신자·채널별 격리, 재기동 ING 고착, @Scheduled 겹침 없음으로 생기는 지연, 느린 메일이 인앱 알림을 붙잡는 이유(트랜잭션 하나), 조건부 선점·하트비트·메일 묶음 발송
- [JSP에서 서버 값을 JavaScript 문자열에 넣을 때 이스케이프](JSP에서 서버 값을 JavaScript 문자열에 넣을 때 이스케이프.md) — c:out을 JS 문자열에 넣으면 &amp;가 값에 남는 이유, spring:escapeBody javaScriptEscape, 넣는 위치별 이스케이프, 모델에 없는 이름은 빈 값
- [web.xml security-constraint로 http를 https로 리다이렉트하기](web.xml security-constraint로 http를 https로 리다이렉트하기.md) — transport-guarantee CONFIDENTIAL, 목적지 포트는 WAS redirectPort, URL 패턴 범위, 철자 오류의 WAS별 차이, 앞단 TLS 종료 시 반복 리다이렉트
- [OpenAPI 문서 화면(Scalar·Swagger UI) 노출 제어와 명세 JSON 보기](OpenAPI 문서 화면(Scalar·Swagger UI) 노출 제어와 명세 JSON 보기.md) — 화면과 명세 경로의 역할, 설정값으로 따로 막기와 기본값, 재기동, CDN 의존과 Swagger UI 대체, 명세 받기·Postman Import, 브라우저·Notepad++ JSON 보기
- [폐쇄망 빌드용 Maven 로컬 저장소 파일 골라 보내기](폐쇄망 빌드용 Maven 로컬 저장소 파일 골라 보내기.md) — 변경 전·후 빌드 차이로 새 파일만 모으기, 전이 의존성과 첫 빌드 플러그인, _remote.repositories 제외, mvn -o 검증
- [Maven 없이 JUnit만 따로 컴파일해 실행하기](Maven 없이 JUnit만 따로 컴파일해 실행하기.md) — 서버가 읽는 출력 폴더를 건드리지 않는 이유, 별도 폴더 javac와 JUnitCore, 바뀐 파일로 테스트 고르기, 일부러 깨뜨려 확인
- [설정 키가 없을 때 Spring 기동 실패와 사이트별 설정 파일](설정 키가 없을 때 Spring 기동 실패와 사이트별 설정 파일.md) — 기본값 없는 @Value·@Scheduled, 빈 값과 키 없음의 차이, 설정 파일을 덮어쓰는 설치처에서 빠지는 bean·포인트컷, 커밋됨과 실행됨 구분, cron 기본값 `-`로 기본 꺼짐 스케줄러(매 주기 깨어나 건너뛰기와 비교)
- [JNI jar와 네이티브 라이브러리(UnsatisfiedLinkError)](JNI jar와 네이티브 라이브러리(UnsatisfiedLinkError).md) — jar는 다리일 뿐인 구조, OS별 파일 이름과 java.library.path, 오류 메시지로 단계 구분, 개발 PC용 모듈 따로 받기
- [목록 API 경계값 입력으로 나는 500 막기(음수 쪽 번호·빈 검색 XML)](목록 API 경계값 입력으로 나는 500 막기(음수 쪽 번호·빈 검색 XML).md) — "0이면 1"만으로 새는 음수 페이징, 범위 밖 쪽의 음수 남은 행, null 검색 조건 NPE, 실패 때 빈 Document를 돌려주는 파서 도우미, 빈 목록·실패 응답으로 계약 안에서 처리, Infinity 등 잘못 저장된 한 건이 목록 전체를 막는 경우
- [StringBuilder와 StringBuffer 차이](StringBuilder와 StringBuffer 차이.md) — 동기화 유무, StringBuffer가 드물게 필요한 이유(메소드 단위 원자성 한계), 반복문 += 대신 append·초기 용량, String.join·StringJoiner
- [짝 없는 서로게이트(surrogate)와 XML 파싱 실패](짝 없는 서로게이트(surrogate)와 XML 파싱 실패.md) — char 두 칸 쌍, 칸 단위 자르기로 반쪽이 남는 경우, 한 행 때문에 XML 전체 파싱 실패, DB에서 읽은 값엔 드문 이유, 코드 포인트 단위 자르기·XML 허용 문자 거르기
- [OOM이 난 요청과 원인 요청 구분하기와 대량 목록 응답 메모리 줄이기](OOM이 난 요청과 원인 요청 구분하기와 대량 목록 응답 메모리 줄이기.md) — 터진 자리≠원인, 로그 공백 대신 5분 단위 처리 시간 분포, 페이징 없는 전체 조회+문자열→DOM→문자열 복사, 값 직접 쓰기와 바이트 비교, skip/max로 상한+1 읽기, 호출처 확인 후 상한 범위 좁히기
- [날짜 포맷과 Calendar가 기본 로캘을 따를 때 생기는 문제](날짜 포맷과 Calendar가 기본 로캘을 따를 때 생기는 문제.md) — 지역 숫자 글자·불기·연호 달력, Locale.ROOT와 시간대 명시, 회계연도 한 곳에서 계산, 고정 시각 경계 테스트와 틀린 사본 확인
- [XML 같은 태그를 전체 순번으로 읽을 때 한 칸 밀리는 버그](XML 같은 태그를 전체 순번으로 읽을 때 한 칸 밀리는 버그.md) — getElementsByTagName이 상위 항목의 같은 태그까지 세는 이유, 값이 모두 같으면 안 드러남, 하위 요소 안에서 읽기, 서로 다른 값으로 시험
