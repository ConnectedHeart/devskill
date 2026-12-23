# 더블클릭할 때 주변 글자가 선택되는 문제(user-select)

> 분류: 기타 / 화면 배치 · 최근 갱신: 2026-12-22

## 한 줄 요약
메뉴나 아이콘을 더블클릭할 때 로고와 글자가 파랗게 선택되면, 그 영역에 `user-select: none`을 `-webkit-` 접두어와 함께 주고 입력칸만 `text`로 되살린다.

## 내용
- 브라우저는 더블클릭을 단어 선택으로 처리한다. 버튼처럼 쓰는 글자·이미지에 선택 금지가 없으면 주변까지 선택된다. 특히 Safari에서 눈에 띈다.
- Safari는 접두어가 있는 `-webkit-user-select`를 써야 한다.
- 영역 전체에 `none`을 주면 그 안의 입력칸에도 영향이 갈 수 있다. 검색창 같은 `input`·`textarea`는 `text`로 되돌린다.
- 본문처럼 사용자가 복사할 글에는 걸지 않는다. 메뉴·도구 모음 범위로 선택자를 좁힌다.

## 핵심 코드
```css
/* 메뉴 영역만 선택 금지 */
.top-menu, .side-menu {
  -webkit-user-select: none;   /* Safari */
  user-select: none;
}
/* 그 안의 입력칸은 그대로 */
.top-menu input, .top-menu textarea,
.side-menu input, .side-menu textarea {
  -webkit-user-select: text;
  user-select: text;
}
```

## 주의할 점
- 크롬에서 계산된 스타일은 확인할 수 있지만, Safari의 더블클릭 동작은 실기에서 봐야 한다.

## 참고
- MDN: `user-select`
