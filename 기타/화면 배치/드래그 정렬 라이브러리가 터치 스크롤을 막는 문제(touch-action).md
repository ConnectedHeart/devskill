# 드래그 정렬 라이브러리가 터치 스크롤을 막는 문제(touch-action)

> 분류: 기타 / 화면 배치 · 최근 갱신: 2026-12-22

## 한 줄 요약
드래그로 순서를 바꾸는 격자 라이브러리(Muuri 등)가 항목 전체에 `touch-action: none`을 걸면, 태블릿에서 그 항목 위를 밀어도 페이지가 스크롤되지 않는다. 항목은 `auto`로 두고 드래그 손잡이에만 `none`을 건다.

## 내용
- **touch-action**: 브라우저가 터치 제스처(스크롤·확대)를 기본 처리할지 정하는 CSS 속성. `none`이면 그 요소 위의 터치를 브라우저가 스크롤로 쓰지 않고 스크립트에 넘긴다. 드래그 라이브러리는 끌기를 받으려고 이 값을 넣는다.
- **손잡이를 못 찾으면 항목 전체가 손잡이**: Muuri(0.9.x)는 `dragHandle` 선택자로 손잡이를 찾고, 못 찾으면 항목 요소 자체를 손잡이로 쓴다(`handle = item.querySelector(dragHandle) || item`). 기본 `dragCssProps`에 `touchAction: 'none'`이 있어 그 손잡이에 인라인으로 걸린다.
- **타이밍 문제**: 빈 틀(내용 없는 항목)을 먼저 그리고 격자를 만든 뒤 내용을 AJAX로 채우면, 격자를 만드는 순간에는 손잡이(제목 줄)가 아직 없다. 그래서 항목 전체가 손잡이가 되고, 항목 전체에 `touch-action: none`이 붙는다 → 화면 대부분에서 터치 스크롤이 안 된다.
- **고치는 방향**: 라이브러리 옵션으로 항목의 `touchAction`을 `auto`로 바꿔 스크롤을 살리고, 손잡이 선택자에만 CSS로 `touch-action: none`을 준다. 터치로 순서를 바꾸는 기능은 손잡이를 잡을 때만 동작한다.
- **손잡이 안의 동영상 컨트롤이 안 눌림**: 영상이 손잡이 안에 있으면 재생·정지 버튼을 누른 입력을 드래그 라이브러리가 먼저 가져간다. Muuri와 jQuery UI sortable은 부모에서 버블 단계로 시작 입력을 받으므로, 컨트롤이 보이는 동안 영상에서 `stopPropagation()`을 부르면 부모까지 가지 않는다. `preventDefault()`는 컨트롤 동작까지 막으니 부르지 않는다. 정지하면 다시 끌 수 있게 조건을 둔다.
- **끄는 항목이 다른 슬라이더 위에서 깨짐**: 끌리는 항목은 2D transform, 슬라이더는 3D transform으로 그려져 겹칠 때 층 순서가 어긋날 수 있다. 끄는 항목의 `z-index`를 올리고, 슬라이더 영역은 `isolation: isolate`로 쌓임 맥락을 나눈다. 끄는 동안 자동 넘김도 멈춘다. (Safari 증상에 대한 추정 대책이며 실기로 확인하지 못했다.)
- 터치 스크롤에 관한 내용은 라이브러리 코드와 화면 코드를 읽고 세운 원인·계획이다. 실제 태블릿에서 고친 뒤 확인한 것은 아니다.

## 핵심 코드
```javascript
// Muuri: 항목 전체에는 기본 터치 스크롤을 허용
var grid = new Muuri('.grid', {
  dragEnabled: true,
  dragHandle: '.item-title',          // 손잡이 선택자
  dragCssProps: { touchAction: 'auto' } // 기본값 'none'을 덮어씀
});
```

```css
/* 손잡이에서만 브라우저 터치 처리를 끄고 드래그를 받음 */
.grid .item .item-title { touch-action: none; cursor: move; }
```

```javascript
// 컨트롤이 보이는 동안 영상 위 누름을 드래그 라이브러리로 올려 보내지 않음
['mousedown', 'pointerdown', 'touchstart'].forEach(function (type) {
  video.addEventListener(type, function (e) {
    if (video.controls) e.stopPropagation();   // preventDefault는 부르지 않는다
  });
});
```

```css
/* 끄는 항목은 위로, 슬라이더 영역은 자체 쌓임 맥락으로 */
.grid .item.muuri-item-dragging  { z-index: 100; will-change: transform; }
.grid .item.muuri-item-releasing { z-index: 99;  will-change: transform; }
.banner { position: relative; z-index: 0; isolation: isolate; }
```

## 주의할 점
- 손잡이가 나중에 그려지는 구조라면, 격자를 내용이 채워진 뒤 만들거나, 손잡이를 빈 틀에 미리 넣어 두는 것도 방법이다.
- `touch-action`은 상속되지 않지만, 부모가 `none`이면 그 안 자식에서 시작한 터치도 부모 규칙의 영향을 받는다. 개발자 도구에서 실제로 인라인 값이 어디에 붙었는지 확인한다.
- 마우스 정렬(jQuery UI sortable 등)은 터치 이벤트를 받지 않아 이 문제와 상관없다.

## 참고
- MDN: `touch-action`
- Muuri 문서: `dragHandle`, `dragCssProps`
