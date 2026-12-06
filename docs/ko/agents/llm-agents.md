# LlmAgent를 사용한 간단한 에이전트

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v0.1.0</span><span class="lst-typescript">TypeScript v0.2.0</span><span class="lst-go">Go v0.1.0</span><span class="lst-java">Java v0.1.0</span><span class="lst-kotlin">Kotlin v0.1.0</span>
</div>

`LlmAgent` 클래스(종종 단순히 `Agent`로 별칭됨)는 ADK의 핵심 구성 요소로, 에이전트 애플리케이션의 중심 역할을 합니다. 이 클래스는 추론, 자연어 이해, 의사 결정, 응답 생성, 도구와의 상호 작용을 위해 대규모 언어 모델(LLM) 또는 생성형 AI 모델의 성능을 활용합니다. 이러한 유형의 에이전트는 AI 모델을 사용하여 지침과 컨텍스트를 해석하므로, AI 모델이 진행 방법, 사용할 도구(있는 경우), 제공할 출력을 동적으로 결정합니다. 따라서 이 유형의 에이전트 동작은 비결정적(non-deterministic)이며, 이러한 특성을 고려하여 구축하고 평가해야 합니다.

효과적인 `LlmAgent`를 구축하려면 에이전트의 정체성을 정의하고, 지침을 통해 동작을 명확하게 안내하며, 필요한 도구와 기능을 갖추어야 합니다.

## 에이전트의 정체성과 목적 정의하기

먼저, 에이전트가 *무엇*이며 *어떤 목적*을 갖는지 설정해야 합니다.

- **`name` (필수):** 모든 에이전트는 고유한 문자열 식별자가 필요합니다. 이 `name`은 내부 작업, 특히 에이전트들이 서로를 참조하거나 작업을 위임해야 하는 다중 에이전트 시스템에서 매우 중요합니다. 에이전트의 기능을 반영하는 설명적인 이름(예: `customer_support_router`, `billing_inquiry_agent`)을 선택하세요. Python에서 이름은 유효한 Python 식별자여야 하며, ADK는 예약된 이름인 `user`를 거부합니다.

- **`description` (선택 사항, 다중 에이전트에 권장):** 에이전트의 기능에 대한 간결한 요약을 제공합니다. 이 설명은 주로 *다른* LLM 에이전트가 이 에이전트에게 작업을 라우팅해야 할지 결정하는 데 사용됩니다. 동료 에이전트와 구별될 수 있도록 구체적으로 작성하세요(예: "결제 에이전트"가 아닌 "현재 청구서에 대한 문의 처리").

- **`model` (Python에서는 선택 사항):** 이 에이전트의 추론을 구동할 기본 LLM을 지정합니다. 이는 `"gemini-flash-latest"`와 같은 문자열 식별자이거나 `BaseLlm` 인스턴스입니다. `model`을 생략하면 에이전트는 `SequentialAgent`, `ParallelAgent`, `LoopAgent` 또는 커스텀 `BaseAgent`와 같이 `LlmAgent`가 아닌 상위 에이전트를 건너뛰고 가장 가까운 `LlmAgent` 상위 에이전트의 모델을 상속합니다. 모델을 설정한 상위 에이전트가 없으면 [기본 모델 구성](#configure-a-default-model)에 설명된 내장 기본 모델로 폴백합니다. 모델 선택은 에이전트의 능력, 비용, 성능에 영향을 미칩니다. 사용 가능한 옵션과 고려 사항은 [모델](/ko/agents/models/) 페이지를 참고하세요.

=== "Python"

    ```python
    # 예시: 기본 정체성 정의
    capital_agent = LlmAgent(
        model="gemini-flash-latest",
        name="capital_agent",
        description="주어진 국가의 수도에 대한 사용자 질문에 답변합니다."
        # instruction과 tools는 다음에 추가됩니다
    )
    ```

=== "TypeScript"

    ```typescript
    // 예시: 기본 정체성 정의
    const capitalAgent = new LlmAgent({
        model: 'gemini-flash-latest',
        name: 'capital_agent',
        description: '주어진 국가의 수도에 대한 사용자 질문에 답변합니다.',
        // instruction과 tools는 다음에 추가됩니다
    });
    ```

=== "Go"

    ```go
    --8<-- "examples/go/snippets/agents/llm-agents/snippets/main.go:identity"
    ```

=== "Java"

    ```java
    // 예시: 기본 정체성 정의
    LlmAgent capitalAgent =
        LlmAgent.builder()
            .model("gemini-flash-latest")
            .name("capital_agent")
            .description("주어진 국가의 수도에 대한 사용자 질문에 답변합니다.")
            // instruction과 tools는 다음에 추가됩니다
            .build();
    ```

=== "Kotlin"

    ```kotlin
    --8<-- "examples/kotlin/snippets/agents/llm-agent/CapitalAgent.kt:identity"
    ```

## 지침으로 에이전트 안내하기

`instruction` 매개변수는 `LlmAgent`의 동작을 결정하는 가장 중요한 요소입니다. 에이전트에 다음 사항을 알려주는 문자열(또는 문자열을 반환하는 함수)을 전달합니다:

- 핵심 과업 또는 목표.
- 성격 또는 페르소나 (예: "당신은 도움이 되는 어시스턴트입니다," "당신은 재치 있는 해적입니다").
- 행동에 대한 제약 조건 (예: "X에 대한 질문에만 답변하세요," "Y는 절대 공개하지 마세요").
- `tools`를 어떻게 그리고 언제 사용해야 하는지. 각 도구의 목적과 호출되어야 하는 상황을 설명하여 도구 자체의 설명을 보충해야 합니다.
- 원하는 출력 형식 (예: "JSON으로 응답하세요," "글머리 기호 목록으로 제공하세요").

**효과적인 지침 작성을 위한 팁:**

- **명확하고 구체적으로 작성:** 모호함을 피하세요. 원하는 행동과 결과를 명확하게 기술하세요.
- **마크다운 사용:** 복잡한 지침의 가독성을 높이기 위해 제목, 목록 등을 사용하세요.
- **예시 제공 (Few-Shot):** 복잡한 작업이나 특정 출력 형식의 경우, 지침에 직접 예시를 포함하세요.
- **도구 사용 안내:** 도구를 나열만 하지 말고, 에이전트가 *언제* 그리고 *왜* 사용해야 하는지 설명하세요.

**동적 상태 변수 사용:**

- 지침은 문자열 템플릿이며, `{var}` 구문을 사용하여 동적 값을 지침에 삽입할 수 있습니다.
- `{var}`는 `var`라는 이름의 상태 변수 값을 삽입하는 데 사용됩니다.
- `{artifact.var}`는 `var`라는 이름의 아티팩트(artifact) 텍스트 내용을 삽입하는 데 사용됩니다.
- 상태 변수나 아티팩트가 존재하지 않으면 에이전트는 오류를 발생시킵니다. 오류를 무시하려면 변수 이름 뒤에 `?`를 붙여 `{var?}`와 같이 사용할 수 있습니다.

=== "Python"

    ```python
    # 예시: 지침 추가
    capital_agent = LlmAgent(
        model="gemini-flash-latest",
        name="capital_agent",
        description="주어진 국가의 수도에 대한 사용자 질문에 답변합니다.",
        instruction="""당신은 국가의 수도를 알려주는 에이전트입니다.
    사용자가 국가의 수도를 물으면:
    1. 사용자 쿼리에서 국가 이름을 식별합니다.
    2. `get_capital_city` 도구를 사용하여 수도를 찾습니다.
    3. 사용자에게 수도를 명확하게 언급하며 응답합니다.
    예시 쿼리: "프랑스의 수도는 어디인가요?"
    예시 응답: "프랑스의 수도는 파리입니다."
    """,
        # tools는 다음에 추가됩니다
    )
    ```

=== "TypeScript"

    ```typescript
    // 예시: 지침 추가
    const capitalAgent = new LlmAgent({
        model: 'gemini-flash-latest',
        name: 'capital_agent',
        description: '주어진 국가의 수도에 대한 사용자 질문에 답변합니다.',
        instruction: `당신은 국가의 수도를 알려주는 에이전트입니다.
            사용자가 국가의 수도를 물으면:
            1. 사용자 쿼리에서 국가 이름을 식별합니다.
            2. \`getCapitalCity\` 도구를 사용하여 수도를 찾습니다.
            3. 사용자에게 수도를 명확하게 언급하며 응답합니다.
            예시 쿼리: "프랑스의 수도는 어디인가요?"
            예시 응답: "프랑스의 수도는 파리입니다."
            `,
        // tools는 다음에 추가됩니다
    });
    ```

=== "Go"

    ```go
    --8<-- "examples/go/snippets/agents/llm-agents/snippets/main.go:instruction"
    ```

=== "Java"

    ```java
    // 예시: 지침 추가
    LlmAgent capitalAgent =
        LlmAgent.builder()
            .model("gemini-flash-latest")
            .name("capital_agent")
            .description("주어진 국가의 수도에 대한 사용자 질문에 답변합니다.")
            .instruction(
                """
                당신은 국가의 수도를 알려주는 에이전트입니다.
                사용자가 국가의 수도를 물으면:
                1. 사용자 쿼리에서 국가 이름을 식별합니다.
                2. `get_capital_city` 도구를 사용하여 수도를 찾습니다.
                3. 사용자에게 수도를 명확하게 언급하며 응답합니다.
                예시 쿼리: "프랑스의 수도는 어디인가요?"
                예시 응답: "프랑스의 수도는 파리입니다."
                """)
            // tools는 다음에 추가됩니다
            .build();
    ```

=== "Kotlin"

    ```kotlin
    --8<-- "examples/kotlin/snippets/agents/llm-agent/CapitalAgent.kt:instruction"
    ```

Python에서 Model Context Protocol(MCP) 서버로부터 에이전트 지침을 동적으로 가져오려면 [`McpInstructionProvider`를 사용한 동적 지침](/ko/tools-custom/mcp-tools/advanced/#dynamic-instructions-with-mcpinstructionprovider)을 참고하세요.

!!! note "GlobalInstructionPlugin"

    시스템의 *모든* 에이전트에 공통 규칙이나 일관된 페르소나를 적용하려면 더 이상 사용되지 않는(deprecated) `global_instruction` 매개변수 대신 `GlobalInstructionPlugin`을 사용하세요.
    ADK Go의 경우 `llmagent.Config`에 `GlobalInstruction` 또는 `GlobalInstructionProvider`를 설정하세요.

## 에이전트에 도구 장착하기

도구는 `LlmAgent`에게 LLM의 내장된 지식이나 추론 능력을 넘어서는 기능을 제공합니다. 도구를 통해 에이전트는 외부 세계와 상호 작용하고, 계산을 수행하며, 실시간 데이터를 가져오거나 특정 작업을 실행할 수 있습니다.

- **`tools` (선택 사항):** 에이전트가 사용할 수 있는 도구 목록을 제공합니다. 목록의 각 항목은 다음 중 하나일 수 있습니다:
    - 네이티브 함수 또는 메서드(`FunctionTool`로 래핑됨). Python ADK는 네이티브 함수를 자동으로 `FunctionTool`로 래핑하지만, Java에서는 `FunctionTool.create(...)`를 사용하여 명시적으로 메서드를 래핑해야 합니다. Kotlin에서는 `@Tool` 어노테이션을 사용하여 컴파일 타임에 `FunctionTool`을 자동으로 생성할 수 있습니다.
    - `BaseTool`을 상속하는 클래스의 인스턴스.
    - 다른 에이전트를 래핑하여 에이전트 간 위임을 가능하게 하는 `AgentTool`. 자세한 내용은 [커스텀 에이전트 워크플로](/ko/agents/custom-agents/#delegation)를 참고하세요. Python에서는 `AgentTool(agent=...)` 구문을 직접 사용하는 대신, 에이전트에 `mode='single_turn'`을 설정하고 `sub_agents`에 추가하여 인라인 도구로 자동 제공하는 방식을 권장합니다.

LLM은 함수/도구 이름, 설명(docstring이나 `description` 필드에서 가져옴), 그리고 매개변수 스키마를 사용하여 대화와 지침에 따라 어떤 도구를 호출할지 결정합니다.

=== "Python"

    ```python
    # 도구 함수 정의
    def get_capital_city(country: str) -> str:
      """주어진 국가의 수도를 조회합니다."""
      # 실제 로직으로 대체 (예: API 호출, 데이터베이스 조회)
      capitals = {"france": "Paris", "japan": "Tokyo", "canada": "Ottawa"}
      return capitals.get(country.lower(), f"죄송합니다. {country}의 수도는 알지 못합니다.")

    # 에이전트에 도구 추가
    capital_agent = LlmAgent(
        model="gemini-flash-latest",
        name="capital_agent",
        description="주어진 국가의 수도에 대한 사용자 질문에 답변합니다.",
        instruction="""당신은 국가의 수도를 알려주는 에이전트입니다... (이전 지침 텍스트)""",
        tools=[get_capital_city] # 함수를 직접 제공
    )
    ```

=== "TypeScript"

    ```typescript
    import {z} from 'zod';
    import { LlmAgent, FunctionTool } from '@google/adk';

    // 도구 입력 매개변수 스키마 정의
    const getCapitalCityParamsSchema = z.object({
        country: z.string().describe('수도를 찾을 국가'),
    });

    // 도구 함수 정의
    async function getCapitalCity(params: z.infer<typeof getCapitalCityParamsSchema>): Promise<{ capitalCity: string }> {
    const capitals: Record<string, string> = {
        'france': 'Paris',
        'japan': 'Tokyo',
        'canada': 'Ottawa',
    };
    const result = capitals[params.country.toLowerCase()] ??
        `죄송합니다. ${params.country}의 수도를 알지 못합니다.`;
    return {capitalCity: result}; // 도구는 객체를 반환해야 합니다
    }

    // FunctionTool 인스턴스 생성
    const getCapitalCityTool = new FunctionTool({
        name: 'getCapitalCity',
        description: '주어진 국가의 수도를 조회합니다.',
        parameters: getCapitalCityParamsSchema,
        execute: getCapitalCity,
    });

    // 도구를 에이전트에 추가
    const capitalAgent = new LlmAgent({
        model: 'gemini-flash-latest',
        name: 'capitalAgent',
        description: '주어진 국가의 수도에 대한 사용자 질문에 답변합니다.',
        instruction: '당신은 국가의 수도를 알려주는 에이전트입니다... (이전 지침 텍스트)',
        tools: [getCapitalCityTool], // FunctionTool 인스턴스를 배열로 제공
    });
    ```

=== "Go"

    ```go
    --8<-- "examples/go/snippets/agents/llm-agents/snippets/main.go:tool_example"
    ```

=== "Java"

    ```java

    // 도구 함수 정의
    // 주어진 국가의 수도를 조회합니다.
    public static Map<String, Object> getCapitalCity(
            @Schema(name = "country", description = "수도를 찾을 국가")
            String country) {
      // 실제 로직으로 대체 (예: API 호출, 데이터베이스 조회)
      Map<String, String> countryCapitals = new HashMap<>();
      countryCapitals.put("canada", "Ottawa");
      countryCapitals.put("france", "Paris");
      countryCapitals.put("japan", "Tokyo");

      String result =
              countryCapitals.getOrDefault(
                      country.toLowerCase(), "죄송합니다, " + country + "의 수도를 찾을 수 없습니다.");
      return Map.of("result", result); // 도구는 Map을 반환해야 합니다
    }

    // 에이전트에 도구 추가
    FunctionTool capitalTool = FunctionTool.create(experiment.getClass(), "getCapitalCity");
    LlmAgent capitalAgent =
        LlmAgent.builder()
            .model("gemini-flash-latest")
            .name("capital_agent")
            .description("주어진 국가의 수도에 대한 사용자 질문에 답변합니다.")
            .instruction("당신은 국가의 수도를 알려주는 에이전트입니다... (이전 지침 텍스트)")
            .tools(capitalTool) // FunctionTool로 래핑된 함수 제공
            .build();
    ```

=== "Kotlin"

    ```kotlin
    --8<-- "examples/kotlin/snippets/agents/llm-agent/CapitalAgent.kt:tool_definition"

    // 에이전트에 도구 추가
    --8<-- "examples/kotlin/snippets/agents/llm-agent/CapitalAgent.kt:tool_usage"
    ```

도구에 대한 자세한 내용은 [커스텀 도구](/ko/tools-custom/)를 참고하세요.

## 고급 설정 및 제어

핵심 매개변수 외에도 `LlmAgent`는 더 세밀한 제어를 위한 여러 옵션을 제공합니다.

### AI 모델 동작 미세 조정

`generate_content_config`를 사용하여 기본 AI 모델이 응답을 생성하는 방식을 조정할 수 있습니다.

- **`generate_content_config` (선택 사항):** [`google.genai.types.GenerateContentConfig`](https://googleapis.github.io/python-genai/genai.html#genai.types.GenerateContentConfig)의 인스턴스를 전달하여 `temperature`(무작위성), `max_output_tokens`(응답 길이), `top_p`, `top_k` 및 안전 설정과 같은 매개변수를 제어합니다. Python에서는 `generate_content_config`에 `tools`, `system_instruction`, `response_schema` 또는 `http_options.base_url`을 설정하면 ADK가 `ValueError`를 발생시킵니다. 처음 세 항목은 에이전트의 `tools`, `instruction`, `output_schema` 필드를 통해 설정하고, 기본 URL은 모델이나 해당 클라이언트에 설정하세요.

=== "Python"

    ```python
    from google.genai import types

    agent = LlmAgent(
        # ... 다른 매개변수들
        generate_content_config=types.GenerateContentConfig(
            temperature=0.2, # 더 결정적인 출력
            max_output_tokens=250,
            safety_settings=[
                types.SafetySetting(
                    category=types.HarmCategory.HARM_CATEGORY_DANGEROUS_CONTENT,
                    threshold=types.HarmBlockThreshold.BLOCK_LOW_AND_ABOVE,
                )
            ]
        )
    )
    ```

=== "TypeScript"

    ```typescript
    import { GenerateContentConfig } from '@google/genai';

    const generateContentConfig: GenerateContentConfig = {
        temperature: 0.2, // 더 결정적인 출력
        maxOutputTokens: 250,
    };

    const agent = new LlmAgent({
        // ... 다른 매개변수들
        generateContentConfig,
    });
    ```

=== "Go"

    ```go
    import "google.golang.org/genai"

    --8<-- "examples/go/snippets/agents/llm-agents/snippets/main.go:gen_config"
    ```

=== "Java"

    ```java
    import com.google.genai.types.GenerateContentConfig;

    LlmAgent agent =
        LlmAgent.builder()
            // ... 다른 매개변수들
            .generateContentConfig(GenerateContentConfig.builder()
                .temperature(0.2F) // 더 결정적인 출력
                .maxOutputTokens(250)
                .build())
            .build();
    ```

=== "Kotlin"

    ```kotlin
    --8<-- "examples/kotlin/snippets/agents/llm-agent/CapitalAgent.kt:gen_config"
    ```

### 기본 모델 구성

<div class="language-support-tag" title="">
   <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v1.22.0</span>
</div>

`set_default_model` 클래스 메서드를 사용하여 모든 `LlmAgent` 인스턴스에 대한 시스템 전체 기본 모델을 설정할 수 있습니다. 에이전트를 생성할 때 모델을 지정하지 않으면 ADK의 내장 기본 모델로 폴백합니다. 이 설정을 사용하면 중복된 모델 지정을 피하고 모든 에이전트의 모델을 한 번에 쉽게 변경할 수 있습니다.

=== "Python"

    ```python
    from google.adk.agents import LlmAgent

    # 모든 에이전트에 대해 새 기본 모델 설정
    LlmAgent.set_default_model("gemini-flash-latest")

    # 이 에이전트는 이제 기본적으로 "gemini-flash-latest"를 사용합니다
    agent_with_default_model = LlmAgent(
        name="default_model_agent",
        instruction="당신은 도움이 되는 어시스턴트입니다."
    )

    # 특정 에이전트에 대해서는 기본값을 재정의할 수 있습니다
    specific_agent = LlmAgent(
        name="specific_model_agent",
        model="gemini-pro-latest",
        instruction="당신은 창의적인 작가입니다."
    )
    ```

### 데이터 입출력 구조화 {#data-handling}

`LLM Agent`와 구조화된 데이터 교환이 필요한 시나리오를 위해 ADK는 스키마 정의를 사용하여 예상 입력 및 원하는 출력 형식을 정의하는 메커니즘을 제공합니다.

- **`input_schema` (선택 사항):** 이 에이전트가 *도구로* 호출될 때 예상되는 입력 구조를 나타내는 스키마를 정의합니다. Python에서 `AgentTool`은 호출 에이전트의 인수를 스키마에 대해 검증하고 그 결과를 이 에이전트의 입력으로 전달합니다. 에이전트에 직접 전송되는 사용자 메시지에는 이 스키마가 적용되지 않습니다.

- **`output_schema` (선택 사항):** 원하는 출력 구조를 나타내는 스키마를 정의합니다. 설정된 경우, 에이전트의 최종 응답은 이 스키마를 준수하는 JSON 문자열이어야 합니다.
  - Python에서 지원되는 스키마 유형은 다음과 같습니다:
    - Pydantic 모델 클래스 (예: `MySchema`)
    - 원시 타입 리스트 (예: `list[str]`, `list[int]`, `list[bool]`, `list[float]`)
    - `dict`
    - `google.genai.types.Schema`

!!! note "`output_schema`와 `tools` 함께 사용"

    Python에서 ADK는 동일한 에이전트에서 `output_schema`와 `tools`를 함께 지원합니다. 에이전트가 작업하는 동안 도구는 계속 사용할 수 있으며, 스키마는 최종 응답에만 적용됩니다. Google Cloud의 Gemini 모델 및 응답 스키마를 지원하는 제공업체의 `LiteLlm` 모델과 같이 일부 모델은 단일 요청에서 두 가지를 모두 허용하므로 ADK가 이를 직접 전달합니다. 그 외 모델의 경우 ADK는 [`set_model_response` 함수 도구](https://github.com/google/adk-python/blob/main/src/google/adk/tools/set_model_response_tool.py)를 추가하고 모델이 해당 도구를 통해 최종 답변을 반환하도록 지시하지만, 안정적으로 작동하지 않을 수 있습니다. 이러한 경우에는 출력 형식을 별도로 처리하는 하위 에이전트를 사용하는 것을 고려하세요.

- **`output_key` (선택 사항):** 문자열 키를 제공합니다. 설정된 경우, 에이전트의 *최종* 응답이 이 키 아래 세션 상태 딕셔너리에 자동으로 저장됩니다. 이는 에이전트 간 또는 워크플로 단계 간에 결과를 전달하는 데 유용합니다.
    - Python에서는 `session.state[output_key] = agent_response_text`와 같이 보일 수 있습니다. `output_schema`도 함께 설정된 경우, ADK는 먼저 스키마에 대해 응답을 파싱하고 응답 텍스트 대신 파싱된 값을 저장합니다. `BaseModel` 스키마는 `dict`로 저장되고, `list[BaseModel]` 스키마는 `list[dict]`로 저장됩니다.
    - Java에서는 `session.state().put(outputKey, agentResponseText)`와 같습니다.
    - Golang에서는 콜백 핸들러 내에서 `ctx.State().Set(output_key, agentResponseText)`와 같습니다.

    Java 및 Kotlin에서는 `output_schema`가 함께 설정된 경우 텍스트 대신 *파싱된* 응답이 `Map`으로 저장됩니다.

!!! note "Java 및 Kotlin에서의 스키마 유효성 검사"

    Java 및 Kotlin은 스키마의 *구조*(`type`, `required`, `nullable`, `anyOf`, `items`)를 기준으로 응답을 검사합니다([`SchemaUtils`](https://github.com/google/adk-kotlin/blob/v1.0.0/core/src/commonMain/kotlin/com/google/adk/kt/SchemaUtils.kt) 참고).
    `pattern`, `minLength`, `minimum`과 같은 제약 조건 필드는 스키마의 일부로 모델에 전송되지만, ADK가 이를 다시 검사하지는 않으므로 준수 여부는 모델이 결정합니다. Python은 선언된 제약 조건을 자체적으로 강제하는 Pydantic 모델을 기준으로 유효성을 검사합니다.

    Java 및 Kotlin은 최상위 객체(object) 스키마만 허용하며, 최상위 배열(array) 또는 원시 타입(primitive)은 유효성 검사에 실패합니다. Python은 목록(list) 및 원시 타입 출력 스키마도 지원합니다.

    응답의 유효성 검사가 실패하면 ADK는 오류를 로깅하고 파싱된 객체 대신 원시 응답 문자열을 `output_key` 아래에 저장합니다([`LlmAgent`](https://github.com/google/adk-kotlin/blob/v1.0.0/core/src/commonMain/kotlin/com/google/adk/kt/agents/LlmAgent.kt) 참고).



=== "Python"

    입력 및 출력 스키마는 일반적으로 `Pydantic` BaseModel입니다.

    ```python
    from pydantic import BaseModel, Field

    class CapitalOutput(BaseModel):
        capital: str = Field(description="국가의 수도.")

    structured_capital_agent = LlmAgent(
        # ... name, model, description
        instruction="""당신은 수도 정보 에이전트입니다. 국가가 주어지면 수도를 포함하는 JSON 객체로만 응답하세요. 형식: {"capital": "capital_name"}""",
        output_schema=CapitalOutput, # JSON 출력 강제
        output_key="found_capital"  # 결과를 state['found_capital']에 저장
        # tools=[...]는 output_schema와 함께 결합할 수 있습니다. 위의 참고 사항을 확인하세요
    )
    ```

=== "TypeScript"

    ```typescript
    import {z} from 'zod';
    import { Schema, Type } from '@google/genai';

    // 출력 스키마 정의
    const CapitalOutputSchema: Schema = {
        type: Type.OBJECT,
        properties: {
            capital: {
                type: Type.STRING,
                description: '국가의 수도.',
            },
        },
        required: ['capital'],
    };

    // LlmAgent 인스턴스 생성
    const structuredCapitalAgent = new LlmAgent({
        // ... name, model, description
        instruction: `당신은 수도 정보 에이전트입니다. 국가가 주어지면 수도를 포함하는 JSON 객체로만 응답하세요. 형식: {"capital": "capital_name"}`,
        outputSchema: CapitalOutputSchema, // JSON 출력 강제
        outputKey: 'found_capital', // 결과를 state['found_capital']에 저장
        // 여기서는 tools를 효과적으로 사용할 수 없음
    });
    ```

=== "Go"

    입력 및 출력 스키마는 `google.genai.types.Schema` 객체입니다.

    ```go
    --8<-- "examples/go/snippets/agents/llm-agents/snippets/main.go:schema_example"
    ```

=== "Java"

     입력 및 출력 스키마는 `google.genai.types.Schema` 객체입니다.

    ```java
    private static final Schema CAPITAL_OUTPUT =
        Schema.builder()
            .type("OBJECT")
            .description("수도 정보 스키마.")
            .properties(
                Map.of(
                    "capital",
                    Schema.builder()
                        .type("STRING")
                        .description("국가의 수도.")
                        .build()))
            .build();

    LlmAgent structuredCapitalAgent =
        LlmAgent.builder()
            // ... name, model, description
            .instruction(
                    "당신은 수도 정보 에이전트입니다. 국가가 주어지면 수도를 포함하는 JSON 객체로만 응답하세요. 형식: {\"capital\": \"capital_name\"}")
            .outputSchema(CAPITAL_OUTPUT) // JSON 출력 강제
            .outputKey("found_capital") // 결과를 state.get("found_capital")에 저장
            // 여기서는 tools(getCapitalCity)를 효과적으로 사용할 수 없음
            .build();
    ```

=== "Kotlin"

    입력 및 출력 스키마는 GenAI SDK의 동명 타입이 아니라 ADK 자체의 `com.google.adk.kt.types.Schema`입니다. ADK Kotlin v0.8.0부터 JSON 스키마에는 `pattern`, `minLength`, `maxLength`, `minimum`, `maximum`, `minItems`, `maxItems`, `format`, `nullable`, `default`, `anyOf`, `title` 필드에 대한 제약 조건이 포함됩니다.

    ```kotlin
    --8<-- "examples/kotlin/snippets/agents/llm-agent/CapitalAgent.kt:schema_example"
    ```

    `format` 필드는 해당 필드의 타입에 대해 모델이 허용하는 값만 허용합니다. 허용되는 값은 Gemini [`Schema` 레퍼런스](https://ai.google.dev/api/caching#Schema)를 참고하세요.

    `default` 필드는 JSON 네이티브 값을 포함해야 합니다. ADK 자체의 `Json`은 이를 직렬화하지만, 컨텍스트 기반 `Any` 직렬화기(serializer)가 없는 커스텀 직렬화기는 직렬화하지 못합니다.

### 에이전트 컨텍스트 관리

에이전트가 이전 대화 기록을 수신할지 여부를 제어합니다.

- **`include_contents` (선택 사항, 기본값: `'default'`):** `contents`(기록)가 LLM으로 전송될지 여부를 결정합니다.
    - `'default'`: 에이전트는 관련 대화 기록을 수신합니다.
    - `'none'`: 에이전트는 이전 `contents`를 받지 않습니다. 현재 지침과 *현재* 턴에 제공된 입력에만 기반하여 작동합니다 (상태 비저장 작업이나 특정 컨텍스트 강제에 유용).

=== "Python"

    ```python
    stateless_agent = LlmAgent(
        # ... 다른 매개변수들
        include_contents='none'
    )
    ```

=== "TypeScript"

    ```typescript
    const statelessAgent = new LlmAgent({
        // ... 다른 매개변수들
        includeContents: 'none',
    });
    ```

=== "Go"

    ```go
    import "google.golang.org/adk/v2/agent/llmagent"

    --8<-- "examples/go/snippets/agents/llm-agents/snippets/main.go:include_contents"
    ```

=== "Java"

    ```java
    import com.google.adk.agents.LlmAgent.IncludeContents;

    LlmAgent statelessAgent =
        LlmAgent.builder()
            // ... 다른 매개변수들
            .includeContents(IncludeContents.NONE)
            .build();
    ```

=== "Kotlin"

    ```kotlin
    --8<-- "examples/kotlin/snippets/agents/llm-agent/CapitalAgent.kt:include_contents"
    ```

!!! note "Go v2.0.0: 에이전트 실행 모드"

    ADK Go v2.0.0은 그래프 기반 또는 동적 워크플로 내에서 에이전트가 실행되는 방식을 제어하는 명시적인 `Mode` 필드를 `llmagent.Config`에 도입했습니다. 세 가지 모드를 사용할 수 있습니다:

    - **`ModeChat`** (서브 에이전트로 사용되는 에이전트의 기본값): 에이전트가 사용자와 멀티턴 대화에 참여하며, 동료 에이전트로부터 `transfer_to_agent`를 통해 호출될 수 있습니다.
    - **`ModeSingleTurn`** (워크플로 노드로 사용되는 에이전트의 기본값): 에이전트가 사용자와 대화하지 않고 단일 턴에서 작업을 완료합니다.
    - **`ModeTask`**: 작업을 완수하기 위해 사용자와 대화하는 태스크 에이전트입니다. `ModeSingleTurn`과 달리 작업을 완료할 때까지 여러 턴에 걸쳐 사용자와 상호 작용할 수 있습니다.

    `workflow.NewAgentNode`로 `llmagent`를 래핑할 때 모드를 지정하지 않으면 워크플로 엔진이 자동으로 모드를 `ModeSingleTurn`으로 설정합니다. 이는 워크플로 노드로 사용되는 에이전트에 대한 Python의 `mode="single_turn"`과 동일합니다. 그래프 기반 워크플로에서 에이전트를 구성하는 방법에 대한 자세한 내용은 [그래프 기반 에이전트 워크플로](/ko/graphs/)를 참고하세요.

    워크플로 노드와 같이 `ModeSingleTurn` 노드로 실행되는 에이전트는 마치 `IncludeContents`가 `IncludeContentsNone`인 것처럼 현재 턴만 확인합니다. ADK Go v2.4.0부터는 `IncludeContents`를 `llmagent.IncludeContentsDefault`로 명시적으로 설정하여 대화 기록을 유지할 수 있습니다. 이전 버전에서는 단일 턴 노드에 대해 해당 설정을 무시합니다.

### 플래너 구성

<div class="language-support-tag" title="">
   <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v0.1.0</span>
</div>


**`planner` (선택 사항):** `BasePlanner` 인스턴스를 할당하여 실행 전에 다단계 추론 및 계획을 활성화합니다. 두 가지 주요 플래너가 있습니다:

- **`BuiltInPlanner`:** 모델의 내장 계획 기능(예: Gemini의 사고 기능)을 활용합니다. 자세한 내용과 예시는 [Gemini Thinking](https://ai.google.dev/gemini-api/docs/thinking)을 참고하세요.

    여기서 `thinking_budget` 매개변수는 응답 생성 시 사용할 사고 토큰 수를 모델에 안내합니다. `include_thoughts` 매개변수는 모델이 가공되지 않은 사고 내용(raw thoughts)과 내부 추론 과정을 응답에 포함할지 여부를 제어합니다.

    ```python
    from google.adk import Agent
    from google.adk.planners import BuiltInPlanner
    from google.genai import types

    my_agent = Agent(
        name="my_agent",
        model="gemini-flash-latest",
        planner=BuiltInPlanner(
            thinking_config=types.ThinkingConfig(
                include_thoughts=True,
                thinking_budget=1024,
            )
        ),
        # ... 여기에 도구 추가
    )
    ```

- **`PlanReActPlanner`:** 이 플래너는 모델이 출력에서 특정 구조를 따르도록 지시합니다: 먼저 계획을 세우고, 그런 다음 행동(도구 호출 등)을 실행하고, 단계에 대한 추론을 제공합니다. *특히 내장된 "사고" 기능이 없는 모델에 유용합니다*.

    ```python
    from google.adk import Agent
    from google.adk.planners import PlanReActPlanner

    my_agent = Agent(
        name="my_agent",
        model="gemini-flash-latest",
        planner=PlanReActPlanner(),
        # ... 여기에 도구 추가
    )
    ```

    에이전트의 응답은 구조화된 형식을 따릅니다:

    ```
    [user]: ai news
    [google_search_agent]: /*PLANNING*/
    1. 인공 지능 관련 최신 업데이트 및 헤드라인을 얻기 위해 "최신 AI 뉴스"로 구글 검색을 수행합니다.
    2. 검색 결과의 정보를 종합하여 최근 AI 뉴스 요약을 제공합니다.

    /*ACTION*/
    /*REASONING*/
    검색 결과는 회사 개발, 연구 돌파구 및 응용 프로그램과 같은 다양한 측면을 다루는 최근 AI 뉴스에 대한 포괄적인 개요를 제공합니다. 사용자의 요청에 답변하기에 충분한 정보가 있습니다.

    /*FINAL_ANSWER*/
    최근 AI 뉴스 요약입니다:
    ....
    ```

내장 플래너 사용 예시:

```python
from dotenv import load_dotenv


import asyncio
import os

from google.genai import types
from google.adk.agents.llm_agent import LlmAgent
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService
from google.adk.artifacts.in_memory_artifact_service import InMemoryArtifactService # Optional
from google.adk.planners import BasePlanner, BuiltInPlanner, PlanReActPlanner
from google.adk.models import LlmRequest

from google.genai.types import ThinkingConfig
from google.genai.types import GenerateContentConfig

import datetime
from zoneinfo import ZoneInfo

APP_NAME = "weather_app"
USER_ID = "1234"
SESSION_ID = "session1234"

def get_weather(city: str) -> dict:
    """Retrieves the current weather report for a specified city.

    Args:
        city (str): The name of the city for which to retrieve the weather report.

    Returns:
        dict: status and result or error msg.
    """
    if city.lower() == "new york":
        return {
            "status": "success",
            "report": (
                "The weather in New York is sunny with a temperature of 25 degrees"
                " Celsius (77 degrees Fahrenheit)."
            ),
        }
    else:
        return {
            "status": "error",
            "error_message": f"Weather information for '{city}' is not available.",
        }


def get_current_time(city: str) -> dict:
    """Returns the current time in a specified city.

    Args:
        city (str): The name of the city for which to retrieve the current time.

    Returns:
        dict: status and result or error msg.
    """

    if city.lower() == "new york":
        tz_identifier = "America/New_York"
    else:
        return {
            "status": "error",
            "error_message": (
                f"Sorry, I don't have timezone information for {city}."
            ),
        }

    tz = ZoneInfo(tz_identifier)
    now = datetime.datetime.now(tz)
    report = (
        f'The current time in {city} is {now.strftime("%Y-%m-%d %H:%M:%S %Z%z")}'
    )
    return {"status": "success", "report": report}

# Step 1: Create a ThinkingConfig
thinking_config = ThinkingConfig(
    include_thoughts=True,   # Ask the model to include its thoughts in the response
    thinking_budget=256      # Limit the 'thinking' to 256 tokens (adjust as needed)
)
print("ThinkingConfig:", thinking_config)

# Step 2: Instantiate BuiltInPlanner
planner = BuiltInPlanner(
    thinking_config=thinking_config
)
print("BuiltInPlanner created.")

# Step 3: Wrap the planner in an LlmAgent
agent = LlmAgent(
    model="gemini-flash-latest",  # Set your model name
    name="weather_and_time_agent",
    instruction="You are an agent that returns time and weather",
    planner=planner,
    tools=[get_weather, get_current_time]
)

# Session and Runner
session_service = InMemorySessionService()
session = asyncio.run(
    session_service.create_session(app_name=APP_NAME, user_id=USER_ID, session_id=SESSION_ID)
)
runner = Runner(agent=agent, app_name=APP_NAME, session_service=session_service)

# Agent Interaction
def call_agent(query):
    content = types.Content(role='user', parts=[types.Part(text=query)])
    events = runner.run(user_id=USER_ID, session_id=SESSION_ID, new_message=content)

    for event in events:
        print(f"\nDEBUG EVENT: {event}\n")
        if event.is_final_response() and event.content and event.content.parts:
            final_answer = event.content.parts[0].text.strip()
            print("\n🟢 FINAL ANSWER\n", final_answer, "\n")

call_agent("If it's raining in New York right now, what is the current temperature?")
```

### 코드 실행

<div class="language-support-tag">
   <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v0.1.0</span><span class="lst-java">Java v0.1.0</span>
</div>

- **`code_executor` (선택 사항):** `BaseCodeExecutor` 인스턴스를 제공하여 에이전트가 LLM의 응답에서 발견된 코드 블록을 실행할 수 있도록 합니다. 자세한 내용은 [Gemini API를 사용한 코드 실행](/ko/integrations/code-execution/)을 참고하세요.

=== "Python"

    ```python
    --8<-- "examples/python/snippets/tools/built-in-tools/code_execution.py"
    ```

=== "Java"

    ```java
    --8<-- "examples/java/snippets/src/main/java/tools/CodeExecutionAgentApp.java:full_code"
    ```

## 코드 예제

다음 예제는 이 페이지에서 다룬 핵심 개념을 보여줍니다. 더 복잡한 에이전트는 스키마, 컨텍스트 제어, 계획 등을 통합할 수 있습니다.

??? "코드"
    완전한 기본 `capital_agent` 예제는 다음과 같습니다:

    === "Python"

        ```python
        --8<-- "examples/python/snippets/agents/llm-agent/capital_agent.py"
        ```

    === "TypeScript"

        ```typescript
        --8<-- "examples/typescript/snippets/agents/llm-agent/capital_agent.ts"
        ```

    === "Go"

        ```go
        --8<-- "examples/go/snippets/agents/llm-agents/main.go:full_code"
        ```

    === "Java"

        ```java
        --8<-- "examples/java/snippets/src/main/java/agents/LlmAgentExample.java:full_code"
        ```

    === "Kotlin"

        ```kotlin
        --8<-- "examples/kotlin/snippets/agents/llm-agent/CapitalAgent.kt:full_example"
        ```

## 추가 기능

ADK는 이 가이드에서 다루지 않은 다음과 같은 추가 에이전트 기능을 제공합니다:

- **콜백(Callbacks):** [콜백](/ko/callbacks/types-of-callbacks/)을 사용하여 모델 호출 전후, 도구 호출 전후 등 에이전트 실행 지점을 가로채어 더 세밀한 제어를 추가할 수 있습니다.
- **그래프 기반 워크플로:** [그래프 기반 에이전트 워크플로](/ko/graphs/)를 사용하여 결정론적 그래프 기반 파이프라인의 단계로 LLM 에이전트를 구성할 수 있습니다. Go v2.0.0에서는 `workflow.NewAgentNode`를 사용하여 모든 LLM 에이전트를 워크플로 노드로 래핑할 수 있습니다.
- **다중 에이전트 시스템:** 에이전트 전환(`disallow_transfer_to_parent`, `disallow_transfer_to_peers`) 및 앱의 모든 에이전트에 대한 일관된 정체성과 규칙(`GlobalInstructionPlugin` 또는 Go의 `GlobalInstruction`)을 포함한 고급 에이전트 상호 작용 전략입니다. [다중 에이전트 워크플로](/ko/workflows/) 및 [협업 에이전트 팀](/ko/workflows/collaboration/)을 참고하세요.
