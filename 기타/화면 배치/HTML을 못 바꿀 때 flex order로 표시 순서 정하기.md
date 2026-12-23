# HTML을 못 바꿀 때 flex order로 표시 순서 정하기

> 분류: 기타 / 화면 배치 · 최근 갱신: 2026-12-22

## 한 줄 요약
목록 HTML을 외부 스크립트가 만들어 요소 순서를 바꿀 수 없으면, 행을 flex로 만들고 `order`로 화면 순서를 정한다. 제목만 늘고 줄게 하고 나머지는 최대 폭을 둔다.

## 내용
- **float의 문제**: `float: left`와 `right`를 섞은 행은 HTML 순서에 따라 위치가 달라진다. 작성자를 왼쪽 float로 두면 오른쪽이 아니라 제목 앞에 붙는다.
- **order**: flex 자식의 화면 순서를 HTML과 따로 정한다. 외부 스크립트가 `date, name, title`로 넣든 `title, date, name`으로 넣든 결과가 같다.
- **폭 나누기**
  - 제목: `flex: 1 1 auto; min-width: 0`. 남는 폭을 모두 쓰고 모자라면 줄어든다. `min-width: 0`이 없으면 글자 길이 아래로 줄지 않아 줄임표가 나오지 않는다.
  - 부가 정보: `flex: 0 0 auto`와 `max-width`. 줄어들 수 있게(`0 1 auto`) 두면 제목이 길 때 함께 줄어든다.
- **확인 방법**: 서버 없이 브라우저에 CSS와 예시 행만 넣고 폭(좁음·넓음) × HTML 순서 × 제목 길이를 조합해 위치를 잰다.

## 핵심 코드
```css
.item-list li { display: flex; align-items: center; }
.item-list li > span { overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }

.item-list .title  { order: 1; flex: 1 1 auto; min-width: 0; }
.item-list .group  { order: 2; flex: 0 0 auto; margin-left: 10px; max-width: 30%; }
.item-list .author { order: 3; flex: 0 0 auto; margin-left: 10px; max-width: 20%; }
```

## 주의할 점
- `order`는 보이는 순서만 바꾼다. 키보드 이동과 화면 낭독기는 HTML 순서를 따르므로, HTML을 고칠 수 있으면 그쪽이 먼저다.
- 인라인 `style`의 고정 높이·폭은 CSS 파일의 규칙을 이긴다. CSS에 맞는 값이 있는데 적용되지 않으면 인라인 값부터 찾는다.

## 참고
- MDN: `order`, `flex`, `min-width`
