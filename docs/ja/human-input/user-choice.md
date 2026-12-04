# ユーザーの選択を取得する

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v0.1.0</span><span class="lst-typescript">TypeScript v1.6.0</span><span class="lst-kotlin">Kotlin v0.5.0</span>
</div>

Agent Development Kit（ADK）の `get_user_choice` ツールを使用すると、エージェントは実行を一時停止し、エンドユーザーにリストから 1 つの選択肢を選ぶよう求めることができます。ツールを呼び出すタイミングと提示する選択肢はモデルが決定します。クライアントアプリケーションがユーザーに選択肢を表示し、選択結果をエージェントに返すと、エージェントはユーザーの回答をもとに処理を続行します。エージェントが具体的な選択肢を持っており、その中からユーザーに決定してもらう必要がある場合にこのツールを使用してください。たとえば次のようなケースです。

-   検索結果のリストからフライト、ホテル、または配送時間帯を選択する。
-   顧客アカウントなど、一致する複数のレコードのうち、エージェントが操作すべき対象を選ぶ。
-   エージェントが注文を確定する前に、プラン、サイズ、または構成を選択する。

このツールは[長時間実行関数ツール](/ja/tools-custom/function-tools/#long-run-tool)です。ツール自体は結果を返さないため、ツール呼び出しの時点でエージェントの実行は停止し、クライアントがユーザーの選択を返すまで待機します。

## はじめに

エージェントに `get_user_choice` ツールを追加し、いつ選択肢を提示すべきかをエージェントの指示（instruction）で指定します。次の例では、提案した選択肢からユーザーに選んでもらう旅行計画エージェントを作成します。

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

モデルがツールを呼び出すと、次のような `get_user_choice` 関数呼び出しを含むイベントで実行が終了します。

```json
{
  "name": "get_user_choice",
  "id": "adk-6f1c...",
  "args": {"options": ["Window seat", "Aisle seat", "No preference"]}
}
```

このイベントでは、長時間実行ツール ID の一覧にもこの関数呼び出し ID が含まれており、応答待ちであることが示されます。実行を続行するには、次のセクションの説明に従ってユーザーの選択を返します。

## ユーザーの選択を返す

`get_user_choice` 呼び出しを完了するには、クライアントアプリケーションで次の手順を実行します。

1.  実行のイベントを読み取り、イベントの長時間実行ツール ID の一覧に ID が含まれている `get_user_choice` 関数呼び出しを見つけます。
2.  関数呼び出し引数の `options` をユーザーに表示し、選択結果を受け取ります。
3.  同じセッションで、`FunctionResponse` を含むユーザーメッセージを指定して新しい実行を開始します。このレスポンスには同じ関数呼び出し ID と `get_user_choice` という名前を指定し、`response` ペイロードに選択結果を含める必要があります。

エージェントは関数レスポンスをモデルに渡し、モデルはユーザーの選択をもとに処理を続行します。次の例では、前のセクションのエージェントを実行し、最初の `get_user_choice` 呼び出しに対して最初の選択肢を返して、エージェントの応答を出力します。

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

レスポンスを実装する際は、次の点に留意してください。

-   **いつ尋ねるかをエージェントの指示に記述する。** `get_user_choice` をいつ呼び出すか、どの選択肢を提示するかはモデルが判断します。モデルが自分で選択肢を決めてしまわずにツールを呼び出すよう、どの決定をユーザーに委ねるかと、選択を待つ必要があることを指示に明記してください。
-   **クライアント側で選択内容を検証する。** ADK は、レスポンスが提示された選択肢のいずれかと一致するかをチェックしません。UI で自由入力を許可する場合は、送信前に値を検証するか、リストにない回答をどう扱うかをモデルの指示に記述してください。
-   **明確なレスポンスペイロードを使用する。** モデルは `response` ペイロードをツール呼び出しの結果として読み取ります。モデルが処理を続行するには、`{"choice": "Aisle seat"}` のようなシンプルなペイロードで十分です。

アプリで [再開（Resume）](/ja/runtime/resume/) 機能を使用している場合、Python と TypeScript では関数レスポンスで `get_user_choice` 呼び出しを行った invocation も指定する必要があります。Kotlin では関数呼び出し ID から invocation が解決されます。詳細は[長時間実行関数ツール](/ja/tools-custom/function-tools/#long-run-tool)の長時間実行関数レスポンスに関する注記を参照してください。

## 構成オプション

`get_user_choice` ツールには構成オプションはありません。事前定義済みのツールインスタンスをエージェントに追加すると、モデルがツールの唯一の引数を指定します。

| 引数 | 型 | 説明 |
| :--- | :--- | :--- |
| `options` | 文字列のリスト | ユーザーに提示する選択肢です。モデルがツールを呼び出す際にこの値を設定します。 |

各言語でのツールの提供形態は次のとおりです。

| 言語 | ツール | 関数呼び出し名 |
| :--- | :--- | :--- |
| Python | `google.adk.tools.get_user_choice` | `get_user_choice` |
| TypeScript | `@google/adk` の `getUserChoiceTool` | `get_user_choice` |
| Kotlin | `com.google.adk.kt.tools.GetUserChoiceTool()` | `get_user_choice` |

## 次のステップ

-   [長時間実行関数ツール](/ja/tools-custom/function-tools/#long-run-tool): エージェントの実行を一時停止し、外部からの応答を待つ独自のツールを構築します。
-   [ADK ツールのアクション確認を取得する](/ja/tools-custom/confirmation/): ツールを実行する前にユーザーの確認を求めるようにします。
-   [エージェントワークフロー向けのユーザー入力](/ja/graphs/human-input/): グラフワークフローの固定ステップでユーザーからの入力を要求します。
