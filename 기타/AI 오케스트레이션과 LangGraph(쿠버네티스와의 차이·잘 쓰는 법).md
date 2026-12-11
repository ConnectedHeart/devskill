# AI 오케스트레이션과 LangGraph(쿠버네티스와의 차이·잘 쓰는 법)

> 분류: 기타 · 최근 갱신: 2026-12-09

## 한 줄 요약
AI 오케스트레이션은 여러 에이전트·도구에 일을 나눠 순서·병렬·결과 합치기를 조율하는 방식이다. LangGraph는 그 흐름을 짜는 **애플리케이션 층** 라이브러리이고, 쿠버네티스는 그렇게 만든 서비스를 띄우고 늘리는 **인프라 층** 도구다. 잘 쓰는 사람은 흐름을 코드로 고정하고 LLM은 판단이 필요한 노드에만 둔다.

## 내용
### 기본 구조와 패턴
- 오케스트레이터(작업 쪼개기·배정·결과 판단) / 워커(조각 하나 처리) / 도구(파일·DB·빌드·브라우저).
- 패턴: 순차(분석→수정→검증), 병렬 팬아웃(관점별 리뷰 후 합치기), 검증 루프(다른 에이전트가 반박·확인, 타당한 것만 반영), 라우팅(요청 종류별 전문 에이전트).
- 주의: 에이전트 수만큼 토큰 증가, 인계 때 맥락 손실, 워커가 틀린 결과를 자신 있게 보고 → 오케스트레이터가 다시 확인해야 함.

### LangGraph와 쿠버네티스
| 구분 | LangGraph | 쿠버네티스 |
|---|---|---|
| 조율 대상 | 에이전트, LLM 호출, 도구 호출 | 컨테이너 |
| 관심사 | 다음에 어느 노드가 무엇을 하나 | 몇 개를 어느 서버에 띄우나 |
| 예 | 분류→검색→생성→검증 실패 시 재검색 | 파드 3개 유지, 부하 시 확장, GPU 노드 배치 |
| 비슷한 것 | CrewAI, AutoGen, OpenAI Agents SDK, Claude Agent SDK | Docker Swarm, Nomad, EKS·GKE |

- LangGraph는 노드(할 일)·엣지(다음, 조건 분기·반복)·상태(공용 데이터)로 그래프를 정의한다. 체크포인트로 중간 사람 승인과 끊긴 지점 재개가 된다.
- 흔한 구성: API 게이트웨이 → 에이전트 서버(LangGraph, K8s 파드 N개) → LLM 추론 서버·벡터 DB·Redis/DB 체크포인트.

### 숙련자의 습관
- **에이전트보다 워크플로**: 순서가 정해진 일은 if문 분기, LLM에게 다음 단계를 고르게 하는 것은 정말 열린 문제에서만.
- 단일 에이전트+도구부터 시작, 멀티 에이전트는 마지막 수단. 노드는 작게 한 가지 일만. LLM 출력은 스키마로 받기.
- 상태는 타입으로 엄격히, 리스트 누적은 리듀서, 큰 데이터는 ID만. 운영 체크포인터는 Postgres·Redis(`thread_id`로 서버 여러 대에서 이어 실행). 되돌릴 수 없는 노드(발송·DB 쓰기) 앞 `interrupt`. `recursion_limit`·재시도·토큰 예산 상한, 멱등성(외부 호출에 요청 ID), 진행 스트리밍.
- 품질: 트레이싱(LangSmith·OpenTelemetry), 평가 데이터셋으로 프롬프트·모델 변경마다 회귀, LLM 노드를 가짜 응답으로 바꿔 분기 로직만 결정적으로 테스트.

### CLI와 GUI
- 작성은 코드, 로컬 실행 `langgraph dev`, 디버깅은 LangGraph Studio(그래프 위 실행 경로·노드별 상태), 비용·평가는 LangSmith 화면, 테스트·평가 자동화와 배포는 CLI·CI.
- 숙련자일수록 재현성·자동화·AI 코딩 도구 궁합 때문에 CLI 비중이 크지만, 분기 많은 흐름과 평가 추이는 GUI로 본다.

### 개발 보조용으로는 과할 때
- 토큰은 "호출당 컨텍스트 × 호출 수"에서 나온다. 사람과 대화하며 고치는 긴 세션이 가장 큰 비용이라면 그래프로 바꿔도 줄지 않는다.
- 코딩 에이전트 도구가 이미 주는 것(프롬프트 캐시 자동 적용, 파일 도구, 권한 훅, 스킬)을 다시 만들어야 하고 API 별도 과금이 생긴다.
- 검토할 만한 때: 사람 없이 도는 무인 처리 서버, 팀 공용 서비스, 단계가 많고 되돌아가기·중간 저장이 필요한 흐름.

## 핵심 코드
```python
# LangGraph 최소 예: 검색 → 답변 → 검증, 실패하면 최대 3번 재검색
from typing import TypedDict
from langgraph.graph import StateGraph, END

class State(TypedDict):
    question: str
    docs: list[str]
    answer: str
    tries: int

def search(s: State):  return {"docs": my_search(s["question"]), "tries": s["tries"] + 1}
def generate(s: State): return {"answer": my_llm(s["question"], s["docs"])}
def route(s: State):
    if is_grounded(s["answer"], s["docs"]) or s["tries"] >= 3:
        return END                      # 분기는 코드로
    return "search"

g = StateGraph(State)
g.add_node("search", search)
g.add_node("generate", generate)
g.set_entry_point("search")
g.add_edge("search", "generate")
g.add_conditional_edges("generate", route)
app = g.compile()                       # 운영에선 checkpointer=PostgresSaver(...)
print(app.invoke({"question": "...", "docs": [], "answer": "", "tries": 0},
                 config={"recursion_limit": 20}))
```

```bash
langgraph dev        # 로컬 서버 + Studio 연결
langgraph build -t my-agent:latest   # 배포 이미지
kubectl apply -f deploy.yaml         # K8s 배포
```

## 주의할 점
- 멀티 에이전트로 쪼갤수록 토큰이 늘고 인계 손실이 생긴다. 넓게 나눠 찾는 일에는 효과가 크지만 단계끼리 의존이 강한 코딩 작업에는 덜 맞는다는 공개 사례가 많다.
- 메모리 체크포인터는 서버 재시작·다중 서버에서 상태를 잃는다.
- 프롬프트 캐시를 직접 쓰는 API에서는 캐시 지점을 잘못 잡으면 같은 내용을 매번 정가로 낸다.

## 참고
- LangGraph 공식 문서(Concepts: State, Checkpointers, Human-in-the-loop)
- Anthropic 엔지니어링 블로그: Building effective agents, multi-agent research system
