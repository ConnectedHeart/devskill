# 개발용 Tomcat을 스크립트로 띄우고 준비 확인하기

> 분류: Windows·자동화 · 최근 갱신: 2026-12-30

## 한 줄 요약
`catalina.bat run`은 전경 실행이라 자동화 도구나 다른 스크립트에서 부르면 서버가 떠도 명령이 끝나지 않는다. 백그라운드로 띄우고 "실제 페이지가 200을 줄 때까지만" 기다리게 하고, 여러 사람·세션이 같은 서버를 쓰면 기동 잠금과 "최근 사용 중이면 끄지 않기"를 함께 넣는다.

## 내용
### 왜 명령이 안 끝나나
- `catalina.bat run`(또는 `catalina.sh run`)은 JVM을 현재 콘솔에 붙여 띄운다. 서버가 다 떠도 프로세스가 끝나지 않으므로, 이 명령을 기다리는 쪽(CI 단계, 에이전트 도구 호출, 다른 스크립트)은 시간 제한까지 묶인다. 기동은 40초인데 호출은 수백 초가 걸리는 것처럼 보인다.
- 해결: 서버는 별도 프로세스로 창 없이 띄우고, 스크립트는 준비 확인 루프만 돌다 끝낸다.

### 준비 판정은 포트가 아니라 페이지로
- 포트가 열린 시점은 아직 웹앱이 올라오는 중일 수 있다. 로그인 화면 같은 실제 페이지가 200을 줄 때를 "준비 완료"로 본다.
- 실패하면 종료 코드 1과 함께 콘솔 출력 끝 몇십 줄을 보여 주면 원인을 바로 볼 수 있다. 콘솔 출력은 파일로 리다이렉트해 둔다.

### 여럿이 같은 서버를 쓸 때
- **동시 기동**: 두 호출이 거의 같이 기동하면 뒤의 호출이 앞 서버가 뜨는 중에 설정 파일(server.xml, 컨텍스트 xml)을 다시 써서 꼬인다. 기동하는 동안 잠금 파일을 두고, 잠금이 있거나 같은 폴더로 뜬 java가 이미 있으면 설정은 건드리지 않고 준비될 때까지 함께 기다리기만 한다.
- **사용 중 종료 막기**: 접근 로그의 마지막 요청 시각을 보고 최근 N초(예: 120초) 안에 요청이 있으면 끄지 않는다. 그 요청이 자기 것이면 `-Force` 같은 옵션으로만 끈다. 준비 확인용 헬스체크 요청은 사용 기록에서 뺀다. 안 빼면 방금 자기가 보낸 확인 요청 때문에 스스로 종료를 거부당한다.
- **접근 로그 버퍼**: Tomcat AccessLogValve는 기본적으로 버퍼에 모았다가 몇 초(약 10초)마다 파일에 쓴다. "최근 사용" 판정에 쓰려면 `buffered="false"`로 바로 쓰게 한다.
- **종료 확인**: stop 뒤 java 프로세스가 완전히 내려갈 때까지 기다린다. 내려가는 중인 프로세스를 "기동 중"으로 잘못 보는 판정도 조심한다.
- 창 없이 띄운 프로세스에는 스크립트 안에서만 만든 환경 변수가 전달되지 않을 수 있다. 서버가 쓸 값은 실행 파일(setenv 등) 안에서 다시 만들게 한다.

### 기동 시간 줄일 여지
- 기동 시간을 로그로 나눠 본다: jar·클래스 스캔, 루트 컨텍스트, 디스패처 서블릿. 첫 기동은 디스크 캐시가 비어 스캔이 두 배 이상 걸리기도 한다.
- "리소스 캐시가 가득 찼다" 경고가 많으면 컨텍스트의 캐시 크기를 키우고, 스캔할 필요 없는 jar는 `jarsToSkip`으로 뺀다.
- jar 스캔은 효과가 큰 편이다. jar 216개를 모두 훑던 앱에서 TLD·`web-fragment.xml`·`ServletContainerInitializer`가 든 12개만 훑게 하자 기동이 55초에서 39초로 줄었다. 빼는 목록이 틀리면 태그 라이브러리나 웹소켓이 조용히 빠지므로, 로그인 화면·JSP·API·웹소켓 주소의 응답 코드를 전후로 비교하고 전부 훑는 옵션을 남겨 둔다.
- 창 없이 띄운 자바는 Windows 전력 제한 때문에 몇 배 느릴 수 있다. [창 없이 띄운 프로세스가 느려지는 이유](창 없이 띄운 프로세스가 느려지는 이유(EcoQoS 전력 제한).md)를 먼저 확인한다.

## 핵심 코드
```powershell
# 백그라운드 기동 + 로그인 페이지 200까지 대기 (경로·포트·URL은 환경에 맞게)
$tc = 'C:\tomcat'; $url = 'http://localhost:8080/login'
$lock = Join-Path $tc 'start.lock'
if (Test-Path $lock) { Write-Host 'another start in progress; waiting' }
else {
  New-Item $lock -ItemType File | Out-Null
  Start-Process -FilePath "$tc\bin\catalina.bat" -ArgumentList 'run' -WindowStyle Hidden `
    -RedirectStandardOutput "$tc\logs\console.out" -RedirectStandardError "$tc\logs\console.err"
}
$deadline = (Get-Date).AddSeconds(180)
do {
  Start-Sleep 3
  try { $code = (Invoke-WebRequest $url -UseBasicParsing -TimeoutSec 5).StatusCode } catch { $code = 0 }
} until ($code -eq 200 -or (Get-Date) -gt $deadline)
Remove-Item $lock -ErrorAction SilentlyContinue
if ($code -ne 200) { Get-Content "$tc\logs\console.out" -Tail 30; exit 1 }
"login=200"
```
```powershell
# 종료 전: 접근 로그 마지막 요청이 120초 안이면 거부 (헬스체크 URL은 제외)
$last = Get-ChildItem "$tc\logs\localhost_access_log*" | Sort-Object LastWriteTime | Select-Object -Last 1
$recent = Get-Content $last.FullName -Tail 50 | Where-Object { $_ -notmatch 'GET /login ' } | Select-Object -Last 1
# $recent 의 [dd/MMM/yyyy:HH:mm:ss] 를 파싱해 120초 이내면: "in use; use -Force" 출력 후 exit
```
```xml
<!-- server.xml: 접근 로그를 바로 기록 -->
<Valve className="org.apache.catalina.valves.AccessLogValve" directory="logs"
       prefix="localhost_access_log" suffix=".txt" buffered="false"
       pattern="%h %l %u %t &quot;%r&quot; %s %b %D" />
```
```xml
<!-- context.xml: 리소스 캐시 키우기, conf/catalina.properties 의 tomcat.util.scan.StandardJarScanFilter.jarsToSkip 로 스캔 제외 -->
<Resources cachingAllowed="true" cacheMaxSize="100000" />
```

## 주의할 점
- 전경 실행 방식이 필요할 때(콘솔로 로그를 보며 Ctrl+C로 끄기)는 옵션으로 남겨 둔다.
- 잠금 파일은 기동이 실패해도 지워지게 한다. 남은 잠금 때문에 다음 기동이 영원히 기다릴 수 있다.
- 같은 출력 폴더(컴파일 결과)를 여러 서버가 읽는 구조라면, 누가 쓰는 중인지 확인하지 않은 컴파일·재기동은 다른 사람의 서버를 섞인 클래스로 만든다.
- PowerShell 스크립트를 `& script.ps1`로 부르면 실행 정책에 막힐 수 있다. `powershell -NoProfile -ExecutionPolicy Bypass -File script.ps1`로 부른다.

## 참고
- Apache Tomcat 문서: Access Log Valve(`buffered`), Resources(`cacheMaxSize`), Jar Scanner
- [톰캣 폴더 교체 배포 스크립트 설계](../기타/톰캣 폴더 교체 배포 스크립트 설계.md)
