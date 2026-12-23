# iframe 스크립트가 부모 문서보다 먼저 실행될 때

> 분류: 기타 · 최근 갱신: 2026-12-22

## 한 줄 요약
iframe 안의 스크립트가 부모 문서의 요소를 쓰는데 그 요소가 iframe보다 뒤에 있으면, 부모가 덜 읽힌 순간에는 null이라 초기화가 중간에 멈춘다. 부모의 `readyState`를 보고 준비된 뒤에 실행한다.

## 내용
- **왜 생기나**: 부모 HTML을 읽는 도중에도 iframe은 따로 로드된다. 캐시된 화면을 다시 열 때처럼 iframe이 빨리 끝나면, 부모의 뒤쪽 요소가 아직 없는 상태에서 iframe 스크립트가 돈다.
- **증상**: 가끔, 또는 특정 브라우저의 새로고침에서만 `null is not an object` 오류가 난다. 오류가 난 줄 뒤의 초기화(팝업 띄우기, `window.onload` 등록 등)가 모두 빠져서, 원인과 상관없어 보이는 기능이 안 되는 것처럼 보인다.
- **고치는 방법**
  1. 부모가 준비됐으면 바로, 아니면 부모의 `DOMContentLoaded`에서 실행한다. 보통 순서일 때의 동작은 바뀌지 않는다.
  2. 처음에 한 번만 찾아 둔 요소 참조는 null로 남아 있으므로 실행 직전에 다시 찾는다.
  3. 미룬 작업이 여러 개면 대기열에 넣어 등록 순서대로 실행한다.
- **재현**: 부모 문서의 응답을 iframe 태그 뒤에서 일부러 늦추면 크롬에서도 같은 오류를 만들 수 있다. 마지막 기능만 미루지 말고 어디서 처음 멈추는지 확인한다. 앞쪽 초기화가 먼저 깨지는 경우가 있다.

## 핵심 코드
```javascript
// iframe 안에서: 부모 문서가 준비된 뒤 순서대로 실행 (같은 출처)
var queue = [];
function isParentReady() {
  var doc = parent.document;
  return !!doc.getElementById('popupLayer') || doc.readyState !== 'loading';
}
function runAfterParentReady(fn) {
  if (!queue.length && isParentReady()) { fn(); return; }
  queue.push(fn);
  if (queue.length === 1) {
    parent.document.addEventListener('DOMContentLoaded', function () {
      refreshRefs();                       // null로 남은 참조 다시 찾기
      while (queue.length) queue.shift()();
    });
  }
}
```

```javascript
var refs = { mainFrame: null, popupLayer: null };   // 키 = 요소 id
function refreshRefs() {
  Object.keys(refs).forEach(function (id) {
    if (!refs[id]) refs[id] = parent.document.getElementById(id);
  });
}
refreshRefs();
runAfterParentReady(initMenu);
runAfterParentReady(openPopups);
```

## 주의할 점
- 부모와 출처가 다르면 `parent.document`에 접근할 수 없다. 그때는 `postMessage`로 준비를 알린다.
- 부모 요소를 iframe보다 앞으로 옮기는 방법도 있지만, 배치와 다른 코드에 영향이 없는지 봐야 한다.

## 참고
- MDN: `Document.readyState`, `DOMContentLoaded`
- 관련: [프레임 화면 로딩 순서와 동기 XHR(onload 대신 DOMContentLoaded)](프레임 화면 로딩 순서와 동기 XHR(onload 대신 DOMContentLoaded).md)
