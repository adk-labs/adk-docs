---
catalog_title: CrewAI
catalog_description: ADK 에이전트 내부에서 CrewAI 프레임워크 도구를 래핑하여 재사용합니다
catalog_icon: /integrations/assets/toolbox.svg
catalog_tags: ["connectors"]
---

# ADK용 CrewAI 도구

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v2.14.0</span><span class="lst-typescript">TypeScript v2.4.0</span>
</div>

`CrewaiTool` 래퍼는 [CrewAI](https://docs.crewai.com/) 도구 및 CrewAI 호환 도구 객체를 어댑팅하여 Agent Development Kit(ADK) 에이전트가 이를 직접 호출할 수 있도록 합니다. 기존 도구 정의를 다시 작성할 필요 없이 도구 인스턴스를 래핑하여 에이전트의 `tools` 목록에 등록하면 됩니다. 이 래퍼는 매개변수 스키마를 모델 호환 함수 선언으로 변환하고, 도구 이름을 정규화하며, 실행 시 인수와 ADK 컨텍스트를 전달합니다.

## 사용 사례

- **기존 도구 구현 재사용**: 매개변수 스키마를 다시 작성하지 않고도 CrewAI 도구와 CrewAI 호환 도구 객체를 ADK 에이전트에 통합합니다.
- **유연한 동적 인수 처리**: 프레임워크 내부 매개변수는 분리한 상태로 유지하면서 동적 키워드 인수를 받는 도구를 실행합니다.
- **프레임워크 간 상호운용성**: 중복 래퍼를 유지 관리하지 않고도 CrewAI 워크플로와 ADK 에이전트 간에 도구 정의를 공유합니다.

## 사전 요구 사항

- `GOOGLE_API_KEY`에 설정된 Gemini API 키 등 모델 자격 증명이 구성된 ADK 프로젝트
- ADK Python의 경우 Python 3.11 이상, ADK TypeScript의 경우 Node.js 24.13.0 이상
- 래핑하려는 특정 CrewAI 도구에 필요한 API 키 또는 자격 증명

## 설치

아래와 같이 ADK 패키지와 지원 라이브러리를 사용하여 이 통합을 설치하세요.

=== "Python"

    ```bash
    pip install "google-adk[extensions]"
    ```

    ??? note "CrewAI 사전 빌드 도구 사용"

        `extensions` 추가 옵션은 Python 3.11에서 `crewai[tools]`를 자동으로 설치합니다. CrewAI가 지원하는 최신 Python 버전에서는 `google-adk`와 `crewai`를 설치하고, 사전 빌드 도구를 사용하는 경우 `crewai-tools`를 함께 설치하세요.

        ```bash
        pip install google-adk crewai crewai-tools
        ```

=== "TypeScript"

    ```bash
    npm install @google/adk @google/adk-integrations zod
    ```

## 에이전트와 함께 사용하기

CrewAI 도구를 `CrewaiTool`로 래핑하고 에이전트의 `tools` 목록에 전달하세요.

=== "Python"

    ```python
    from crewai.tools import BaseTool
    from google.adk.agents import Agent
    from google.adk.integrations.crewai import CrewaiTool
    from pydantic import BaseModel, Field


    class SearchInput(BaseModel):
        query: str = Field(..., description="The search query string")
        limit: int | None = Field(None, description="Maximum number of results")


    class CustomSearchTool(BaseTool):
        name: str = "Custom Search"
        description: str = "Search for information with an optional result limit."
        args_schema: type[BaseModel] = SearchInput

        def _run(self, query: str, **kwargs) -> str:
            limit = kwargs.get("limit", 5)
            return f"Searching for '{query}' with limit {limit}"


    crewai_search_tool = CustomSearchTool()

    adk_search_tool = CrewaiTool(
        crewai_search_tool,
        name="search_with_filters",
        description="Search for information with an optional result limit.",
    )

    root_agent = Agent(
        model="gemini-flash-latest",
        name="crewai_search_agent",
        instruction="Help users search for information using the search_with_filters tool.",
        tools=[adk_search_tool],
    )
    ```

=== "TypeScript"

    ```typescript
    import { LlmAgent } from "@google/adk";
    import { CrewaiTool } from "@google/adk-integrations";
    import { z } from "zod";

    const searchTool = new CrewaiTool({
        name: "search_with_filters",
        description: "Search for information with an optional result limit.",
        tool: {
            name: "Custom Search",
            description: "Search for information with an optional result limit.",
            argsSchema: z.object({
                query: z.string().describe("The search query string"),
                limit: z
                    .number()
                    .int()
                    .optional()
                    .describe("Maximum number of results"),
            }),
            run: ({ query, limit }: Record<string, unknown>) => {
                const maxResults = typeof limit === "number" ? limit : 5;
                return `Searching for '${String(query)}' with limit ${maxResults}`;
            },
        },
    });

    const rootAgent = new LlmAgent({
        model: "gemini-flash-latest",
        name: "crewai_search_agent",
        instruction:
            "Help users search for information using the search_with_filters tool.",
        tools: [searchTool],
    });

    export { rootAgent };
    ```

## 사용 가능한 도구

이 통합은 고정된 엔드포인트 카탈로그를 제공하는 대신 사용자가 제공하는 CrewAI 도구를 래핑합니다. Python에서는 `crewai-tools`의 호환 가능한 사전 빌드 도구를 포함하여 `crewai.tools.BaseTool` 서브클래스를 래핑할 수 있습니다. TypeScript에서는 `CrewaiToolLike` 인터페이스를 충족하는 객체를 래핑할 수 있습니다.

이 통합은 다음 클래스, 함수 및 인터페이스를 내보냅니다(export).

심볼 | 언어 | 설명
------ | -------- | -----------
`CrewaiTool` | Python, TypeScript | CrewAI 도구를 ADK `FunctionTool`로 래핑하여 스키마를 변환하고 호출을 전달합니다.
`CrewaiToolConfig` | Python, TypeScript | ADK Python의 Agent Config 파일이나 ADK TypeScript의 생성자 옵션에서 `CrewaiTool`을 생성하기 위한 구성 스키마입니다.
`isCrewaiTool` | TypeScript | 객체가 `CrewaiTool`의 인스턴스인지 확인하는 타입 가드입니다.
`CrewaiToolLike` | TypeScript | `name`, `description`, `argsSchema`, `run`을 갖춘 CrewAI 호환 도구 객체를 위한 구조적 인터페이스입니다.
`CrewaiSchemaLike` | TypeScript | 허용되는 매개변수 스키마 타입입니다. Zod 스키마, `jsonSchema()` 또는 `modelJsonSchema()`를 제공하는 객체, 일반 JSON Schema 객체를 지원합니다.

## 구성

이 섹션에서는 매개변수 스키마 및 컨텍스트 구성 방법을 포함하여 CrewAI 통합의 구성 옵션을 설명합니다.

### 생성자 및 구성 옵션

`CrewaiTool`을 생성할 때 래핑된 도구의 이름과 설명을 재정의(override)할 수 있습니다.

옵션 | 필수 여부 | 기본값 | 설명
------ | -------- | ------- | -----------
`tool` | 필수 | None | 래핑할 CrewAI 도구 인스턴스입니다. ADK Python Agent Config 파일에서는 도구 인스턴스에 대한 전체 임포트 경로(fully qualified import path)를 지정하세요.
`name` | Python 생성자: 필수 (`""` 허용); Config 및 TypeScript: 선택 | 정규화된 `tool.name` | 모델에 제공되는 사용자 지정 도구 이름입니다. 비어 있거나 생략된 경우 ADK는 `tool.name`을 소문자로 변환하고 공백을 밑줄(`_`)로 바꿉니다(예: `"Custom Search"` → `"custom_search"`). ADK TypeScript에서는 `tool.name`도 없는 경우 `tool.run.name` 또는 `"crewai_tool"`로 폴백합니다.
`description` | 선택 | `tool.description` 또는 `""` | 모델에 제공되는 사용자 지정 도구 설명입니다. 비어 있거나 생략된 경우 ADK는 기본 도구의 `description`을 사용합니다.

### 매개변수 스키마, 인수 및 컨텍스트

도구 선언 및 실행 중에 `CrewaiTool`은 매개변수 스키마를 모델 함수 선언으로 변환하고, 인수를 전달하며, 요청 시 ADK 실행 컨텍스트를 함께 전달합니다.

=== "Python"

    - **스키마 변환**: `tool.args_schema`의 Pydantic 모델로부터 모델 함수 선언을 생성합니다.
    - **키워드 인수(`**kwargs`)**: 래핑된 콜러블(callable)이 `**kwargs`를 받는 경우, ADK는 `self` 같은 프레임워크 내부 키를 제거한 뒤 모든 모델 인수를 전달합니다. 콜러블이 `**kwargs` 없이 명시적 매개변수만 선언한 경우, ADK는 예상치 못한 인수를 필터링해 제외합니다.
    - **컨텍스트 주입**: 래핑된 도구의 `run` 메서드에 `tool_context` 매개변수 또는 `Context`로 타입이 지정된 매개변수를 선언하면 ADK의 `Context`를 전달받을 수 있습니다.

    ```python
    from crewai.tools import BaseTool
    from google.adk.agents.context import Context
    from google.adk.integrations.crewai import CrewaiTool
    from pydantic import BaseModel, Field


    class SessionSearchInput(BaseModel):
        query: str = Field(..., description="The search query string")


    class SessionSearchTool(BaseTool):
        name: str = "Session Search"
        description: str = "Search using the active session ID."
        args_schema: type[BaseModel] = SessionSearchInput

        def run(self, query: str, tool_context: Context | None = None, **kwargs) -> str:
            session_id = tool_context.session.id if tool_context else "unknown"
            return f"Searching for '{query}' in session {session_id}"

        def _run(self, query: str, **kwargs) -> str:
            return f"Searching for '{query}'"


    context_aware_tool = CrewaiTool(
        SessionSearchTool(),
        name="session_search",
    )
    ```

=== "TypeScript"

    - **스키마 변환**: Zod 스키마, `jsonSchema()` 또는 `modelJsonSchema()`를 제공하는 객체, 일반 JSON Schema 객체(`CrewaiSchemaLike`)를 정규화합니다.
    - **생성자 형태**: 단일 `CrewaiToolConfig` 객체(`new CrewaiTool({ tool, name, description })`)로 생성하거나, 도구 인스턴스 뒤에 옵션 객체를 전달(`new CrewaiTool(tool, { name, description })`)하여 `CrewaiTool`을 인스턴스화할 수 있습니다.
    - **컨텍스트 주입**: 래핑된 도구의 `run` 메서드에서 선택적 두 번째 인수로 `Context`를 받을 수 있습니다.

    ```typescript
    import type { Context } from "@google/adk";
    import { CrewaiTool } from "@google/adk-integrations";
    import { z } from "zod";

    const contextAwareTool = new CrewaiTool({
        tool: {
            name: "Session Search",
            description: "Search using the active session ID.",
            argsSchema: z.object({
                query: z.string().describe("The search query string"),
            }),
            run: (args: Record<string, unknown>, toolContext?: Context) => {
                const query = String(args.query ?? "");
                const sessionId = toolContext?.sessionId ?? "unknown";
                return `Searching for '${query}' in session ${sessionId}`;
            },
        },
    });
    ```

## Agent Config에서 로드하기

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python</span>
</div>

ADK Python에서는 `CrewaiTool.from_config`와 `CrewaiToolConfig`를 사용하여 [Agent Config](/ko/agents/config/) YAML 파일에서 `CrewaiTool`을 인스턴스화할 수 있습니다. `tool`에는 기존 CrewAI 도구 인스턴스의 전체 Python 경로를 지정하세요.

```yaml
tools:
  - name: google.adk.integrations.crewai.CrewaiTool
    args:
      tool: my_package.my_tools.crewai_search_tool
      name: search_with_filters
      description: Search for information with an optional result limit.
```

## 추가 리소스

- [ADK 커스텀 도구](/ko/tools-custom/)
- [CrewAI 도구 kwargs 샘플 (Python)](https://github.com/google/adk-python/tree/main/contributing/samples/integrations/crewai_tool_kwargs)
- [CrewAI 도구 문서](https://docs.crewai.com/en/concepts/tools)
- [GitHub의 CrewAI](https://github.com/crewAIInc/crewAI)
- [PyPI의 google-adk](https://pypi.org/project/google-adk/)
- [npm의 @google/adk-integrations](https://www.npmjs.com/package/@google/adk-integrations)
