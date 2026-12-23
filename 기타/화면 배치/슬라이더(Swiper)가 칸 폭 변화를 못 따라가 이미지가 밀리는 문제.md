# 슬라이더(Swiper)가 칸 폭 변화를 못 따라가 이미지가 밀리는 문제

> 분류: 기타 / 화면 배치 · 최근 갱신: 2026-12-22

## 한 줄 요약
Swiper 4.x는 만들 때와 창 크기가 바뀔 때만 칸 폭을 잰다. 그 뒤에 클래스나 배치로 칸 폭이 달라지면 옛 폭이 남아 칸이 비거나 이미지가 밀리므로, `observer`·`observeParents` 옵션을 켜고 폭을 바꾼 직후 `update()`를 부른다.

## 내용
- **증상**: 슬라이드가 칸의 일부만 채우거나 옆으로 밀려 보인다. 창 크기를 한 번 바꾸면 정상으로 돌아오는 것이 특징이다.
- **원인**: 슬라이더를 AJAX 응답 직후 만들면 그때의 폭으로 슬라이드 폭과 위치를 계산한다. 이후 칸이 하나만 남아 전체 폭 클래스가 붙거나, 브라우저가 배치를 늦게 확정하면 실제 폭과 어긋난다. Swiper 4.5.1에는 칸 크기 자체를 감지하는 기능(ResizeObserver)이 없다.
- **고치는 방법**
  1. `observer: true, observeParents: true`: 슬라이더와 부모 요소의 속성 변화를 지켜보다 크기를 다시 잰다. 숨겼다 다시 보이는 경우도 처리된다.
  2. 폭을 바꾸는 코드 바로 뒤에서 `update()`를 부른다.
  3. 속성 변화 없이 배치만 늦게 확정되는 경우를 위해 페이지 load 뒤 한 번 더 잰다.
- **확인**: 활성 슬라이드의 폭과 컨테이너의 폭이 같은지 숫자로 비교한다. 크롬에서도 전체 폭 클래스가 붙는 경우로 재현할 수 있었다. Safari 새로고침에서만 어긋나는 경우는 실기로 확인하지 못했다.

## 핵심 코드
```javascript
// 부모의 클래스·스타일이 바뀌면 크기를 다시 잰다 (Swiper 4.x)
var swiper = new Swiper('.banner .swiper-container', {
  loop: true,
  observer: true,
  observeParents: true
});

function refresh() {
  if (swiper && !swiper.destroyed) swiper.update();
}
// 배치가 끝난 뒤 한 번 더
if (document.readyState === 'complete') setTimeout(refresh, 0);
else window.addEventListener('load', refresh);
```

```javascript
// 칸 폭을 바꾼 직후
panel.classList.add('full-width');
refresh();

// 확인: 두 값이 같아야 한다
[document.querySelector('.swiper-slide-active').offsetWidth,
 document.querySelector('.swiper-container').offsetWidth];
```

## 주의할 점
- `observeParents`는 모든 부모의 속성 변화에 반응한다. 스크롤 때마다 부모 클래스가 바뀌는 화면이면 자동 넘김이 끊기지 않는지 본다.
- 새 버전은 `resizeObserver` 옵션을 제공하므로 쓰는 버전의 문서를 확인한다.

## 참고
- Swiper API 문서: `observer`, `observeParents`, `update()`
