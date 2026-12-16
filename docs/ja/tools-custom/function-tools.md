# 関数ツール

<div class="language-support-tag">
  <span class="lst-supported">Supported in ADK</span><span class="lst-python">Python v0.1.0</span><span class="lst-typescript">TypeScript v0.2.0</span><span class="lst-go">Go v0.1.0</span><span class="lst-java">Java v0.1.0</span><span class="lst-kotlin">Kotlin v0.1.0</span>
</div>

事前に構築された ADK ツールが要件を満たさない場合は、カスタムの*関数ツール*を
作成できます。関数ツールを構築すると、独自のデータベースへの接続や独自の
アルゴリズムの実装など、要件に合わせた機能を作成できます。たとえば、関数ツール
`myfinancetool` は特定の財務指標を計算する関数にできます。ADK は長時間実行
される関数もサポートしているため、その計算に時間がかかる場合でも、エージェントは
他のタスクを続行できます。

ADK は、それぞれ異なるレベルの複雑さと制御に適した、関数ツールを作成する
ためのいくつかの方法を提供しています。

- [関数ツール](#function-tool)
- [長時間実行関数ツール](#long-run-tool)
- [ツールとしてのエージェント](#agent-tool)

## 関数ツール {#function-tool}

Python 関数をツールに変換することは、カスタムロジックをエージェントに統合する
簡単な方法です。エージェントの `tools` リストに関数を割り当てると、フレームワークは
自動的にそれを `FunctionTool` としてラップします。

### 仕組み

ADK フレームワークは、名前、docstring、パラメーター、型ヒント、デフォルト値
など、Python 関数のシグネチャを自動的に検査してスキーマを生成します。このスキーマ
は、LLM がツールの目的、使用タイミング、および必要な引数を理解するために使用
されます。

### 関数シグネチャの定義

LLM がツールを正しく使用するには、明確に定義された関数シグネチャが重要です。

#### パラメーター

パラメーターは、呼び出し時にツールが受け取ることを期待するデータを決定します。
ツールのニーズに基づいて、必須またはオプションとして構成できます。

##### 必須パラメーター

=== "Python"

    パラメーターは、型ヒントがあるが**デフォルト値がない**場合に**必須**と
    見なされます。LLM はツールを呼び出すときにこの引数の値を指定する必要があり
    ます。ADK はパラメーターごとの個別の説明は出力せず、docstring 全体がツール
    の単一のトップレベル `description` になるため、各パラメーターの説明は
    docstring 内に記述してください。

    ???+ "例: 必須パラメーター"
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

    この例では、`city` と `unit` の両方が必須です。LLM がどちらか一方なしで
    `get_weather` を呼び出そうとすると、ADK は LLM にエラーを返し、呼び出しを
    修正するように促します。

=== "Go"

    Go では、構造体タグを使用して JSON スキーマを制御します。2 つの主要なタグは
    `json` と `jsonschema` です。

    パラメーターは、構造体フィールドの `json` タグに `omitempty` または
    `omitzero` オプションが**ない**場合に**必須**と見なされます。

    `jsonschema` タグは、引数の説明を提供するために使用されます。これは、LLM が
    引数が何であるかを理解するために重要です。

    ???+ "例: 必須パラメーター"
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

    この例では、`location` と `unit` の両方が必須です。

=== "Java"

    Java では、プリミティブ型（`int`、`double`、`boolean` など）は `null` に
    できないため、本質的に**必須**となります。オブジェクト型（`String` や
    `Integer` など）は、明示的にオプションとしてマークされない限り、通常は必須と
    見なされます。

    `@Schema` アノテーションは引数の説明を提供するために使用され、パラメーターの
    プロパティを明示的に定義できます。これは、LLM が引数が何であるかを理解する
    ために重要です。

    ???+ "例: 必須パラメーター"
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

    この例では、`location` と `unit` の両方が必須です。

=== "Kotlin"

    Kotlin では、パラメーターが非 null 許容型でありデフォルト値がない場合、
    デフォルトで**必須**と見なされます。LLM はこれらの引数に値を指定する必要が
    あります。

    `@Param` アノテーションは引数の説明を提供するために使用されます。これは、
    LLM が引数が何であるかを理解するために重要です。

    ???+ "例: 必須パラメーター"
        ```kotlin
        --8<-- "examples/kotlin/snippets/tools/function-tools/RequiredParams.kt:required_params"
        ```

    この例では、`location` と `unit` の両方が必須です。

##### オプションのパラメーター

=== "Python"

    パラメーターは、**デフォルト値**を指定した場合にのみ**オプション**と見なされ
    ます。このアプローチは、オプションの引数を定義するための標準的な Python の
    方法です。`typing.Optional[SomeType]` または `| None` 構文（Python 3.10
    以降）でパラメーターに型注釈を付けるだけでは、オプションには**なりません**。
    デフォルト値がない場合、パラメーターは必須のままになります。

    デフォルト値は、本当にオプションである値にだけ使用してください。モデルが
    ユーザーリクエストから導き出すべき情報や、ユーザーに確認すべき情報には
    デフォルト値を追加しないでください。

    ???+ "例: オプションのパラメーター"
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

    ここでは、`flexible_days` はオプションです。LLM はこれを提供することを
    選択できますが、必須ではありません。

=== "Go"

    パラメーターは、構造体フィールドの `json` タグに `omitempty` または
    `omitzero` オプションがある場合に**オプション**と見なされます。

    ???+ "例: オプションのパラメーター"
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
    ここでは、`unit` と `days` はオプションです。LLM はこれらを提供することを
    選択できますが、必須ではありません。

=== "Java"

    Java では、`null` 値を許可するオブジェクト型（`int` の代わりに `Integer`
    など）を使用するか、`java.util.Optional` を使用して明示的にオプションとして
    定義することで、パラメーターを**オプション**と見なすことができます。

    ???+ "例: オプションのパラメーター"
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

    ここでは、`flexibleDays` はオプションです。LLM はこれを提供することを
    選択できますが、必須ではありません。

=== "Kotlin"

    Kotlin では、パラメーターが **null 許容型**である場合、または**デフォルト値**
    を持つ場合に**オプション**と見なされます。

    ???+ "例: オプションのパラメーター"
        ```kotlin
        --8<-- "examples/kotlin/snippets/tools/function-tools/OptionalParams.kt:optional_params"
        ```

    ここでは、`flexibleDays` はオプションです。LLM はこれを提供することを
    選択できますが、必須ではありません。

##### `typing.Optional` を使用したオプションのパラメーター

パラメーターが `None` になり得ることを示すには、`typing.Optional[SomeType]`
または `| None` 構文（Python 3.10 以降）を使用します。標準的なオプション
パラメーターにするにはデフォルト値の `None` と組み合わせてください。型注釈だけ
ではパラメーターは必須のままになります。

???+ "例: `typing.Optional`"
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

##### Pydantic モデルのパラメーター

`pydantic.BaseModel` のサブクラス、または `list[Model]`、`Optional[Model]`、
モデルのユニオンでパラメーターに型注釈を付けます。ADK はツール宣言内にモデルの
スキーマをネストし、関数が実行される前に LLM が渡したオブジェクトを対象クラス
のインスタンスに変換します。

???+ "例: Pydantic モデルのパラメーター"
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

##### 可変長引数（`*args` および `**kwargs`）

他の目的で関数シグネチャに `*args`（可変長位置引数）および `**kwargs`（可変長
キーワード引数）を含めることはできますが、LLM 用のツールスキーマを生成する際に
**ADK フレームワークによって無視されます**。LLM はそれらを認識せず、引数を渡す
ことはできません。LLM から受け取る予定のすべてのデータについては、明示的に
定義されたパラメーターを使用することをおすすめします。

#### コンテキストの注入

コンテキストの注入（context injection）を使用すると、カスタム関数からセッション
ステートや利用可能なアクションなど、エージェントの環境にアクセスできます。有効に
するには、`ToolContext` 型として型注釈を付けたパラメーターを関数に追加します。
ADK は関数の実行前にコンテキストデータを自動的に注入し、このパラメーターが LLM
から見えないようにします。

```python
from google.adk.tools import ToolContext

def my_tool(arg1: str, tool_context: ToolContext):
    # Example: Accessing session state
    user_id = tool_context.state.get("user_id")
    # Example: Triggering an action
    # tool_context.actions.transfer_to_agent = "secondary_agent"
```

`ToolContext` は以下へのアクセスを提供します。

- **`state`:** セッションスコープのデータ用の辞書ライクなオブジェクト。
- **`actions`:** `transfer_to_agent` など、エージェントの動作を制御するためのオブジェクト。
- **メソッド**: `load_artifact` や `save_artifact` など、アーティファクトを扱うためのメソッド。

##### パラメーター名のカスタマイズ

デフォルトでは、注入されるパラメーター名は `tool_context` ですが、任意の名前を
付けることができます。ADK は名前ではなく `ToolContext` の型注釈によってこれを
検出します。たとえば、`ctx` という名前を使用するには次のようにします。

```python
from google.adk.tools import ToolContext

def my_tool(arg1: str, ctx: ToolContext):
    # 'ctx' receives the ToolContext because of its type annotation
    user_id = ctx.state.get("user_id")
```

#### 戻り値の型

関数ツールの推奨される戻り値の型は、Python では**辞書**、Java では **Map**
またはカスタムの **Record / POJO**、TypeScript では**オブジェクト**、Kotlin
では **Map** または **Data Class** です。これにより、キーと値のペアで応答を
構造化し、LLM にコンテキストと明確さを提供できます。関数が辞書やマップ以外の型を
返す場合、フレームワークは自動的にそれを **`"result"`** という単一のキーを持つ
辞書にラップします。

戻り値はできるだけ説明的になるようにしてください。*たとえば*、数値のエラー
コードを返す代わりに、人間が読める説明を含む `"error_message"` キーを持つ辞書を
返します。コードではなく **LLM** が結果を理解する必要があることを忘れないで
ください。ベストプラクティスとして、戻り値の辞書に `"status"` キーを含めて全体的な
結果（`"success"`、`"error"`、`"pending"` など）を示し、LLM に操作の状態に関する
明確なシグナルを提供します。

#### Docstrings

関数の docstring はツールの**説明**として機能し、LLM に送信されます。したがっ
て、LLM がツールを効果的に使用する方法を理解するには、適切に記述された包括的な
docstring が不可欠です。関数の目的、パラメーターの意味、および期待される戻り値
を明確に説明してください。Java では、Javadoc コメントまたはメソッドの
`@Schema(description="...")` アノテーションをこの説明として使用できます。
Kotlin では、KDoc コメントまたは `@Tool(description="...")` および
`@Param(description="...")` アノテーションを使用してこれらの説明を提供できます。

### ツール間のデータ受け渡し

エージェントが複数のツールを順番に呼び出す場合、あるツールから別のツールに
データを渡す必要がある場合があります。推奨される方法は、セッションステートで
`temp:` プレフィックスを使用することです。

ツールは `temp:` 変数にデータを書き込むことができ、後続のツールはそれを読み取る
ことができます。このデータは現在の呼び出しでのみ利用可能であり、その後は破棄
されます。

!!! note "共有呼び出しコンテキスト"

    単一のエージェントターン内のすべてのツール呼び出しは、同じ
    `InvocationContext` を共有します。つまり、同じ一時的な（`temp:`）ステートも
    共有するため、ツール間でデータを渡すことができます。

### 例

??? "例"

    === "Python"

        このツールは、指定された株式ティッカー/シンボルの株価を取得する Python
        関数です。

        <u>注</u>: このツールを使用する前に、`pip install yfinance` ライブラリを
        インストールする必要があります。

        ```python
        --8<-- "examples/python/snippets/tools/function-tools/func_tool.py"
        ```

        このツールからの戻り値は辞書にラップされます。

        ```json
        {"result": "$123"}
        ```

    === "TypeScript"

        このツールは、株価のモック値を取得します。

        ```typescript
        --8<-- "examples/typescript/snippets/tools/function-tools/function-tools-example.ts"
        ```

        このツールからの戻り値はオブジェクトになります。

        ```json
        For input `GOOG`: {"price": 2800.0, "currency": "USD"}
        ```

    === "Go"

        このツールは、株価のモック値を取得します。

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

        このツールからの戻り値は `getStockPriceResults` インスタンスになります。

        ```json
        For input `{"symbol": "GOOG"}`: {"price":300.6,"symbol":"GOOG"}
        ```

    === "Java"

        このツールは、株価のモック値を取得します。

        ```java
        --8<-- "examples/java/snippets/src/main/java/tools/StockPriceAgent.java:full_code"
        ```

        このツールからの戻り値は `Map<String, Object>` にラップされます。

        ```json
        For input `GOOG`: {"symbol": "GOOG", "price": "1.0"}
        ```

    === "Kotlin"

        このツールは、株価のモック値を取得します。

        ```kotlin
        --8<-- "examples/kotlin/snippets/tools/function-tools/FuncTool.kt:full_example"
        ```

        このツールからの戻り値は `Map` になります。

        ```json
        For input `GOOG`: {"symbol": "GOOG", "price": 123.45}
        ```

### ベストプラクティス

関数を定義する際にはかなりの柔軟性がありますが、シンプルさが LLM の使いやすさ
を向上させることを忘れないでください。次のガイドラインを検討してください。

- **パラメーターは少ない方が良い:** 複雑さを減らすためにパラメーターの数を最小限に
  抑えます。
- **単純なデータ型:** 可能な場合は、カスタムクラスよりも `str` や `int` などの
  プリミティブデータ型を優先します。
- **意味のある名前:** 関数の名前とパラメーター名は、LLM がツールを解釈して利用
  する方法に大きく影響します。関数の目的と入力の意味を明確に反映する名前を選択
  してください。`do_stuff()` や `beAgent()` などの一般的な名前は避けてください。
- **並列実行用に構築:** 複数のツールが実行されるときに非同期操作用に構築する
  ことで、関数呼び出しのパフォーマンスを向上させます。ツールの並列実行を有効にする
  方法については、[並列実行によるツールパフォーマンスの向上](/ja/tools-custom/performance/)
  を参照してください。

## 長時間実行関数ツール {#long-run-tool}

このツールは、エージェントの実行をブロックすることなく、エージェントワークフロー
の操作の外部で処理され、かなりの処理時間を必要とするタスクを開始および管理する
のに役立つように設計されています。このツールは `FunctionTool` のサブクラスです。

`LongRunningFunctionTool` を使用する場合、関数は長時間実行操作を開始し、
オプションで長時間実行操作 ID などの**初期結果**を返すことができます。長時間
実行関数ツールが呼び出されると、エージェントランナーはエージェントの実行を
一時停止し、エージェントクライアントが長時間実行操作が終了するまで続行するか
待機するかを決定できるようにします。エージェントクライアントは、長時間実行操作の
進行状況をクエリし、中間または最終応答を返信できます。その後、エージェントは他の
タスクを続行できます。例としては、エージェントがタスクを続行する前に人間の承認が
必要なヒューマンインザループシナリオがあります。

!!! warning "Warning: Execution handling"

    長時間実行関数ツールは、エージェントワークフローの一部として長時間実行タスクを
    開始および*管理*するのに役立つように設計されており、実際の長時間タスクを
    ***実行***するわけではありません。完了にかなりの時間が必要なタスクの場合は、
    タスクを実行する別のサーバーを実装する必要があります。

!!! tip "Tip: Parallel execution"

    構築しているツールの種類によっては、非同期操作用に設計する方が、長時間実行
    ツールを作成するよりも優れたソリューションになる場合があります。詳細については、
    [並列実行によるツールパフォーマンスの向上](/ja/tools-custom/performance/)
    を参照してください。

### 仕組み

Python では、関数を `LongRunningFunctionTool` でラップします。Java では、メソッド
名を `LongRunningFunctionTool.create()` に渡します。TypeScript では、
`LongRunningFunctionTool` クラスをインスタンス化します。Go では、
`functiontool.New` に渡す `functiontool.Config` で
`IsLongRunning: true` を設定します。

1. **開始:** LLM がツールを呼び出すと、関数は長時間実行操作を開始します。
2. **初期更新:** 関数はオプションで初期結果（長時間実行操作 ID など）を返す
   必要があります。ADK フレームワークは結果を受け取り、`FunctionResponse` 内に
   パッケージ化して LLM に返します。これにより、LLM はユーザーに通知できます
   （ステータス、完了率、メッセージなど）。その後、エージェントの実行は終了/一時
   停止されます。
3. **続行または待機:** 各エージェントの実行が完了した後、エージェントクライアント
   は長時間実行操作の進行状況をクエリし、中間応答でエージェントの実行を続行するか
   （進行状況を更新するため）、最終応答が取得されるまで待機するかを決定できます。
   エージェントクライアントは、次回の実行のために中間または最終応答をエージェント
   に返信する必要があります。
4. **フレームワーク処理:** ADK フレームワークは実行を管理します。エージェント
   クライアントから送信された中間または最終 `FunctionResponse` を LLM に送信して、
   ユーザーフレンドリーなメッセージを生成します。

### ツールの作成

ツール関数を定義し、`LongRunningFunctionTool` クラスを使用してラップします。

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

    Kotlin では、`@Tool` アノテーションの `isLongRunning` プロパティを `true` に
    設定することで、長時間実行関数ツールを作成できます。

    ```kotlin
    --8<-- "examples/kotlin/snippets/tools/function-tools/LongRunningTool.kt:long_running_tool"
    ```

### 中間 / 最終結果の更新

エージェントクライアントは、長時間実行関数呼び出しでイベントを受信し、チケットの
ステータスを確認します。その後、エージェントクライアントは中間または最終応答を
返信して進行状況を更新できます。フレームワークは、この値（`None` であっても）を
LLM に返される `FunctionResponse` のコンテンツにパッケージ化します。

!!! note "Note: Long running function response with Resume feature"

    ADK エージェントワークフローが
    [再開](/ja/runtime/resume/)機能で構成されている場合は、長時間実行
    関数応答とともに呼び出し ID（`invocation_id`）パラメーターも指定する必要が
    あります。指定する呼び出し ID は、長時間実行関数リクエストを生成した呼び出し
    と同じでなければなりません。そうしないと、システムは応答で新しい呼び出しを
    開始します。エージェントが再開機能を使用する場合は、応答に含めることができる
    ように、長時間実行関数リクエストとともに呼び出し ID をパラメーターとして含める
    ことを検討してください。再開機能の使用方法の詳細については、
    [停止したエージェントの再開](/ja/runtime/resume/)を参照してください。

    **Kotlin** では、ランナーが関数応答自体の呼び出し ID から呼び出しを解決する
    ため、`runAsync` に `invocationId` を渡す必要はありません。セッション内の
    どの関数呼び出しとも一致しない ID を持つ応答は、代わりに例外をスローします。

??? Tip "Applies to only Java ADK"

    関数ツールで `ToolContext` を渡す場合は、次のいずれかが当てはまることを
    確認してください。

    - スキーマが関数シグネチャの `ToolContext` パラメーターとともに渡されます。例:

      ```
      @com.google.adk.tools.Annotations.Schema(name = "toolContext") ToolContext toolContext
      ```
    または

    - 次の `-parameters` フラグが mvn コンパイラプラグインに設定されています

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

    次の例は、マルチターンワークフローを示しています。まず、ユーザーはエージェント
    にチケットを作成するように依頼します。エージェントは長時間実行ツールを呼び出し、
    クライアントは `FunctionCall` ID をキャプチャします。次に、クライアントは、
    チケット ID と最終ステータスを提供するために後続の `FunctionResponse`
    メッセージをエージェントに返信することで、非同期作業の完了をシミュレートします。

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

#### この例の主な側面

- **`LongRunningFunctionTool`**: 提供されたメソッド/関数をラップし、長時間実行
  としてマークします。フレームワークは他の関数ツールと同様にこの関数を 1 回だけ
  呼び出し、ジェネレーターから `yield` された値は消費しません。
- **エージェントの指示**: LLM にツールを使用させ、その後にエージェントクライアント
  から送信される進行状況および完了の `FunctionResponse` を解釈してユーザーへの
  更新を行うよう指示します。
- **初期の戻り値**: 関数が返した値は最初の `FunctionResponse` として送信され、
  関数が何も返さないか空の値を返した場合は送信されません。それ以降のすべての進行
  状況または完了の更新は、エージェントクライアントが送信する `FunctionResponse`
  です。
- **Kotlin には `LongRunningFunctionTool` クラスがありません**: 関数に
  `@Tool(isLongRunning = true)` をアノテーションするか、`BaseTool` サブクラスに
  `isLongRunning = true` を渡します。
- **Kotlin のターン数**: 上記のツールは `Unit` ではなく値を返すため、再開不可能
  な (non-resumable) アプリはそのプレースホルダーをモデルに送信し、2 回目に
  呼び出して中間応答でターン 1 を終了します。再開可能な (resumable) アプリは、
  2 回目のモデル呼び出しを行わずに、関数呼び出しで一時停止します。`Unit` を返す
  と、プレースホルダー応答が完全に抑制され、どちらのモードでも関数呼び出しで
  ターンが終了します。

## ツールとしてのエージェント {#agent-tool}

この機能により、システム内の他のエージェントの機能をツールとして呼び出すことで
活用できます。ツールとしてのエージェントを使用すると、別のエージェントを呼び出し
て特定のタスクを実行させ、効果的に**責任を委任**できます。これは、概念的には、
別のエージェントを呼び出し、エージェントの応答を関数の戻り値として使用する
Python 関数を作成することに似ています。

### サブエージェントとの主な違い

ツールとしてのエージェントとサブエージェントを区別することが重要です。

- **ツールとしてのエージェント:** エージェント A がエージェント B をツールとして
  呼び出すと（ツールとしてのエージェントを使用）、エージェント B の回答は
  エージェント A に**返され**、エージェント A は回答を要約してユーザーに応答を
  生成します。エージェント A は制御を維持し、将来のユーザー入力を引き続き処理
  します。
- **サブエージェント:** エージェント A がエージェント B をサブエージェントとして
  呼び出すと、ユーザーに応答する責任は完全に**エージェント B に移管**されます。
  エージェント A は事実上ループから外れます。後続のすべてのユーザー入力は
  エージェント B によって応答されます。

### `AgentTool` の使用

エージェントをツールとして使用するには、エージェントを `AgentTool` クラスで
ラップします。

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

!!! note "Python: `single_turn` サブエージェントの検討"

    ADK Python における標準的なインライン委任では、サブエージェントを
    `AgentTool` でラップするよりも、サブエージェントに `mode="single_turn"` を
    設定して `sub_agents=[...]` でアタッチすることを推奨します。ADK は
    サブエージェントをツールとして公開し、親のセッション内でインライン実行します。
    詳細は [協調エージェントチームを構築する](/ja/workflows/collaboration/) を
    参照してください。

### エージェントツールのカスタマイズ

`AgentTool` クラスは、その動作をカスタマイズするための次の属性を提供します。

#### 要約のスキップ

**`skip_summarization`** (boolean)
`True` に設定すると、フレームワークはツールエージェントの応答の **LLM ベースの
要約をバイパス**します。これは、ツールの応答がすでに適切にフォーマットされており、
それ以上の処理が必要ない場合に役立ちます。

- **使用:** Python/TypeScript (`skip_summarization`)、Kotlin/Java
  (`skipSummarization`)。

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

##### 仕組み

1. `root_agent` が長いテキストを受信すると、その指示により、長いテキストには
   'summarize' ツールを使用するように指示されます。
2. フレームワークは、'summarize' を `summary_agent` をラップする `AgentTool`
   として認識します。
3. 内部的には、`root_agent` は長いテキストを入力として `summary_agent` を呼び出し
   ます。
4. `summary_agent` は、その指示に従ってテキストを処理し、要約を生成します。
5. **`summary_agent` からの応答は、`root_agent` に返されます。**
6. `root_agent` は、要約を取得して、ユーザーへの最終的な応答を作成できます
   （例: "Here's a summary of the text: ..."）。

#### グラウンディング メタデータの伝播

**`propagate_grounding_metadata`** (boolean、デフォルト: `False`)
`True` に設定すると、サブエージェントが生成した Google 検索の引用などのグラウン
ディング メタデータが親エージェントのセッション ステートに自動的に転送されます。
このカスタマイズにより、専門の検索エージェントをツールとして使用する際に引用情報
が保持されることが保証されます。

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

#### プラグイン継承の制御

エージェントを `AgentTool` でラップする場合、`include_plugins` パラメーターを
使用して親ランナーからプラグインを継承するかどうかを制御できます。

- **`include_plugins=True` (デフォルト):** 子エージェントは親のすべてのプラグイン
  を継承し、トレース スパンとイベント ストリーミングを保持します。
- **`include_plugins=False`:** 子エージェントは親からプラグインを継承せず、隔離
  された環境で実行されます。エージェントの実行を自己完結型にし、親のプラグイン
  環境の影響を受けないようにするには、この設定を使用します。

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
