# 함수 도구

<div class="language-support-tag">
  <span class="lst-supported">Supported in ADK</span><span class="lst-python">Python v0.1.0</span><span class="lst-typescript">TypeScript v0.2.0</span><span class="lst-go">Go v0.1.0</span><span class="lst-java">Java v0.1.0</span><span class="lst-kotlin">Kotlin v0.1.0</span>
</div>

사전 빌드된 ADK 도구가 요구 사항을 충족하지 않는 경우 사용자 지정
*함수 도구*를 만들 수 있습니다. 함수 도구를 빌드하면 독점 데이터베이스에 연결하거나
고유한 알고리즘을 구현하는 등 맞춤형 기능을 만들 수 있습니다. 예를 들어,
함수 도구 `myfinancetool`은 특정 재무 지표를 계산하는 함수일 수 있습니다.
ADK는 장기 실행 함수도 지원하므로 해당 계산에 시간이 걸리는 경우 에이전트가
다른 작업을 계속 수행할 수 있습니다.

ADK는 각각 다른 수준의 복잡성과 제어에 적합한 여러 가지 방법으로 함수 도구를
만들 수 있도록 지원합니다.

- [함수 도구](#function-tool)
- [장기 실행 함수 도구](#long-run-tool)
- [도구로서의 에이전트](#agent-tool)

## 함수 도구 {#function-tool}

Python 함수를 도구로 변환하는 것은 커스텀 로직을 에이전트에 통합하는 간단한
방법입니다. 에이전트의 `tools` 목록에 함수를 지정하면 프레임워크가 자동으로 이를
`FunctionTool`로 래핑합니다.

### 작동 방식

ADK 프레임워크는 함수 이름, docstring, 매개변수, 타입 힌트 및 기본값을 포함한
Python 함수 시그니처를 자동으로 검사하여 스키마를 생성합니다. LLM은 이 스키마를
통해 도구의 목적, 사용 시점, 필요한 인수를 파악합니다.

### 함수 시그니처 정의

잘 정의된 함수 시그니처는 LLM이 도구를 올바르게 사용하는 데 핵심적인 역할을 합니다.

#### 매개변수

매개변수는 도구가 호출될 때 수신할 것으로 예상되는 데이터를 결정합니다. 도구의 필요에 따라 필수 또는 선택 사항으로 구성할 수 있습니다.

##### 필수 매개변수

=== "Python"

    매개변수는 타입 힌트가 있지만 **기본값이 없는** 경우 **필수**로 간주됩니다.
    LLM은 도구를 호출할 때 이 인수에 대한 값을 제공해야 합니다. ADK는 매개변수별
    설명을 별도로 내보내지 않으며, 전체 docstring이 도구의 단일 최상위
    `description`이 되므로 각 매개변수를 docstring 안에 설명하세요.

    ???+ "예: 필수 매개변수"
        ```python
        def get_weather(city: str, unit: str):
            """
            Retrieves the weather for a city in the specified unit.

            Args:
                city (str): The city name.
                unit (str): The temperature unit, either 'Celsius' or 'Fahrenheit'.
            """
            # ... function logic ...
            return {"status": "success", "report": f"Weather for {city} is sunny."}
        ```

    이 예에서 `city`와 `unit`은 모두 필수입니다. LLM이 둘 중 하나 없이
    `get_weather`를 호출하려고 하면 ADK는 LLM에 오류를 반환하여 호출을 수정하도록
    유도합니다.

=== "Go"

    Go에서는 구조체 태그를 사용하여 JSON 스키마를 제어합니다. 두 가지 기본 태그는
    `json`과 `jsonschema`입니다.

    매개변수는 구조체 필드의 `json` 태그에 `omitempty` 또는 `omitzero` 옵션이
    **없는** 경우 **필수**로 간주됩니다.

    `jsonschema` 태그는 인수의 설명을 제공하는 데 사용됩니다. 이는 LLM이 인수가
    무엇인지 이해하는 데 중요합니다.

    ???+ "예: 필수 매개변수"
        ```go
        // GetWeatherParams defines the arguments for the getWeather tool.
        type GetWeatherParams struct {
            // This field is REQUIRED (no "omitempty").
            // The jsonschema tag provides the description.
            Location string `json:"location" jsonschema:"The city and state, e.g., San Francisco, CA"`

            // This field is also REQUIRED.
            Unit     string `json:"unit" jsonschema:"The temperature unit, either 'celsius' or 'fahrenheit'"`
        }
        ```

    이 예에서 `location`과 `unit`은 모두 필수입니다.

=== "Java"

    Java에서는 기본형(primitive type, 예: `int`, `double`, `boolean`)이 `null`이
    될 수 없으므로 본질적으로 **필수**입니다. 객체 타입(`String` 또는 `Integer` 등)은
    명시적으로 선택 사항으로 표시하지 않는 한 일반적으로 필수로 간주됩니다.

    `@Schema` 어노테이션은 인수의 설명을 제공하는 데 사용되며 매개변수 속성을
    명시적으로 정의할 수 있습니다. 이는 LLM이 인수가 무엇인지 이해하는 데 중요합니다.

    ???+ "예: 필수 매개변수"
        ```java
        // The @Schema annotation on the parameter provides the description.
        public static Map<String, Object> getWeather(
            @Schema(description = "The city and state, e.g., San Francisco, CA", name = "location")
            String location,

            @Schema(description = "The temperature unit, either 'Celsius' or 'Fahrenheit'", name = "unit")
            String unit) {

            // ... function logic ...
            return Map.of("status", "success", "report", "Weather for " + location + " is sunny.");
        }
        ```

    이 예에서 `location`과 `unit`은 모두 필수입니다.

=== "Kotlin"

    Kotlin에서는 매개변수가 non-nullable 타입이고 기본값이 없으면 기본적으로
    **필수**로 간주됩니다. LLM은 이러한 인수에 대한 값을 제공해야 합니다.

    `@Param` 어노테이션은 인수의 설명을 제공하는 데 사용됩니다. 이는 LLM이 인수가
    무엇인지 이해하는 데 중요합니다.

    ???+ "예: 필수 매개변수"
        ```kotlin
        --8<-- "examples/kotlin/snippets/tools/function-tools/RequiredParams.kt:required_params"
        ```

    이 예에서 `location`과 `unit`은 모두 필수입니다.

##### 선택적 매개변수

=== "Python"

    매개변수는 **기본값**을 제공하는 경우에만 **선택 사항**으로 간주됩니다. 이 접근
    방식은 선택적 인수를 정의하는 표준 Python 방식입니다.
    `typing.Optional[SomeType]` 또는 `| None` 구문(Python 3.10 이상)으로
    매개변수에 어노테이션을 추가하는 것만으로는 선택 사항이 되지 **않습니다**.
    기본값이 없으면 매개변수는 계속 필수로 유지됩니다.

    기본값은 실제로 선택 사항인 값에만 사용하세요. 모델이 사용자 요청에서
    추론해야 하거나 사용자에게 물어봐야 하는 정보에는 기본값을 추가하지 마세요.

    ???+ "예: 선택적 매개변수"
        ```python
        def search_flights(destination: str, departure_date: str, flexible_days: int = 0):
            """
            Searches for flights.

            Args:
                destination (str): The destination city.
                departure_date (str): The desired departure date.
                flexible_days (int, optional): Number of flexible days for the search. Defaults to 0.
            """
            # ... function logic ...
            if flexible_days > 0:
                return {"status": "success", "report": f"Found flexible flights to {destination}."}
            return {"status": "success", "report": f"Found flights to {destination} on {departure_date}."}
        ```

    여기서 `flexible_days`는 선택 사항입니다. LLM은 이를 제공하도록 선택할 수 있지만
    필수는 아닙니다.

=== "Go"

    매개변수는 구조체 필드의 `json` 태그에 `omitempty` 또는 `omitzero` 옵션이 있는
    경우 **선택 사항**으로 간주됩니다.

    ???+ "예: 선택적 매개변수"
        ```go
        // GetWeatherParams defines the arguments for the getWeather tool.
        type GetWeatherParams struct {
            // Location is required.
            Location string `json:"location" jsonschema:"The city and state, e.g., San Francisco, CA"`

            // Unit is optional.
            Unit string `json:"unit,omitempty" jsonschema:"The temperature unit, either 'celsius' or 'fahrenheit'"`

            // Days is optional.
            Days int `json:"days,omitzero" jsonschema:"The number of forecast days to return (defaults to 1)"`
        }
        ```
    여기서 `unit`과 `days`는 선택 사항입니다. LLM은 이를 제공하도록 선택할 수 있지만
    필수는 아닙니다.

=== "Java"

    Java에서는 `null` 값을 허용하는 객체 타입(`int` 대신 `Integer` 등)을 사용하거나,
    `java.util.Optional`을 사용해 명시적으로 선택 사항으로 정의하여 매개변수를
    **선택 사항**으로 지정할 수 있습니다.

    ???+ "예: 선택적 매개변수"
        ```java
        import java.util.Map;
        import java.util.Optional;

        public static Map<String, Object> searchFlights(
            @Schema(description = "The destination city.", name = "destination")
            String destination,

            @Schema(description = "The desired departure date.", name = "departureDate")
            String departureDate,

            @Schema(description = "Number of flexible days for the search. Defaults to 0.", name = "flexibleDays")
            Optional<Integer> flexibleDays) {

            // ... function logic ...
            int days = flexibleDays.orElse(0);
            if (days > 0) {
                return Map.of("status", "success", "report", "Found flexible flights to " + destination + ".");
            }
            return Map.of("status", "success", "report", "Found flights to " + destination + " on " + departureDate + ".");
        }
        ```

    여기서 `flexibleDays`는 선택 사항입니다. LLM은 이를 제공하도록 선택할 수 있지만
    필수는 아닙니다.

=== "Kotlin"

    Kotlin에서는 매개변수가 **nullable 타입**이거나 **기본값**이 있는 경우
    **선택 사항**으로 간주됩니다.

    ???+ "예: 선택적 매개변수"
        ```kotlin
        --8<-- "examples/kotlin/snippets/tools/function-tools/OptionalParams.kt:optional_params"
        ```

    여기서 `flexibleDays`는 선택 사항입니다. LLM은 이를 제공하도록 선택할 수 있지만
    필수는 아닙니다.

##### `typing.Optional`을 사용한 선택적 매개변수

매개변수가 `None`일 수 있음을 나타내려면 `typing.Optional[SomeType]` 또는
`| None` 구문(Python 3.10 이상)을 사용하세요. 표준 선택적 매개변수로 만들려면
이를 기본값 `None`과 함께 사용해야 하며, 어노테이션만으로는 매개변수가 필수로
남습니다.

???+ "예: `typing.Optional`"
    === "Python"

        ```python
        from typing import Optional

        def create_user_profile(username: str, bio: Optional[str] = None):
            """
            Creates a new user profile.

            Args:
                username (str): The user's unique username.
                bio (str, optional): A short biography for the user. Defaults to None.
            """
            # ... function logic ...
            if bio:
                return {"status": "success", "message": f"Profile for {username} created with a bio."}
            return {"status": "success", "message": f"Profile for {username} created."}
        ```

##### Pydantic 모델 매개변수

`pydantic.BaseModel` 서브클래스나 `list[Model]`, `Optional[Model]`, 또는 모델의
유니온으로 매개변수에 어노테이션을 추가하세요. ADK는 도구 선언 내부에 모델의
스키마를 중첩하고, 함수가 실행되기 전에 LLM이 제공한 객체를 해당 클래스의
인스턴스로 변환합니다.

???+ "예: Pydantic 모델 매개변수"
    === "Python"

        ```python
        import pydantic

        class UserProfile(pydantic.BaseModel):
            """A user's profile."""

            name: str
            age: int

        def create_user(profile: UserProfile):
            """
            Creates a user account.

            Args:
                profile (UserProfile): The profile to create the account from.
            """
            # 'profile' receives a UserProfile instance, not a dict.
            return {"status": "success", "name": profile.name}
        ```

##### 가변 매개변수(`*args` 및 `**kwargs`)

다른 목적으로 함수 시그니처에 `*args`(가변 위치 인수) 및 `**kwargs`(가변 키워드
인수)를 포함할 수는 있지만, LLM용 도구 스키마를 생성할 때 **ADK 프레임워크에서
무시**됩니다. LLM은 이를 인식하지 못하며 인수를 전달할 수도 없습니다. LLM으로부터
전달받아야 하는 모든 데이터에는 명시적으로 정의된 매개변수를 사용하는 것이 가장
좋습니다.

#### 컨텍스트 주입

컨텍스트 주입(context injection)을 사용하면 커스텀 함수에서 세션 상태나 사용
가능한 액션 등 에이전트의 환경에 접근할 수 있습니다. 이를 활성화하려면 함수에
`ToolContext` 타입의 매개변수를 추가하세요. ADK는 함수가 실행되기 전에 컨텍스트
데이터를 자동으로 주입하며, 이 매개변수가 LLM에 노출되지 않도록 합니다.

```python
from google.adk.tools import ToolContext

def my_tool(arg1: str, tool_context: ToolContext):
    # Example: Accessing session state
    user_id = tool_context.state.get("user_id")
    # Example: Triggering an action
    # tool_context.actions.transfer_to_agent = "secondary_agent"
```

`ToolContext`는 다음에 대한 접근을 제공합니다:

- **`state`:** 세션 범위 데이터를 위한 딕셔너리 형태 객체입니다.
- **`actions`:** 에이전트 동작 제어용 객체입니다(예: `transfer_to_agent`).
- **메서드**: `load_artifact` 또는 `save_artifact`와 같이 아티팩트를 처리하기 위한 메서드입니다.

##### 매개변수 이름 사용자 지정

기본적으로 주입되는 매개변수 이름은 `tool_context`이지만, 원하는 어떤 이름으로든
지정할 수 있습니다. ADK는 이름이 아니라 `ToolContext` 타입 어노테이션으로 이를
감지합니다. 예를 들어 `ctx`라는 이름을 사용하려면 다음과 같이 작성합니다:

```python
from google.adk.tools import ToolContext

def my_tool(arg1: str, ctx: ToolContext):
    # 'ctx' receives the ToolContext because of its type annotation
    user_id = ctx.state.get("user_id")
```

#### 반환 타입

함수 도구의 권장 반환 타입은 Python에서는 **딕셔너리(`dict`)**, Java에서는
**`Map`** 또는 커스텀 **Record / POJO**, TypeScript에서는 **객체(`object`)**,
Kotlin에서는 **`Map`** 또는 **Data Class**입니다. 키-값 쌍으로 응답을 구조화하면
LLM에 풍부한 컨텍스트와 명확한 의미를 전달할 수 있습니다. 함수가 딕셔너리나 맵
이외의 타입을 반환하는 경우 프레임워크는 이를 **`"result"`**라는 단일 키를 가진
딕셔너리로 자동 래핑합니다.

반환 값은 가능한 한 설명적으로 작성하세요. *예를 들어,* 숫자 오류 코드만 반환하는
대신 사람이 읽을 수 있는 설명이 담긴 `"error_message"` 키를 포함한 딕셔너리를
반환하세요. 결과를 해석해야 하는 주체는 일반 코드가 아니라 **LLM**이라는 점을
기억하세요. 모범 사례로 반환 딕셔너리에 `"status"` 키를 포함하여 전체 실행
결과(예: `"success"`, `"error"`, `"pending"`)를 나타내면 LLM에 작업 상태를
명확히 전달할 수 있습니다.

#### Docstrings

함수의 docstring은 도구의 **설명** 역할을 하며 LLM으로 전송됩니다. 따라서 잘
작성되고 포괄적인 docstring은 LLM이 도구를 효과적으로 사용하는 방법을 이해하는 데
중요합니다. 함수의 목적, 매개변수의 의미 및 예상 반환 값을 명확하게 설명하세요.
Java에서는 Javadoc 주석이나 메서드의 `@Schema(description="...")` 어노테이션을
이 설명으로 사용할 수 있습니다. Kotlin에서는 KDoc 주석이나
`@Tool(description="...")` 및 `@Param(description="...")` 어노테이션을 사용하여
이러한 설명을 제공할 수 있습니다.

### 도구 간 데이터 전달

에이전트가 여러 도구를 순서대로 호출할 때 한 도구에서 다른 도구로 데이터를 전달해야
할 수 있습니다. 권장되는 방법은 세션 상태에서 `temp:` 접두사를 사용하는 것입니다.

도구는 `temp:` 변수에 데이터를 쓸 수 있고 후속 도구는 이를 읽을 수 있습니다. 이
데이터는 현재 호출에만 사용할 수 있으며 이후에는 삭제됩니다.

!!! note "공유 호출 컨텍스트"

    단일 에이전트 턴 내의 모든 도구 호출은 동일한 `InvocationContext`를
    공유합니다. 즉, 동일한 임시(`temp:`) 상태를 공유하므로 도구 간에 데이터를
    전달할 수 있습니다.

### 예

??? "예"

    === "Python"

        이 도구는 지정된 종목 기호(티커)의 주가를 가져오는 Python 함수입니다.

        <u>참고</u>: 이 도구를 사용하기 전에 `pip install yfinance` 라이브러리를
        설치해야 합니다.

        ```python
        --8<-- "examples/python/snippets/tools/function-tools/func_tool.py"
        ```

        이 도구의 반환 값은 딕셔너리로 래핑됩니다.

        ```json
        {"result": "$123"}
        ```

    === "TypeScript"

        이 도구는 모의 주가 값을 조회합니다.

        ```typescript
        --8<-- "examples/typescript/snippets/tools/function-tools/function-tools-example.ts"
        ```

        이 도구의 반환 값은 객체입니다.

        ```json
        For input `GOOG`: {"price": 2800.0, "currency": "USD"}
        ```

    === "Go"

        이 도구는 모의 주가 데이터를 조회합니다.

        ```go
        import (
            "google.golang.org/adk/v2/agent"
            "google.golang.org/adk/v2/agent/llmagent"
            "google.golang.org/adk/v2/model/gemini"
            "google.golang.org/adk/v2/runner"
            "google.golang.org/adk/v2/session"
            "google.golang.org/adk/v2/tool"
            "google.golang.org/adk/v2/tool/functiontool"
            "google.golang.org/genai"
        )

        --8<-- "examples/go/snippets/tools/function-tools/func_tool.go"
        ```

        이 도구의 반환 값은 `getStockPriceResults` 인스턴스가 됩니다.

        ```json
        For input `{"symbol": "GOOG"}`: {"price":300.6,"symbol":"GOOG"}
        ```

    === "Java"

        이 도구는 모의 주가 데이터를 조회합니다.

        ```java
        --8<-- "examples/java/snippets/src/main/java/tools/StockPriceAgent.java:full_code"
        ```

        이 도구의 반환 값은 `Map<String, Object>`로 래핑됩니다.

        ```json
        For input `GOOG`: {"symbol": "GOOG", "price": "1.0"}
        ```

    === "Kotlin"

        이 도구는 모의 주가 데이터를 조회합니다.

        ```kotlin
        --8<-- "examples/kotlin/snippets/tools/function-tools/FuncTool.kt:full_example"
        ```

        이 도구의 반환 값은 `Map`입니다.

        ```json
        For input `GOOG`: {"symbol": "GOOG", "price": 123.45}
        ```

### 모범 사례

함수를 정의하는 데 상당한 유연성이 있지만 단순성이 LLM의 사용성을 향상시킨다는
점을 기억하세요. 다음 지침을 고려하세요.

- **매개변수가 적을수록 좋습니다:** 복잡성을 줄이기 위해 매개변수 수를
  최소화하세요.
- **단순한 데이터 유형:** 가능한 경우 사용자 지정 클래스보다 `str` 및 `int`와 같은
  기본 데이터 유형을 선호하세요.
- **의미 있는 이름:** 함수의 이름과 매개변수 이름은 LLM이 도구를 해석하고 활용하는
  방식에 큰 영향을 미칩니다. 함수의 목적과 입력의 의미를 명확하게 반영하는 이름을
  선택하세요. `do_stuff()` 또는 `beAgent()`와 같은 일반적인 이름은 피하세요.
- **병렬 실행을 위한 빌드:** 여러 도구가 실행될 때 비동기 작업을 위해 빌드하여
  함수 호출 성능을 향상시킵니다. 도구에 대한 병렬 실행을 활성화하는 방법에 대한
  정보는 [병렬 실행으로 도구 성능 향상](/ko/tools-custom/performance/)을
  참고하세요.

## 장기 실행 함수 도구 {#long-run-tool}

이 도구는 에이전트 워크플로 외부에서 처리되며 에이전트 실행을 블로킹하지 않고
상당한 처리 시간이 걸리는 작업을 시작하고 관리할 수 있도록 설계되었습니다. 이
도구는 `FunctionTool`의 하위 클래스입니다.

`LongRunningFunctionTool`을 사용할 때 함수는 장기 실행 작업을 시작하고 선택적으로
장기 실행 작업 ID와 같은 **초기 결과**를 반환할 수 있습니다. 장기 실행 함수 도구가
호출되면 에이전트 `Runner`는 에이전트 실행을 일시 중지하여, 에이전트 클라이언트가
작업을 계속 진행할지 아니면 장기 실행 작업이 완료될 때까지 대기할지 결정할 수
있도록 합니다. 에이전트 클라이언트는 장기 실행 작업의 진행 상황을 조회하고 중간 또는
최종 응답을 다시 전달할 수 있으며, 이후 에이전트는 다른 작업을 이어갈 수 있습니다.
예를 들어 작업을 진행하기 전에 사람의 승인이 필요한 Human-in-the-Loop 시나리오가
이에 해당합니다.

!!! warning "Warning: Execution handling"

    장기 실행 함수 도구는 에이전트 워크플로의 일부로 장기 실행 작업을 시작하고
    *관리*하기 위해 설계되었으며, 실제 장기 작업을 직접 ***수행***하지는 않습니다.
    완료하는 데 오랜 시간이 걸리는 작업은 별도의 서버나 워커에서 처리하도록 구현해야
    합니다.

!!! tip "Tip: Parallel execution"

    빌드하는 도구 유형에 따라 장기 실행 도구를 만드는 것보다 비동기 작업으로
    설계하는 것이 더 적합한 해결책일 수 있습니다. 자세한 내용은
    [병렬 실행으로 도구 성능 향상](/ko/tools-custom/performance/)을 참고하세요.

### 작동 방식

Python에서는 함수를 `LongRunningFunctionTool`로 래핑합니다. Java에서는 메서드
이름을 `LongRunningFunctionTool.create()`에 전달합니다. TypeScript에서는
`LongRunningFunctionTool` 클래스를 인스턴스화합니다. Go에서는
`functiontool.New`에 전달하는 `functiontool.Config`에서
`IsLongRunning: true`를 설정합니다.

1. **시작:** LLM이 도구를 호출하면 함수가 장기 실행 작업을 시작합니다.
2. **초기 업데이트:** 함수는 선택적으로 초기 결과(예: 장기 실행 작업 ID)를 반환할
   수 있습니다. ADK 프레임워크는 이 결과를 `FunctionResponse`에 담아 LLM에 전달하며,
   이를 통해 LLM이 사용자에게 현재 상태, 진행률 또는 안내 메시지를 알릴 수 있습니다.
   그런 다음 에이전트 실행이 종료(일시 중지)됩니다.
3. **계속 또는 대기:** 각 에이전트 실행이 완료된 후 에이전트 클라이언트는 장기 실행
   작업의 진행 상황을 확인하고, 중간 응답으로 에이전트 실행을 이어갈지(진행 상황
   업데이트용) 아니면 최종 응답을 받을 때까지 기다릴지 결정할 수 있습니다. 다음
   실행을 진행하려면 에이전트 클라이언트가 중간 또는 최종 응답을 에이전트에 다시
   전달해야 합니다.
4. **프레임워크 처리:** ADK 프레임워크가 후속 실행을 관리하며, 에이전트
   클라이언트가 보낸 중간 또는 최종 `FunctionResponse`를 LLM에 전달하여 사용자
   친화적인 메시지를 생성합니다.

### 도구 만들기

도구 함수를 정의하고 `LongRunningFunctionTool` 클래스를 사용하여 래핑합니다.

=== "Python"

    ```python
    --8<-- "examples/python/snippets/tools/function-tools/human_in_the_loop.py:define_long_running_function"
    ```

=== "TypeScript"

    ```typescript
    --8<-- "examples/typescript/snippets/tools/function-tools/long-running-function-tool-example.ts:define_long_running_function"
    ```

=== "Go"

    ```go
    import (
        "google.golang.org/adk/v2/agent"
        "google.golang.org/adk/v2/agent/llmagent"
        "google.golang.org/adk/v2/model/gemini"
        "google.golang.org/adk/v2/tool"
        "google.golang.org/adk/v2/tool/functiontool"
        "google.golang.org/genai"
    )

    --8<-- "examples/go/snippets/tools/function-tools/long-running-tool/long_running_tool.go:create_long_running_tool"
    ```

=== "Java"

    ```java
    import com.google.adk.agents.LlmAgent;
    import com.google.adk.tools.LongRunningFunctionTool;
    import java.util.HashMap;
    import java.util.Map;

    public class ExampleLongRunningFunction {

      // Define your Long Running function.
      // Ask for approval for the reimbursement.
      public static Map<String, Object> askForApproval(String purpose, double amount) {
        // Simulate creating a ticket and sending a notification
        System.out.println(
            "Simulating ticket creation for purpose: " + purpose + ", amount: " + amount);

        // Send a notification to the approver with the link of the ticket
        Map<String, Object> result = new HashMap<>();
        result.put("status", "pending");
        result.put("approver", "Sean Zhou");
        result.put("purpose", purpose);
        result.put("amount", amount);
        result.put("ticket-id", "approval-ticket-1");
        return result;
      }

      public static void main(String[] args) throws NoSuchMethodException {
        // Pass the method to LongRunningFunctionTool.create
        LongRunningFunctionTool approveTool =
            LongRunningFunctionTool.create(ExampleLongRunningFunction.class, "askForApproval");

        // Include the tool in the agent
        LlmAgent approverAgent =
            LlmAgent.builder()
                // ...
                .tools(approveTool)
                .build();
      }
    }
    ```

=== "Kotlin"

    Kotlin에서는 `@Tool` 어노테이션의 `isLongRunning` 속성을 `true`로 설정하여
    장기 실행 함수 도구를 만들 수 있습니다.

    ```kotlin
    --8<-- "examples/kotlin/snippets/tools/function-tools/LongRunningTool.kt:long_running_tool"
    ```

### 중간 / 최종 결과 업데이트

에이전트 클라이언트는 장기 실행 함수 호출과 함께 이벤트를 수신하고 티켓 상태를
확인합니다. 그런 다음 에이전트 클라이언트는 중간 또는 최종 응답을 다시 보내 진행
상황을 업데이트할 수 있습니다. 프레임워크는 이 값(`None`인 경우에도)을 LLM에 다시
보내는 `FunctionResponse`의 내용에 패키징합니다.

!!! note "Note: Long running function response with Resume feature"

    ADK 에이전트 워크플로가
    [재개](/ko/runtime/resume/) 기능으로 구성된 경우 장기 실행
    함수 응답과 함께 호출 ID(`invocation_id`) 매개변수도 포함해야 합니다.
    제공하는 호출 ID는 장기 실행 함수 요청을 생성한 것과 동일한
    호출이어야 합니다. 그렇지 않으면 시스템이 응답으로 새 호출을 시작합니다.
    에이전트가 재개 기능을 사용하는 경우 응답에 포함될 수 있도록
    장기 실행 함수 요청과 함께 호출 ID를 매개변수로 포함하는 것을 고려하세요.
    재개 기능 사용에 대한 자세한 내용은
    [중지된 에이전트 재개](/ko/runtime/resume/)를 참고하세요.

    **Kotlin**에서는 러너가 함수 응답 자체의 호출 ID로부터 호출을 확인하므로
    `runAsync`에 `invocationId`를 전달할 필요가 없습니다. 세션의 함수 호출과
    일치하는 ID가 없는 응답은 대신 예외를 발생시킵니다.

??? Tip "Applies to only Java ADK"

    함수 도구에 `ToolContext`를 전달할 때는 다음 두 조건 중 하나를 충족해야 합니다.

    - 함수 시그니처의 `ToolContext` 매개변수에 스키마 어노테이션을 함께 지정합니다. 예:

      ```
      @com.google.adk.tools.Annotations.Schema(name = "toolContext") ToolContext toolContext
      ```
    또는

    - 다음 `-parameters` 플래그가 mvn 컴파일러 플러그인에 설정됩니다.

    ```
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.14.0</version> <!-- or newer -->
                <configuration>
                    <compilerArgs>
                        <arg>-parameters</arg>
                    </compilerArgs>
                </configuration>
            </plugin>
        </plugins>
    </build>
    ```

=== "Python"

    ```python
    --8<-- "examples/python/snippets/tools/function-tools/human_in_the_loop.py:call_reimbursement_tool"
    ```

=== "TypeScript"

    ```typescript
    --8<-- "examples/typescript/snippets/tools/function-tools/long-running-function-tool-example.ts"
    ```

=== "Go"

    다음 예는 다중 턴 워크플로를 보여줍니다. 먼저 사용자는 에이전트에게 티켓을
    만들도록 요청합니다. 에이전트는 장기 실행 도구를 호출하고 클라이언트는
    `FunctionCall` ID를 캡처합니다. 그런 다음 클라이언트는 티켓 ID와 최종 상태를
    제공하기 위해 후속 `FunctionResponse` 메시지를 에이전트에 다시 보내 비동기
    작업 완료를 시뮬레이션합니다.

    ```go
    --8<-- "examples/go/snippets/tools/function-tools/long-running-tool/long_running_tool.go:run_long_running_tool"
    ```

=== "Java"

    ```java
    --8<-- "examples/java/snippets/src/main/java/tools/LongRunningFunctionExample.java:full_code"
    ```

=== "Kotlin"

    ```kotlin
    --8<-- "examples/kotlin/snippets/tools/function-tools/LongRunningTool.kt:call_reimbursement_tool"
    ```

??? "Python complete example: Reimbursement Approval"

    ```python
    --8<-- "examples/python/snippets/tools/function-tools/human_in_the_loop.py"
    ```

#### 이 예의 주요 측면

- **`LongRunningFunctionTool`**: 제공된 메서드/함수를 래핑하고 장기 실행으로
  표시합니다. 프레임워크는 다른 함수 도구와 마찬가지로 이 함수를 한 번만 호출하며
  제너레이터에서 `yield`된 값은 소비하지 않습니다.
- **에이전트 지침**: LLM이 도구를 사용하고, 이후 에이전트 클라이언트가 보내는
  진행 상황 및 완료 `FunctionResponse`를 해석하여 사용자에게 업데이트하도록
  지시합니다.
- **초기 반환**: 함수가 반환하는 값은 무엇이든 첫 번째 `FunctionResponse`로
  전송되며, 함수가 아무것도 반환하지 않거나 빈 값을 반환하면 응답을 내보내지
  않습니다. 이후의 모든 진행 상황 또는 완료 업데이트는 에이전트 클라이언트가
  보내는 `FunctionResponse`입니다.
- **Kotlin에는 `LongRunningFunctionTool` 클래스가 없음**: 함수에
  `@Tool(isLongRunning = true)`을 어노테이션하거나 `BaseTool` 서브클래스에
  `isLongRunning = true`를 전달합니다.
- **Kotlin 턴 수**: 위 도구는 `Unit` 대신 값을 반환하므로, 재개할 수
  없는(non-resumable) 앱은 해당 플레이스홀더를 모델에 보내고 두 번째로 호출하여
  중간 응답으로 턴 1을 종료합니다. 재개 가능한(resumable) 앱은 두 번째 모델
  호출 없이 함수 호출에서 일시 중지됩니다. `Unit`을 반환하면 플레이스홀더 응답이
  완전히 억제되어 어느 모드에서든 함수 호출에서 턴이 종료됩니다.

## 도구로서의 에이전트 {#agent-tool}

이 기능을 사용하면 시스템 내의 다른 에이전트의 기능을 도구로 호출하여 활용할 수
있습니다. 도구로서의 에이전트를 사용하면 다른 에이전트를 호출하여 특정 작업을
수행하도록 하여 효과적으로 **책임을 위임**할 수 있습니다. 이는 개념적으로 다른
에이전트를 호출하고 에이전트의 응답을 함수의 반환 값으로 사용하는 Python 함수를
만드는 것과 유사합니다.

### 하위 에이전트와의 주요 차이점

도구로서의 에이전트와 하위 에이전트를 구별하는 것이 중요합니다.

- **도구로서의 에이전트:** 에이전트 A가 에이전트 B를 도구로 호출하면(도구로서의
  에이전트 사용) 에이전트 B의 답변은 에이전트 A로 **다시 전달**되며, 에이전트 A는
  답변을 요약하고 사용자에게 응답을 생성합니다. 에이전트 A는 제어권을 유지하고
  향후 사용자 입력을 계속 처리합니다.
- **하위 에이전트:** 에이전트 A가 에이전트 B를 하위 에이전트로 호출하면 사용자에게
  응답하는 책임이 완전히 **에이전트 B로 이전**됩니다. 에이전트 A는 사실상 루프에서
  벗어납니다. 모든 후속 사용자 입력은 에이전트 B에서 응답합니다.

### `AgentTool` 사용

에이전트를 도구로 사용하려면 `AgentTool` 클래스로 에이전트를 래핑합니다.

=== "Python"

    ```python
    tools=[AgentTool(agent=agent_b)]
    ```

=== "TypeScript"

    ```typescript
    tools: [new AgentTool({agent: agentB})]
    ```

=== "Go"

    ```go
    agenttool.New(agent, &agenttool.Config{...})
    ```

=== "Java"

    ```java
    AgentTool.create(agent)
    ```

=== "Kotlin"

    ```kotlin
    AgentTool(agent = agentB)
    ```

!!! note "Python: `single_turn` 하위 에이전트 사용 고려"

    ADK Python의 표준 인라인 위임에서는 에이전트를 `AgentTool`로 래핑하는 대신
    하위 에이전트에 `mode="single_turn"`을 설정하고 `sub_agents=[...]`로 연결하는
    방식을 권장합니다. ADK는 하위 에이전트를 도구로 제공하고 상위 에이전트의 세션
    내에서 인라인으로 실행합니다. 자세한 내용은
    [에이전트 협업](/ko/workflows/collaboration/)을 참고하세요.

### 에이전트 도구 사용자 지정

`AgentTool` 클래스는 동작을 사용자 지정하기 위한 다음 속성을 제공합니다.

#### 요약 건너뛰기

**`skip_summarization`** (boolean)
`True`로 설정하면 프레임워크는 도구 에이전트의 응답에 대한 **LLM 기반 요약을
건너뜁니다**. 도구의 응답이 이미 잘 정돈된 형식이어서 추가 가공이 필요하지 않은
경우에 유용합니다.

- **사용법:** Python/TypeScript (`skip_summarization`), Kotlin/Java
  (`skipSummarization`).

??? "Example"

    === "Python"

        ```python
        --8<-- "examples/python/snippets/tools/function-tools/summarizer.py"
        ```

    === "TypeScript"

        ```typescript
        --8<-- "examples/typescript/snippets/tools/function-tools/agent-as-a-tool-example.ts"
        ```

    === "Go"

        ```go
        import (
            "google.golang.org/adk/v2/agent"
            "google.golang.org/adk/v2/agent/llmagent"
            "google.golang.org/adk/v2/model/gemini"
            "google.golang.org/adk/v2/tool"
            "google.golang.org/adk/v2/tool/agenttool"
            "google.golang.org/genai"
        )

        --8<-- "examples/go/snippets/tools/function-tools/func_tool.go:agent_tool_example"
        ```

    === "Java"

        ```java
        --8<-- "examples/java/snippets/src/main/java/tools/AgentToolCustomization.java:full_code"
        ```

    === "Kotlin"

        ```kotlin
        --8<-- "examples/kotlin/snippets/tools/function-tools/AgentTool.kt:agent_tool"
        ```

##### 작동 방식

1. `root_agent`가 긴 텍스트를 받으면 지침에 따라 긴 텍스트에 대해 'summarize'
   도구를 사용하도록 지시합니다.
2. 프레임워크는 'summarize'를 `summary_agent`를 래핑하는 `AgentTool`로
   인식합니다.
3. 내부적으로 `root_agent`는 긴 텍스트를 입력으로 `summary_agent`를 호출합니다.
4. `summary_agent`는 지침에 따라 텍스트를 처리하고 요약을 생성합니다.
5. **`summary_agent`의 응답은 `root_agent`로 다시 전달됩니다.**
6. 그런 다음 `root_agent`는 요약 결과를 받아 사용자에게 전달할 최종 응답을 구성할
   수 있습니다(예: "Here's a summary of the text: ...").

#### 그라운딩 메타데이터 전파

**`propagate_grounding_metadata`** (boolean, 기본값: `False`)
`True`로 설정하면 하위 에이전트가 생성한 Google Search 출처(citation)와 같은
그라운딩 메타데이터를 상위 에이전트의 세션 상태로 자동 전달합니다. 이 사용자
지정을 통해 전문 검색 에이전트를 도구로 사용할 때 출처 정보가 보존되도록
보장합니다.

=== "Python"

    ```python
    from google.adk.agents import Agent
    from google.adk.tools import AgentTool

    search_specialist_agent = Agent(
        # Specify your generative model
        model="gemini-flash-latest",
        name="search_specialist_agent",
        instruction=(
            "You are a search expert. Find and "
            "compile citations on requested topics."
        ),
        # Add any search tools here
    )

    search_agent_tool = AgentTool(
        agent=search_specialist_agent,
        # Keeps citations intact back to the root
        propagate_grounding_metadata=True
    )

    root_agent = Agent(
        model="gemini-flash-latest",
        name="root_agent",
        description=(
            "A central coordinator that delegates "
            "to specialist agents."
        ),
        tools=[search_agent_tool]
    )
    ```

#### 플러그인 상속 제어

에이전트를 `AgentTool`로 감쌀 때 `include_plugins` 파라미터를 사용하여 상위
러너로부터 플러그인을 상속받을지 여부를 제어할 수 있습니다.

- **`include_plugins=True` (기본값):** 하위 에이전트는 상위 에이전트의 모든
  플러그인을 상속받아 추적 스팬(trace spans) 및 이벤트 스트리밍을 유지합니다.
- **`include_plugins=False`:** 하위 에이전트는 상위 에이전트의 플러그인 환경을
  상속받지 않고 격리된 환경에서 실행됩니다. 에이전트의 실행을 자립적(self-contained)으로
  유지하고 상위 에이전트의 플러그인 환경에 영향을 받지 않도록 하려면 이 설정을
  사용하세요.

=== "Python"

    ```python
    from google.adk.tools import agent_tool

    # Placeholder definition for MyImageAgent
    class MyImageAgent:
        def __init__(
            self, name="My Agent", description="A simple image agent."
        ):
            self.name = name
            # Added description attribute
            self.description = description 

    # Example 1: Isolate MyImageAgent from parent plugins
    my_isolated_tool = agent_tool.AgentTool(
        agent=MyImageAgent(), # Instantiate MyImageAgent
        include_plugins=False
    )

    # Example 2: Inherit plugins
    my_observable_tool = agent_tool.AgentTool(
        agent=MyImageAgent(), # Instantiate MyImageAgent
        include_plugins=True
    )
    ```
