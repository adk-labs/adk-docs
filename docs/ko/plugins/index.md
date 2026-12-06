# 플러그인

<div class="language-support-tag">
    <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v1.7.0</span><span class="lst-typescript">TypeScript v0.2.5</span><span class="lst-go">Go v0.4.0</span><span class="lst-java">Java v0.3.0</span><span class="lst-kotlin">Kotlin v0.7.0</span>
</div>

ADK(Agent Development Kit)의 플러그인은 콜백 훅(hook)을 사용하여 에이전트 워크플로 라이프사이클의 다양한 단계에서 실행될 수 있는 사용자 지정 코드 모듈입니다. 플러그인은 에이전트 워크플로 전반에 걸쳐 적용되는 기능에 사용합니다. 플러그인의 일반적인 활용 사례는 다음과 같습니다.

-   **로깅 및 추적**: 디버깅 및 성능 분석을 위해 에이전트, 도구 및 생성형 AI 모델 활동에 대한 자세한 로그를 생성합니다.
-   **정책 적용**: 특정 도구를 사용할 권한이 있는지 확인하고 권한이 없는 경우 실행을 방지하는 함수와 같은 보안 가드레일을 구현합니다.
-   **모니터링 및 측정 항목**: Prometheus 또는 [Google Cloud Observability](https://cloud.google.com/stackdriver/docs) (이전 Stackdriver)와 같은 모니터링 시스템에 토큰 사용량, 실행 시간 및 호출 횟수에 대한 측정 항목을 수집하고 내보냅니다.
-   **응답 캐싱**: 요청이 이전에 이루어졌는지 확인하여 비용이 많이 들거나 시간이 오래 걸리는 AI 모델 또는 도구 호출을 건너뛰고 캐시된 응답을 반환할 수 있습니다.
-   **요청 또는 응답 수정**: AI 모델 프롬프트에 정보를 동적으로 추가하거나 도구 출력 응답을 표준화합니다.

!!! tip "팁: 안전 기능에는 플러그인 사용"
    보안 가드레일과 정책을 구현할 때는 콜백보다 모듈성과 유연성이 높은 ADK 플러그인을 사용하는 것이 좋습니다. 자세한 내용은 [보안 가드레일을 위한 콜백 및 플러그인](/ko/safety/#callbacks-and-plugins-for-security-guardrails)을 참고하세요.

!!! tip "팁: ADK 통합"
    ADK용 사전 구축 플러그인 및 기타 통합 목록은 [도구 및 통합](/ko/integrations/)을 참고하세요.

## 플러그인 작동 방식

ADK 플러그인은 `BasePlugin` 클래스를 확장하며 에이전트 라이프사이클에서 플러그인이 실행되어야 하는 위치를 나타내는 하나 이상의 `callback` 메서드를 포함합니다. 에이전트의 `Runner` 클래스(Python의 경우 `App` 객체)에 플러그인을 등록하여 에이전트에 통합합니다. 에이전트 애플리케이션에서 플러그인을 트리거할 수 있는 방법과 위치에 대한 자세한 내용은 [플러그인 콜백 훅](#plugin-callback-hooks)을 참고하세요.

플러그인 기능은 ADK의 확장 가능한 아키텍처의 핵심 설계 요소인 [콜백](../callbacks/index.md)을 기반으로 합니다. 일반적인 에이전트 콜백은 *특정 작업*을 위해 *단일 에이전트, 단일 도구*에 구성되는 반면, 플러그인은 `Runner`(Python의 경우 `App`)에 *한 번* 등록되며 해당 콜백은 해당 러너가 관리하는 모든 에이전트, 도구 및 LLM 호출에 *전역적으로* 적용됩니다. 플러그인을 사용하면 관련 콜백 함수를 함께 묶어 워크플로 전체에서 사용할 수 있습니다. 따라서 플러그인은 전체 에이전트 애플리케이션에 걸쳐 있는 기능을 구현하는 데 이상적인 솔루션입니다.

## 사전 빌드된 플러그인

ADK에는 에이전트 워크플로에 즉시 추가할 수 있는 여러 플러그인이 포함되어 있습니다.

*   [**반영 및 재시도 도구**](/ko/integrations/reflect-and-retry/):
    도구 실패를 추적하고 도구 요청을 지능적으로 재시도합니다.
*   [**BigQuery 분석**](/ko/integrations/bigquery-agent-analytics/):
    BigQuery를 사용하여 에이전트 로깅 및 분석을 활성화합니다.
*   [**Model Armor**](/ko/integrations/model-armor/):
    Google Cloud Model Armor 템플릿을 기반으로 사용자 입력 및 모델 출력을 필터링합니다.
*   [**컨텍스트 필터**](https://github.com/google/adk-python/blob/main/src/google/adk/plugins/context_filter_plugin.py):
    생성형 AI 컨텍스트를 필터링하여 크기를 줄입니다.
*   [**전역 지침**](https://github.com/google/adk-python/blob/main/src/google/adk/plugins/global_instruction_plugin.py):
    앱 수준에서 전역 지침 기능을 제공하는 플러그인입니다.
*   [**아티팩트로 파일 저장**](https://github.com/google/adk-python/blob/main/src/google/adk/plugins/save_files_as_artifacts_plugin.py):
    사용자 메시지에 포함된 파일을 아티팩트로 저장합니다.
*   [**자동 트레이싱(Auto Tracing)**](https://github.com/google/adk-python/blob/main/src/google/adk/plugins/auto_tracing_plugin.py):
    에이전트 자체 패키지의 함수를 OpenTelemetry 스팬으로 래핑합니다.
*   [**멀티모달 도구 결과(Multimodal Tool Results)**](https://github.com/google/adk-python/blob/main/src/google/adk/plugins/multimodal_tool_results_plugin.py):
    함수 도구가 콘텐츠 파트를 모델에 직접 반환할 수 있도록 합니다.
*   [**로깅**](https://github.com/google/adk-python/blob/main/src/google/adk/plugins/logging_plugin.py):
    각 에이전트 워크플로 콜백 지점에서 중요한 정보를 로깅합니다.
*   [**디버그 로깅(Debug Logging)**](https://github.com/google/adk-python/blob/main/src/google/adk/plugins/debug_logging_plugin.py):
    각 호출에 대한 전체 디버그 정보를 YAML 파일로 캡처합니다.
*   [**모델 반영 및 재시도(Reflect and Retry Model)**](https://github.com/google/adk-python/blob/main/src/google/adk/plugins/_reflect_retry_model_plugin.py):
    잘못된 형식의 함수 호출과 같이 응답이 오류로 끝날 때 모델에 다시 시도하도록 요청합니다.
*   [**도구 호출 무결성(Tool Call Integrity)**](https://github.com/google/adk-python/blob/main/src/google/adk/plugins/_tool_call_integrity_plugin.py):
    세션에 저장된 각 함수 호출에 비밀 키로 서명하고 호출의 서명이 검증된 경우에만 도구를 실행합니다. 워크플로 노드로 실행되는 도구는 확인하지 않습니다.

에이전트를 위한 추가 기본 플러그인 및 서드파티 플러그인은 [ADK 통합](/ko/integrations/) 페이지를 확인하세요.

## 플러그인 정의 및 등록

이 섹션에서는 플러그인 클래스를 정의하고 에이전트 워크플로의 일부로 등록하는 방법을 설명합니다. 완전한 코드 예시는 저장소의 [플러그인 기본](https://github.com/google/adk-python/tree/main/contributing/samples/plugins/plugin_basic)을 참고하세요.

### 플러그인 클래스 생성

`BasePlugin` 클래스를 확장하고 다음 코드 예시에 표시된 대로 하나 이상의 `callback` 메서드를 추가하여 시작합니다.

=== "Python"

    ```py title="count_plugin.py"
    from google.adk.agents.base_agent import BaseAgent
    from google.adk.agents.callback_context import CallbackContext
    from google.adk.models.llm_request import LlmRequest
    from google.adk.plugins.base_plugin import BasePlugin

    class CountInvocationPlugin(BasePlugin):
        """A custom plugin that counts agent and tool invocations."""

        def __init__(self) -> None:
            """Initialize the plugin with counters."""
            super().__init__(name="count_invocation")
            self.agent_count: int = 0
            self.tool_count: int = 0
            self.llm_request_count: int = 0

        async def before_agent_callback(
            self, *, agent: BaseAgent, callback_context: CallbackContext
        ) -> None:
            """Count agent runs."""
            self.agent_count += 1
            print(f"[Plugin] Agent run count: {self.agent_count}")

        async def before_model_callback(
            self, *, callback_context: CallbackContext, llm_request: LlmRequest
        ) -> None:
            """Count LLM requests."""
            self.llm_request_count += 1
            print(f"[Plugin] LLM request count: {self.llm_request_count}")
    ```

=== "TypeScript"

    ```typescript title="count_plugin.ts"
    import { BaseAgent, BasePlugin, Context } from "@google/adk";
    import type { LlmRequest, LlmResponse } from "@google/adk";
    import type { Content } from "@google/genai";


    /**
     * A custom plugin that counts agent and tool invocations.
     */
    export class CountInvocationPlugin extends BasePlugin {
        public agentCount = 0;
        public toolCount = 0;
        public llmRequestCount = 0;

        constructor() {
            super("count_invocation");
        }

        /**
         * Count agent runs.
         */
        async beforeAgentCallback(
            agent: BaseAgent,
            context: Context
        ): Promise<Content | undefined> {
            this.agentCount++;
            console.log(`[Plugin] Agent run count: ${this.agentCount}`);
            return undefined;
        }

        /**
         * Count LLM requests.
         */
        async beforeModelCallback(
            context: Context,
            llmRequest: LlmRequest
        ): Promise<LlmResponse | undefined> {
            this.llmRequestCount++;
            console.log(`[Plugin] LLM request count: ${this.llmRequestCount}`);
            return undefined;
        }
    }
    ```

=== "Java"

    ```java title="CountInvocationPlugin.java"
    import com.google.adk.agents.BaseAgent;
    import com.google.adk.agents.CallbackContext;
    import com.google.adk.models.LlmRequest;
    import com.google.adk.models.LlmResponse;
    import com.google.adk.plugins.BasePlugin;
    import com.google.genai.types.Content;
    import io.reactivex.rxjava3.core.Maybe;

    /** A custom plugin that counts agent and tool invocations. */
    public class CountInvocationPlugin extends BasePlugin {
      public int agentCount = 0;
      public int toolCount = 0;
      public int llmRequestCount = 0;

      public CountInvocationPlugin() {
        super("count_invocation");
      }

      /** Count agent runs. */
      @Override
      public Maybe<Content> beforeAgentCallback(BaseAgent agent, CallbackContext callbackContext) {
        agentCount++;
        System.out.println("[Plugin] Agent run count: " + agentCount);
        return Maybe.empty();
      }

      /** Count LLM requests. */
      @Override
      public Maybe<LlmResponse> beforeModelCallback(
          CallbackContext callbackContext, LlmRequest.Builder llmRequest) {
        llmRequestCount++;
        System.out.println("[Plugin] LLM request count: " + llmRequestCount);
        return Maybe.empty();
      }
    }
    ```

=== "Go"

    ```go title="count_plugin.go"
    package main

    import (
    	"fmt"

    	"google.golang.org/adk/v2/agent"
    	"google.golang.org/adk/v2/model"
    	"google.golang.org/adk/v2/plugin"
        "google.golang.org/genai"
    )

    /**
     * A custom plugin that counts agent and tool invocations.
     */
    type CountInvocationPlugin struct {
    	AgentCount      int
    	ToolCount       int
    	LlmRequestCount int
    }

    func NewCountInvocationPlugin() (*plugin.Plugin, error) {
    	p := &CountInvocationPlugin{}
    	return plugin.New(plugin.Config{
    		Name:                "count_invocation",
    		BeforeAgentCallback: p.BeforeAgentCallback,
    		BeforeModelCallback: p.BeforeModelCallback,
    	})
    }

    /**
     * Count agent runs.
     */
    func (p *CountInvocationPlugin) BeforeAgentCallback(ctx agent.Context) (*genai.Content, error) {
    	p.AgentCount++
    	fmt.Printf("[Plugin] Agent run count: %d\n", p.AgentCount)
    	return nil, nil
    }

    /**
     * Count LLM requests.
     */
    func (p *CountInvocationPlugin) BeforeModelCallback(ctx agent.Context, req *model.LLMRequest) (*model.LLMResponse, error) {
    	p.LlmRequestCount++
    	fmt.Printf("[Plugin] LLM request count: %d\n", p.LlmRequestCount)
    	return nil, nil
    }
    ```

=== "Kotlin"

    ```kotlin
    --8<-- "examples/kotlin/snippets/plugins/CountInvocationPlugin.kt:create_plugin"
    ```

이 예시 코드는 에이전트 라이프사이클 동안 이러한 작업의 실행 횟수를 계산하기 위해 `before_agent_callback` 및 `before_model_callback`에 대한 콜백을 구현합니다.

### 플러그인 클래스 등록

`plugins` 매개변수를 사용하여 에이전트 초기화 시 `Runner` 클래스(Python의 경우 `App` 객체)의 일부로 플러그인 클래스를 등록하여 통합합니다. 이 매개변수로 여러 플러그인을 지정할 수 있습니다. 다음 코드 예시는 이전 섹션에서 정의된 `CountInvocationPlugin` 플러그인을 간단한 ADK 에이전트에 등록하는 방법을 보여줍니다.

!!! note "Python: `Runner(plugins=...)` 대신 `App(plugins=...)` 사용"

    Python에서 `Runner` 및 `InMemoryRunner`의 `plugins` 매개변수는 지원 중단되었으며 `DeprecationWarning`을 발생시킵니다. 대신 [`App`](../apps/index.md)에 `plugins`를 설정하고 해당 `App`을 `InMemoryRunner(app=app)`로 러너에 전달하세요. `plugins`와 `app`을 모두 전달하면 `ValueError`가 발생합니다.

=== "Python"

    ```py
    from google.adk.runners import InMemoryRunner
    from google.adk import Agent
    from google.adk.apps import App
    from google.adk.tools.tool_context import ToolContext
    from google.genai import types
    import asyncio

    # Import the plugin.
    from .count_plugin import CountInvocationPlugin

    async def hello_world(tool_context: ToolContext, query: str):
        print(f'Hello world: query is [{query}]')

    root_agent = Agent(
        model='gemini-flash-latest',
        name='hello_world',
        description='Prints hello world with user query.',
        instruction="""Use hello_world tool to print hello world and user query.
        """,
        tools=[hello_world],
    )

    app = App(
        name='test_app_with_plugin',
        root_agent=root_agent,

        # Add your plugin here. You can add multiple plugins.
        plugins=[CountInvocationPlugin()],
    )

    async def main():
        """Main entry point for the agent."""
        prompt = 'hello world'
        runner = InMemoryRunner(app=app)

        # The rest is the same as starting a regular ADK runner.
        session = await runner.session_service.create_session(
            user_id='user',
            app_name='test_app_with_plugin',
        )

        async for event in runner.run_async(
            user_id='user',
            session_id=session.id,
            new_message=types.Content(
                role='user', parts=[types.Part.from_text(text=prompt)]
            )
        ):
            print(f'** Got event from {event.author}')

    if __name__ == "__main__":
        asyncio.run(main())
    ```

=== "TypeScript"

    ```typescript
    import { InMemoryRunner, LlmAgent, FunctionTool } from "@google/adk";
    import type { Content } from "@google/genai";
    import { z } from "zod";

    // Import the plugin.
    import { CountInvocationPlugin } from "./count_plugin.ts";

    const HelloWorldInput = z.object({
        query: z.string().describe("The query string to print."),
    });

    async function helloWorld({ query }: z.infer<typeof HelloWorldInput>): Promise<{ result: string }> {
        const output = `Hello world: query is [${query}]`;
        console.log(output);
        // Tools should return a string or JSON-compatible object
        return { result: output };
    }

    const helloWorldTool = new FunctionTool({
        name: "hello_world",
        description: "Prints hello world with user query.",
        parameters: HelloWorldInput,
        execute: helloWorld,
    });

    const rootAgent = new LlmAgent({
        model: "gemini-flash-latest", // Preserved from your Python code
        name: "hello_world",
        description: "Prints hello world with user query.",
        instruction: `Use hello_world tool to print hello world and user query.`,
        tools: [helloWorldTool],
    });

    /**
    * Main entry point for the agent.
    */
    async function main(): Promise<void> {
        const prompt = "hello world";
        const runner = new InMemoryRunner({
            agent: rootAgent,
            appName: "test_app_with_plugin",

            // Add your plugin here. You can add multiple plugins.
            plugins: [new CountInvocationPlugin()],
        });

        // The rest is the same as starting a regular ADK runner.
        const session = await runner.sessionService.createSession({
            userId: "user",
            appName: "test_app_with_plugin",
        });

        // runAsync returns an async iterable stream in TypeScript
        const runStream = runner.runAsync({
            userId: "user",
            sessionId: session.id,
            newMessage: {
            role: "user",
            parts: [{ text: prompt }],
            },
        });

        // Use 'for await...of' to loop through the async stream
        for await (const event of runStream) {
            console.log(`** Got event from ${event.author}`);
        }
    }

    main();
    ```

=== "Java"

    ```java
    import com.google.adk.agents.LlmAgent;
    import com.google.adk.runner.InMemoryRunner;
    import com.google.adk.sessions.Session;
    import com.google.adk.tools.Annotations.Schema;
    import com.google.adk.tools.FunctionTool;
    import com.google.genai.types.Content;
    import com.google.genai.types.Part;
    import java.util.Collections;
    import java.util.List;
    import java.util.Map;

    // Import the plugin.
    // import com.example.CountInvocationPlugin;

    public class Main {

      public static class HelloTool {
        @Schema(name = "hello_world", description = "Prints hello world with user query.")
        public static Map<String, Object> helloWorld(
            @Schema(name = "query", description = "The query string to print.") String query) {
          String output = "Hello world: query is [" + query + "]";
          System.out.println(output);
          return Map.of("result", output);
        }
      }

      public static void main(String[] args) {
        LlmAgent rootAgent = LlmAgent.builder()
            .model("gemini-flash-latest")
            .name("hello_world")
            .description("Prints hello world with user query.")
            .instruction("Use hello_world tool to print hello world and user query.")
            .tools(FunctionTool.create(HelloTool.class, "helloWorld"))
            .build();

        // Add your plugin here. You can add multiple plugins.
        InMemoryRunner runner = new InMemoryRunner(
            rootAgent,
            "test_app_with_plugin",
            Collections.singletonList(new CountInvocationPlugin())
        );

        // The rest is the same as starting a regular ADK runner.
        Session session = runner.sessionService().createSession(
            "test_app_with_plugin",
            "user"
        ).blockingGet();

        String prompt = "hello world";
        Content newContent = Content.builder()
            .role("user")
            .parts(List.of(Part.builder().text(prompt).build()))
            .build();

        runner.runAsync(
            "user",
            session.id(),
            newContent
        ).blockingForEach(event -> {
             if (event.author() != null) {
                System.out.println("** Got event from " + event.author());
            }
        });
      }
    }
    ```

=== "Go"

    ```go
    package main

    import (
    	"context"
    	"fmt"
    	"log"

    	"google.golang.org/adk/v2/agent"
    	"google.golang.org/adk/v2/agent/llmagent"
    	"google.golang.org/adk/v2/model/gemini"
    	"google.golang.org/adk/v2/plugin"
    	"google.golang.org/adk/v2/runner"
    	"google.golang.org/adk/v2/session"
    	"google.golang.org/adk/v2/tool"
    	"google.golang.org/adk/v2/tool/functiontool"
    	"google.golang.org/genai"
    )

    type helloWorldArgs struct {
    	Query string `json:"query"`
    }

    type helloWorldResult struct {
    	Result string `json:"result"`
    }

    func helloWorld(ctx agent.Context, args helloWorldArgs) (helloWorldResult, error) {
    	output := fmt.Sprintf("Hello world: query is [%s]", args.Query)
    	fmt.Println(output)
    	return helloWorldResult{Result: output}, nil
    }

    func main() {
    	ctx := context.Background()
    	model, err := gemini.NewModel(ctx, "gemini-flash-latest", &genai.ClientConfig{})
    	if err != nil {
    		log.Fatalf("failed to create model: %v", err)
    	}

    	helloWorldTool, err := functiontool.New(functiontool.Config{
    		Name:        "hello_world",
    		Description: "Prints hello world with user query.",
    	}, helloWorld)
    	if err != nil {
    		log.Fatalf("failed to create tool: %v", err)
    	}

    	rootAgent, err := llmagent.New(llmagent.Config{
    		Model:       model,
    		Name:        "hello_world",
    		Description: "Prints hello world with user query.",
    		Instruction: "Use hello_world tool to print hello world and user query.",
    		Tools:       []tool.Tool{helloWorldTool},
    	})
    	if err != nil {
    		log.Fatalf("failed to create agent: %v", err)
    	}

    	// Create your plugin.
    	countPlugin, err := NewCountInvocationPlugin()
    	if err != nil {
    		log.Fatalf("failed to create plugin: %v", err)
    	}

    	sessionService := session.InMemoryService()
    	// Add your plugin here. You can add multiple plugins.
    	r, err := runner.New(runner.Config{
    		AppName:        "test_app_with_plugin",
    		Agent:          rootAgent,
    		SessionService: sessionService,
    		PluginConfig: runner.PluginConfig{
    			Plugins: []*plugin.Plugin{countPlugin},
    		},
    	})
    	if err != nil {
    		log.Fatalf("failed to create runner: %v", err)
    	}

    	// The rest is the same as starting a regular ADK runner.
    	sessResp, err := sessionService.Create(ctx, &session.CreateRequest{
    		AppName: "test_app_with_plugin",
    		UserID:  "user",
    	})
    	if err != nil {
    		log.Fatalf("failed to create session: %v", err)
    	}
    	sess := sessResp.Session

    	prompt := "hello world"
    	input := genai.NewContentFromText(prompt, genai.RoleUser)

    	for event, err := range r.Run(ctx, "user", sess.ID(), input, agent.RunConfig{}) {
    		if err != nil {
    			log.Printf("AGENT_ERROR: %v", err)
    			continue
    		}
    		if event.Author != "" {
    			fmt.Printf("** Got event from %s\n", event.Author)
    		}
    	}
    }
    ```

=== "Kotlin"

    ```kotlin
    --8<-- "examples/kotlin/snippets/plugins/CountInvocationPlugin.kt:register_plugin"
    ```

Python에서는 `--extra_plugins` 옵션을 사용하여 `adk web` 또는 `adk api_server`에 가져오기 경로(import path)를 전달함으로써 에이전트 코드를 변경하지 않고도 플러그인을 로드할 수 있습니다. ADK는 `App`에서 등록한 플러그인 뒤에 이를 추가합니다. 생성자가 `name` 인수를 허용하는 경우에만 클래스를 전달하고, 그렇지 않으면 모듈 수준에서 정의된 플러그인 인스턴스를 전달하세요. 둘 이상의 플러그인을 로드하려면 옵션을 반복하여 사용하세요.

```shell
adk web --extra_plugins=google.adk.plugins.LoggingPlugin /path/to/agents
```

### 플러그인으로 에이전트 실행

평소처럼 플러그인을 실행하면 됩니다. 다음은 명령줄에서 실행하는 방법입니다.

=== "Python"

    ```sh
    python3 -m path.to.main.py
    ```

=== "TypeScript"

    ```sh
    npx ts-node path.to.main.ts
    ```

=== "Java"

    ```sh
    ./mvnw -q clean compile exec:java -Dexec.mainClass="com.example.Main"
    ```

=== "Go"

    ```sh
    go run path/to/main.go
    ```

이전에 설명한 에이전트의 출력은 다음과 비슷해야 합니다.

```log
[Plugin] Agent run count: 1
[Plugin] LLM request count: 1
** Got event from hello_world
Hello world: query is [hello world]
** Got event from hello_world
[Plugin] LLM request count: 2
** Got event from hello_world
```


ADK 에이전트 실행에 대한 자세한 내용은 [에이전트 런타임](/ko/runtime/#ways-to-run-agents) 가이드를 참고하세요.

## 플러그인으로 워크플로 빌드

플러그인 콜백 훅은 에이전트의 실행 라이프사이클을 가로채고, 수정하고, 나아가 제어하는 로직을 구현하기 위한 메커니즘입니다. 각 훅은 플러그인 클래스에서 구현할 수 있는 특정 메서드로, 중요한 시점에 코드를 실행할 수 있습니다. 훅의 반환 값에 따라 다음과 같은 작동 모드를 사용할 수 있습니다.

-   **관찰**: 반환 값이 없는 훅(`None`)을 구현합니다. 이 방식은 로깅이나 측정항목 수집과 같은 작업에 사용되며, 에이전트 워크플로가 중단 없이 다음 단계로 진행되도록 합니다. 예를 들어 플러그인의 `after_tool_callback`을 사용하여 디버깅을 위해 모든 도구의 결과를 로깅할 수 있습니다.
-   **개입**: 훅을 구현하고 값을 반환합니다. 이 방식은 워크플로를 조기 종료(단축 실행)합니다. `Runner`는 처리를 중단하고 후속 플러그인과 모델 호출 등 원래 의도된 작업을 건너뛰며, 플러그인 콜백의 반환 값을 결과로 사용합니다. 대표적인 사용 사례는 캐시된 `LlmResponse`를 반환하도록 `before_model_callback`을 구현하여 중복되고 비용이 많이 드는 API 호출을 방지하는 것입니다.
-   **수정**: 훅을 구현하고 Context 객체를 수정합니다. 이 방식은 실행될 모듈의 동작을 중단하지 않으면서 해당 모듈에 전달될 컨텍스트 데이터를 수정할 수 있도록 합니다. 예를 들어 Model 객체 실행을 위해 표준화된 프롬프트 텍스트를 추가할 수 있습니다.

**주의:** 플러그인 콜백 함수는 객체 수준에서 구현된 콜백보다 우선합니다. 즉, 플러그인 수준 콜백 코드는 에이전트, 모델 또는 도구 객체 콜백이 실행되기 *전에* 실행됩니다. 또한 플러그인 수준 에이전트 콜백이 비어 있지 않은(`None`이 아닌) 응답을 반환하면 에이전트, 모델 또는 도구 수준 콜백은 *실행되지 않습니다* (건너뜀).

Python에서 둘 이상의 플러그인을 등록할 때는 다음 동작에 유의하세요.

-   **순서:** ADK는 `plugins` 목록에 플러그인이 나타나는 순서대로 각 콜백을 실행하며, `None` 이외의 값을 반환하는 첫 번째 플러그인에서 멈춥니다.
-   **이름:** 각 플러그인에는 고유한 `name`이 필요합니다. 이름이 같은 두 플러그인이 있으면 `Runner`가 생성될 때 `ValueError`가 발생하므로, 동일한 클래스의 각 인스턴스에 고유한 이름을 지정하세요.
-   **예외:** 플러그인 콜백에서 발생한 예외는 원래 예외를 `__cause__`로 가지는 `RuntimeError`로 코드에 도달합니다.
    `on_agent_error_callback` 및 `on_run_error_callback` 훅은 다르게 작동합니다.
    ADK는 모든 플러그인에서 이를 실행하며, 내부에서 발생한 예외는 다시 발생시키는 대신 로그에 기록합니다.

플러그인 설계는 코드 실행 계층 구조를 설정하고 전역 관심사를 로컬 에이전트 로직에서 분리합니다. 플러그인은 `PerformanceMonitoringPlugin`과 같이 직접 구현하는 상태 저장 *모듈*인 반면, 콜백 훅은 해당 모듈 내에서 실행되는 특정 *함수*입니다. 이 아키텍처는 다음과 같은 중요한 측면에서 표준 에이전트 콜백과 근본적으로 다릅니다.

-   **범위**: 플러그인 훅은 *전역적*입니다. `Runner`(Python의 경우 `App`)에 플러그인을 한 번 등록하면 해당 훅은 관리하는 모든 에이전트, 모델 및 도구에 보편적으로 적용됩니다. 반면 에이전트 콜백은 *로컬*이며 특정 에이전트 인스턴스에 개별적으로 구성됩니다.
-   **실행 순서**: 플러그인이 *우선*합니다. 특정 이벤트에 대해 플러그인 훅은 항상 해당 에이전트 콜백보다 먼저 실행됩니다. 이러한 시스템 동작 덕분에 플러그인은 보안 정책, 범용 캐싱, 애플리케이션 전반의 일관된 로깅과 같은 횡단 관심사(공통 기능)를 구현하기에 적합한 아키텍처 선택입니다.

### 에이전트 콜백 및 플러그인

이전 섹션에서 언급했듯이 플러그인과 에이전트 콜백 사이에는 기능적 유사성이 있습니다. 다음 표는 플러그인과 에이전트 콜백의 차이점을 더 자세히 비교합니다.

<table>
  <thead>
    <tr>
      <th></th>
      <th><strong>플러그인</strong></th>
      <th><strong>에이전트 콜백</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>범위</strong></td>
      <td><strong>전역</strong>: <code>Runner</code>의 모든 에이전트/도구/LLM에 적용됩니다.</td>
      <td><strong>로컬</strong>: 구성된 특정 에이전트 인스턴스에만 적용됩니다.</td>
    </tr>
    <tr>
      <td><strong>주요 사용 사례</strong></td>
      <td><strong>횡단 관심사(공통 기능)</strong>: 로깅, 정책, 모니터링, 전역 캐싱.</td>
      <td><strong>특정 에이전트 로직</strong>: 단일 에이전트의 동작 또는 상태 수정.</td>
    </tr>
    <tr>
      <td><strong>구성</strong></td>
      <td><code>Runner</code>(Python의 경우 <code>App</code>)에서 한 번 구성합니다.</td>
      <td>각 <code>BaseAgent</code> 인스턴스에서 개별적으로 구성합니다.</td>
    </tr>
    <tr>
      <td><strong>실행 순서</strong></td>
      <td>플러그인 콜백은 에이전트 콜백 <strong>전에</strong> 실행됩니다.</td>
      <td>에이전트 콜백은 플러그인 콜백 <strong>후에</strong> 실행됩니다.</td>
    </tr>
  </tbody>
</table>

## 플러그인 콜백 훅 { #plugin-callback-hooks }

플러그인 클래스에서 정의할 콜백 함수를 사용하여 플러그인이 호출되는 시기를 정의합니다. 콜백은 사용자 메시지가 수신될 때, `Runner`, `Agent`, `Model` 또는 `Tool`이 호출되기 전후, `Events`에 대해, 그리고 `Model` 또는 `Tool` 오류가 발생할 때 사용할 수 있습니다. Python에서는 `Agent`가 예외를 발생시킬 때와 실행 자체가 실패할 때에도 오류 콜백이 실행됩니다. 이러한 콜백은 에이전트, 모델 및 도구 클래스 내에 정의된 모든 콜백을 포함하며 우선합니다.

다음 다이어그램은 에이전트 워크플로 중에 플러그인 기능을 연결하고 실행할 수 있는 콜백 지점을 보여줍니다.

![ADK 플러그인 콜백 훅](../assets/workflow-plugin-hooks.svg)
**그림 1.** 플러그인 콜백 훅 위치를 포함한 ADK 에이전트 워크플로 다이어그램.

다음 섹션에서는 플러그인에 사용할 수 있는 콜백 훅에 대해 더 자세히 설명합니다.

-   [사용자 메시지 콜백](#user-message-callbacks)
-   [러너 시작 콜백](#runner-start-callbacks)
-   [에이전트 실행 콜백](#agent-execution-callbacks)
-   [모델 콜백](#model-callbacks)
-   [도구 콜백](#tool-callbacks)
-   [이벤트 콜백](#event-callbacks)
-   [러너 종료 콜백](#runner-end-callbacks)

### 사용자 메시지 콜백 { #user-message-callbacks }

*사용자 메시지* 콜백(`on_user_message_callback`)은 사용자가 메시지를 보낼 때 발생합니다. `on_user_message_callback`은 실행되는 첫 번째 훅으로, 초기 입력을 검사하거나 수정할 기회를 제공합니다.\

-   **실행 시점:** `runner.run()` 직후, 다른 처리 이전에 발생합니다.
-   **목적:** 사용자의 원시 입력을 검사하거나 수정하는 첫 번째 기회입니다.
-   **흐름 제어:** 사용자 원본 메시지를 **대체**할 `types.Content` 객체를 반환합니다.

다음 코드 예시는 이 콜백의 기본 구문을 보여줍니다.

=== "Python"

    ```py
    async def on_user_message_callback(
        self,
        *,
        invocation_context: InvocationContext,
        user_message: types.Content,
    ) -> Optional[types.Content]:
        ...
    ```

=== "TypeScript"

    ```typescript
    async onUserMessageCallback(
        invocationContext: InvocationContext,
        user_message: Content
    ): Promise<Content | undefined> {
      // Your implementation here
    }
    ```

=== "Java"

    ```java
    @Override
    public Maybe<Content> onUserMessageCallback(
      InvocationContext invocationContext, Content userMessage) {
      // Your implementation here
      return Maybe.empty();
    }
    ```

=== "Go"

    ```go
    func (p *MyPlugin) OnUserMessageCallback(ctx agent.InvocationContext, msg *genai.Content) (*genai.Content, error) {
      // Your implementation here
      return nil, nil
    }
    ```

### 러너 시작 콜백 { #runner-start-callbacks }

*러너 시작* 콜백(`before_run_callback`)은 `Runner` 객체가 잠재적으로 수정된 사용자 메시지를 받아 실행을 준비할 때 발생합니다. `before_run_callback`은 여기서 실행되어 에이전트 로직이 시작되기 전에 전역 설정을 허용합니다.

-   **실행 시점:** `on_user_message_callback` 이후 `Runner`가 실행을 준비하고 에이전트 로직이 시작되기 전에 발생합니다.
-   **목적:** 호출이 실행되기 전의 전역 설정 또는 초기화입니다.
-   **흐름 제어:** `types.Content` 객체를 반환하여 **실행을 중지**합니다. `Runner`가 조기에 종료되고 해당 콘텐츠를 결과로 하여 실행을 마칩니다. Python에서는 이 조기 종료가 `LlmAgent` 또는 `Workflow`를 포함한 모든 루트 에이전트에 적용됩니다. 정상적으로 진행하려면 `None`을 반환합니다.

다음 코드 예시는 이 콜백의 기본 구문을 보여줍니다.

=== "Python"

    ```py
    async def before_run_callback(
        self, *, invocation_context: InvocationContext
    ) -> Optional[types.Content]:
        ...
    ```

=== "TypeScript"

    ```typescript
    async beforeRunCallback(invocationContext: InvocationContext): Promise<Content | undefined> {
      // Your implementation here
    }
    ```

=== "Java"

    ```java
    @Override
    public Maybe<Content> beforeRunCallback(InvocationContext invocationContext) {
      // Your implementation here
      return Maybe.empty();
    }
    ```

=== "Go"

    ```go
    func (p *MyPlugin) BeforeRunCallback(ctx agent.InvocationContext) (*genai.Content, error) {
      // Your implementation here
      return nil, nil
    }
    ```

### 에이전트 실행 콜백 { #agent-execution-callbacks }

*에이전트 실행* 콜백(`before_agent`, `after_agent`)은 `Runner` 객체가 에이전트를 호출할 때 발생합니다. `before_agent_callback`은 에이전트의 주요 작업이 시작되기 직전에 실행됩니다. 주요 작업은 모델 또는 도구 호출을 포함할 수 있는 요청 처리의 전체 에이전트 프로세스를 포괄합니다. 에이전트가 모든 단계를 완료하고 결과를 준비한 후 `after_agent_callback`이 실행됩니다. Python에서는 에이전트 실행에서 예외가 발생하면 `after_agent_callback` 대신 `on_agent_error_callback(*, agent, callback_context, error)`이 실행됩니다. 이 콜백은 실패만 관찰하며 반환 값은 무시되고 원래 예외가 그대로 발생합니다.

**주의:** 이러한 콜백을 구현하는 플러그인은 에이전트 수준 콜백이 실행되기 *전에* 실행됩니다. 또한 플러그인 수준 에이전트 콜백이 `None` 또는 null 응답 이외의 다른 값을 반환하면 에이전트 수준 콜백은 *실행되지 않습니다* (건너뜀).

에이전트 객체의 일부로 정의된 에이전트 콜백에 대한 자세한 내용은 [콜백 유형](../callbacks/types-of-callbacks.md#agent-lifecycle-callbacks)을 참고하세요.

### 모델 콜백 { #model-callbacks }

모델 콜백 **(`before_model`, `after_model`, `on_model_error`)**은 모델 객체가 실행되기 전후 또는 모델 호출이 실패할 때 다음과 같이 발생합니다.

-   에이전트가 AI 모델을 호출해야 하는 경우 `before_model_callback`이 먼저 실행됩니다.
-   모델 호출이 성공하면 `after_model_callback`이 다음으로 실행됩니다.
-   모델 호출이 예외와 함께 실패하면 `on_model_error_callback`이 대신 트리거되어 정상적인 복구를 허용합니다.

**주의:** **`before_model`** 및 **`after_model`** 콜백 메서드를 구현하는 플러그인은 모델 수준 콜백이 실행되기 *전에* 실행됩니다. 또한 플러그인 수준 모델 콜백이 `None` 또는 null 응답 이외의 다른 값을 반환하면 모델 수준 콜백은 *실행되지 않습니다* (건너뜀).

#### 모델 오류 시 콜백 세부 정보

모델 객체에 대한 오류 시 콜백은 다음과 같이 작동합니다.

-   **실행 시점:** 모델 호출 중에 예외가 발생할 때.
-   **일반적인 사용 사례:** 정상적인 오류 처리, 특정 오류 로깅 또는 "AI 서비스는 현재 사용할 수 없습니다."와 같은 대체 응답 반환.
-   **흐름 제어:**
    -   `LlmResponse` 객체를 반환하여 **예외를 억제**하고 대체 결과를 제공합니다.
    -   `None`을 반환하여 원래 예외가 발생하도록 허용합니다.

**참고**: 모델 객체의 실행이 `LlmResponse`를 반환하면 시스템은 실행 흐름을 재개하고 `after_model_callback`이 정상적으로 트리ガー됩니다.

다음 코드 예시는 이 콜백의 기본 구문을 보여줍니다.

=== "Python"

    ```py
    async def on_model_error_callback(
        self,
        *,
        callback_context: CallbackContext,
        llm_request: LlmRequest,
        error: Exception,
    ) -> Optional[LlmResponse]:
        ...
    ```

=== "TypeScript"

    ```typescript
    async onModelErrorCallback(
        context: Context,
        llmRequest: LlmRequest,
        error: Error
    ): Promise<LlmResponse | undefined> {
        // Your implementation here
    }
    ```

=== "Java"

    ```java
    @Override
    public Maybe<LlmResponse> onModelErrorCallback(
      CallbackContext callbackContext, LlmRequest.Builder llmRequest, Throwable error) {
      // Your implementation here
      return Maybe.empty();
    }
    ```

=== "Go"

    ```go
    func (p *MyPlugin) OnModelErrorCallback(ctx agent.Context, req *model.LLMRequest, err error) (*model.LLMResponse, error) {
      // Your implementation here
      return nil, nil
    }
    ```

### 도구 콜백 { #tool-callbacks }

플러그인에 대한 도구 콜백 **(`before_tool`, `after_tool`, `on_tool_error`)**은 도구 실행 전후 또는 오류 발생 시 다음과 같이 발생합니다.

-   에이전트가 도구를 실행하면 `before_tool_callback`이 먼저 실행됩니다.
-   도구가 성공적으로 실행되면 `after_tool_callback`이 다음으로 실행됩니다.
-   도구가 예외를 발생시키면 `on_tool_error_callback`이 대신 트리거되어 실패를 처리할 기회를 제공합니다. `on_tool_error_callback`이 dict를 반환하면 `after_tool_callback`이 정상적으로 트리ガー됩니다.

**주의:** 이러한 콜백을 구현하는 플러그인은 도구 수준 콜백이 실행되기 *전에* 실행됩니다. 또한 플러그인 수준 도구 콜백이 `None` 또는 null 응답 이외의 다른 값을 반환하면 도구 수준 콜백은 *실행되지 않습니다* (건너뜀).

#### 도구 오류 시 콜백 세부 정보

도구 객체에 대한 오류 시 콜백은 다음과 같이 작동합니다.

-   **실행 시점:** 도구의 `run` 메서드 실행 중에 예외가 발생할 때.
-   **목적:** 특정 도구 예외(`APIError`와 같은)를 포착하고, 실패를 로깅하고, LLM에 사용자 친화적인 오류 메시지를 다시 제공합니다.
-   **흐름 제어:** `dict`를 반환하여 **예외를 억제**하고 대체 결과를 제공합니다. `None`을 반환하여 원래 예외가 발생하도록 허용합니다.

**참고**: `dict`를 반환하면 실행 흐름이 재개되고 `after_tool_callback`이 정상적으로 트리ガー됩니다.

다음 코드 예시는 이 콜백의 기본 구문을 보여줍니다.

=== "Python"
    ```py
    async def on_tool_error_callback(
        self,
        *,
        tool: BaseTool,
        tool_args: dict[str, Any],
        tool_context: ToolContext,
        error: Exception,
    ) -> Optional[dict]:
        ...
    ```

=== "TypeScript"

    ```typescript
    async onToolErrorCallback(
        tool: BaseTool,
        toolArgs: { [key: string]: any },
        context: Context,
        error: Error
    ): Promise<{ [key:string]: any } | undefined> {
        // Your implementation here
    }
    ```

=== "Java"

    ```java
    @Override
    public Maybe<Map<String, Object>> onToolErrorCallback(
      BaseTool tool, Map<String, Object> toolArgs, ToolContext toolContext, Throwable error) {
      // Your implementation here
      return Maybe.empty();
    }
    ```

=== "Go"

    ```go
    func (p *MyPlugin) OnToolErrorCallback(ctx agent.Context, t tool.Tool, args map[string]any, err error) (map[string]any, error) {
      // Your implementation here
      return nil, nil
    }
    ```

### 이벤트 콜백 { #event-callbacks }

*이벤트 콜백*(`on_event_callback`)은 에이전트가 텍스트 응답 또는 도구 호출 결과와 같은 출력을 생성할 때 `Event` 객체로 출력할 때 발생합니다. `on_event_callback`은 각 이벤트에 대해 실행되어 클라이언트에 스트리밍되기 전에 이벤트를 수정할 수 있도록 합니다.

-   **실행 시점:** 에이전트가 `Event`를 생성한 후 사용자에게 보내기 전에. 에이전트 실행은 여러 이벤트를 생성할 수 있습니다.
-   **목적:** 이벤트 수정 또는 보강(예: 메타데이터 추가) 또는 특정 이벤트에 따라 부작용 트리거에 유용합니다.
-   **흐름 제어:** 원본 이벤트를 **재정의**할 `Event` 객체를 반환합니다. Python에서 ADK는 반환된 이벤트를 원본 이벤트에 병합합니다. 즉, 설정한 필드만 적용되며 `id`, `invocation_id`, `timestamp`는 항상 원본 이벤트에서 가져옵니다.

다음 코드 예시는 이 콜백의 기본 구문을 보여줍니다.

=== "Python"

    ```py
    async def on_event_callback(
        self, *, invocation_context: InvocationContext, event: Event
    ) -> Optional[Event]:
        ...
    ```

=== "TypeScript"

    ```typescript
    async onEventCallback(
        invocationContext: InvocationContext,
        event: Event
    ): Promise<Event | undefined> {
        // Your implementation here
    }
    ```

=== "Java"

    ```java
    @Override
    public Maybe<Event> onEventCallback(InvocationContext invocationContext, Event event) {
      // Your implementation here
      return Maybe.empty();
    }
    ```

=== "Go"

    ```go
    func (p *MyPlugin) OnEventCallback(ctx agent.InvocationContext, event *session.Event) (*session.Event, error) {
      // Your implementation here
      return nil, nil
    }
    ```

### 러너 종료 콜백 { #runner-end-callbacks }

*러너 종료* 콜백 **(`after_run_callback`)**은 에이전트가 전체 프로세스를 완료하고 모든 이벤트가 처리된 뒤 `Runner`가 실행을 마칠 때 발생합니다. `after_run_callback`은 정리 및 최종 보고에 적합한 마지막 훅입니다.

-   **실행 시점:** `Runner`가 요청 실행을 완전히 완료한 후.
-   **목적:** 연결 닫기 또는 로그 및 측정항목 데이터 마무리와 같은 전역 정리 작업에 적합합니다.
-   **흐름 제어:** 이 콜백은 정리(teardown) 전용이며 최종 결과를 변경할 수 없습니다.

다음 코드 예시는 이 콜백의 기본 구문을 보여줍니다.

=== "Python"

    ```py
    async def after_run_callback(
        self, *, invocation_context: InvocationContext
    ) -> None:
        ...
    ```

=== "TypeScript"

    ```typescript
    async afterRunCallback(invocationContext: InvocationContext): Promise<void> {
        // Your implementation here
    }
    ```

=== "Java"

    ```java
    @Override
    public Completable afterRunCallback(InvocationContext invocationContext) {
      // Your implementation here
      return Completable.complete();
    }
    ```

=== "Go"

    ```go
    func (p *MyPlugin) AfterRunCallback(ctx agent.InvocationContext) {
      // Your implementation here
    }
    ```

Python에서 ADK는 플러그인에 두 가지 라이프사이클 이벤트를 추가로 알립니다.

-   **`on_run_error_callback(*, invocation_context, error)`**: 처리되지 않은 예외로 인해 실행이 실패할 때 `after_run_callback` 대신 실행됩니다. 이 콜백은 실패만 관찰하며 반환 값은 무시되고 원래 예외가 그대로 발생합니다.
-   **`close()`**: 실행당 한 번이 아니라 `await runner.close()`로 `Runner`를 닫을 때 플러그인당 한 번 실행됩니다. HTTP 클라이언트나 측정항목 내보내기(exporter)와 같이 플러그인이 소유한 리소스를 해제하는 데 사용하세요. 각 `close()` 호출은 러너의 `plugin_close_timeout`(기본값 5초)으로 제한됩니다.

Go에서는 프로세스가 종료되기 전에 플러시해야 하는 버퍼링된 내보내기(exporter)와 같이 플러그인이 소유한 리소스를 해제하려면 `plugin.Config`에 `CloseFunc`를 설정하세요. `Runner`가 이를 대신 호출해 주지 않으므로 애플리케이션이 종료될 때 플러그인의 `Close` 메서드를 직접 호출해야 합니다. ADK Go는 `runner.PluginConfig.CloseTimeout`을 강제하지 않으므로 느린 정리 작업은 `CloseFunc` 내부에서 직접 제한 시간을 설정하세요.

```go
p, err := plugin.New(plugin.Config{
	Name: "my_plugin",
	CloseFunc: func() error {
		// Flush buffers and release clients here.
		return nil
	},
})
if err != nil {
	log.Fatal(err)
}
defer p.Close()
```

## 다음 단계

ADK 프로젝트에 플러그인을 개발하고 적용하기 위한 다음 리소스를 확인하세요.

-   더 많은 ADK 플러그인 코드 예시는 [ADK Samples 저장소](https://github.com/google/adk-samples)를 참고하세요.
-   보안 목적으로 플러그인을 적용하는 방법에 대한 정보는 [보안 가드레일을 위한 콜백 및 플러그인](/ko/safety/#callbacks-and-plugins-for-security-guardrails)을 참고하세요.
