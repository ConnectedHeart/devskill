# 창 없이 띄운 프로세스가 느려지는 이유(EcoQoS 전력 제한)

> 분류: Windows·자동화 · 최근 갱신: 2026-12-30

## 한 줄 요약
Windows 11은 창이 없는 프로세스를 급하지 않은 작업으로 보고 낮은 클럭과 효율 코어로 돌릴 수 있다. 창 없이 띄운 서버나 빌드가 3~4배 느리면 전력 제한(Power Throttling, EcoQoS)을 의심하고, 그 프로세스만 제한에서 뺀다.

## 내용
### 왜 느려지나
- Windows는 프로세스마다 서비스 품질(QoS) 등급을 매긴다. 지금 쓰는 창의 프로그램은 높고, 창이 안 보이거나 없으면 낮게 분류될 수 있다.
- 등급이 낮으면 CPU 클럭을 낮추고, 성능 코어와 효율 코어가 섞인 CPU에서는 주로 효율 코어에 배정한다. 둘이 겹치면 같은 계산이 몇 배 느려진다.
- 우선순위(보통, 보통 미만)와는 별개다. 우선순위가 "보통"이어도 제한이 걸릴 수 있다. CPU 사용률만 보면 바빠 보여서 원인을 놓치기 쉽다.

### 측정 예
창 없이 띄운 자바에서 같은 계산이 4.8~7.9초 걸리던 것이 제한을 풀자 1.4~2.3초로 줄었고, 개발용 웹 서버 기동은 113초에서 67초로 줄었다(노트북 한 대의 결과).

### 확인 방법
- 작업 관리자 → 세부 정보 → 열 선택에서 "전원 제한"을 켜고 해당 프로세스를 본다.
- 같은 계산을 보이는 콘솔과 창 없는 상태에서 각각 돌려 시간을 비교한다.

### 푸는 방법
| 방법 | 범위 | 특징 |
|---|---|---|
| `powercfg /powerthrottling disable /path` | 그 실행 파일 | 관리자 권한, 계속 유지됨 |
| `SetProcessInformation` 호출 | 그 프로세스 하나 | 띄운 직후 스크립트에서 호출, 흔적 없음 |
| 전원 모드를 "최고 성능"으로 | PC 전체 | 전력 소모가 늘어남 |

## 핵심 코드
```powershell
# 방법 1: 실행 파일 단위로 제외(관리자 PowerShell). 되돌릴 때는 disable 대신 reset
powercfg /powerthrottling disable /path "C:\<경로>\bin\java.exe"
```
```powershell
# 방법 2: 이미 떠 있는 프로세스 하나만 제한 해제 ($targetPid 를 바꾼다)
Add-Type @'
using System;
using System.Runtime.InteropServices;
public static class PowerQos {
  [StructLayout(LayoutKind.Sequential)]
  struct State { public uint Version; public uint ControlMask; public uint StateMask; }
  [DllImport("kernel32.dll", SetLastError = true)]
  static extern bool SetProcessInformation(IntPtr h, int cls, ref State s, int size);
  public static bool Disable(IntPtr h) {
    // Version 1, ControlMask 1 = 실행 속도 제어, StateMask 0 = 제한 끔
    var s = new State { Version = 1, ControlMask = 1, StateMask = 0 };
    return SetProcessInformation(h, 4, ref s, Marshal.SizeOf(s)); // 4 = ProcessPowerThrottling
  }
}
'@
[PowerQos]::Disable((Get-Process -Id $targetPid).Handle)
```

## 주의할 점
- 위 예제는 일반 형태로 새로 쓴 것이라 그대로 실행해 보지는 않았다. 반환값이 `True`인지 확인하고 전후 시간을 재 본다.
- 배치 파일로 띄우면 `cmd.exe`가 아니라 실제로 일하는 자식 프로세스(예: `java.exe`)에 적용해야 한다.
- 창 없이 띄운 서버에서 잰 응답 시간은 실제보다 느릴 수 있다. 개선 전후를 비교할 때는 같은 방식으로 띄운다.
- Windows의 전력 관리 동작이므로 리눅스 서버가 느린 이유로 볼 수는 없다.

## 참고
- Microsoft Learn: SetProcessInformation, PROCESS_POWER_THROTTLING_STATE, Quality of Service
- [개발용 Tomcat을 스크립트로 띄우고 준비 확인하기](개발용 Tomcat을 스크립트로 띄우고 준비 확인하기.md)
