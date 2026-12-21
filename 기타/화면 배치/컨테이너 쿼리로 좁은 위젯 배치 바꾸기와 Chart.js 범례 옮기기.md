# 컨테이너 쿼리로 좁은 위젯 배치 바꾸기와 Chart.js 범례 옮기기

> 분류: 기타 / 화면 배치 · 최근 갱신: 2026-12-17

## 한 줄 요약
대시보드 위젯(포틀릿)처럼 화면 폭이 아니라 **자기 칸 폭**이 테마·열 수에 따라 바뀌는 요소는 미디어 쿼리 대신 컨테이너 쿼리로 좁을 때만 배치를 바꾸고, 차트는 그래프 폭을 재서 범례 위치·글자 크기를 바꾼다.

## 내용
- **증상**: 같은 화면 폭(예: 태블릿 1280px)이라도 옆 영역이 넓은 테마에서는 위젯이 260px 정도로 좁아진다. 넓은 폭만 전제로 한 고정 크기 아이콘·비율 폭 때문에 아이콘과 글자가 겹치고, 짧은 항목 이름이 한 글자씩 줄바꿈된다.
- **미디어 쿼리가 안 맞는 이유**: 미디어 쿼리는 창 폭을 본다. 위젯 폭은 창 폭이 아니라 배치(열 수, 옆 패널)에 따라 달라지므로 같은 창 폭에서 넓기도 좁기도 하다.
- **컨테이너 쿼리**: 위젯 안 내용 상자를 `container-type: inline-size`로 지정하면, 그 상자 폭으로 조건을 걸 수 있다. 좁을 때만 규칙이 적용되므로 넓은 폭 모양은 그대로 둔다. 지원하지 않는 옛 브라우저에서는 규칙이 무시되어 원래 모양이 보인다.
- **차트(Chart.js 2.x)**:
  - 범례를 오른쪽에 고정하면 좁은 폭에서 범례가 자리를 차지해 그래프가 수십 px만 남고, 큰 축 글자는 잘린다(예: "90,000"이 "0,000"으로 보임).
  - 그래프 폭이 기준보다 좁으면 범례를 위로, 축 글자를 줄이고, x축 글자 회전을 끄고 autoSkip을 켠다.
  - 여러 차트가 **같은 옵션 객체를 공유**하면 한 차트에서 바꾼 값이 다른 차트에도 번진다. 옵션은 복사해서 쓴다.
  - 처음 그릴 때는 부모 폭(안쪽 여백 제외)으로 판단하고, 크기가 바뀌면 `onResize`에서 `chart.options`를 다시 맞춘다(2.9.x는 onResize 뒤에 update를 부른다).

## 핵심 코드
```css
/* 위젯 내용 상자를 컨테이너로 지정 */
.widget .widget-content { container-type: inline-size; container-name: widget; }

/* 위젯 폭이 420px 이하일 때만 */
@container widget (max-width: 420px) {
  .weather-now .icon { flex: 0 0 48px; width: 48px; }
  .weather-now .icon img { max-width: 100%; }
  .weather-now .name, .weather-now .temp {
    white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
  }
  .weather-stats .label { white-space: nowrap; flex-shrink: 0; }
}
```

```javascript
// Chart.js 2.x: 공유 옵션 복사 + 폭에 맞춰 범례·축 조정
var baseOptions = { legend: { position: 'right' },
  scales: { xAxes: [{ ticks: { fontSize: 14, maxRotation: 50 } }],
            yAxes: [{ ticks: { fontSize: 14 } }] } };

function fitToWidth(options, width) {
  var narrow = width < 400;
  options.legend.position = narrow ? 'top' : 'right';
  options.legend.labels = { boxWidth: narrow ? 20 : 40 };
  options.scales.xAxes[0].ticks.fontSize = narrow ? 12 : 14;
  options.scales.xAxes[0].ticks.maxRotation = narrow ? 0 : 50;
  options.scales.xAxes[0].ticks.autoSkip = narrow;
  options.scales.yAxes[0].ticks.fontSize = narrow ? 12 : 14;
}

var options = Chart.helpers.merge({}, baseOptions);   // 공유 객체를 직접 바꾸지 않음
var el = document.getElementById('chartArea');
fitToWidth(options, el.parentNode.clientWidth - 20);  // 처음: 부모 폭 - 안쪽 여백
options.onResize = function (chart, size) { fitToWidth(chart.options, size.width); };
new Chart(el, { type: 'bar', data: data, options: options });
```

## 주의할 점
- 컨테이너로 지정한 요소는 inline-size 기준으로 크기 포함(containment)이 걸려, 내용으로 폭이 정해지던 요소면 폭이 0이 될 수 있다. 폭이 부모에서 정해지는 상자에 건다.
- 좁은 폭에서 말줄임을 넣으면 긴 외국어 이름은 잘린다. 언어별로 폭을 재서 확인한다.
- 서버를 띄우기 어려우면, 실제 CSS·JS 파일을 브라우저에 불러 폭을 220~800px로 바꿔 가며 겹침·줄 수·그래프 폭을 재는 방법으로도 확인할 수 있다.

## 참고
- MDN: CSS container queries, `container-type`
- Chart.js 2.9 문서: Responsive `onResize`, Legend configuration
