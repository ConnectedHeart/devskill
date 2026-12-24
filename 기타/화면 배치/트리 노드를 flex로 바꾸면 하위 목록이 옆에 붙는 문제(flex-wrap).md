# 트리 노드를 flex로 바꾸면 하위 목록이 옆에 붙는 문제(flex-wrap)

> 분류: 기타 / 화면 배치 · 최근 갱신: 2026-12-23

## 한 줄 요약
아이콘과 이름을 세로 가운데로 맞추려고 트리 노드에 `display:flex`를 주면, 같은 노드 안에 있는 하위 목록 영역도 flex 항목이 되어 아래가 아니라 이름 옆에 놓인다.

## 내용
- 트리 스크립트 중에는 하위 노드를 담는 `div`를 노드 `div`의 마지막 자식으로 넣는 것이 많다. 블록 배치에서는 이 `div`가 저절로 다음 줄로 내려간다.
- 노드를 `display:flex`로 바꾸면 직속 자식이 모두 한 줄에 놓인다. 기본값이 `flex-wrap: nowrap`이라 하위 목록도 이름 오른쪽에 붙는다.
- 펼치기 전에는 하위 영역이 비어 있어 정상으로 보이고, 하위 항목이 있는 노드를 펼쳤을 때만 드러난다.
- 줄바꿈을 허용하고 하위 영역이 한 줄 전체를 차지하게 하면, 아이콘과 이름의 정렬은 유지되고 하위 목록만 다음 줄로 내려간다.

## 핵심 코드
### 1) 구조
```html
<div class="node">
  <img src="folder.png" alt=""><span class="name">상위</span>
  <div class="children"><!-- 펼칠 때 하위 .node가 들어온다 --></div>
</div>
```

### 2) 마크업을 못 바꿀 때: 하위 영역만 다음 줄로
```css
.node { display: flex; align-items: center; flex-wrap: wrap; }
.node > .children { flex-basis: 100%; width: 100%; }   /* 한 줄을 모두 차지 */
```

### 3) 마크업을 바꿀 수 있을 때: 줄만 flex로
```css
/* <div class="node"><div class="row">아이콘·이름</div><div class="children">…</div></div> */
.node .row { display: flex; align-items: center; }
```

## 주의할 점
- `flex-wrap: wrap`을 주면 이름이 길 때 아이콘과 이름 사이에서도 줄이 바뀔 수 있다. 이름 칸의 폭을 정하고 말줄임을 함께 쓴다.
- 공통 트리 스크립트를 쓰는 화면에서 한 화면만 깨지면, 스크립트보다 그 화면에만 있는 CSS를 먼저 본다.

## 참고
- MDN: flex-wrap, flex-basis
