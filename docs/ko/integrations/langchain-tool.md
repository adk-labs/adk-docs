---
catalog_title: LangChain 도구
catalog_description: ADK 에이전트 내부에서 서드파티 도구와 스키마를 래핑하여 재사용
catalog_icon: /integrations/assets/toolbox.svg
catalog_tags: ["connectors"]
---

# ADK용 LangChain 도구

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python</span><span class="lst-typescript">TypeScript</span>
</div>

`LangchainTool` 래퍼는 ADK 에이전트가 [LangChain](https://docs.langchain.com/) 도구와 LangChain 호환 도구 객체를 직접 호출할 수 있도록 어댑터 역할을 합니다. 기존 도구 정의를 새로 작성하는 대신 도구 인스턴스를 래핑하여 에이전트의 `tools` 목록에 등록하면 됩니다. 이 어댑터는 매개변수 스키마를 모델과 호환되는 함수 선언으로 변환하고, 도구 메타데이터를 유지하며, 실행 시 인자를 전달합니다.

## 사용 사례

- **기존 LangChain 도구 재사용**: 실행 로직이나 매개변수 스키마를 다시 작성하지 않고도 사전 빌드된 LangChain 도구와 커스텀 도구를 ADK 에이전트에 통합할 수 있습니다.
- **구조화된 매개변수 검증**: Pydantic 모델, Zod 스키마 또는 JSON Schema 정의를 기반으로 하는 구조화된 도구를 래핑하여 모델이 타입이 지정된 인자 선언을 받을 수 있도록 합니다.
- **직접 도구 응답 반환**: 래핑된 도구에 `return_direct=True` 매개변수가 설정된 경우, 모델의 추가 요약 단계 없이 원시 도구 출력을 호출자에게 직접 반환합니다.

## 사전 요구 사항

- ADK Python의 경우 Python 3.11 이상, ADK TypeScript의 경우 Node.js 20.19 이상
- `GOOGLE_API_KEY`에 설정된 Gemini API 키 등 모델 자격 증명이 구성된 ADK 프로젝트
- 래핑하려는 특정 LangChain 도구에 필요한 API 키 또는 추가 종속성

## 설치

아래 안내에 따라 이 통합 패키지를 설치하세요.

=== "Python"


    ```bash
    pip install google-adk langchain-core
    ```

=== "TypeScript"


    ```bash
    npm install @google/adk @google/adk-integrations @langchain/core zod
    ```

!!! tip "LangChain 커뮤니티 도구 패키지"
    LangChain 커뮤니티 도구 패키지를 사용하는 경우, ADK 에이전트 개발 환경에도 해당 패키지를 함께 설치하세요.

## 에이전트와 함께 사용하기

LangChain 도구를 `LangchainTool`로 래핑하여 에이전트의 `tools` 목록에 전달합니다.

=== "Python"

    ```python
    from google.adk.agents import Agent
    from google.adk.integrations.langchain import LangchainTool
    from langchain_core.tools import tool


    @tool
    def calculate_order_total(unit_price: float, quantity: int) -> float:
        """Calculate the total price for an order."""
        return unit_price * quantity


    adk_order_tool = LangchainTool(tool=calculate_order_total)

    root_agent = Agent(
        model="gemini-flash-latest",
        name="langchain_tool_agent",
        instruction="Help users calculate order totals using the available tool.",
        tools=[adk_order_tool],
    )
    ```

=== "TypeScript"

    ```typescript
    import { LlmAgent } from "@google/adk";
    import { LangchainTool } from "@google/adk-integrations";
    import { tool } from "@langchain/core/tools";
    import { z } from "zod";

    const calculateOrderTotal = tool(
        async ({ unitPrice, quantity }) => unitPrice * quantity,
        {
            name: "calculate_order_total",
            description: "Calculate the total price for an order.",
            schema: z.object({
                unitPrice: z.number().describe("Price per unit"),
                quantity: z.number().int().describe("Number of units"),
            }),
        },
    );

    const adkOrderTool = new LangchainTool(calculateOrderTotal);

    const rootAgent = new LlmAgent({
        model: "gemini-flash-latest",
        name: "langchain_tool_agent",
        instruction: "Help users calculate order totals using the available tool.",
        tools: [adkOrderTool],
    });

    export { rootAgent };
    ```

## 사용 가능한 도구

이 통합은 고정된 엔드포인트 카탈로그를 제공하는 대신 사용자가 전달한 지원되는 LangChain 도구를 래핑합니다. 도구 요구 사항과 제약 조건은 [제한 사항](#limitations)을 참고하세요. ADK Python에서는 `StructuredTool` 및 `@tool` 데코레이터 함수를 포함한 모든 `langchain_core.tools.BaseTool` 인스턴스 또는 `run`이나 `_run` 메서드를 구현한 객체를 래핑할 수 있습니다. ADK TypeScript에서는 `@langchain/core/tools`로 생성한 도구를 포함해 `LangchainToolLike` 타입을 만족하는 모든 객체를 래핑할 수 있습니다.

이 통합은 다음 클래스, 함수 및 타입을 내보냅니다.

심볼 | 언어 | 설명
------ | -------- | -----------
`LangchainTool`{ style="white-space: nowrap" } | Python, TypeScript | LangChain 도구를 ADK `FunctionTool`로 래핑하여 스키마를 변환하고 호출을 전달합니다.
`LangchainToolConfig`{ style="white-space: nowrap" } | Python, TypeScript | ADK Python의 Agent Config 파일이나 ADK TypeScript의 생성자 옵션에서 `LangchainTool`을 생성하기 위한 구성 스키마입니다.
`isLangchainTool`{ style="white-space: nowrap" } | TypeScript | 객체가 `LangchainTool` 인스턴스인지 확인하는 타입 가드입니다.
`LangchainToolLike`{ style="white-space: nowrap" } | TypeScript | 선택적 `name`, `description`, `argsSchema`, `schema`, `args`와 러너 메서드(`invoke`, `call`, `run`, `func`, `_run`, 또는 `_call`)를 갖는 LangChain 호환 도구 객체의 구조적 타입입니다.
`LangchainSchemaLike`{ style="white-space: nowrap" } | TypeScript | 허용되는 매개변수 스키마 타입입니다. Zod 스키마 같은 ADK `SchemaLike`, `toJsonSchema()`, `jsonSchema()`, `modelJsonSchema()`를 가진 객체, 또는 일반 JSON Schema 객체를 지원합니다.

## 구성

`name`과 `description`을 재정의하여 LangChain 도구가 래핑된 도구를 에이전트에 제공하는 방식을 구성할 수 있습니다. 기본적으로 ADK는 래핑된 도구의 메타데이터와 매개변수 스키마를 상속하며, 비동기 호출, `return_direct`, 러너 해석, 컨텍스트 전달과 같은 실행 동작을 ADK 런타임에 맞게 조정합니다.

### 생성자 및 구성 옵션

`LangchainTool`을 생성할 때 래핑된 도구의 이름과 설명을 재정의합니다.

| 옵션 | 필수 여부 | 기본값 | 설명 |
| --- | --- | --- | --- |
| `tool` | 필수 | 없음 | 래핑할 LangChain 도구 인스턴스, 또는 ADK Python Agent Config 파일에서의 전체 정규화된 임포트 경로 |
| `name` | 선택 | `tool.name`{ style="white-space: nowrap" } | 모델에 제공되는 커스텀 도구 이름. 지정하지 않으면 래핑된 함수의 이름(TypeScript에서는 `"langchain_tool"`)으로 대체됩니다. |
| `description`{ style="white-space: nowrap" } | 선택 | `tool.description`{ style="white-space: nowrap" } | 모델에 제공되는 커스텀 도구 설명. 지정하지 않으면 Python에서는 래핑된 함수의 docstring을 사용하며, 없을 경우 `""`로 설정됩니다. |

ADK Python Agent Config 파일에서 `LangchainToolConfig`는 생략된 `name` 및 `description` 필드를 기본값 `""`로 설정하여 래핑된 도구의 메타데이터를 덮어쓰므로, YAML에 두 필드를 모두 명시적으로 지정하세요.

### 구조화된 스키마 및 실행 동작

도구 선언 및 실행 중에 `LangchainTool`은 LangChain 스키마와 실행 규칙을 ADK에 맞게 변환합니다.

=== "Python"

    - **구조화된 도구 및 비동기 함수**: 동기 `func` 또는 비동기 `coroutine`과 Pydantic `args_schema`를 가진 `StructuredTool` 인스턴스를 래핑합니다. ADK는 `args_schema`를 기반으로 모델 함수 선언을 생성하며 LangChain의 내부 `run_manager` 매개변수는 무시합니다.
    - **직접 반환**: 래핑된 도구에 `return_direct=True`가 설정되어 있으면, 호출이 성공한 후 ADK가 `tool_context.actions.skip_summarization = True`를 설정하여 원시 결과를 직접 반환합니다. 도구가 누락된 인자 오류처럼 참(truthy) 값의 `"error"` 키가 포함된 오류 딕셔너리를 반환하면, 모델이 오류를 확인하고 재시도할 수 있도록 ADK가 요약을 계속 활성화 상태로 유지합니다.
    - **표준 임포트 경로**: `google.adk.integrations.langchain`에서 `LangchainTool`을 임포트하세요. 이전 경로인 `google.adk.tools.langchain_tool`은 지원이 중단되었습니다.

    ```python
    from google.adk.integrations.langchain import LangchainTool
    from langchain_core.tools.structured import StructuredTool
    from pydantic import BaseModel, Field


    class AddInput(BaseModel):
        x: int = Field(..., description="First integer")
        y: int = Field(..., description="Second integer")


    async def add_numbers(x: int, y: int) -> int:
        return x + y


    structured_tool = StructuredTool.from_function(
        coroutine=add_numbers,
        name="add_numbers",
        description="Adds two integers together.",
        args_schema=AddInput,
    )

    adk_add_tool = LangchainTool(
        tool=structured_tool,
        name="sum_two_integers",
        description="Compute the sum of two integers.",
    )
    ```

=== "TypeScript"

    - **생성자 형식**: 도구 인스턴스와 선택적 재정의 객체로 `new LangchainTool(tool, { name, description })`처럼 생성하거나, 단일 `LangchainToolConfig` 객체로 `new LangchainTool({ tool, name, description })`처럼 생성합니다.
    - **러너 해석**: ADK는 도구의 실행 메서드를 `invoke`, `call`, `run`, `func`, `_run`, `_call` 순서로 찾습니다. LangChain이 입력을 한 번만 검증하도록 가능하면 `invoke`나 `call` 같은 공개 진입점을 우선 사용하는 것이 좋습니다.
    - **스키마 소스**: ADK는 `tool.args`, `tool.argsSchema`, 또는 `tool.schema`에서 매개변수 정의를 추출하며, Zod 스키마, `toJsonSchema()` / `jsonSchema()` / `modelJsonSchema()` 메서드가 있는 객체, 일반 JSON Schema 객체를 지원합니다.
    - **컨텍스트 전달**: ADK는 `invoke`, `call`, `run`, `_run`, 또는 `_call`을 호출할 때 선택적 ADK `Context`를 두 번째 인자로 전달합니다. `func`만 있는 `DynamicTool`을 래핑할 때는 인자 객체만 전달합니다.

    ```typescript
    import type { Context } from "@google/adk";
    import { LangchainTool } from "@google/adk-integrations";
    import { z } from "zod";

    const sessionLookupTool = new LangchainTool({
        name: "lookup_session_note",
        description: "Look up a note scoped to the current session.",
        tool: {
            argsSchema: z.object({
                key: z.string().describe("Note key to look up"),
            }),
            _run: (args: Record<string, unknown>, toolContext?: Context) => {
                const sessionId = toolContext?.sessionId ?? "unknown";
                return `Fetched '${String(args.key)}' for session ${sessionId}`;
            },
        },
    });
    ```

### Agent Config에서 로드

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python</span>
</div>

`LangchainTool.from_config`와 `LangchainToolConfig`를 사용하여 [Agent Config](/ko/agents/config/) YAML 파일에서 `LangchainTool`을 로드합니다. `tool`에는 기존 LangChain 도구 인스턴스의 전체 정규화된 Python 임포트 경로를 설정하고, ADK가 빈 문자열로 덮어쓰지 않도록 `name`과 `description`을 명시적으로 지정하세요.

```yaml
tools:
  - name: google.adk.integrations.langchain.LangchainTool
    args:
      tool: my_package.my_tools.calculate_order_total
      name: calculate_order_total
      description: Calculate the total price for an order.
```

## 제한 사항 {#limitations}

- **필수 실행 메서드**: LangChain 도구가 ADK 에이전트와 원활하게 동작하려면 특정 구문을 포함해야 합니다.
    -   **ADK Python:** 래핑된 객체는 `run` 또는 `_run` 메서드를 정의해야 하며, `StructuredTool`은 `func`, `coroutine`, 또는 서브클래스 `_run` 오버라이드를 정의해야 합니다. 그렇지 않으면 초기화 시 `ValueError`가 발생합니다.
    -   **ADK TypeScript:** 래핑된 객체는 `invoke`, `call`, `run`, `func`, `_run`, 또는 `_call`을 정의해야 하며, 그렇지 않으면 초기화 시 `TypeError`가 발생합니다.

- **LangChain 런타임 주입 매개변수**: `ToolRuntime` 또는 `Command` 상태 업데이트처럼 LangGraph 전용 런타임 주입에 의존하는 LangChain 도구는 LangGraph 실행 런타임이 필요하며, `LangchainTool`은 해당 매개변수를 자동으로 채우지 않습니다.

## 추가 리소스

- [ADK 커스텀 도구](/ko/tools-custom/)
- [LangChain StructuredTool 샘플 (Python)](https://github.com/google/adk-python/tree/main/contributing/samples/integrations/langchain_structured_tool_agent)
- [LangChain YouTube 검색 샘플 (Python)](https://github.com/google/adk-python/tree/main/contributing/samples/integrations/langchain_youtube_search_agent)
- [LangChain Tools 문서 (Python)](https://docs.langchain.com/oss/python/langchain/tools)
- [LangChain Tools 문서 (JavaScript/TypeScript)](https://docs.langchain.com/oss/javascript/langchain/tools)
- [npm의 @google/adk-integrations](https://www.npmjs.com/package/@google/adk-integrations)
