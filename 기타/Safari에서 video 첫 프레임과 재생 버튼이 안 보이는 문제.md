# Safari에서 video 첫 프레임과 재생 버튼이 안 보이는 문제

> 분류: 기타 · 최근 갱신: 2026-12-22

## 한 줄 요약
Safari에서 동영상이 검은 칸으로만 보이면 세 가지를 본다. 첫 프레임은 주소 끝에 `#t=0.1`을 붙여 그리게 하고, `<video/>` 대신 `</video>`로 닫고, 위에 겹친 버튼에는 `z-index`를 준다.

## 내용
- **첫 프레임**: `preload="metadata"`이고 `poster`가 없으면 Safari는 첫 프레임을 그리지 않을 수 있다. 주소에 미디어 조각 `#t=0.1`을 붙이면 그 지점의 프레임을 읽는다. 대신 재생도 0.1초에서 시작한다. 썸네일 이미지가 있으면 `poster`를 쓰는 편이 낫다.
- **스스로 닫는 태그**: HTML에서 `video`는 빈 요소가 아니라서 `<video ... />`의 `/`는 무시된다. 뒤에 오는 버튼과 제목이 video의 자식(대체 내용)이 되어 화면에 나오지 않는다. 옛 jQuery처럼 문자열의 태그를 풀어 주는 코드를 거치면 우연히 정상으로 보일 수 있다.
- **겹치는 버튼**: video는 별도 층으로 그려질 수 있어, `z-index` 없이 겹친 버튼이 아래로 가려질 수 있다.
- **컨트롤이 안 눌림**: 영상이 드래그 손잡이 안에 있으면 라이브러리가 누름을 먼저 가져간다. 해결은 [드래그 정렬 라이브러리가 터치 스크롤을 막는 문제(touch-action)](화면 배치/드래그 정렬 라이브러리가 터치 스크롤을 막는 문제(touch-action).md)에 적었다.
- 태그 구조 문제는 크롬에서 확인했다. Safari에서만 나는 부분은 코드로 세운 추정이며 실기로 확인하지 못했다.

## 핵심 코드
```html
<div class="player">
  <video id="movie" src="/media/sample.mp4#t=0.1" preload="metadata"></video>
  <button class="play" type="button">재생</button>
  <p class="caption">제목</p>
</div>
```

```css
.player { position: relative; }
.player video { display: block; width: 100%; height: 100%; }
.player .play { position: absolute; z-index: 2; top: 50%; left: 50%; transform: translate(-50%, -50%); }
.player .caption { position: absolute; z-index: 1; bottom: 0; }
```

```javascript
// 버튼이 실제로 맨 위에 있는지 확인
const r = document.querySelector('.play').getBoundingClientRect();
document.elementFromPoint(r.left + r.width / 2, r.top + r.height / 2);
```

## 주의할 점
- video를 inline에서 block으로 바꾸면 줄 아래 여백이 없어져, 음수 여백으로 겹쳐 둔 요소가 몇 px 움직일 수 있다.

## 참고
- W3C Media Fragments URI, MDN: `<video>`
- 관련: [audio 태그로 mp4 재생과 MIME 타입](audio 태그로 mp4 재생과 MIME 타입.md)
