# XML 같은 태그를 전체 순번으로 읽을 때 한 칸 밀리는 버그

> 분류: Java·Spring · 최근 갱신: 2026-12-23

## 한 줄 요약
`getElementsByTagName`은 문서 전체에서 같은 이름의 태그를 모두 모은다. 상위 항목과 하위 항목이 같은 태그 이름을 쓰면 하위 항목의 순번이 한 칸 밀리므로, 하위 요소를 먼저 고른 뒤 그 안에서 읽는다.

## 내용
- 예를 들어 주문 자체에 `<WAREHOUSE>`가 있고 품목마다 `<WAREHOUSE>`가 또 있으면, 전체 목록의 0번은 주문의 값이다. 품목 `k`의 값을 `item(k)`로 읽으면 첫 품목에는 주문의 값이, 둘째 품목에는 첫 품목의 값이 들어간다.
- 상위에 없는 태그는 밀리지 않는다. 그래서 같은 반복문 안에서도 어떤 값은 맞고 어떤 값만 틀린다.
- 상위와 하위 값이 모두 같으면 결과가 같아 드러나지 않는다. 서로 다른 값을 골랐을 때만 나타나므로 오래 숨어 있을 수 있다.
- `item(k + 1)`로 고치면 당장은 맞지만, 상위에 태그가 빠지거나 하나 더 생기면 다시 밀린다.

## 핵심 코드
### 1) 문제가 되는 코드
```java
// <ORDER><WAREHOUSE>A</WAREHOUSE>
//   <ITEM><WAREHOUSE>B</WAREHOUSE></ITEM><ITEM><WAREHOUSE>C</WAREHOUSE></ITEM></ORDER>
NodeList items = doc.getElementsByTagName("ITEM");
for (int k = 0; k < items.getLength(); k++) {
    // A, B 가 나온다 (기대값 B, C)
    String warehouse = doc.getElementsByTagName("WAREHOUSE").item(k).getTextContent();
}
```

### 2) 하위 요소 안에서 읽기
```java
for (int k = 0; k < items.getLength(); k++) {
    Element item = (Element) items.item(k);
    String warehouse = childText(item, "WAREHOUSE");
}

static String childText(Element parent, String tag) {
    NodeList list = parent.getElementsByTagName(tag);      // parent 아래에서만 찾는다
    return list.getLength() == 0 ? "" : list.item(0).getTextContent();
}
```

### 3) 값을 모두 다르게 한 시험
```java
// 상위 A, 하위 B·C·D 처럼 모두 다른 값을 넣어야 밀림이 드러난다
assertEquals(Arrays.asList("B", "C", "D"), readWarehouses(xml("A", "B", "C", "D")));
```

## 주의할 점
- 한 태그의 밀림을 고칠 때는 같은 반복문에서 순번으로 읽는 다른 태그도 모두 확인한다. 일부만 고치면 나머지가 그대로 남는다.
- 같은 데이터를 저장하는 경로가 여럿이면 경로마다 읽는 방식이 다를 수 있으니 함께 비교한다.
- 이미 잘못 저장된 값은 원래 값이 따로 남아 있지 않으면 DB만으로 되돌릴 수 없다.

## 참고
- Java SE API: `org.w3c.dom.Element#getElementsByTagName`
