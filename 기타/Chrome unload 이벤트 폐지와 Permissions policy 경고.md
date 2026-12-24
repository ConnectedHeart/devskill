# Chrome unload 이벤트 폐지와 Permissions policy 경고

> 분류: 기타 · 최근 갱신: 2026-12-23

## 한 줄 요약
콘솔의 `[Violation] Permissions policy violation: unload is not allowed in this document.`는 오류가 아니라 경고이며, 스크립트는 계속 돌지만 등록한 `unload` 핸들러는 실행되지 않는다.

## 내용
- Chrome은 페이지를 떠날 때 발생하는 `unload` 이벤트를 단계적으로 없애는 중이다. 뒤로·앞으로 캐시(bfcache)를 막고 모바일에서 신뢰성이 낮기 때문이다.
- 브라우저 기본값이나 사이트의 `Permissions-Policy` 헤더에서 `unload`가 허용되지 않은 문서에서 `window.onunload = …` 또는 `addEventListener("unload", …)`를 등록하면 이 경고가 찍힌다. 앞에 붙은 숫자는 같은 경고가 난 횟수다.
- 직접 쓰지 않아도 함께 불러오는 라이브러리(구버전 jQuery, 웹 에디터, 외부 iframe 등)가 내부에서 등록해 나올 수 있다. 출처는 개발자 도구에서 메시지를 펼쳐 파일명·줄 번호로 확인한다.

### 영향과 대응
- 다른 기능 오류의 원인이 되는 경우는 드물다. 다만 "창을 닫을 때 자식 팝업 닫기, 잠금 해제, 임시 데이터 정리"를 `unload`에서 하던 화면은 그 정리가 안 될 수 있다.
- 대체 이벤트: `pagehide`(페이지를 떠날 때), `visibilitychange`(탭이 숨겨질 때 상태 저장). 서버로 마지막 데이터를 보내야 하면 `navigator.sendBeacon`을 쓴다.

### 팝업을 닫아도 부모 목록이 안 바뀌는 증상
- 팝업이 처리 결과를 부모 창에 알리는 콜백을 `onunload`에서만 부르면, 이 이벤트가 불리지 않는 브라우저에서는 창만 닫히고 부모 목록이 그대로 남는다.
- 옛 목록에 남은 항목을 다시 처리하면 이미 없어진 ID를 찾다가 서버 오류가 난다. 두 번째 오류만 보면 원인을 서버에서 찾기 쉽다.
- 창을 닫는 이벤트에 기대지 말고, 처리에 성공한 자리에서 콜백을 직접 부른 뒤 닫는다. 닫힘 이벤트는 예비로만 남기고 한 번만 불리게 막는다(핵심 코드 6).

## 핵심 코드

### 1) unload 대신 pagehide
```js
// unload 대신
window.addEventListener("pagehide", function (e) {
  // e.persisted 가 true면 bfcache에 들어간 것(나중에 돌아올 수 있음)
  cleanup();
});
```

### 2) 자식 팝업 닫기·잠금 해제를 pagehide 로 옮기기
```javascript
var children = [];
function openChild(url, name) {
  var w = window.open(url, name);
  if (w) children.push(w);
  return w;
}

window.addEventListener("pagehide", function () {
  children.forEach(function (w) { if (!w.closed) w.close(); });
  // 페이지를 떠나는 중에도 전송이 보장되는 방식 (바꿔야 할 곳: 해제 API 주소)
  navigator.sendBeacon("/api/lock/release", new URLSearchParams({ doc: docId }));
});

window.addEventListener("pageshow", function (e) {
  if (e.persisted) reacquireLock();      // bfcache 에서 돌아왔으면 다시 잠근다
});
```

### 3) 탭이 숨겨질 때 상태 저장
```javascript
document.addEventListener("visibilitychange", function () {
  if (document.visibilityState === "hidden") {
    var data = new Blob([JSON.stringify(collectDraft())], { type: "application/json" });
    navigator.sendBeacon("/api/draft", data);
  }
});
```

### 4) beforeunload 는 변경이 있을 때만 등록
```javascript
function onBeforeUnload(e) { e.preventDefault(); e.returnValue = ""; }   // 확인 창 표시
function setDirty(dirty) {
  if (dirty) window.addEventListener("beforeunload", onBeforeUnload);
  else       window.removeEventListener("beforeunload", onBeforeUnload); // 저장 후 해제 → bfcache 가능
}
```

### 5) 누가 unload 를 등록했는지 찾기와 미리 시험하기
```javascript
// Chrome 개발자 도구 콘솔 전용 함수
getEventListeners(window).unload;
```
```text
# 응답 헤더: 이 문서와 iframe 에서 unload 를 금지해 폐지 이후 동작을 미리 본다
Permissions-Policy: unload=()
```

### 6) 팝업에서 부모 콜백을 직접 부르고 닫기
```javascript
var notified = false;
function notifyParent(evt) {
  if (notified || (evt && evt.persisted)) return;   // 한 번만, bfcache 진입은 닫힘이 아님
  notified = true;
  try {
    if (window.opener && window.opener.onItemsChanged) window.opener.onItemsChanged();
  } catch (e) { /* 부모가 이미 닫혔거나 다른 출처 */ }
}
function onSaved() {            // 처리에 성공했을 때
  notifyParent();
  window.close();
}
window.addEventListener("pagehide", notifyParent);  // 사용자가 창을 직접 닫을 때의 예비
```

## 주의할 점
- `beforeunload`는 "나가시겠습니까?" 확인용으로 아직 쓸 수 있지만 남용하면 bfcache를 막는다. 저장되지 않은 변경이 있을 때만 등록한다.
- 경고가 보인다고 원인으로 단정하지 말고, 실제 증상(정리가 안 됨)이 있을 때 해당 코드를 `pagehide`로 바꾼다.

## 참고
- Chrome for Developers: "Deprecating the unload event"
- MDN: Window: pagehide event, Permissions-Policy
