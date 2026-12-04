# 사용자 선택 받기

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v0.1.0</span><span class="lst-typescript">TypeScript v1.6.0</span><span class="lst-kotlin">Kotlin v0.5.0</span>
</div>

Agent Development Kit(ADK)의 `get_user_choice` 도구는 에이전트가 실행을 일시 중지하고 최종 사용자에게 목록에서 하나의 옵션을 선택하도록 요청할 수 있게 해 줍니다. 도구를 호출할 시점과 어떤 옵션을 제시할지는 모델이 결정합니다. 클라이언트 애플리케이션이 사용자에게 옵션을 보여 주고 선택 결과를 에이전트에 다시 전달하면, 에이전트는 사용자의 답변을 바탕으로 실행을 이어갑니다. 에이전트가 구체적인 대안을 가지고 있고 사용자가 그중 하나를 결정해야 할 때 이 도구를 사용하세요. 예를 들어 다음과 같은 경우에 유용합니다.

-   검색 결과 목록에서 항공편, 호텔 또는 배송 시간대 선택하기
-   고객 계정 등 일치하는 여러 레코드 중 에이전트가 작업을 수행할 대상 고르기
-   에이전트가 주문을 실행하기 전에 요금제, 크기 또는 구성 선택하기

이 도구는 [장기 실행 함수 도구](/ko/tools-custom/function-tools/#long-run-tool)입니다. 자체적으로 결과를 반환하지 않으므로 도구 호출 시점에서 에이전트 실행이 중지되고, 클라이언트가 사용자의 선택을 제공할 때까지 대기합니다.

## 시작하기

에이전트에 `get_user_choice` 도구를 추가하고, 지침(instruction)에 언제 선택지를 제시해야 하는지 명시합니다. 다음 예제는 제안한 옵션 중 하나를 선택하도록 요청하는 여행 계획 에이전트를 생성합니다.

=== "Python"

    ```python
    from google.adk.agents import Agent
    from google.adk.tools import get_user_choice

    root_agent = Agent(
        name="trip_planner",
        model="gemini-flash-latest",
        instruction="""
            You are a travel-planning assistant. When the user should pick
            between concrete alternatives, call get_user_choice with the list
            of options. Wait for the user's choice before you continue.
        """,
        tools=[get_user_choice],
    )
    ```

=== "TypeScript"

    ```typescript
    import {LlmAgent, getUserChoiceTool} from '@google/adk';

    export const rootAgent = new LlmAgent({
      name: 'trip_planner',
      model: 'gemini-flash-latest',
      instruction: `
        You are a travel-planning assistant. When the user should pick
        between concrete alternatives, call get_user_choice with the list
        of options. Wait for the user's choice before you continue.
      `,
      tools: [getUserChoiceTool],
    });
    ```

=== "Kotlin"

    ```kotlin
    import com.google.adk.kt.agents.Instruction
    import com.google.adk.kt.agents.LlmAgent
    import com.google.adk.kt.models.Gemini
    import com.google.adk.kt.tools.GetUserChoiceTool

    val rootAgent =
        LlmAgent(
            name = "trip_planner",
            model = Gemini(name = "gemini-flash-latest"),
            instruction =
                Instruction(
                    """
                    You are a travel-planning assistant. When the user should pick
                    between concrete alternatives, call get_user_choice with the list
                    of options. Wait for the user's choice before you continue.
                    """.trimIndent()
                ),
            tools = listOf(GetUserChoiceTool()),
        )
    ```

모델이 도구를 호출하면, 다음과 같은 `get_user_choice` 함수 호출을 포함한 이벤트와 함께 실행이 종료됩니다.

```json
{
  "name": "get_user_choice",
  "id": "adk-6f1c...",
  "args": {"options": ["Window seat", "Aisle seat", "No preference"]}
}
```

이 이벤트는 장기 실행 도구 ID 목록에도 해당 함수 호출 ID를 포함하여, 이 호출이 응답을 기다리는 중임을 표시합니다. 실행을 계속하려면 다음 섹션의 설명에 따라 사용자의 선택을 반환하세요.

## 사용자 선택 반환하기

`get_user_choice` 호출을 완료하려면 클라이언트 애플리케이션에서 다음 단계를 수행합니다.

1.  실행의 이벤트를 읽어, 이벤트의 장기 실행 도구 ID 목록에 ID가 포함된 `get_user_choice` 함수 호출을 찾습니다.
2.  함수 호출 인자의 `options`를 사용자에게 표시하고 선택을 수집합니다.
3.  동일한 세션에서 `FunctionResponse`를 포함한 사용자 메시지로 새 실행을 시작합니다. 이 응답은 동일한 함수 호출 ID와 `get_user_choice` 이름을 사용해야 하며, `response` 페이로드에 선택 결과를 담아야 합니다.

에이전트는 함수 응답을 모델에 전달하고, 모델은 사용자의 선택을 반영하여 작업을 계속합니다. 다음 예제는 앞선 섹션의 에이전트를 실행하고, 첫 번째 `get_user_choice` 호출에 대해 첫 번째 옵션으로 응답한 뒤, 에이전트의 답변을 출력합니다.

=== "Python"

    ```python
    import asyncio

    from google.adk.runners import InMemoryRunner
    from google.genai import types

    APP_NAME = "trip_planner_app"
    USER_ID = "user_1"


    def find_user_choice_call(event):
        """Returns the pending get_user_choice call in an event, if any."""
        for call in event.get_function_calls():
            if (
                call.name == "get_user_choice"
                and call.id in (event.long_running_tool_ids or set())
            ):
                return call
        return None


    def print_text(event):
        if event.content and event.content.parts:
            if text := "".join(part.text or "" for part in event.content.parts):
                print(f"[{event.author}]: {text}")


    async def main():
        runner = InMemoryRunner(agent=root_agent, app_name=APP_NAME)
        session = await runner.session_service.create_session(
            app_name=APP_NAME, user_id=USER_ID
        )

        # Turn 1: the agent offers options and pauses.
        choice_call = None
        async for event in runner.run_async(
            user_id=USER_ID,
            session_id=session.id,
            new_message=types.Content(
                role="user",
                parts=[types.Part(text="Book me a seat on the 9 AM flight.")],
            ),
        ):
            choice_call = choice_call or find_user_choice_call(event)
            print_text(event)

        if not choice_call:
            return

        # Show choice_call.args["options"] to the user in your UI. This example
        # picks the first option.
        selection = choice_call.args["options"][0]

        # Turn 2: send the selection back with the same function call ID.
        async for event in runner.run_async(
            user_id=USER_ID,
            session_id=session.id,
            new_message=types.Content(
                role="user",
                parts=[
                    types.Part(
                        function_response=types.FunctionResponse(
                            id=choice_call.id,
                            name=choice_call.name,
                            response={"choice": selection},
                        )
                    )
                ],
            ),
        ):
            print_text(event)


    asyncio.run(main())
    ```

=== "TypeScript"

    ```typescript
    import {
      Event,
      InMemoryRunner,
      getFunctionCalls,
      stringifyContent,
    } from '@google/adk';
    import {FunctionCall, createUserContent} from '@google/genai';

    const APP_NAME = 'trip_planner_app';
    const USER_ID = 'user_1';

    // Returns the pending get_user_choice call in an event, if any.
    function findUserChoiceCall(event: Event): FunctionCall | undefined {
      return getFunctionCalls(event).find(
        (call) =>
          call.name === 'get_user_choice' &&
          call.id !== undefined &&
          (event.longRunningToolIds ?? []).includes(call.id),
      );
    }

    function printText(event: Event) {
      const text = stringifyContent(event);
      if (text) {
        console.log(`[${event.author}]: ${text}`);
      }
    }

    async function main() {
      const runner = new InMemoryRunner({agent: rootAgent, appName: APP_NAME});
      const session = await runner.sessionService.createSession({
        appName: APP_NAME,
        userId: USER_ID,
      });

      // Turn 1: the agent offers options and pauses.
      let choiceCall: FunctionCall | undefined;
      for await (const event of runner.runAsync({
        userId: USER_ID,
        sessionId: session.id,
        newMessage: createUserContent('Book me a seat on the 9 AM flight.'),
      })) {
        choiceCall ??= findUserChoiceCall(event);
        printText(event);
      }

      if (!choiceCall) {
        return;
      }

      // Show choiceCall.args.options to the user in your UI. This example
      // picks the first option.
      const options = choiceCall.args?.['options'] as string[];
      const selection = options[0];

      // Turn 2: send the selection back with the same function call ID.
      for await (const event of runner.runAsync({
        userId: USER_ID,
        sessionId: session.id,
        newMessage: {
          role: 'user',
          parts: [
            {
              functionResponse: {
                id: choiceCall.id,
                name: choiceCall.name,
                response: {choice: selection},
              },
            },
          ],
        },
      })) {
        printText(event);
      }
    }

    main();
    ```

=== "Kotlin"

    ```kotlin
    import com.google.adk.kt.events.Event
    import com.google.adk.kt.runners.InMemoryRunner
    import com.google.adk.kt.types.Content
    import com.google.adk.kt.types.FunctionCall
    import com.google.adk.kt.types.FunctionResponse
    import com.google.adk.kt.types.Part

    const val USER_ID = "user_1"
    const val SESSION_ID = "session_1"

    // Returns the pending get_user_choice call in an event, if any.
    fun findUserChoiceCall(event: Event): FunctionCall? =
        event.functionCalls().firstOrNull {
            it.name == "get_user_choice" && it.id in event.longRunningToolIds
        }

    fun printText(event: Event) {
        val text = event.content?.parts?.mapNotNull { it.text }?.joinToString("").orEmpty()
        if (text.isNotEmpty()) println("[${event.author}]: $text")
    }

    suspend fun main() {
        val runner = InMemoryRunner(agent = rootAgent, appName = "trip_planner_app")

        // Turn 1: the agent offers options and pauses.
        var choiceCall: FunctionCall? = null
        runner
            .runAsync(
                userId = USER_ID,
                sessionId = SESSION_ID,
                newMessage =
                    Content(
                        role = "user",
                        parts = listOf(Part(text = "Book me a seat on the 9 AM flight.")),
                    ),
            ).collect { event ->
                if (choiceCall == null) choiceCall = findUserChoiceCall(event)
                printText(event)
            }

        val call = choiceCall ?: return

        // Show the options to the user in your UI. This example picks the first one.
        val options = call.args["options"] as List<*>
        val selection = options.first().toString()

        // Turn 2: send the selection back with the same function call ID.
        val response =
            FunctionResponse(
                name = call.name,
                id = call.id,
                response = mapOf("choice" to selection),
            )
        runner
            .runAsync(
                userId = USER_ID,
                sessionId = SESSION_ID,
                newMessage = Content(role = "user", parts = listOf(Part(functionResponse = response))),
            ).collect(::printText)
    }
    ```

응답을 구현할 때는 다음 사항을 염두에 두세요.

-   **에이전트 지침에 언제 질문할지 명시하세요.** `get_user_choice`를 호출할 시점과 제시할 옵션은 모델이 결정합니다. 모델이 스스로 옵션을 고르지 않고 도구를 호출하도록, 어떤 결정이 사용자에게 속하는지와 선택을 기다려야 한다는 점을 지침에 명확히 작성하세요.
-   **클라이언트에서 선택값을 검증하세요.** ADK는 응답이 제시된 옵션 중 하나와 일치하는지 확인하지 않습니다. UI에서 자유 형식 입력을 허용하는 경우, 값을 전송하기 전에 검증하거나 목록에 없는 답변을 어떻게 처리할지 모델 지침에 안내하세요.
-   **명확한 응답 페이로드를 사용하세요.** 모델은 `response` 페이로드를 도구 호출의 결과로 읽습니다. `{"choice": "Aisle seat"}`와 같은 간단한 페이로드만으로도 모델이 작업을 이어가는 데 충분합니다.

앱에서 [재개(Resume)](/ko/runtime/resume/) 기능을 사용하는 경우, Python과 TypeScript에서는 함수 응답이 `get_user_choice` 호출을 발생시킨 invocation을 함께 대상으로 지정해야 합니다. Kotlin은 함수 호출 ID로부터 invocation을 자동으로 확인합니다. 자세한 내용은 [장기 실행 함수 도구](/ko/tools-custom/function-tools/#long-run-tool)의 장기 실행 함수 응답 관련 참고 사항을 확인하세요.

## 구성 옵션

`get_user_choice` 도구에는 별도의 구성 옵션이 없습니다. 미리 정의된 도구 인스턴스를 에이전트에 추가하면, 모델이 도구의 유일한 인자를 제공합니다.

| 인자 | 타입 | 설명 |
| :--- | :--- | :--- |
| `options` | 문자열 목록 | 사용자에게 제시할 옵션입니다. 모델이 도구를 호출할 때 이 값을 설정합니다. |

각 언어에서 이 도구는 다음과 같이 제공됩니다.

| 언어 | 도구 | 함수 호출 이름 |
| :--- | :--- | :--- |
| Python | `google.adk.tools.get_user_choice` | `get_user_choice` |
| TypeScript | `@google/adk`의 `getUserChoiceTool` | `get_user_choice` |
| Kotlin | `com.google.adk.kt.tools.GetUserChoiceTool()` | `get_user_choice` |

## 다음 단계

-   [장기 실행 함수 도구](/ko/tools-custom/function-tools/#long-run-tool): 에이전트 실행을 일시 중지하고 외부 응답을 기다리는 자체 도구를 구축해 보세요.
-   [ADK 도구에 대한 작업 확인 받기](/ko/tools-custom/confirmation/): 도구가 실행되기 전에 사용자의 확인을 받도록 설정합니다.
-   [에이전트 워크플로우를 위한 사용자 입력](/ko/graphs/human-input/): 그래프 워크플로우의 지정된 단계에서 사용자 입력을 요청합니다.
