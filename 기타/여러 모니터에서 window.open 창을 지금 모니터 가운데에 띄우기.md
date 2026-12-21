# 여러 모니터에서 window.open 창을 지금 모니터 가운데에 띄우기

> 분류: 기타 · 최근 갱신: 2026-12-17

## 한 줄 요약
팝업 위치를 `(screen.availWidth - 폭) / 2`로만 계산하면 보조 모니터에서 창이 그 모니터 왼쪽 끝(또는 주 모니터)에 붙는다. 지금 모니터의 시작 좌표 `screen.availLeft`·`availTop`을 더하고, 계산에 쓰는 폭·높이를 실제 창 크기와 같게 맞춘다.

## 내용
- **좌표계**: 여러 모니터를 쓰면 `window.open`의 `left`·`top`은 가상 화면 전체 기준 좌표다. 보조 모니터가 주 모니터 오른쪽에 있으면 그 모니터의 x는 1920부터 시작한다. `screen.availWidth`는 지금 모니터 폭일 뿐이라, 그것만으로 구한 값은 주 모니터 기준 좌표가 된다.
- **availLeft·availTop**: Chromium·Firefox는 `screen.availLeft`·`availTop`으로 지금 창이 있는 모니터의 작업 영역 시작 좌표를 준다(표준 속성이 아니라 없을 수 있어 0으로 대신한다).
- **계산 크기와 실제 크기 불일치**: 위치 계산에 쓰는 고정 숫자(폭·높이)와 `window.open` 특성 문자열의 `width`·`height`를 따로 적어 두면, 한쪽만 고친 커밋이 쌓여 가운데에서 벗어난다. 한 함수에 폭·높이를 넘겨 위치와 크기를 같은 값으로 쓴다.
- **인자 자리 실수**: `window.open(url, name, features)`에서 특성 문자열을 4번째 인자로 넘기거나, 3번째 자리에 `"&key=value"` 같은 URL 조각을 넘기면 브라우저가 크기·위치 지정을 통째로 무시한다. URL 조각은 URL에 붙이고 특성은 3번째 인자로 넘긴다.
- **창이 모니터보다 크면** 음수 좌표가 나오므로 모니터 시작 좌표로 붙인다.

## 핵심 코드
```javascript
// 지금 모니터 기준 가운데 좌표
function screenCenterPos(w, h) {
  var s = window.screen;
  var baseX = (typeof s.availLeft === 'number') ? s.availLeft : 0;
  var baseY = (typeof s.availTop === 'number') ? s.availTop : 0;
  var left = baseX + Math.max(0, Math.floor((s.availWidth - w) / 2));
  var top  = baseY + Math.max(0, Math.floor((s.availHeight - h) / 2));
  return { left: left, top: top };
}

// 크기와 위치를 같은 값으로
function openCentered(url, name, w, h) {
  var p = screenCenterPos(w, h);
  var features = 'width=' + w + ',height=' + h + ',left=' + p.left + ',top=' + p.top +
                 ',resizable=yes,scrollbars=yes';
  return window.open(url, name, features);   // 특성은 3번째 인자
}

openCentered('/items/view?id=1&mode=full', 'itemView', 800, 600);
```

```javascript
// 보조 모니터 흉내 시험(Playwright 등): screen 값을 덮어쓰고 window.open 인자를 가로채 확인
Object.defineProperty(window.screen, 'availLeft', { get: () => 1920 });
window.open = (u, n, f) => { console.log(f); return null; };
```

## 주의할 점
- 실제 위치는 OS·브라우저가 창 장식(제목 줄) 크기나 작업 표시줄 위치에 따라 조금 옮길 수 있다. 흉내 시험은 인자 확인용이고, 실제 듀얼 모니터 확인은 따로 한다.
- 이미 같은 이름으로 열린 창이 있으면 `window.open`은 그 창을 재사용하고 크기·위치 지정을 무시할 수 있다.
- 브라우저마다 높이 기준(창 바깥/안쪽)이 달라 몇 px 차이가 날 수 있다.

## 참고
- MDN: `Window.open()`, `Screen.availLeft`
- 관련 노트: [window.open 창 이름 재사용과 opener](window.open 창 이름 재사용과 opener.md)
