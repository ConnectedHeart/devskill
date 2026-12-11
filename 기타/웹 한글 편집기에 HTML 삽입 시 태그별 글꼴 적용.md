# 웹 한글 편집기에 HTML 삽입 시 태그별 글꼴 적용

> 분류: 기타 · 최근 갱신: 2026-12-09

## 한 줄 요약
웹 기반 한글(HWP) 편집기에 HTML을 넣으면 `p`·`div`·`span`에 준 글꼴 style만 반영되고, `li`·`td`·`th`·`h1~h6`·`pre` 바로 안의 글자는 style을 줘도 HTML 기본 글꼴(굴림 10pt 등)로 들어간다. 글자를 `span`이나 `p`로 감싸서 넘기면 본문 글꼴로 맞출 수 있다.

## 내용
- AI 답변처럼 외부에서 받은 HTML을 문서 편집기의 본문 필드에 "HTML 형식으로 붙이기"로 넣으면, 편집기가 HTML을 자기 문단·글자 모양으로 변환한다. 이때 어떤 태그의 style을 읽는지는 편집기 변환기 구현에 달려 있다.
- 실측 결과(본문이 돋움 12pt인 양식, 누름틀·표 칸 양식 모두 같음):

| 넣은 모양 | 들어간 글꼴 |
|---|---|
| `<p style="본문글꼴">`, 그 안의 `strong`·`em`·`a`·`code` | 본문 글꼴 ✓ |
| `<div>`, `<blockquote><p>` | 본문 글꼴 ✓ |
| `<li>글자</li>`, `<li><strong>굵게</strong> 글자</li>` | 굴림 10pt ✗ (굵게는 유지) |
| `<li><p>글자</p></li>`, `<li><span style>…</span></li>` | 본문 글꼴 ✓ |
| `<h1>`~`<h6>` (안에 strong이 있어도) | 굴림 24·18·14·12·8pt ✗ |
| `<td>글자</td>`, `<th>` | 굴림 10pt ✗ |
| `<td><p>글자</p></td>` | 본문 글꼴 ✓ |
| `<pre><code>`, 블록 없는 맨 글자 | 굴림 ✗ |

- `li`·`td`·`h`에 style을 더 많이 붙이는 방식으로는 고쳐지지 않는다. 변환기가 그 태그의 style을 통째로 무시하기 때문이다. `strong` 자체의 style도 무시되고, 감싸는 `p`·`span`의 글꼴을 물려받는다.
- 바깥 `div` 하나에 style을 주는 방법도 반영되지 않았다. 글자를 직접 감싸는 요소에 줘야 한다.
- 같은 목록이라도 생성 쪽이 `li`만 보내느냐 `li>p`로 보내느냐에 따라 결과가 달라지므로, 넣기 직전에 받은 쪽에서 모양을 정규화하는 편이 결과가 일정하다.
- 본문 글꼴을 "본문 필드 끝 글자"에서 읽으면, 표 칸처럼 끝에 이전 삽입 글이 남는 양식에서 두 번째 삽입 때 앞서 넣은 글(굴림)의 모양을 읽는다. 필드의 처음 글자에서 읽는 것이 안전하다.
- `li>p`는 일부 편집기에서 빈 글머리표 줄을 만들 수 있어 `li>span`이 더 안전했다.

### 사용자가 Ctrl+V로 붙여넣을 때 (표가 본문 폭을 넘는 문제)
- 우리 코드의 "삽입" 버튼을 거치지 않고 클립보드에서 바로 붙이면, 복사한 웹 화면의 표 style(고정 `width`·`min-width`, 좌우 여백, `float`, `display:block`, `white-space:nowrap`)이 그대로 들어가 표가 본문 폭을 넘고 한쪽으로 치우칠 수 있다.
- 편집기 틀(iframe)이 같은 출처에서 열리면, 틀 window의 `paste` 이벤트를 편집기보다 먼저(캡처 단계) 받아 `clipboardData.getData('text/html')`을 읽고 기본 붙여넣기를 막은 뒤, 정리한 HTML을 편집기 API로 커서 자리에 넣을 수 있다.
- 가로채는 범위는 좁게 둔다. 표가 있을 때만 가로채고, 스프레드시트·워드 프로세서·편집기 안에서 복사한 것(원래 열 폭·서식 유지가 필요), 그림이 든 것, 읽기 전용 화면은 기본 동작에 맡긴다. 출처는 클립보드 HTML의 `<meta name="ProgId">`·`urn:schemas-microsoft-com:office` 같은 흔적으로 가린다.
- 넣을 때 정리: 표·칸·감싼 요소의 폭·여백·float·display·nowrap style을 지우고 표에 `width="100%"`, 글자는 커서 자리 글꼴로 위의 정규화를 똑같이 적용. 선택 영역이 있으면 기본 붙여넣기처럼 지우고 넣고, 문단 중간·끝이면 새 문단에서 시작한다.
- 표 없는 HTML까지 가로채 글꼴을 맞추면 다른 웹 페이지에서 복사한 글의 글꼴까지 모두 바뀐다. 특정 출처만 고르려면 그 출처가 클립보드에 넣는 실제 HTML 샘플이 필요하다.
- 헤드리스 브라우저에서는 편집기 기본 붙여넣기가 끝나지 않는 경우가 있어, 수정 전 증상 재현과 최종 확인은 실제 브라우저로 한다.

### 외부 HTML(AI 답변 등)을 본문 끝에 넣을 때: 살균·그림 분리·평문
- 순서: HTML 살균(스크립트·이벤트 속성·id·class 제거, 링크는 http·https만, 그림은 `data:`만) → 그림을 자리 표시 글자(`[[IMG_1]]` 같은 고유 문자열)로 바꿈 → 위의 글꼴 정규화(글꼴은 본문 처음 글자에서 읽기) → 본문 필드 끝으로 이동해 HTML로 넣기(기존 본문이 있으면 새 문단) → 자리 표시를 편집기 찾기 API로 찾아 지우고 그 자리에 그림 넣기 API로 삽입.
- 그림을 HTML 안에 두지 않는 이유: data URI 그림이 든 HTML 변환은 수 초~수십 초가 걸릴 수 있어, 응답 제한 시간이 있는 호출(예: 위젯 액션 5초)을 넘긴다. 그림만 따로 넣는 API는 0.2초 안쪽이었다. 크기는 들어갈 칸(또는 용지) 폭에 맞춰 비율대로 줄인다(화면 96px ≈ 25mm 환산).
- 평문 답변은 줄바꿈을 `\r`로 바꿔 유니코드 텍스트 형식으로 넣는다.
- 붙여넣기 가로채기를 다른 시스템(다른 서버 언어)에 옮길 때도 서버 코드는 필요 없고 JS만 있으면 되지만, 편집기 iframe이 페이지와 **같은 출처**여야 한다. 다르면 iframe 안에 이벤트를 달 수 없으니 리버스 프록시로 출처를 맞춘다.
- 생성 쪽이 HTML과 평문 두 형식 중 무엇을 보낼지 고를 수 있는 구조라면, 받는 쪽은 둘 다 처리해야 한다(HTML을 요청해도 평문이 오는 경우가 있음).

## 핵심 코드
```javascript
// 편집기에 넘기기 전에 글꼴이 안 먹는 태그 안 글자를 span/p로 감싼다. bodyFont 예: "font-family:돋움;font-size:12pt"
function normalizeForHwp(container, bodyFont) {
  container.querySelectorAll('li').forEach(function (li) {
    var span = document.createElement('span');
    span.setAttribute('style', bodyFont);
    while (li.firstChild) span.appendChild(li.firstChild);   // 중첩 ul/ol은 따로 처리
    li.appendChild(span);
  });
  container.querySelectorAll('td, th').forEach(function (cell) {
    var p = document.createElement('p');
    p.setAttribute('style', bodyFont);
    while (cell.firstChild) p.appendChild(cell.firstChild);
    cell.appendChild(p);
  });
  container.querySelectorAll('h1,h2,h3,h4,h5,h6').forEach(function (h) {
    var p = document.createElement('p');                      // 제목은 굵게·조금 크게
    p.setAttribute('style', bodyFont + ';font-weight:bold');
    while (h.firstChild) p.appendChild(h.firstChild);
    h.parentNode.replaceChild(p, h);
  });
  return container.innerHTML;
}
```

```javascript
// 편집기 틀 window에서 표가 든 HTML 붙여넣기를 먼저 받아 폭을 정리한 뒤 넣는다
function installTablePasteFix(frameWin, editor, getCursorFont) {
  frameWin.addEventListener('paste', function (e) {
    var html = e.clipboardData && e.clipboardData.getData('text/html');
    if (!html || !/<table/i.test(html)) return;                     // 표 없으면 기본 동작
    if (/ProgId|urn:schemas-microsoft-com:office/i.test(html)) return; // 오피스에서 복사
    if (editor.isReadOnly()) return;
    e.preventDefault(); e.stopImmediatePropagation();
    var box = document.createElement('div');
    box.innerHTML = html;
    box.querySelectorAll('table, td, th, div').forEach(function (el) {
      ['width', 'min-width', 'margin-left', 'margin-right', 'float', 'display', 'white-space']
        .forEach(function (p) { el.style.removeProperty(p); });
      el.removeAttribute('width');
    });
    box.querySelectorAll('table').forEach(function (t) { t.setAttribute('width', '100%'); });
    editor.insertHtmlAtCursor(normalizeForHwp(box, getCursorFont()));  // 편집기 API 이름으로 바꾼다
  }, true);                                                           // 캡처 단계
}
```

```javascript
// 외부 HTML을 본문 끝에 넣기: 살균 → 그림 자리 표시 → 정규화 → 삽입 → 그림만 따로 넣기
function appendExternalHtml(editor, rawHtml, bodyFont) {
  var clean = DOMPurify.sanitize(rawHtml, {
    FORBID_ATTR: ['id', 'class'],
    ALLOWED_URI_REGEXP: /^(?:https?:|data:image\/)/i      // 링크 http(s), 그림 data:만
  });
  var box = document.createElement('div');
  box.innerHTML = clean;
  var images = [];
  box.querySelectorAll('img').forEach(function (img, i) {
    var mark = '[[IMG_' + Date.now() + '_' + i + ']]';
    images.push({ mark: mark, src: img.src, w: img.width });
    img.replaceWith(document.createTextNode(mark));
  });
  editor.moveToBodyEnd();                                   // 본문 필드 끝으로
  editor.insertHtml(normalizeForHwp(box, bodyFont));
  images.forEach(function (im) {
    if (editor.findAndDelete(im.mark)) {                    // 찾아서 지운 자리에
      editor.insertPicture(im.src, fitWidthMm(im.w));       // 칸·용지 폭에 맞춰 축소
    }
  });
}
// 평문은 줄바꿈을 \r로 바꿔 텍스트 형식으로
function appendPlainText(editor, text) {
  editor.moveToBodyEnd();
  editor.insertText(text.replace(/\r?\n/g, '\r'));
}
```

## 주의할 점
- 생성 쪽 HTML에 인라인 `font-family` style이 들어 있으면 HTML 살균기(DOMPurify 기본 설정)는 인라인 style을 지우지 않으므로 그 값이 이길 수 있다.
- 제목을 `p`로 바꾸면 제목 크기는 직접 정해야 한다(본문 +2~4pt 등).
- 목록 기호와 들여쓰기는 편집기 변환 방식을 따르므로 양식의 목록 문단 모양과 똑같이 맞추기 어렵다.
- 한글 글꼴 이름만 넘기면 영문·숫자 글꼴이 다른 양식에서는 차이가 남을 수 있다.
- 편집기 버전마다 결과가 다를 수 있으니 태그별 시험 표를 만들어 직접 확인한다.
