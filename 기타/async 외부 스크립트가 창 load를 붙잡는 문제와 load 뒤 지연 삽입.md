# async 외부 스크립트가 창 load를 붙잡는 문제와 load 뒤 지연 삽입

> 분류: 기타 · 최근 갱신: 2026-12-09

## 한 줄 요약
`<script async>`는 HTML 파싱과 DOMContentLoaded는 막지 않지만 **window load 이벤트는 그 스크립트를 받거나 실패할 때까지 미룬다.** 외부 위젯 서버가 방화벽에 막혀 응답이 없으면 `onload`로 초기화하는 화면이 수십 초 비어 보인다. 대기열 스텁을 두고 load가 끝난 뒤 script 요소를 붙이면 해결된다.

## 내용
- 증상: 창은 바로 뜨는데 본문(편집기, 목록 등)이 오랫동안 비어 있고 탭이 계속 로딩 중으로 보인다. `window.onload`·`<body onload>`에서 초기화하는 화면만 그렇고, `DOMContentLoaded`(jQuery `$(fn)`)만 쓰는 화면은 탭 로딩 표시만 길어진다.
- 지연 길이는 방화벽 동작에 따라 다르다.
  - **DROP**(응답 없이 버림): TCP 연결 시간 초과까지 기다림. Windows 기본 약 21초.
  - **REJECT/RST**(바로 거부): 곧 실패로 끝나 지연이 거의 없다.
- 해결: 정적 `<script async>` 태그 대신, load 이벤트가 끝난 뒤 `document.createElement('script')`로 붙인다. **load 이후에 추가한 스크립트는 load를 미루지 않는다.** 이미 load가 끝난 상태(스크립트가 늦게 실행됨)면 바로 붙인다. `addEventListener`를 쓰면 화면 쪽 `window.onload` 할당과 겹치지 않는다.
- 위젯 SDK가 흔히 쓰는 **대기열 스텁**(`window.Widget = function(){ q.push(arguments) }` 형태)을 먼저 두면, SDK가 오기 전에 호출한 `init`·`on`·`open` 등이 버려지지 않고 쌓였다가 SDK가 로드되며 처리된다. 그래서 로드 시점을 늦춰도 호출 코드는 그대로 둘 수 있다.
- 대가: 위젯 준비가 "페이지 load 완료 + 스크립트 받기"만큼 늦어진다. 캐시가 있으면 수십~수백 ms라 보통 체감하기 어렵다. 다만 load는 iframe 안 문서까지 다 받아야 끝나므로 무거운 화면일수록 더 늦어진다.
- 새로고침·뒤로가기 때 script가 쌓이지 않는다: 브라우저가 문서를 통째로 새로 만들고 이전 DOM·리스너·전역 객체를 버린다. bfcache로 복원되면 load가 다시 발생하지 않고(`pageshow`만) 이미 붙은 하나가 그대로다. 쌓일 수 있는 경우는 같은 문서에서 로더 코드가 두 번 실행될 때(같은 조각을 두 번 include하거나 ajax로 HTML을 끼워 넣을 때)뿐이다.
- 서버 쪽 연결이 막힌 경우(서버가 외부 서버를 부르다 시간 초과)는 원인이 다르므로, 지연이 보이면 브라우저→외부 스크립트인지 서버→외부 API인지 먼저 가른다.

## 핵심 코드
```html
<!-- 1) 대기열 스텁: SDK가 오기 전 호출을 쌓아 둔다 -->
<script>
  (function (w) {
    if (w.Widget) return;
    var stub = function () { stub._q.push(arguments); };
    stub._q = [];
    w.Widget = stub;
  })(window);
  Widget('init', { lang: 'ko' });   // 바로 호출해도 버려지지 않음
</script>
```

```html
<!-- 2) 예전 방식: load를 붙잡는다 -->
<!-- <script src="https://widget.example.com/embed.js" async></script> -->

<!-- 3) load가 끝난 뒤에 붙인다 -->
<script>
  (function () {
    function loadEmbed() {
      var s = document.createElement('script');
      s.src = 'https://widget.example.com/embed.js';   // 위젯 주소로 바꾼다
      s.async = true;
      document.body.appendChild(s);
    }
    if (document.readyState === 'complete') loadEmbed();          // 이미 load 끝남
    else window.addEventListener('load', loadEmbed, { once: true });
  })();
</script>
```

```javascript
// 4) 확인: 문서 안 script 개수와 load 시각
console.log(document.querySelectorAll('script[src*="embed.js"]').length);  // 1이어야 함
console.log(performance.getEntriesByType('navigation')[0].loadEventEnd);   // ms
```

## 주의할 점
- 재현은 위젯 주소를 응답하지 않는 포트(연결만 받고 답하지 않는 서버)로 돌려 본다. 바로 거부되는 주소로는 증상이 안 난다.
- SDK가 대기열 스텁 형식을 지원하는지 먼저 확인한다. 지원하지 않으면 늦게 붙일 때 앞선 호출을 직접 보관했다가 다시 불러야 한다.
- 같은 페이지 조각을 여러 번 include하는 구조면 로더에 "이미 붙였는지" 표시(전역 플래그나 id 확인)를 둔다.
- 다른 스크립트(동기 `<script src>`)는 파싱 자체를 막으므로 이 방법과 별개로 본다.

## 참고
- HTML Living Standard: script 요소의 async·defer와 "delay the load event"
- MDN: Window load event, pageshow event(persisted)
