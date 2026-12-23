# 목록 API 경계값 입력으로 나는 500 막기(음수 쪽 번호·빈 검색 XML)

> 분류: Java·Spring · 최근 갱신: 2026-12-22

## 한 줄 요약
쪽 번호 -1·범위 밖, 빈 검색 조건, 깨진 XML 요청이 들어오면 페이징 값이 음수로 SQL에 들어가거나 파서가 만든 빈 문서에서 NPE가 나 500이 된다. 쪽 번호는 1 이상으로 맞추고, 가져올 행이 없으면 조회를 건너뛰고, 파싱 결과의 루트·필수 노드를 확인해 빈 목록이나 실패 응답을 돌려준다.

## 내용
- **음수 페이징**: "0이면 1로" 같은 처리만 있으면 -1은 그대로 통과한다. `offset = size × (page-1)`이 음수가 되고, 남은 행 수를 `total - size × (page-1)`로 계산하는 코드는 범위를 넘는 쪽에서 음수가 되어 SQL 오류가 난다.
- **null 검색 조건**: 검색어가 비면 검색 조건 객체를 null로 넘기는 코드가 있으면, 서비스가 그 객체에서 바로 요소를 꺼내다 NPE가 난다. 같은 서비스를 부르는 다른 경로(일괄 처리 등)도 같은 문제를 갖는다.
- **예외를 던지지 않는 파서 도우미**: XML 문자열을 Document로 바꾸는 공통 함수가 실패 때 예외 대신 루트 없는 빈 Document를 돌려주는 경우가 있다. 호출부는 성공한 줄 알고 `getElementsByTagName(...).item(0)`을 쓰다 NPE가 난다. 호출부에서 루트와 필수 노드를 확인해야 한다.
- **잘못 저장된 한 건이 목록 전체를 막는 경우**: 화면의 숫자 검사가 `isNaN`뿐이면 `Infinity`, `1e+300`, int 범위를 넘는 10자리 수가 통과해 저장된다. 조회 때 `Integer.parseInt`가 그 행에서 예외를 내면 목록 전체가 실패해 아무것도 안 보인다. 세 곳을 함께 막는다: 화면은 정수와 범위 제한, 저장은 서버 검사, 조회는 잘못된 행만 건너뛰고 로그.
- **처리 원칙**: 잘못된 입력은 "빈 목록", "빈 응답", "실패(FALSE)"처럼 계약 안의 응답으로 돌려주고, 정상 요청의 결과는 바꾸지 않는다. 고친 뒤에는 경계값 회귀 판정(쪽 -1, 쪽 99999, 빈 검색어, 깨진 XML, 빈 본문, XML 아닌 본문)으로 확인한다.
- 같은 컨트롤러 파일을 여러 단계에서 고친다면 병렬로 나눠 하지 말고 순서대로 한다(충돌·덮어쓰기 방지).

## 핵심 코드
### 1) 쪽 번호와 남은 행 수
```java
int page = Math.max(1, parseIntOr(req.getParameter("page"), 1));   // -1, 0 → 1
int size = 20;
int offset = size * (page - 1);
int remain = total - offset;                // 범위 밖이면 0 이하
if (remain <= 0) {
    return emptyList();                     // SQL을 부르지 않고 빈 목록
}
List<Item> rows = itemMapper.findPage(offset, Math.min(size, remain));
```

### 2) 파싱 결과 확인
```java
Document doc = XmlUtil.parseOrEmpty(body);                // 실패하면 루트 없는 빈 문서
Element root = doc.getDocumentElement();
if (root == null || root.getFirstChild() == null) {
    return "<RESULT>FALSE</RESULT>";                       // 500 대신 실패 응답
}
NodeList nodes = root.getChildNodes();
if (nodes.getLength() < REQUIRED_NODE_COUNT) {
    return "<RESULT>FALSE</RESULT>";
}
Node company = root.getElementsByTagName("companyId").item(0);
String companyId = (company != null) ? company.getTextContent() : null;   // item(0)은 null일 수 있음
```

### 3) null 검색 조건 허용
```java
public int countItems(Document cond) {
    String keyword = (cond == null) ? null : textOf(cond, "keyword");   // null이면 조건 없이
    return itemMapper.count(keyword);
}
```

### 4) 잘못 저장된 행만 건너뛰기
```java
for (Item item : rows) {
    try {
        int interval = Integer.parseInt(item.getInterval());   // "Infinity", "9999999999" → 예외
        if (interval < 1 || interval > 999) throw new NumberFormatException("range");
        result.addAll(expand(item, interval));
    } catch (NumberFormatException e) {
        log.warn("skip invalid interval. itemId={}", item.getId());   // 한 건만 빠지고 나머지는 보인다
    }
}
```

```javascript
// 화면: isNaN 대신 정수·범위를 직접 검사
function isValidInterval(v) { return /^[1-9]\d{0,2}$/.test(v); }   // 1부터 999
```

## 주의할 점
- 판정 대상이 아닌 비슷한 경로(반려·보류 같은 다른 처리, 다른 목록 경로)에도 같은 패턴이 남아 있을 수 있다. 이번에 고치지 않았으면 남은 위험으로 적어 둔다.
- 공통 파서 도우미 자체를 "실패하면 예외"로 바꾸면 기존 호출부 동작이 크게 바뀐다. 호출부에서 확인하는 쪽이 범위가 좁다.
- 관련: [XML 응답의 빈 요소와 firstChild.nodeValue 오류](../기타/XML 응답의 빈 요소와 firstChild.nodeValue 오류.md), [코드 점검에서 자주 나오는 결함 패턴](코드 점검에서 자주 나오는 결함 패턴.md)

## 참고
- Java SE API: org.w3c.dom.Document, NodeList.item
