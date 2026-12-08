---
catalog_title: LangGraph
catalog_description: 컴파일된 상태 그래프를 단일 턴 또는 멀티 턴 ADK 에이전트로 실행합니다
catalog_icon: /integrations/assets/adk.png
catalog_tags: ["connectors"]
---

# ADK용 LangGraph 에이전트

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v0.1.0</span><span class="lst-typescript">TypeScript v2.3.0</span>
</div>

ADK의 `LangGraphAgent` 클래스를 사용하면 컴파일된 [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview) 상태 그래프를 ADK `BaseAgent`로 어댑팅할 수 있습니다. 기존 LangGraph 그래프를 ADK 애플리케이션 내부에서 실행하고, ADK 세션 메시지를 그래프에 전달하며, 그래프의 최종 응답을 ADK 이벤트로 반환할 수 있습니다.

`LangGraphAgent`는 `BaseAgent`를 상속하므로 컴파일된 그래프를 독립 실행형 루트 에이전트로 배포하거나, ADK 오케스트레이터에서 서브 에이전트로 작업을 위임하거나, [ADK 워크플로](/ko/workflows/) 내부에 포함할 수 있습니다.

## 사용 사례

- **기존 LangGraph 그래프 재사용**: 그래프 노드, 엣지 또는 상태 리듀서를 다시 작성하지 않고도 컴파일된 LangGraph 워크플로를 ADK 내부에서 실행합니다.
- **멀티 에이전트 오케스트레이션**: ADK `Agent` 또는 워크플로 에이전트에 `LangGraphAgent`를 서브 에이전트로 연결하여, ADK가 라우팅을 담당하고 LangGraph가 특화된 그래프 실행을 처리하도록 구성합니다.
- **상태 유지 멀티 턴 대화**: LangGraph 체크포인터를 연결해 여러 턴에 걸쳐 그래프 상태를 유지하거나, 체크포인터를 구성하지 않은 경우 ADK가 세션 이벤트에서 대화 히스토리를 재생(replay)하도록 합니다.

## 사전 요구 사항

시작하기 전에 다음 항목이 준비되어 있는지 확인하세요.

- ADK Python의 경우 Python 3.11 이상, ADK TypeScript의 경우 Node.js 24.13.0 이상
- `GOOGLE_API_KEY`로 내보낸(export) [Gemini API 키](https://aistudio.google.com/app/apikey), 또는 LangChain에서 지원하는 다른 채팅 모델의 자격 증명

## 설치

`LangGraphAgent` 클래스는 ADK Python 및 ADK TypeScript에 내장되어 있습니다. 해당 ADK 패키지와 함께 LangGraph 및 LangChain 채팅 모델 공급자 패키지를 설치하세요.

=== "Python"

    ```bash
    pip install "google-adk>=2.15.0" "langgraph>=1.0.10,<2" \
        "langgraph-checkpoint>=4.1.1,<5" langchain-google-genai
    ```

    `pip install "google-adk[extensions]>=2.15.0"` 명령으로 ADK `extensions` 추가 옵션을 통해 LangGraph 의존성을 설치할 수도 있으며, `langchain-google-genai`와 같은 채팅 모델 공급자 패키지도 함께 설치해야 합니다. ADK Python에서 LangGraph는 선택적 의존성이므로 `google.adk.agents`가 아닌 `google.adk.agents.langgraph_agent`에서 `LangGraphAgent`를 직접 임포트하세요.

=== "TypeScript"

    ```bash
    npm install @google/adk@^2.3.0 @langchain/langgraph \
        @langchain/core @langchain/google
    ```

## 에이전트와 함께 사용하기

`messages` 필드를 포함하는 상태(state)로 LangGraph 그래프를 빌드하고 컴파일한 다음, 컴파일된 그래프를 `LangGraphAgent`에 전달하세요.

### 기본 설정

인메모리 체크포인터로 단일 노드 LangGraph 그래프를 컴파일하고 ADK 루트 에이전트로 제공합니다.

=== "Python"

    ```python
    from google.adk.agents.langgraph_agent import LangGraphAgent
    from langchain_google_genai import ChatGoogleGenerativeAI
    from langgraph.checkpoint.memory import InMemorySaver
    from langgraph.graph import END, MessagesState, START, StateGraph

    model = ChatGoogleGenerativeAI(model="gemini-flash-latest")


    def assistant_node(state: MessagesState) -> dict:
        response = model.invoke(state["messages"])
        return {"messages": [response]}


    builder = StateGraph(MessagesState)
    builder.add_node("assistant", assistant_node)
    builder.add_edge(START, "assistant")
    builder.add_edge("assistant", END)

    graph = builder.compile(checkpointer=InMemorySaver())

    root_agent = LangGraphAgent(
        name="langgraph_assistant",
        description="Answers user questions using a compiled LangGraph workflow.",
        instruction="You are a helpful assistant.",
        graph=graph,
    )
    ```

=== "TypeScript"

    ```typescript
    import { type CompiledGraphLike, LangGraphAgent } from "@google/adk";
    import { ChatGoogle } from "@langchain/google/node";
    import {
      END,
      MemorySaver,
      MessagesValue,
      START,
      StateGraph,
      StateSchema,
    } from "@langchain/langgraph";

    const State = new StateSchema({
      messages: MessagesValue,
    });

    const model = new ChatGoogle({
      model: "gemini-flash-latest",
    });

    const graph = new StateGraph(State)
      .addNode("assistant", async (state) => {
        const response = await model.invoke(state.messages);
        return { messages: [response] };
      })
      .addEdge(START, "assistant")
      .addEdge("assistant", END)
      .compile({ checkpointer: new MemorySaver() });

    const rootAgent = new LangGraphAgent({
      name: "langgraph_assistant",
      description: "Answers user questions using a compiled LangGraph workflow.",
      instruction: "You are a helpful assistant.",
      // CompiledStateGraph is compatible at runtime, but its generic invoke
      // signature requires a CompiledGraphLike assertion in TypeScript.
      graph: graph as unknown as CompiledGraphLike,
    });

    export { rootAgent };
    ```

### 서브 에이전트로 사용하기

상위 ADK 에이전트에서 `LangGraphAgent`로 특화된 요청을 위임할 수 있습니다. 상위 에이전트가 일치하는 요청을 LangGraph 서브 에이전트로 올바르게 라우팅할 수 있도록 명확한 `description`을 지정하세요.

=== "Python"

    ```python
    from google.adk.agents import Agent
    from google.adk.agents.langgraph_agent import LangGraphAgent
    from langchain_google_genai import ChatGoogleGenerativeAI
    from langgraph.checkpoint.memory import InMemorySaver
    from langgraph.graph import END, MessagesState, START, StateGraph

    model = ChatGoogleGenerativeAI(model="gemini-flash-latest")


    def draft_node(state: MessagesState) -> dict:
        response = model.invoke(state["messages"])
        return {"messages": [response]}


    builder = StateGraph(MessagesState)
    builder.add_node("draft", draft_node)
    builder.add_edge(START, "draft")
    builder.add_edge("draft", END)

    research_agent = LangGraphAgent(
        name="research_graph_agent",
        description="Synthesizes research notes into structured summaries.",
        instruction="Summarize the user's topic clearly and concisely.",
        graph=builder.compile(checkpointer=InMemorySaver()),
    )

    root_agent = Agent(
        model="gemini-flash-latest",
        name="coordinator_agent",
        instruction=(
            "Route research summary requests to research_graph_agent. "
            "Answer general questions directly."
        ),
        sub_agents=[research_agent],
    )
    ```

=== "TypeScript"

    ```typescript
    import { type CompiledGraphLike, LangGraphAgent, LlmAgent } from "@google/adk";
    import { ChatGoogle } from "@langchain/google/node";
    import {
      END,
      MemorySaver,
      MessagesValue,
      START,
      StateGraph,
      StateSchema,
    } from "@langchain/langgraph";

    const State = new StateSchema({
      messages: MessagesValue,
    });

    const model = new ChatGoogle({
      model: "gemini-flash-latest",
    });

    const researchGraph = new StateGraph(State)
      .addNode("draft", async (state) => {
        const response = await model.invoke(state.messages);
        return { messages: [response] };
      })
      .addEdge(START, "draft")
      .addEdge("draft", END)
      .compile({ checkpointer: new MemorySaver() });

    const researchAgent = new LangGraphAgent({
      name: "research_graph_agent",
      description: "Synthesizes research notes into structured summaries.",
      instruction: "Summarize the user's topic clearly and concisely.",
      graph: researchGraph as unknown as CompiledGraphLike,
    });

    const rootAgent = new LlmAgent({
      model: "gemini-flash-latest",
      name: "coordinator_agent",
      instruction:
        "Route research summary requests to research_graph_agent. " +
        "Answer general questions directly.",
      subAgents: [researchAgent],
    });

    export { rootAgent };
    ```

## 동작 방식

각 턴(turn)이 실행되는 동안 `LangGraphAgent`는 다음 네 단계를 거쳐 ADK [세션](/ko/sessions/)과 LangGraph 그래프 상태를 연결합니다.

1. **스레드 ID 도출**: 에이전트는 활성 ADK 세션으로부터 도출된 `configurable.thread_id`를 포함하여 LangGraph 실행 가능(runnable) 구성을 생성합니다.
2. **시스템 지침(instruction) 앞에 추가**: `instruction`을 구성했고 현재 스레드에 대해 그래프에 저장된 메시지가 아직 없는 경우, 에이전트는 `instruction`이 포함된 시스템 메시지를 맨 앞에 추가합니다. 체크포인터에 해당 스레드의 이전 메시지가 이미 저장되어 있다면 `instruction`을 다시 전송하지 않습니다.
3. **세션 메시지 선택**:
   - **체크포인터가 있는 경우**: 에이전트는 LangGraph가 이전 턴을 영구 저장한다고 가정하고, 상위 코디네이터의 위임 이벤트처럼 끝에 위치한 비사용자(non-user) 이벤트를 건너뛴 뒤 가장 최근의 연속된 사용자 메시지만 전송합니다.
   - **체크포인터가 없는 경우**: 에이전트는 ADK 세션 이벤트 목록에서 모든 사용자 메시지와 이 `LangGraphAgent`가 작성한 모든 이전 응답을 재생(replay)합니다. 상위 코디네이터와 같은 다른 에이전트가 작성한 이벤트는 제외합니다.
4. **그래프 호출(invocation) 및 ADK 이벤트 생성**: 에이전트는 `{ "messages": messages }`와 실행 가능 구성을 전달해 컴파일된 그래프를 호출하고, 반환된 `messages` 목록의 마지막 메시지에서 텍스트를 추출한 뒤, 해당 에이전트가 작성한 단일 ADK `Event`를 생성(yield)합니다.

### 체크포인터와 스레드 격리

인메모리 또는 데이터베이스 기반 체크포인터 같은 LangGraph 체크포인터와 함께 그래프를 컴파일하면, ADK는 각 세션을 LangGraph 스레드 ID에 매핑합니다.

- **Python**: 세션 ID가 동일하더라도 앱과 사용자 간에 체크포인트 스레드가 격리되도록 ADK가 `(app_name, user_id, session_id)`를 SHA-256으로 해싱하여 `configurable.thread_id`를 자동으로 도출합니다.
- **TypeScript**: ADK가 `session.id`를 `configurable.thread_id`로 직접 전달합니다. 영구 체크포인터 백엔드를 공유하는 경우 세션 ID가 사용자와 애플리케이션 전체에서 고유한지 확인하세요.

!!! warning "Python의 영구 체크포인터"

    Python에서 영구 LangGraph 체크포인터를 사용할 때는 `google-adk[extensions]`에 포함된 `langgraph-checkpoint>=4.1.1`을 설치하고, LangGraph를 임포트하여 그래프를 컴파일하기 전에 환경 변수 `LANGGRAPH_STRICT_MSGPACK=true`를 설정하세요. 이 환경 변수는 저장된 체크포인트에 대해 LangGraph의 엄격한 msgpack 역직렬화 허용 목록을 활성화합니다. 체크포인터 설정 및 직렬화에 대한 자세한 내용은 [LangGraph 영속성(persistence) 문서](https://docs.langchain.com/oss/python/langgraph/persistence)를 참고하세요.

## 구성 옵션

`LangGraphAgent`를 인스턴스화할 때 다음 옵션을 사용하세요.

=== "Python"

    | 옵션 | 타입 | 기본값 | 설명 |
    | :--- | :--- | :--- | :--- |
    | `name`{ style="white-space: nowrap" } | `str` | 필수 | 에이전트 트리 내 고유 에이전트 식별자입니다. 유효한 식별자여야 하며 `"user"`는 사용할 수 없습니다. |
    | `graph`{ style="white-space: nowrap" } | `CompiledStateGraph`{ style="white-space: nowrap" } | 필수 | `messages` 상태 키를 가진 컴파일된 LangGraph 그래프입니다. |
    | `instruction`{ style="white-space: nowrap" } | `str` | `""` | 그래프 상태에 기존 메시지가 없을 때 시스템 메시지로 맨 앞에 추가되는 시스템 지침입니다. |
    | `description`{ style="white-space: nowrap" } | `str` | `""` | 에이전트 기능에 대한 짧은 요약으로, 상위 에이전트가 위임 여부를 결정할 때 사용합니다. |

    `LangGraphAgent` 클래스는 `sub_agents`, `before_agent_callback`, `after_agent_callback` 등 표준 `BaseAgent` 옵션도 지원합니다.

=== "TypeScript"

    | 옵션 | 타입 | 기본값 | 설명 |
    | :--- | :--- | :--- | :--- |
    | `name`{ style="white-space: nowrap" } | `string` | 필수 | 에이전트 트리 내 고유 에이전트 식별자입니다. 유효한 식별자여야 하며 `"user"`는 사용할 수 없습니다. |
    | `graph`{ style="white-space: nowrap" } | `CompiledGraphLike`{ style="white-space: nowrap" } | 필수 | `messages` 상태 키를 가진 컴파일된 LangGraph 그래프입니다. `@langchain/langgraph`의 `CompiledStateGraph`를 `CompiledGraphLike`로 타입 단언하세요. |
    | `instruction`{ style="white-space: nowrap" } | `string` | `""` | 그래프 상태에 기존 메시지가 없을 때 시스템 메시지로 맨 앞에 추가되는 시스템 지침입니다. |
    | `description`{ style="white-space: nowrap" } | `string` | `""` | 에이전트 기능에 대한 짧은 요약으로, 상위 에이전트가 위임 여부를 결정할 때 사용합니다. |

    `LangGraphAgent` 클래스는 `subAgents`, `beforeAgentCallback`, `afterAgentCallback` 등 표준 `BaseAgent` 옵션도 지원합니다.

## 제한 사항

`LangGraphAgent`를 사용하기 전에 다음 제한 사항을 확인하세요.

- **텍스트 전용, 비실시간(non-live) 실행**: `LangGraphAgent` 클래스는 각 ADK 세션 이벤트의 첫 번째 파트인 `parts[0]`의 텍스트만 그래프로 전송하고, 최종 반환된 메시지에서도 텍스트 콘텐츠만 추출합니다. 이미지나 오디오 같은 비텍스트 멀티모달 파트와 양방향 실시간 스트리밍은 지원하지 않으며, 비텍스트 입력은 유효성 검사 오류를 발생시킬 수 있습니다.
- **턴당 단일 최종 이벤트**: 중간 LangGraph 노드 단계와 도구 호출은 그래프 호출 내부에서 실행되며, 에이전트가 이를 별도의 ADK 이벤트로 스트리밍하지 않습니다.
- **비어 있지 않은 `messages` 출력 필수**: 컴파일된 그래프는 출력 `messages` 목록에 최소 하나 이상의 메시지를 반환해야 합니다.

## 추가 리소스

- [LangGraph Python 문서](https://docs.langchain.com/oss/python/langgraph/overview)
- [LangGraph JavaScript 및 TypeScript 문서](https://docs.langchain.com/oss/javascript/langgraph/overview)
- [LangGraph 영속성 및 체크포인터 (Python)](https://docs.langchain.com/oss/python/langgraph/persistence)
- [LangGraph 영속성 및 체크포인터 (TypeScript)](https://docs.langchain.com/oss/javascript/langgraph/persistence)
- [PyPI의 LangGraph](https://pypi.org/project/langgraph/)
- [GitHub의 LangGraph (Python)](https://github.com/langchain-ai/langgraph)
- [GitHub의 LangGraph.js (TypeScript)](https://github.com/langchain-ai/langgraphjs)
- [ADK TypeScript `LangGraphAgent` API 레퍼런스](/ko/api-reference/typescript/classes/LangGraphAgent.html)
- [ADK 에이전트 개요](/ko/agents/)
