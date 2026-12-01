# Maven 없이 JUnit만 따로 컴파일해 실행하기

> 분류: Java·Spring · 최근 갱신: 2026-12-01

## 한 줄 요약
개발 서버가 빌드 출력 폴더를 읽고 있을 때 `mvn test`를 돌리면 그 폴더가 다시 쓰이고 테스트 JVM도 여러 개 뜬다. 테스트를 별도 폴더에 컴파일해 JUnit만 실행하면 서버를 건드리지 않고 수백 건을 10~20초에 돌릴 수 있다.

## 내용
- 클래스패스는 `테스트 출력 폴더 : 이미 컴파일된 제품 클래스(읽기만) : 의존 jar` 순서다. 의존 jar 목록은 마지막 surefire 실행 기록이나 `dependency:build-classpath` 결과를 파일로 남겨 재사용하고, `pom.xml`이 바뀌면 다시 만든다.
- 고친 제품 파일이 아직 컴파일되지 않았으면 그 파일도 별도 폴더에 컴파일해 클래스패스 맨 앞에 둔다.
- 바뀐 파일에서 테스트를 고르는 규칙은 이름 규칙(`Foo` → `FooTest`, `FooXxxTest`)만으로는 빠지는 것이 많다. 공통 유틸처럼 이름이 안 맞는 것은 대응표를 둔다. 맞는 테스트가 없으면 "통과"가 아니라 "건너뜀"으로 보고한다.
- 테스트가 실제로 잡는지는 제품 코드를 일부러 깨뜨려 실패하는지로 확인한다. 과거 버그의 수정 전 코드로 되돌려 실패하는지 보면 더 확실하다.
- 화면만 고치는 결함은 단위 테스트로 잡지 못한다. 결함 이력에서 층별 비율을 세어 기대 효과를 먼저 본다.

## 핵심 코드
```bash
# 1) 의존 클래스패스를 한 번만 만들어 둔다 (pom.xml이 바뀌면 다시)
mvn -q dependency:build-classpath -Dmdep.outputFile=/tmp/cp.txt
```

```bash
# 2) 별도 폴더에 컴파일 (-g: 지역 변수·매개변수 이름 유지)
OUT=/tmp/unit-out; mkdir -p $OUT
CP="target/classes:$(cat /tmp/cp.txt)"
javac -g -encoding UTF-8 -d $OUT -cp "$CP" src/test/java/com/example/OrderServiceTest.java

# 3) JUnit 4 실행, 힙을 작게
java -Xmx256m -cp "$OUT:$CP" org.junit.runner.JUnitCore com.example.OrderServiceTest
```

```bash
# 4) 바뀐 제품 파일에 맞는 테스트 찾기
git diff --name-only HEAD -- 'src/main/java/*.java' | while read f; do
  n=$(basename "$f" .java)
  find src/test/java -name "${n}*Test.java" | grep . || echo "테스트 없음: $f"
done
```

## 주의할 점
- Windows에서는 클래스패스 구분자가 `;`다. 길면 `@argfile`로 넘긴다.
- 테스트 리소스(`src/test/resources`)가 필요하면 그 폴더도 클래스패스에 넣는다.
- 같은 판정을 수만 번 도는 테스트는 해당 클래스의 로그를 끈다.
- 이 방식은 전체 빌드를 대신하지 않는다. 배포 전에는 정식 빌드로 한 번 더 확인한다.

## 참고
- JUnit 4 `JUnitCore`, Maven Dependency Plugin `build-classpath`
- 관련 노트: [JVM 힙 상한(-Xms·-Xmx)과 개발 PC 메모리 부족](JVM 힙 상한(-Xms·-Xmx)과 개발 PC 메모리 부족.md)
