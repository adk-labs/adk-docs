# ADK エージェント用の Google Gemini モデル

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v0.1.0</span><span class="lst-typescript">TypeScript v0.2.0</span><span class="lst-go">Go v0.1.0</span><span class="lst-java">Java v0.2.0</span><span class="lst-kotlin">Kotlin v0.1.0</span>
</div>

ADK は、幅広い機能を備えた強力な Google Gemini シリーズの生成 AI モデルをサポートしています。
[コード実行](/ja/integrations/code-execution/)、
[Google Search](/ja/integrations/google-search/)、
[コンテキストキャッシュ](/ja/context/caching/)、
[コンピュータ使用](/ja/integrations/computer-use/)、
[Interactions API](#interactions-api)、
および [Gemini Decisions API](#decisions-api) などの多くの Gemini 機能をサポートします。

## はじめに

以下のコード例は、エージェントで Gemini モデルを使用する基本的な実装を示しています。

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

??? note "注: Gemini モデルセレクタ `gemini-flash-latest`"

    ADK ドキュメントのほとんどのコード例では、利用可能な最新の Gemini Flash
    バージョンを選択するために `gemini-flash-latest` を使用しています。ただし、
    `us-central1` のようなリージョンエンドポイントから Gemini にアクセスする場合、
    この選択文字列は動作しないことがあります。その場合は、[Gemini モデル](https://ai.google.dev/gemini-api/docs/models)
    ページまたは Google Cloud の [Gemini モデル](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models)
    一覧から、特定のモデルバージョン文字列を使用してください。

## Gemini モデル認証

Gemini API や Google Cloud などのサービスを通じて AI モデルを使用する場合、API キーを提供するかサービスで認証する必要があります。この情報を提供する最も直接的な方法は、環境変数または `.env` ファイルを使用することです。次の例では、Gemini API または Google Cloud で使用するためにエージェントを構成する最も一般的な方法を示します。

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

Google Cloud 上でホストされているモデルやサービスに ADK エージェントを接続する方法の詳細については、[Google Cloud に接続](/ja/get-started/google-cloud/)ガイドを参照してください。

## 音声および動画ストリーミングのサポート

ADK で音声/動画ストリーミングを使用するには、Live API をサポートする Gemini モデルを使用する必要があります。Gemini Live API をサポートする **モデル ID** は、以下のドキュメントで確認できます。

- [Google AI Studio: Gemini Live API](https://ai.google.dev/gemini-api/docs/models#live-api)
- [Google Cloud: Gemini Live API](https://docs.cloud.google.com/gemini/platform/models/live-api)

## Gemini Interactions API {#interactions-api}

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v1.21.0</span>
</div>

Gemini の [Interactions API](https://ai.google.dev/gemini-api/docs/interactions)
は、***generateContent*** 推論 API の代替で、ステートフルな会話機能を提供します。
各リクエストで会話履歴全体を送信する代わりに `previous_interaction_id`
を用いてやり取りを連結できるため、長い会話ではより効率的に動作します。

次のコードスニペットのように、Gemini モデル設定で
`use_interactions_api=True` パラメータを設定することで Interactions API を有効にできます。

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

完全なコードサンプルは、
[Interactions API サンプル](https://github.com/google/adk-python/tree/main/contributing/samples/models/interactions_api)を参照してください。

Interactions API を有効にすると、実行ごとにサービングティアを選択することもできます。オフピーク容量で実行されるようにモデル呼び出しをキューに入れる方法の詳細については、[遅延スケジューリング](deferred-schedule.md)を参照してください。

### 既知の制限

Interactions API は、同じエージェント内でカスタム関数呼び出しツールと
[Google Search](/ja/integrations/google-search/) のような組み込みツールを混在して使用することを**サポートしません**。
`bypass_multi_tools_limit` パラメータを使用して組み込みツールをカスタムツールとして動作させることで、この制限を回避できます。

=== "Python"

    ```python
    # Use bypass_multi_tools_limit=True to convert google_search to a function tool
    GoogleSearchTool(bypass_multi_tools_limit=True)
    ```

この例では、このオプションにより組み込みの `google_search` を関数呼び出しツール（`GoogleSearchAgentTool` 経由）へ変換し、カスタム関数ツールと併用できるようにします。

## Gemini Decisions API {#decisions-api}

Gemini Decisions API は、出力トークンを生成せずに、入力に関する型付きの分類質問に回答し、校正された（calibrated）確率を返す専用の意思決定モデルです。`GeminiDecisionsClassifier` クラスを使用すると、エージェントやグラフワークフローからリクエストのルーティング、ツール呼び出しのゲーティング、または入力のスコアリングを行えます。詳細は、[ADK で Gemini Decisions API を使用する](/ja/agents/models/classifiers/gemini-decisions/)を参照してください。

## トラブルシューティング

### エラーコード 429 - RESOURCE_EXHAUSTED

このエラーは通常、リクエスト数がリクエストを処理するために割り当てられた容量を超えた場合に発生します。

これを緩和するには、次のいずれかを実行します。

1.  使用しようとしているモデルのクォータ上限の引き上げを申請します。

2.  クライアント側のリトライを有効にします。リトライにより、一時的なクォータ問題の場合に一定時間待機した後にクライアントが自動的にリクエストを再送信できるようになります。

    リトライオプションを設定する方法は 2 つあります。

    **オプション 1:** `generate_content_config` の一部としてエージェントにリトライオプションを設定します。

    モデルを名前文字列として渡し、ADK にモデルアダプターの作成を任せる場合は、このオプションを使用します。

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

    **オプション 2:** このモデルアダプターにリトライオプションを設定します。

    アダプターのインスタンスを自分で生成する場合は、このオプションを使用します。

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

        Kotlin では、`Client` インスタンスを自分で作成して `Gemini` コンストラクタに渡すことでこれを実現できます。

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
