# cmd 창에 UTF-8 파일을 찍을 때 한글 깨짐(type 대신 node)

> 분류: Windows·자동화 · 최근 갱신: 2026-12-14

## 한 줄 요약
배치 파일에서 `chcp 65001` 뒤 `type 파일`로 UTF-8 내용을 새 콘솔 창에 찍으면 한글이 깨질 수 있다. 파일을 UTF-8로 읽어 유니코드로 쓰는 프로그램(node 등)으로 출력하면 코드페이지와 상관없이 제대로 나온다.

## 내용
- **상황**: 한 프로그램이 `Start-Process`로 새 콘솔 창을 띄우고, 그 창의 배치 파일이 요청 파일(UTF-8) 내용을 보여 준 뒤 다른 도구를 실행한다. 파일 자체는 정상 UTF-8인데 창에 보이는 한글이 깨진다.
- **추정 원인**
  - `type`은 파일을 바이트 그대로 콘솔에 넘긴다. 콘솔이 UTF-8로 바뀌어 있어도 한글 한 글자(3바이트)가 쓰기 단위 경계에서 잘리면 그 글자가 깨질 수 있다.
  - 새로 뜬 콘솔이 시스템 기본 코드페이지(한국어 Windows는 949)를 따라가면 `chcp` 전후 출력이 섞여 깨진다.
- **해법**: 출력만 node로 바꾼다. node는 파일을 UTF-8 문자열로 읽고 콘솔에 유니코드 API로 쓰므로 코드페이지 영향을 받지 않는다. node가 없거나 실패하면 예전처럼 `type`으로 되돌아가게 하면 안전하다.
- 도구에 파일을 입력으로 넘기는 부분(`도구 < 파일`)은 화면 출력과 별개라 그대로 둔다.
- **확인**: 같은 방식(새 콘솔 창)으로 시험 창을 띄워 바꾼 방식과 예전 방식을 위아래로 찍어 비교한다. 출력을 파이프로 받아 보는 것만으로는 창에 보이는 모양을 확인할 수 없다.

## 핵심 코드
### 1) 배치 파일: type 대신 node, 실패하면 type
```bat
@echo off
chcp 65001 >nul
set "INPUT=%~1"
rem 파일을 UTF-8로 읽어 그대로 출력 (node가 없으면 type로 대체)
node -e "process.stdout.write(require('fs').readFileSync(process.argv[1],'utf8'))" "%INPUT%" 2>nul || type "%INPUT%"
echo.
rem 실제 도구 실행은 그대로 (입력 리다이렉트)
mytool exec - < "%INPUT%"
```

### 2) 비교용 시험 창 띄우기 (PowerShell)
```powershell
$f = "$env:TEMP\ko-test.txt"
[IO.File]::WriteAllText($f, "한글 출력 시험: 가나다라 마바사`r`n", (New-Object Text.UTF8Encoding $false))
$cmd = "chcp 65001>nul & echo NEW (node) & node -e ""process.stdout.write(require('fs').readFileSync(process.argv[1],'utf8'))"" ""$f"" & echo OLD (type) & type ""$f"" & pause"
Start-Process cmd.exe -ArgumentList '/c', $cmd
```

## 주의할 점
- 이 실행기를 여러 도구가 함께 쓰면 출력 방식 변경이 모두에 적용된다. 고치기 전에 사용처를 확인한다.
- PowerShell 5.1에서 출력할 때는 `[Console]::OutputEncoding = [Text.Encoding]::UTF8`을 먼저 설정해야 한다. 관련 내용: [PowerShell과 Git Bash 사용 시 주의점](PowerShell과 Git Bash 사용 시 주의점.md).

## 참고
- Microsoft Docs: chcp, type 명령
- Node.js Docs: fs.readFileSync
