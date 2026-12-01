# JVM 힙 상한(-Xms·-Xmx)과 개발 PC 메모리 부족

> 분류: Java·Spring · 최근 갱신: 2026-11-30

## 한 줄 요약
IDE와 로컬 WAS를 함께 띄우는 개발 PC가 뜨거워지고 버벅이면, 힙 상한 없이 뜬 JVM들이 RAM을 나눠 먹다 GC를 계속 도는 경우가 많다. 각 JVM에 `-Xmx`를 정해 합계가 RAM 안에 들어오게 한다.

## 내용
### -Xms와 -Xmx
- `-Xms`: 시작할 때 잡는 힙 크기(s = start). 필수는 아니다.
- `-Xmx`: 힙이 커질 수 있는 최대치(x = max). `2048m`과 `2g`는 같다.
- `-Xmx`를 주지 않으면 JVM은 기본값으로 **물리 RAM의 1/4**까지 힙을 늘릴 수 있다. 16GB PC에서 JVM 하나가 약 4GB, 톰캣 두 개면 약 8GB까지 갈 수 있다.
- JVM은 상한까지 여유가 있으면 쓴 메모리를 OS에 잘 돌려주지 않는다. 그래서 오래 켜 둘수록 점유가 커진다.
- 상한을 너무 낮게 잡으면 `OutOfMemoryError: Java heap space`로 멈춘다. 그때 조금씩 올린다.

### 증상으로 알아보기
- 요청이 없는데도 서버가 응답하지 않거나(타임아웃) 500을 내고, CPU와 팬이 올라간다 → 힙이 차서 GC를 연달아 도는 상태일 가능성이 크다.
- Windows 이벤트 로그의 "가상 메모리 부족" 경고, 작업 폴더에 남은 `hs_err_pid*.log`(JVM 비정상 종료 기록)도 같은 신호다.
- Windows는 프로세스별 CPU 사용 기록을 남기지 않는다. 다시 켜기 전에 작업 관리자 "세부 정보" 탭을 CPU·메모리 순으로 정렬해 확인해야 원인을 잡을 수 있다.

### 어느 JVM의 옵션인지 구분하기
- IDE(IntelliJ 등) 자체의 힙은 IDE 설정 폴더의 `*.vmoptions` 파일(메뉴: 도움말 > 사용자 지정 VM 옵션 편집)에서 정한다. 로컬 WAS의 힙과 별개다.
- IDE에서 띄운 톰캣의 힙은 실행 구성(Run Configuration)의 VM options, 톰캣 `bin/setenv`, `JAVA_OPTS`/`CATALINA_OPTS` 환경 변수 중 하나에서 온다. 셋 다 비어 있으면 기본값(RAM 1/4)이다.
- 실제로 적용됐는지는 실행 중인 프로세스의 명령줄에 `-Xmx`가 들어 있는지로 확인한다. IDE는 옵션 파일을 내부에서 읽어 명령줄에 안 보일 수 있다. 정확한 값은 `jcmd <pid> VM.flags`로 본다(JDK에 포함, JRE만 있으면 없음).

### Maven 테스트 JVM이 코어 수만큼 뜨는 경우
- surefire의 `forkCount`에 `1C`처럼 C를 붙이면 "CPU 코어 수 × 값"만큼 테스트 JVM을 동시에 띄운다. 16코어 PC면 16개다.
- IDE·로컬 WAS·브라우저가 떠 있는 PC에서 `mvn package`를 돌리면 테스트 JVM들이 `There is insufficient memory for the Java Runtime Environment`로 죽고, 저장소 루트에 `hs_err_pid*.log`·`replay_pid*.log`가 남으며 빌드가 실패한다.
- 빌드 도구(배포 툴 등)가 `mvn clean package`를 그대로 부르면 같은 문제를 겪는다. 테스트를 돌릴 필요가 없으면 `-Dmaven.test.skip=true`, 돌려야 하면 `-DforkCount=2`처럼 동시 수를 줄인다(명령줄 값이 pom 설정보다 우선하는 것은 pom에서 `${forkCount}` 같은 프로퍼티로 받았을 때다. 값이 직접 적혀 있으면 pom을 고친다).
- `-DskipTests`는 테스트 컴파일은 하고 실행만 건너뛴다. 메모리 문제는 피하지만, 테스트 컴파일 자체가 무거우면 `-Dmaven.test.skip=true`가 낫다.

```bash
mvn clean package -Dmaven.test.skip=true   # 테스트 컴파일·실행 모두 건너뜀
mvn clean package -DforkCount=2            # 테스트는 돌리되 동시 JVM 2개
```

### 합계로 계산하기
- 최악의 경우 = IDE 상한 + WAS 상한 × 대수 + DB 서버 + 브라우저·메신저. 이것이 RAM보다 크면 오래 켜 둘 때 페이징과 GC가 겹친다.
- 16GB 기준 예: IDE 4GB, 주 WAS 2GB, 보조 WAS 1GB 정도면 대부분의 로컬 개발에 충분하다. 안 쓰는 WAS는 꺼 둔다.

### 운영 서버·컨테이너: 실제 힙 사용량으로 -Xmx 정하기
- 여러 JVM(여러 톰캣·앱 서버)이 한 호스트/VM에 올라가 메모리·swap이 꽉 찬 경우, `-Xmx`를 줄이기 전에 **각 JVM이 실제로 쓰는 힙**을 보고 정한다. 당장 쓰는 양이 적어도 상한이 과도하면 OS가 메모리를 못 거둬 들여 전체가 눌린다.
- 방법: `jcmd <pid> GC.run`으로 Full GC를 한 번 일으킨 뒤, `jstat -gc <pid>`의 **Old 사용량(`OU`, KB)**을 본다. Full GC 직후의 Old는 "살아 있는 객체"에 가깝다.
- Java 8 기본 GC에서 Old 영역은 대략 힙의 2/3다. 그래서 `-Xmx`를 512MB로 잡으면 Old 영역은 약 341MB. **Full GC 후 Old가 그 값을 넘으면 그 상한으로는 못 버틴다**(기동 직후 Full GC가 잦아져 느려지거나 `OutOfMemoryError`). 대략: Old가 상한 Old의 2/3 이하면 여유, 2/3~넘기면 주의, 넘으면 불가.
- Full GC는 짧게(수백 ms~수 초) 멈추므로 사용자가 적은 때 한다. RSS(실제 메모리)는 Full GC로 거의 안 줄고, 값을 바꾸고 **재기동해야** 실제로 줄어든다.
- `-Xms`가 `-Xmx`와 같게 박혀 있으면(`-Xms1536m -Xmx1536m`) `-Xmx`만 낮추면 `-Xms`가 더 커서 기동이 안 된다. `-Xms`도 함께 낮춘다.
- 설정 파일에 `-Xmx`가 여러 번 나오면 마지막 값이 적용된다. `setenv`/`run.sh`/`catalina.sh`/`wrapper.conf` 중 실제로 적용되는 곳을 확인한다(자동 기동이 다른 스크립트를 쓰면 다른 값이 적용될 수 있다).

### 함께 알아 둘 것
- **Windows 빠른 시작**이 켜져 있으면 "시스템 종료"는 최대 절전처럼 동작해 커널·드라이버가 초기화되지 않는다. 커널 가동 시간이 며칠씩 이어진다. 완전히 초기화하려면 "다시 시작"을 쓴다.
- Chrome·Electron 기반 앱(데스크톱 메신저, AI 앱 등)은 화면(renderer)·GPU·utility·crashpad를 각각 프로세스로 띄운다. 작업 관리자에 프로세스가 10개 넘게 보여도 앱이 그만큼 켜진 것이 아니다. 메모리는 프로세스 합계로 본다.
- 일부 스토어 앱은 레지스트리 Run 목록이 아니라 앱 패키지의 "시작 작업"으로 자동 실행된다. 설정 > 앱 > 시작 프로그램에서 끄면 둘 다 처리된다.

## 핵심 코드
### 1) WAS 실행 구성의 VM options (IDE 실행 구성 또는 setenv)
```bash
# 주 WAS
-Xms512m -Xmx2048m -Dfile.encoding=UTF-8
# 보조 WAS
-Xms512m -Xmx1024m
```

### 2) 톰캣 setenv로 지정하는 경우 (bin 폴더에 새로 만듦)
```bat
rem bin\setenv.bat
set "CATALINA_OPTS=%CATALINA_OPTS% -Xms512m -Xmx2048m"
```

### 3) IDE 자체 힙 (예: idea64.exe.vmoptions)
```text
-Xms1024m
-Xmx4096m
```

### 4) 적용 확인 (PowerShell)
```powershell
# java 프로세스 명령줄에서 -Xmx 확인
Get-CimInstance Win32_Process -Filter "Name='java.exe'" |
  Select-Object ProcessId, @{n='Xmx';e={([regex]'-Xmx\S+').Match($_.CommandLine).Value}}

# 커널 가동 시간 (빠른 시작 때문에 종료해도 안 줄어드는지)
(Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime
```

```bash
# JDK가 있으면 실제 적용된 힙 상한
jcmd <pid> VM.flags | findstr MaxHeapSize
```

### 5) 운영 서버: Full GC 후 Old 사용량으로 -Xmx 판단 (컨테이너 안에서)
```bash
jps -l                       # 컨테이너 안에서 pid 다시 찾기
jcmd <pid> GC.run            # Full GC 유도(짧게 멈춤) — 사용자 적을 때
jstat -gc <pid>              # OU(Old 사용량, KB)를 본다. OU/1024 가 MB
# -Xmx 512m이면 Old 영역 약 341MB. OU가 그보다 크면 512m 불가 → 1024m 등으로
jstat -gcutil <pid> 5000     # FGC가 계속 늘면 힙 부족(5초 간격)
```

## 주의할 점
- IDE가 열려 있는 동안 `*.vmoptions`를 바깥에서 고치면 IDE가 덮어쓸 수 있다. IDE 메뉴에서 바꾸고 재시작한다.
- 힙 상한은 힙만 제한한다. 메타스페이스·스레드 스택·다이렉트 버퍼 때문에 실제 프로세스 메모리는 `-Xmx`보다 수백 MB 더 크다.

## 참고
- Oracle Java 문서: java 명령 옵션(-Xms, -Xmx), jcmd
- Apache Tomcat 문서: RUNNING.txt (setenv, CATALINA_OPTS)
