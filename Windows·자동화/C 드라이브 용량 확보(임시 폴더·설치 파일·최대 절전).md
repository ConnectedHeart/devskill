# C 드라이브 용량 확보(임시 폴더·설치 파일·최대 절전)

> 분류: Windows·자동화 · 최근 갱신: 2026-12-08

## 한 줄 요약
개발 PC의 C 드라이브가 차면 폴더별 크기를 먼저 재고, 지워도 되는 것(오래된 도구 임시 폴더, 끝난 사본·번들, 설치 파일·중복 다운로드)과 시스템 기능으로 줄일 것(WinSxS 정리, 최대 절전 파일)을 나눠 처리한다.

## 내용
### 어디가 큰가
- 한 사례(199GB 중 16.5GB 남음)의 큰 항목: AI 코딩 도구의 세션 임시 폴더 15.7GB, `C:\Windows` 31.6GB(그중 WinSxS 19GB), 프로젝트 사본·백업 28GB, 바탕화면 16GB, 다운로드 9.9GB, `hiberfil.sys` 6.8GB, 브라우저·IDE 캐시 수 GB.
- 정리 후 53GB까지 늘었다(약 37GB 확보).

### 항목별 처리
- **도구 임시 폴더**(`%LOCALAPPDATA%\Temp\<도구>`): 세션마다 폴더가 생기고 끝나도 남는다. 지금 쓰는 세션 폴더가 섞여 있으므로 통째로 지우지 말고 "마지막 수정이 며칠 지난 하위 폴더"만 지운다.
- **프로젝트 사본·옛 백업·반출 번들**: 원본 저장소에서 다시 만들 수 있는지 확인하고 지운다. 지우기 전에 그 사본에만 있는 미커밋 수정이나 옛 이력이 없는지, 그 폴더를 원격(remote)으로 쓰는 저장소 설정이 없는지 본다.
- **git 작업 트리 폴더**는 폴더를 직접 지우지 말고 `git worktree remove`로 정리한다(직접 지우면 메타데이터가 남는다).
- **다운로드**: 이미 설치한 프로그램 설치 파일, `(1)`이 붙은 중복, 새 판이 나와 필요 없어진 번들부터.
- **WinSxS**: 직접 지우지 않는다. 디스크 정리의 "Windows 업데이트 정리" 또는 DISM 구성 요소 정리를 쓴다.
- **최대 절전 파일**: 최대 절전을 쓰지 않으면 `powercfg /h off`로 없앤다(관리자 권한). 빠른 시작도 함께 꺼진다.
- **캐시**: 브라우저·IDE 캐시는 각 앱 메뉴에서 지운다.
- SSD는 성능·수명 때문에 20~30GB 정도 비워 두는 편이 좋다. 다른 드라이브에 여유가 있으면 큰 보관물은 옮긴다.

## 핵심 코드
```powershell
# 폴더별 크기(GB) 상위 20개 — 시작 경로를 바꿔 가며 내려간다
Get-ChildItem C:\ -Directory -Force -ErrorAction SilentlyContinue | ForEach-Object {
  $s = (Get-ChildItem $_.FullName -Recurse -File -Force -ErrorAction SilentlyContinue | Measure-Object Length -Sum).Sum
  [pscustomobject]@{ GB = [math]::Round($s/1GB, 1); Path = $_.FullName }
} | Sort-Object GB -Descending | Select-Object -First 20
```
```powershell
# 도구 임시 폴더에서 3일 넘게 안 바뀐 하위 폴더만 지우기 (먼저 -WhatIf로 목록 확인)
$root = Join-Path $env:LOCALAPPDATA 'Temp\<도구 폴더>'
Get-ChildItem $root -Directory | Where-Object { $_.LastWriteTime -lt (Get-Date).AddDays(-3) } |
  Remove-Item -Recurse -Force -WhatIf
```
```powershell
# 다운로드 폴더 큰 파일 목록
Get-ChildItem "$env:USERPROFILE\Downloads" -Recurse -File | Sort-Object Length -Descending |
  Select-Object -First 30 @{n='GB';e={[math]::Round($_.Length/1GB,2)}}, LastWriteTime, Name
```
```powershell
# (관리자) 업데이트 구성 요소 정리, 최대 절전 끄기
Dism.exe /Online /Cleanup-Image /StartComponentCleanup
powercfg /h off
```

## 주의할 점
- `Remove-Item`은 휴지통을 거치지 않는다. 먼저 `-WhatIf`로 대상을 보고, 되돌릴 수 없다는 점을 확인한 뒤 실행한다.
- 폴더의 마지막 수정 시각은 하위 파일 변경을 다 반영하지 않을 수 있다. 실행 중인 프로세스가 쓰는 폴더는 따로 빼 둔다.
- 사본을 지우면 그 사본에만 있던 미커밋 수정도 함께 사라진다. `git status`로 먼저 본다.

## 참고
- Microsoft 문서: Clean up the WinSxS folder, powercfg 명령줄 옵션
