# 정적 JS 파일 속 JSP 태그와 IE 전용 오류 속성(e.description)

> 분류: 기타 · 최근 갱신: 2026-12-08

## 한 줄 요약
`.js` 파일은 서버가 JSP처럼 해석하지 않으므로 그 안의 `<spring:message …>` 같은 태그는 알림창에 글자 그대로 나온다. 또 `catch (e) { alert(e.description) }`은 IE 전용 속성이라 다른 브라우저에서는 어떤 오류든 "undefined"만 띄워 원인을 가린다.

## 내용
### 정적 JS 안의 서버 태그
- JSP 파일 안의 `<script>` 블록에서는 서버 태그가 먼저 치환되므로 `alert('<spring:message code="..."/>')`가 동작한다. 같은 줄을 별도 `.js` 파일로 복사하면 치환되지 않고 태그 문자열이 그대로 화면에 뜬다.
- 해결: 다국어 문구는 JS용 언어 파일(언어별 변수 정의)에 두고 변수로 쓰거나, JSP에서 값을 JS 변수로 넘겨 받는다. 바꾸기 전에 같은 문구 변수가 이미 있는지, **모든 언어 파일**에 있는지 확인한다(한·영·일만 있는 줄 알았는데 6개 언어인 경우 등).
- 찾는 법: 정적 JS 폴더에서 `<spring:`, `<c:`, `<%`, `${` 같은 서버 문법을 검색한다.

### e.description과 "undefined" 알림
- `Error.prototype.description`은 옛 IE에만 있다. 다른 브라우저에서는 `undefined`라 `alert(e.description)`은 무슨 오류든 "undefined"만 보인다.
- 증상 예: 어떤 요소를 조건부로 그리지 않게 바꿨는데, onload 코드가 그 요소를 `getElementById(...).style`로 무조건 만진다 → `null`에서 `style` 읽기 TypeError → catch가 "undefined" 알림. 실제 오류는 콘솔에만 남는다.
- 같은 처리를 jQuery(`$('#id').css(...)`)로 한 화면은 요소가 없어도 조용히 넘어가서 증상이 화면마다 다르게 나타난다.
- 해결: 요소를 그리는 조건과 같은 조건으로 그 요소를 만지는 코드도 감싸거나 존재 여부를 확인한다. catch에서는 `e.message`를 쓰고 콘솔에도 남긴다.

### 함께 보는 패턴: 콜백 결과값을 보지 않는 확인 창
- 암호 입력 같은 확인 창이 성공 `"TRUE"`, 닫기 `"cancel"`처럼 결과를 콜백 인자로 넘기는데, 콜백이 인자를 안 보고 바로 다음 동작(문서 열기 등)을 하면 닫기만 해도 통과된다. 콜백 첫 줄에서 성공 값일 때만 진행하게 한다. 화면 검사는 우회할 수 있으므로 서버 쪽 확인도 따로 필요하다.

## 핵심 코드
```javascript
// 언어 파일 (lang/ko.js, lang/en.js ... 모든 언어에 같은 이름으로)
var MSG_ERROR = "오류가 발생하였습니다.";
// 정적 JS: 태그 대신 변수
function onSaveFail() { alert(MSG_ERROR); }        // X: alert('<spring:message code="common.error"/>')
```
```javascript
// 조건부로 그린 요소는 같은 조건으로 만지고, catch는 e.message
try {
  if (isGuest !== 'Y') {
    var like = document.getElementById('likeBox');
    if (like) like.style.paddingLeft = '8px';
  }
} catch (e) {
  console.error(e);
  alert(e.message);                                   // X: alert(e.description) → 크롬에서 "undefined"
}
```
```javascript
// 확인 창 콜백은 결과값부터 본다
function onPasswordChecked(result) {
  if (String(result).toUpperCase() !== 'TRUE') return;  // 닫기("cancel")·실패면 중단
  openDocument();
}
```
```bash
# 정적 JS에 섞인 서버 문법 찾기
grep -rnE '<spring:|<c:|<%|<fmt:' src/main/webapp/js/
```

## 주의할 점
- 정적 JS를 고친 뒤에는 브라우저 캐시 때문에 옛 파일이 돌 수 있다. 강력 새로고침이나 버전 쿼리를 쓴다.
- 오류 경로를 시험하려고 저장 요청을 가로챌 때, 요청이 쿼리 문자열이 붙은 GET이면 글롭 패턴에 안 걸려 실제로 저장될 수 있다. 경로 기준(정규식·URL 객체 pathname)으로 가로챈다.

## 참고
- MDN: Error.prototype.message, Error.prototype.description(비표준)
- [외부 응답을 화면에 넣는 방식(텍스트 노드와 innerHTML)](외부 응답을 화면에 넣는 방식(텍스트 노드와 innerHTML).md)
