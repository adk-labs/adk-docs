---
catalog_title: AG-UI
catalog_description: 스트리밍, 상태 동기화, 에이전트형 액션을 지원하는 인터랙티브 채팅 UI를 구축합니다
catalog_icon: /integrations/assets/ag-ui.png
---

# ADK용 AG-UI 사용자 인터페이스

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python</span><span class="lst-typescript">TypeScript</span><span class="lst-go">Go</span><span class="lst-java">Java</span>
</div>

풍부하고 반응성이 뛰어난 UI를 통해 ADK 에이전트를 완성도 높은 애플리케이션으로 전환하세요.
[AG-UI](https://docs.ag-ui.com/)는 에이전트와 사용자 간의 스트리밍 이벤트, 클라이언트 상태,
양방향 통신을 처리하는 개방형 프로토콜입니다.

[AG-UI](https://github.com/ag-ui-protocol/ag-ui)는 모바일과 웹은 물론 명령줄(CLI)에 이르기까지
다양한 기술 스택에서 풍부한 클라이언트를 구현할 수 있도록 일관된 인터페이스를 제공합니다.
AG-UI를 지원하는 주요 클라이언트는 다음과 같습니다.

- [CopilotKit](https://copilotkit.ai)은 에이전트를 웹 애플리케이션과 긴밀하게 통합하기 위한 도구와 컴포넌트를 제공합니다.
- [Kotlin](https://github.com/ag-ui-protocol/ag-ui/tree/main/sdks/community/kotlin), [Java](https://github.com/ag-ui-protocol/ag-ui/tree/main/sdks/community/java), [Go](https://github.com/ag-ui-protocol/ag-ui/tree/main/sdks/community/go/example/client) 클라이언트 및 TypeScript 기반 [CLI 구현체](https://github.com/ag-ui-protocol/ag-ui/tree/main/apps/client-cli-example/src)

이 튜토리얼에서는 CopilotKit을 사용해 ADK 에이전트 기반의 샘플 앱을 만들고,
AG-UI가 지원하는 주요 기능을 살펴봅니다.

## 빠른 시작

먼저 ADK 에이전트와 간단한 웹 클라이언트로 구성된 샘플 애플리케이션을 생성합니다.

1. 앱을 생성합니다.

    ```bash
    npx copilotkit@latest create -f adk
    ```

2. Google API 키를 설정합니다.

    ```bash
    export GOOGLE_API_KEY="your-api-key"
    ```

3. 의존성을 설치하고 실행합니다.

    ```bash
    npm install && npm run dev
    ```

이 명령은 두 개의 서버를 시작합니다.

- **http://localhost:3000** - 웹 UI (브라우저에서 이 주소를 여세요)
- **http://localhost:8000** - ADK 에이전트 API (백엔드 전용)

브라우저에서 [http://localhost:3000](http://localhost:3000)을 열어 에이전트와 채팅해 보세요.

## 기능

### 채팅

채팅은 에이전트를 제공하는 친숙한 인터페이스이며, AG-UI는 사용자와 에이전트 간의 메시지 스트리밍을 처리합니다.

```tsx title="src/app/page.tsx"
<CopilotSidebar
  clickOutsideToClose={false}
  defaultOpen={true}
  labels={{
    title: "Popup Assistant",
    initial: "👋 Hi, there! You're chatting with an agent. This agent comes with a few tools to get you started..."
  }}
/>
```

채팅 UI에 대한 자세한 내용은 [CopilotKit 문서](https://docs.copilotkit.ai/adk/agentic-chat-ui)에서 확인하세요.

### 생성형 UI

AG-UI를 사용하면 도구 정보를 생성형 UI(Generative UI)와 공유하여 사용자에게 표시할 수 있습니다.

```tsx title="src/app/page.tsx"
useRenderToolCall(
  {
    name: "get_weather",
    description: "Get the weather for a given location.",
    parameters: [{ name: "location", type: "string", required: true }],
    render: ({ args }) => {
      return <WeatherCard location={args.location} themeColor={themeColor} />;
    },
  },
  [themeColor],
);
```

생성형 UI에 대한 자세한 내용은 [CopilotKit 문서](https://docs.copilotkit.ai/adk/generative-ui)에서 확인하세요.

### 공유 상태

ADK 에이전트는 상태(state)를 유지할 수 있으며, 이 상태를 에이전트와 UI 간에 동기화하면 강력하고 매끄러운 사용자 경험을 구현할 수 있습니다. 상태는 양방향으로 동기화되므로 사용자나 애플리케이션의 다른 영역에서 변경한 내용을 에이전트가 자동으로 인식합니다.

```tsx title="src/app/page.tsx"
const { state, setState } = useCoAgent<AgentState>({
  name: "my_agent",
  initialState: {
    proverbs: [
      "A journey of a thousand miles begins with a single step.",
    ],
  },
})
```

공유 상태에 대한 자세한 내용은 [CopilotKit 문서](https://docs.copilotkit.ai/adk/shared-state)에서 확인하세요.

## 리소스

AG-UI로 UI에 추가할 수 있는 다른 기능은 CopilotKit 문서를 참고하세요.

- [Display Components](https://docs.copilotkit.ai/google-adk/generative-ui/display)
- [Human in the Loop](https://docs.copilotkit.ai/adk/human-in-the-loop)
- [프런트엔드 액션 (Frontend Actions)](https://docs.copilotkit.ai/adk/frontend-actions)

또는 [AG-UI Dojo](https://dojo.ag-ui.com)에서 직접 체험해 보세요.
