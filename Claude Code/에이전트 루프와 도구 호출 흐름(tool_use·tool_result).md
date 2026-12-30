# 에이전트 루프와 도구 호출 흐름(tool_use·tool_result)

> 분류: Claude Code · 최근 갱신: 2026-12-29

## 한 줄 요약
코딩 에이전트의 중심은 반복문 하나다. 대화 전체를 API로 보내고, 응답에 도구 호출이 있으면 PC에서 실행한 결과를 대화에 붙여 다시 보낸다. 도구 호출이 없으면 끝난다.

## 내용
### 누가 무엇을 하나
- **모델(서버)**: 다음에 할 일을 정하고 글이나 도구 호출 JSON을 만든다. 파일을 직접 열거나 명령을 실행하지 못한다.
- **프로그램(PC)**: 문맥을 모아 보내고, 도구 호출을 검사·실행하고, 결과를 돌려준다. API 연결이 끊기면 작업도 멈춘다.

### 요청 하나의 흐름
1. 시스템 프롬프트, 도구 목록(이름·설명·입력 스키마), 지금까지의 대화를 모은다.
2. API를 부른다. 응답은 조각(SSE)으로 온다.
3. `tool_use` 블록이 있으면 실행하고, 같은 id를 단 `tool_result`를 사용자 메시지로 붙인다.
4. 2로 돌아간다. `tool_use`가 없으면 답변으로 끝낸다.

| `stop_reason` | 뜻 | 할 일 |
|---|---|---|
| `tool_use` | 도구를 쓰려고 멈춤 | 실행하고 계속 |
| `end_turn` | 답변이 끝남 | 종료 |
| `max_tokens` | 출력 한도에서 잘림 | 이어 받거나 한도를 올림 |

### 도구 하나가 실행되는 순서
입력 스키마 검사 → `PreToolUse` 훅(차단 가능) → 권한 판정(deny가 allow보다 우선) → 실행 → `PostToolUse` 훅 → `tool_result`. 거부나 실패도 오류 결과로 모델에 전달되므로, 오류 문구를 알아보기 쉽게 쓰면 모델이 다음 방법을 찾는다.

### 여기서 나오는 성질
- API는 상태를 저장하지 않아 매번 대화 전체를 보낸다. 대화가 길수록 호출마다 드는 양이 늘고, 같은 앞부분은 캐시로 싸게 읽는다. 주제가 바뀌면 새 세션이 유리하다.
- 한도에 가까워지면 앞부분을 요약하므로 세부 내용이 빠질 수 있다. 꼭 남길 것은 파일에 적는다.
- `CLAUDE.md`는 모델이 읽는 글이라 어길 수 있다. 권한 규칙과 훅은 프로그램이 적용하므로, 반드시 지켜야 하는 것은 그쪽에 건다.

## 핵심 코드
### 1) 최소 에이전트 루프 (Node.js, Anthropic SDK)
```javascript
import Anthropic from "@anthropic-ai/sdk";
import { readFile } from "node:fs/promises";

const client = new Anthropic();                 // ANTHROPIC_API_KEY 환경 변수 사용
const tools = [{
  name: "read_file",
  description: "텍스트 파일을 읽는다. 폴더에는 쓰지 않는다.",
  input_schema: { type: "object", properties: { path: { type: "string" } }, required: ["path"] }
}];

export async function run(prompt, model, maxTurns = 20) {
  const messages = [{ role: "user", content: prompt }];
  for (let turn = 0; turn < maxTurns; turn++) {  // 무한 반복 방지
    const res = await client.messages.create({ model, max_tokens: 4096, tools, messages });
    messages.push({ role: "assistant", content: res.content });
    if (res.stop_reason !== "tool_use") return res;
    const results = [];
    for (const call of res.content.filter(b => b.type === "tool_use")) {
      results.push(await runTool(call));
    }
    messages.push({ role: "user", content: results });
  }
  throw new Error("max turns");
}
```

### 2) 도구 실행: 실패도 결과로 돌려주기
```javascript
async function runTool(call) {
  try {
    if (call.name !== "read_file") throw new Error("unknown tool: " + call.name);
    if (/(^|[\\/])\.env$/.test(call.input.path)) throw new Error("이 파일은 읽을 수 없습니다");  // 가드
    const text = await readFile(call.input.path, "utf8");
    return { type: "tool_result", tool_use_id: call.id, content: text.slice(0, 20000) };
  } catch (e) {
    return { type: "tool_result", tool_use_id: call.id, is_error: true, content: e.message };
  }
}
```

## 주의할 점
- 한 응답에 `tool_use`가 여러 개면 결과도 모두 한 사용자 메시지에 담아 돌려준다. 하나라도 빠지면 요청이 거절된다.
- 최대 턴 수나 비용 상한을 둔다. 종료 조건이 모델의 판단뿐이면 끝나지 않을 수 있다.
- 제품 내부 구현은 공개된 것이 아니다. 이 노트는 공개 API 규격과 문서화된 동작으로 설명한 것이다.

## 참고
- [하네스 엔지니어링 개념](하네스 엔지니어링 개념.md)
- [긴 세션·서브에이전트의 토큰 사용과 세션 나누기](긴 세션·서브에이전트의 토큰 사용과 세션 나누기.md)
- Claude API 문서: Tool use, Handling stop reasons, Streaming
