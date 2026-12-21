# ADK 에이전트를 위한 Google Gemini 모델

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v0.1.0</span><span class="lst-typescript">TypeScript v0.2.0</span><span class="lst-go">Go v0.1.0</span><span class="lst-java">Java v0.2.0</span><span class="lst-kotlin">Kotlin v0.1.0</span>
</div>

ADK는 다양한 기능을 제공하는 강력한 Gemini 계열의 생성형 AI 모델을 지원합니다.
ADK는 [코드 실행](/ko/integrations/code-execution/),
[Google Search](/ko/integrations/google-search/),
[컨텍스트 캐싱](/ko/context/caching/),
[컴퓨터 사용](/ko/integrations/computer-use/),
[Interactions API](#interactions-api),
및 [Gemini Decisions API](#decisions-api)를 비롯해 여러 Gemini 기능을 지원합니다.

## 시작하기

다음 코드 예제는 에이전트에서 Gemini 모델을 사용하는 기본 구현을 보여줍니다.

=== "Python"

    ```python
    from google.adk.agents import LlmAgent

    # --- Example using a stable Gemini Flash model ---
    agent_gemini_flash = LlmAgent(
        # Use the latest stable Flash model identifier
        model="gemini-flash-latest",
        name="gemini_flash_agent",
        instruction="You are a fast and helpful Gemini assistant.",
        # ... other agent parameters
    )
    ```

=== "TypeScript"

    ```typescript
    import {LlmAgent} from '@google/adk';

    // --- Example #2: using a powerful Gemini Pro model with API Key in model ---
    export const rootAgent = new LlmAgent({
      name: 'hello_time_agent',
      model: 'gemini-flash-latest',
      description: 'Gemini flash agent',
      instruction: `You are a fast and helpful Gemini assistant.`,
    });
    ```

=== "Go"

    ```go
    import (
    	"google.golang.org/adk/v2/agent/llmagent"
    	"google.golang.org/adk/v2/model/gemini"
    	"google.golang.org/genai"
    )

    --8<-- "examples/go/snippets/agents/models/models.go:gemini-example"
    ```

=== "Java"

    ```java
    // --- Example #1: using a stable Gemini Flash model with ENV variables---
    LlmAgent agentGeminiFlash =
        LlmAgent.builder()
            // Use the latest stable Flash model identifier
            .model("gemini-flash-latest") // Set ENV variables to use this model
            .name("gemini_flash_agent")
            .instruction("You are a fast and helpful Gemini assistant.")
            // ... other agent parameters
            .build();
    ```

=== "Kotlin"

    ```kotlin
    import com.google.adk.kt.agents.Instruction
    import com.google.adk.kt.agents.LlmAgent
    import com.google.adk.kt.models.Gemini

    // --- Example using a stable Gemini Flash model ---
    val agentGeminiFlash = LlmAgent(
        // Use the latest stable Flash model identifier
        name = "gemini_flash_agent",
        model = Gemini(name = "gemini-flash-latest"),
        instruction = Instruction("You are a fast and helpful Gemini assistant."),
        // ... other agent parameters
    )
    ```

??? note "참고: Gemini 모델 셀렉터 `gemini-flash-latest`"

    ADK 문서의 대부분 예제는 최신 사용 가능한 Gemini Flash 버전을 선택하기 위해
    `gemini-flash-latest`를 사용합니다. 다만 Gemini를 리전 엔드포인트(예:
    `us-central1`)에서 사용하는 경우 이 선택 문자열이 동작하지 않을 수 있습니다.
    그런 경우에는 [Gemini 모델](https://ai.google.dev/gemini-api/docs/models)
    페이지 또는 Google Cloud의 [Gemini 모델](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models)
    목록에서 특정 모델 버전 문자열을 사용하세요.

## Gemini 모델 인증

Gemini API 또는 Google Cloud와 같은 서비스를 통해 AI 모델을 사용할 때는 API 키를 제공하거나 서비스에 인증해야 합니다. 이 정보를 제공하는 가장 직접적인 방법은 환경 변수나 `.env` 파일을 사용하는 것입니다. 다음 예시는 Gemini API 또는 Google Cloud에서 에이전트를 사용하기 위한 가장 일반적인 구성 방법을 보여줍니다.

=== "Gemini API"

    ```
    # .env configuration file
    GOOGLE_API_KEY="PASTE_YOUR_GEMINI_API_KEY_HERE"
    ```

=== "Google Cloud"

    ```
    # .env configuration file
    GOOGLE_CLOUD_PROJECT=your-project-id
    GOOGLE_CLOUD_LOCATION=location-code        # example: us-central1
    GOOGLE_GENAI_USE_ENTERPRISE=True
    ```

Google Cloud 호스팅 모델 및 서비스에 ADK 에이전트를 연결하는 자세한 방법은 [Google Cloud에 연결](/ko/get-started/google-cloud/) 가이드를 참고하세요.

## 음성 및 영상 스트리밍 지원

ADK에서 음성/영상 스트리밍을 사용하려면 Live API를 지원하는 Gemini 모델을 사용해야 합니다. Gemini Live API를 지원하는 **모델 ID**는 다음 문서에서 확인할 수 있습니다.

- [Google AI Studio: Gemini Live API](https://ai.google.dev/gemini-api/docs/models#live-api)
- [Google Cloud: Gemini Live API](https://docs.cloud.google.com/gemini/platform/models/live-api)

## Gemini Interactions API {#interactions-api}

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v1.21.0</span>
</div>

Gemini [Interactions API](https://ai.google.dev/gemini-api/docs/interactions)는
***generateContent*** 추론 API의 대안으로, 매 요청마다 전체 대화 내역을 전송하는 대신
`previous_interaction_id`를 사용하여 상호작용을 연결할 수 있는 상태 유지 대화 기능을 제공합니다.
긴 대화에서는 이 기능을 사용하는 것이 더 효율적일 수 있습니다.

다음 코드 조각처럼 Gemini 모델 구성에서 `use_interactions_api=True` 매개변수를
설정하여 Interactions API를 활성화할 수 있습니다.

=== "Python"

    ```python
    from google.adk.agents.llm_agent import Agent
    from google.adk.models.google_llm import Gemini
    from google.adk.tools.google_search_tool import GoogleSearchTool

    root_agent = Agent(
        model=Gemini(
            model="gemini-flash-latest",
            use_interactions_api=True,  # Enable Interactions API
        ),
        name="interactions_test_agent",
        tools=[
            GoogleSearchTool(bypass_multi_tools_limit=True),  # Converted to function tool
            get_current_weather,  # Custom function tool
        ],
    )
    ```

전체 샘플 코드는
[Interactions API 샘플](https://github.com/google/adk-python/tree/main/contributing/samples/models/interactions_api)을 참고하세요.

Interactions API를 활성화하면 각 실행에 대한 서빙 등급(serving tier)을 선택할 수도 있습니다.
오프피크 용량에서 실행되도록 모델 호출을 대기열에 넣는 방법에 대한 자세한 내용은
[지연 스케줄링](deferred-schedule.md)을 참고하세요.

### 알려진 제한 사항

Interactions API는 동일한 에이전트 내에서 커스텀 함수 호출 도구와
[Google Search](/ko/integrations/google-search/)와 같은 내장 도구를 함께 사용하는 것을
지원하지 **않습니다**. `bypass_multi_tools_limit` 매개변수를 사용해 내장 도구를
커스텀 도구로 동작하도록 설정하면 이 제한을 우회할 수 있습니다.

=== "Python"

    ```python
    # Use bypass_multi_tools_limit=True to convert google_search to a function tool
    GoogleSearchTool(bypass_multi_tools_limit=True)
    ```

이 예제에서 이 옵션은 내장 `google_search`를 `GoogleSearchAgentTool` 기반의 함수 호출 도구로 변환하므로, 커스텀 함수 도구와 함께 사용할 수 있습니다.

## Gemini Decisions API {#decisions-api}

Gemini Decisions API는 출력 토큰을 생성하지 않고 입력에 대한 타입이 지정된 분류 질문에 답하며 보정된(calibrated) 확률을 반환하는 전용 의사결정 모델입니다. `GeminiDecisionsClassifier` 클래스를 사용하여 에이전트와 그래프 워크플로에서 요청을 라우팅하거나, 도구 호출을 게이팅(gating)하거나, 입력 점수를 매길 수 있습니다. 자세한 내용은 [ADK에서 Gemini Decisions API 사용하기](/ko/agents/models/classifiers/gemini-decisions/)를 참고하세요.

## 문제 해결

### 오류 코드 429 - RESOURCE_EXHAUSTED

이 오류는 일반적으로 요청 수가 요청 처리를 위해 할당된 용량을 초과할 때 발생합니다.

다음 방법 중 하나로 완화할 수 있습니다.

1.  사용하려는 모델에 대한 할당량(quota) 상한 상향을 요청합니다.

2.  클라이언트 측 재시도를 활성화합니다. 재시도를 활성화하면 일시적인 할당량 문제인 경우 일정 시간 대기 후 자동으로 요청을 다시 보내므로 문제를 완화하는 데 도움이 됩니다.

    재시도 옵션을 설정하는 방법은 두 가지입니다.

    **옵션 1:** 에이전트의 `generate_content_config` 일부로 재시도 옵션을 설정합니다.

    모델 이름을 문자열로 전달하고 ADK가 모델 어댑터를 생성하도록 하는 경우 이 옵션을 사용합니다.

    === "Python"

        ```python
        from google.genai import types

        # ...

        root_agent = Agent(
            model='gemini-flash-latest',
            # ...
            generate_content_config=types.GenerateContentConfig(
                # ...
                http_options=types.HttpOptions(
                    # ...
                    retry_options=types.HttpRetryOptions(initial_delay=1, attempts=2),
                    # ...
                ),
                # ...
            ),
        )
        ```

    === "Java"

        ```java
        import com.google.adk.agents.LlmAgent;
        import com.google.genai.types.GenerateContentConfig;
        import com.google.genai.types.HttpOptions;
        import com.google.genai.types.HttpRetryOptions;

        // ...

        LlmAgent rootAgent = LlmAgent.builder()
            .model("gemini-flash-latest")
            // ...
            .generateContentConfig(GenerateContentConfig.builder()
                // ...
                .httpOptions(HttpOptions.builder()
                    // ...
                    .retryOptions(HttpRetryOptions.builder().initialDelay(1.0).attempts(2).build())
                    // ...
                    .build())
                // ...
                .build())
            .build();
        ```

    **옵션 2:** 이 모델 어댑터에 재시도 옵션을 설정합니다.

    어댑터 인스턴스를 직접 생성하는 경우 이 옵션을 사용합니다.

    === "Python"

        ```python
        from google.genai import types

        # ...

        agent = Agent(
            model=Gemini(
            retry_options=types.HttpRetryOptions(initial_delay=1, attempts=2),
            )
        )
        ```

    === "Java"

        ```java
        import com.google.adk.agents.LlmAgent;
        import com.google.adk.models.Gemini;
        import com.google.genai.Client;
        import com.google.genai.types.HttpOptions;
        import com.google.genai.types.HttpRetryOptions;

        // ...

        LlmAgent agent = LlmAgent.builder()
            .model(Gemini.builder()
                .modelName("gemini-flash-latest")
                .apiClient(Client.builder()
                    .httpOptions(HttpOptions.builder()
                        .retryOptions(HttpRetryOptions.builder().initialDelay(1.0).attempts(2).build())
                        .build())
                    .build())
                .build())
            .build();
        ```

    === "Kotlin"

        Kotlin에서는 `Client` 인스턴스를 직접 생성하여 `Gemini` 생성자에 전달하면 됩니다.

        ```kotlin
        import com.google.adk.kt.agents.LlmAgent
        import com.google.adk.kt.models.Gemini
        import com.google.genai.Client
        import com.google.genai.types.HttpOptions
        import com.google.genai.types.HttpRetryOptions

        val client = Client.builder()
            .apiKey("YOUR_API_KEY")
            .httpOptions(HttpOptions.builder()
                .retryOptions(HttpRetryOptions.builder().initialDelay(1.0).attempts(2).build())
                .build())
            .build()

        val model = Gemini(client = client, name = "gemini-flash-latest")

        val agent = LlmAgent(
            name = "my_agent",
            model = model
            // ...
        )
        ```
