# JNI jar와 네이티브 라이브러리(UnsatisfiedLinkError)

> 분류: Java·Spring · 최근 갱신: 2026-12-02

## 한 줄 요약
DRM·암호화 모듈처럼 JNI를 쓰는 라이브러리의 jar에는 자바 "다리" 클래스만 있고 실제 기능은 OS별 네이티브 파일(.dll·.so)에 있다. jar만 넣으면 호출 순간 `UnsatisfiedLinkError: no xxx in java.library.path`가 난다.

## 내용
- jar 안의 클래스는 `System.loadLibrary("xxx")`로 네이티브 라이브러리를 찾아 불러오고, `native` 메소드 호출을 그쪽으로 넘긴다.
- 이름 규칙: `loadLibrary("xxx")`는 Windows에서 `xxx.dll`, Linux에서 `libxxx.so`, macOS에서 `libxxx.dylib`를 찾는다.
- 찾는 위치는 `java.library.path`(Windows는 기본으로 PATH 포함, Linux는 `LD_LIBRARY_PATH` 등)다.
- jar(자바 바이트코드)는 OS와 무관하지만 네이티브 파일은 OS·CPU 비트·때로는 JDK 버전에 묶인다. 운영 Linux 서버의 `.so`를 Windows 개발 PC로 가져와도 쓸 수 없다. 개발 PC용(예: Windows 64비트) 파일을 공급사에 따로 요청해야 한다.
- 저장소에 jar만 커밋되어 있고 네이티브 파일과 경로 설정이 없다면, 운영 서버에는 공급사 설치 프로그램으로 네이티브 모듈이 따로 깔려 있는 구조일 가능성이 크다.
- 오류 메시지로 단계 구분:
  - `ClassNotFoundException`·`NoClassDefFoundError`(자바 클래스): jar가 클래스패스에 없음
  - `UnsatisfiedLinkError: no xxx in java.library.path`: jar는 읽혔고 네이티브 파일을 못 찾음
  - `UnsatisfiedLinkError: ... Can't load IA 32-bit .dll on a AMD 64-bit platform` 등: 파일은 찾았지만 비트·OS가 안 맞음
  - `UnsatisfiedLinkError: ... native method xxx`: 파일은 불렀지만 버전이 달라 함수가 없음

## 핵심 코드
```powershell
# jar 안에 네이티브 파일이 들어 있는지 확인 (.dll/.so가 없으면 따로 설치하는 구조)
jar tf vendor-jni.jar | Select-String '\.(dll|so|dylib)$'
```
```bash
# 실행 시 네이티브 파일 위치 지정
java -Djava.library.path=/opt/vendor/lib -cp app.jar:vendor-jni.jar com.example.Main
```
```java
// 어느 경로를 찾는지, 어떤 파일 이름을 기대하는지 확인
System.out.println(System.getProperty("java.library.path"));
System.out.println(System.mapLibraryName("vendor_jni"));   // Windows: vendor_jni.dll, Linux: libvendor_jni.so
try {
    System.loadLibrary("vendor_jni");
} catch (UnsatisfiedLinkError e) {
    // 기능을 끄고 안내하는 편이 서버 전체 오류보다 낫다
    log.warn("native library not available: {}", e.getMessage());
}
```

## 주의할 점
- 톰캣 같은 WAS는 `-Djava.library.path`를 기동 옵션(setenv 등)에 넣어야 하고, 한 JVM에서 같은 네이티브 라이브러리는 한 클래스로더만 불러올 수 있다(웹앱 재배포 시 "already loaded in another classloader").
- 개발 PC에서 시험하려면 그 PC 아키텍처용 파일과 함께 라이브러리가 요구하는 키·설정 파일도 맞춰야 한다.
- 네이티브 파일 이름은 공급사 문서로 확인한다. `mapLibraryName` 결과는 규칙일 뿐 실제 파일명이 다를 수 있다.

## 참고
- Java 문서: `System.loadLibrary`, `System.mapLibraryName`, JNI Specification
