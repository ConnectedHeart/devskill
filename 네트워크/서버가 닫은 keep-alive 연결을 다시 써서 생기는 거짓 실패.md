# 서버가 닫은 keep-alive 연결을 다시 써서 생기는 거짓 실패

> 분류: 네트워크 · 최근 갱신: 2026-12-23

## 한 줄 요약
서버가 유휴 시간이 지나 닫은 연결을 클라이언트가 다시 쓰면 요청이 실패한다. 상태 확인 도구가 이것을 "서버가 꺼짐"으로 읽으면 떠 있는 서버를 꺼진 것으로 잘못 판정한다.

## 내용
- HTTP keep-alive는 연결을 남겨 두었다가 다음 요청에 다시 쓴다. 서버는 정해진 유휴 시간이 지나면 연결을 닫는다.
- 클라이언트가 닫힌 사실을 알아채기 전에 그 연결로 요청을 보내면 `ECONNRESET`이나 `socket hang up`이 난다. 서버에는 요청이 처리된 기록이 남지 않는다.
- 요청 사이가 길 때만 나타난다. 시험 준비처럼 확인 사이에 긴 작업이 끼는 도구에서 잘 생기고, 바로 다시 실행하면 성공하기도 한다.

### 구분하는 방법

| 오류 | 뜻 |
|---|---|
| `ECONNREFUSED` | 포트를 듣는 프로세스가 없음. 서버가 꺼졌을 가능성이 큼 |
| `ECONNRESET`, `socket hang up` | 연결이 끊김. 남은 연결을 다시 쓴 것일 수 있어 새 연결로 한 번 더 확인 |
| 시간 초과 | 서버가 느리거나 멈춤, 또는 방화벽이 버림 |

## 핵심 코드
### 상태 확인은 매번 새 연결로 (Node.js)
```javascript
const http = require('http');

function isUp(url) {
  return new Promise((resolve) => {
    // agent: false → 연결 풀을 쓰지 않고 이 요청만의 새 연결을 연다
    const req = http.get(url, { agent: false, timeout: 5000 }, (res) => {
      res.resume();                          // 본문을 버려야 연결이 정리된다
      resolve(res.statusCode < 500);
    });
    req.on('timeout', () => req.destroy(new Error('timeout')));
    req.on('error', () => resolve(false));
  });
}
```

## 주의할 점
- 일반 요청까지 모두 새 연결로 바꾸면 연결 비용이 는다. 드물게 부르는 상태 확인에만 쓰고, 나머지는 클라이언트의 유휴 시간을 서버보다 짧게 잡는다.
- 자동 재시도는 여러 번 실행해도 결과가 같은 요청(GET 등)에만 건다. 저장 요청은 서버가 이미 처리했을 수 있다.

## 참고
- Node.js 문서: `http.Agent`, `http.request`의 `agent` 옵션
