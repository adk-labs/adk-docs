# Kotlin でライブストリーミングエージェントを構築する

<div class="language-support-tag">
    <span class="lst-supported">ADKでサポート</span><span class="lst-kotlin">Kotlin v1.6.0</span><span class="lst-preview">プレビュー</span>
</div>

このクイックスタートでは、ADK Kotlin を使用してライブストリーミングエージェントを構築し、リアルタイムの双方向音声会話を実行します。Gradle プロジェクトをセットアップし、`GoogleSearchTool` を備えた Google 検索エージェントを定義して、`AdkDevServer` で ADK Web インターフェース上のエージェントを実行します。

!!! example "Kotlin における実験的機能"

    ADK Kotlin のライブストリーミング API は実験的リリースです。
    今後のリリースで変更される可能性があり、本番環境での使用は推奨されません。

## 音声ストリーミング対応モデル {#supported-models}

音声ストリーミングには、Live API に対応した Gemini モデルが必要です。
サポートされている **モデル ID** はドキュメントで確認してください。

- [ライブエージェントでサポートされているモデル](../models.md)
- [Google AI Studio: Gemini Live API](https://ai.google.dev/gemini-api/docs/models#audio-models)
- [Google Cloud Agent Platform: Gemini Live API](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/live-api)

## 環境のセットアップと ADK のインストール {#setup-environment-install-adk}

開始する前に、次のツールがインストールされていることを確認してください。

- JDK 17
- Gradle 8.0 以上

次のセクションで `build.gradle.kts` を設定すると、Gradle が必要な ADK Kotlin の依存関係（`com.google.adk:google-adk-kotlin-core` および `com.google.adk:google-adk-kotlin-webserver`）をダウンロードします。

## プロジェクト構造 {#project-structure}

次のファイルを含むプロジェクトディレクトリを作成します。

```console
adk-streaming/
├── build.gradle.kts
├── .env
└── src/
    └── main/
        └── kotlin/
            └── com/
                └── example/
                    └── streaming/
                        ├── SearchAgent.kt
                        └── Main.kt
```

### build.gradle.kts

プロジェクトのビルド構成を定義します。次のコード例は、`build.gradle.kts` ビルドファイルに必要な設定を示しています。

```kotlin title="adk-streaming/build.gradle.kts"
plugins {
    kotlin("jvm") version "2.1.20"
    application
}

repositories {
    mavenCentral()
}

dependencies {
    implementation("com.google.adk:google-adk-kotlin-core:1.6.0")
    implementation("com.google.adk:google-adk-kotlin-webserver:1.6.0")
}

kotlin {
    jvmToolchain(17)
}

application {
    mainClass.set("com.example.streaming.MainKt")
}
```

### SearchAgent.kt

次のコード例を使用して、ライブエージェントの定義を作成します。`modelName` については、[音声ストリーミング対応モデル](#supported-models)で Live API に対応した最新のモデル ID を確認してください。

```kotlin title="adk-streaming/src/main/kotlin/com/example/streaming/SearchAgent.kt"
package com.example.streaming

import com.google.adk.kt.agents.Instruction
import com.google.adk.kt.agents.LlmAgent
import com.google.adk.kt.models.Gemini
import com.google.adk.kt.models.VertexCredentials
import com.google.adk.kt.tools.GoogleSearchTool

object SearchAgent {
    private val modelName =
        System.getenv("DEMO_AGENT_MODEL")
            ?.takeUnless { it.isBlank() }
            ?: "gemini-3.8-live"

    private val model =
        if (System.getenv("GOOGLE_GENAI_USE_ENTERPRISE").equals("TRUE", ignoreCase = true)) {
            val location =
                System.getenv("GOOGLE_CLOUD_LOCATION")
                    ?.takeUnless { it.isBlank() }
                    ?: "us-central1"
            Gemini(
                name = modelName,
                vertexCredentials = VertexCredentials(location = location),
            )
        } else {
            Gemini(name = modelName)
        }

    val rootAgent = LlmAgent(
        // A unique name for the agent.
        name = "basic_search_agent",
        // The Large Language Model (LLM) that the agent uses.
        model = model,
        // A short description of the agent's purpose.
        description = "Agent to answer questions using Google Search.",
        // Instructions to set the agent's behavior.
        instruction = Instruction(
            "You are an expert researcher. You always stick to the facts."
        ),
        // Add GoogleSearchTool to perform grounding with Google Search.
        tools = listOf(GoogleSearchTool()),
    )
}
```

`LlmAgent` クラスと `GoogleSearchTool` がモデルへの接続と [Google 検索によるグラウンディング](https://ai.google.dev/gemini-api/docs/grounding) を処理するため、開発者はエージェントの目的と指示に集中できます。

!["ユーザー入力が基本検索エージェントを経由して Google 検索ツールおよび Google 検索 API に渡され、結果と応答が返される流れを示す図"](../../assets/quickstart-streaming-tool.png)

### Main.kt

localhost でエージェントとバンドルされた ADK Web インターフェースを提供するには、次のコードを `Main.kt` にコピーします。

```kotlin title="adk-streaming/src/main/kotlin/com/example/streaming/Main.kt"
package com.example.streaming

import com.google.adk.kt.webserver.AdkServerConfig
import com.google.adk.kt.webserver.dev.AdkDevServer

fun main() {
    val server = AdkDevServer(AdkServerConfig.inMemory(SearchAgent.rootAgent))
    println("Serving basic_search_agent at http://localhost:8080/dev-ui")
    server.start(wait = true)
}
```

## プラットフォームのセットアップ {#set-up-the-platform}

エージェントを実行するプラットフォームとして、Google AI Studio または Google Cloud Agent Platform のいずれかを選択します。

=== "Gemini - Google AI Studio"
    1. [Google AI Studio](https://aistudio.google.com/apikey) から API キーを取得します。
    2. `adk-streaming/` 内の **`.env`** ファイルを開くか（Windows PowerShell の場合は **`.env.ps1`** を作成）、次の環境変数を追加します。このファイルはソース管理にコミットしないでください。

        === "macOS / Linux"

            ```bash title=".env"
            export GOOGLE_GENAI_USE_ENTERPRISE=FALSE
            export GOOGLE_API_KEY="PASTE_YOUR_ACTUAL_API_KEY_HERE"
            export DEMO_AGENT_MODEL="gemini-3.8-live"
            ```

        === "Windows PowerShell"

            ```powershell title=".env.ps1"
            $env:GOOGLE_GENAI_USE_ENTERPRISE = "FALSE"
            $env:GOOGLE_API_KEY = "PASTE_YOUR_ACTUAL_API_KEY_HERE"
            $env:DEMO_AGENT_MODEL = "gemini-3.8-live"
            ```

    3. `PASTE_YOUR_ACTUAL_API_KEY_HERE` を実際の API キーに置き換えます。

=== "Gemini - Google Cloud Agent Platform"
    1. Google Cloud アカウントとプロジェクトを準備します。ADK エージェントを Google Cloud に接続する方法の詳細は、[Google Cloud への接続](/ja/get-started/google-cloud/)を参照してください。
    2. `adk-streaming/` 内の **`.env`** ファイルを開くか（Windows PowerShell の場合は **`.env.ps1`** を作成）、次の環境変数を追加してプロジェクト ID とリージョンを更新します。このファイルはソース管理にコミットしないでください。

        === "macOS / Linux"

            ```bash title=".env"
            export GOOGLE_GENAI_USE_ENTERPRISE=TRUE
            export GOOGLE_CLOUD_PROJECT="PASTE_YOUR_ACTUAL_PROJECT_ID"
            export GOOGLE_CLOUD_LOCATION="us-central1"
            export DEMO_AGENT_MODEL="gemini-3.8-live"
            ```

        === "Windows PowerShell"

            ```powershell title=".env.ps1"
            $env:GOOGLE_GENAI_USE_ENTERPRISE = "TRUE"
            $env:GOOGLE_CLOUD_PROJECT = "PASTE_YOUR_ACTUAL_PROJECT_ID"
            $env:GOOGLE_CLOUD_LOCATION = "us-central1"
            $env:DEMO_AGENT_MODEL = "gemini-3.8-live"
            ```

        Live API モデルには、`global` エンドポイントではなく `us-central1` などのリージョンエンドポイントが必要です。

ADK エージェントから Google Cloud に接続する方法の詳細については、[Google Cloud および Agent Platform への接続](/ja/get-started/google-cloud/)を参照してください。

## ADK Web でエージェントを実行する {#test-with-adk-web}

`adk-streaming/` プロジェクトディレクトリから環境変数を読み込み、`AdkDevServer` を起動します。

=== "macOS / Linux"

    ```bash
    source .env
    gradle run
    ```

=== "Windows PowerShell"

    ```powershell
    . .\.env.ps1
    gradle run
    ```

ブラウザで `http://localhost:8080/dev-ui` または `http://127.0.0.1:8080/dev-ui` を直接開きます。`AdkDevServer` へのブラウザ接続はローカルマシン上にとどまります。エージェントメニューから `basic_search_agent` を選択してください。

!!! warning "注意: ADK Web は開発専用です"

    本番環境のデプロイでは ADK Web を使用しないでください。`AdkDevServer` と ADK Web は開発およびデバッグ目的でのみ使用してください。

### 音声入力をテストする

エージェントをビルドして実行したら、音声入力でテストできます。エージェントは `GoogleSearchTool` を使用して最新情報を取得し、リアルタイムの音声で応答します。

音声入力を試すには、次の手順を行います。

1.  ADK Web のブラウザページを再読み込みします。
2.  マイクボタンを選択して音声入力を有効にします。
3.  次のような質問を話しかけてみてください。
    *   *What is the weather in New York?*
    *   *What is the weather in Paris?*
    *   *What is the time in Paris?*

!!! caution "Live モデルではテキスト入力はサポートされていません"
    Gemini Live モデルを含むネイティブ音声・ライブ専用モデルでは、テキスト入力を使用しないでください。ADK Web でメッセージを入力すると `/run_sse` に非ライブリクエストが送信され、ライブ専用モデルによって拒否されます。

### サーバーを停止する

ターミナルで `Ctrl-C` を押してサーバーを停止します。

## 次のステップ: カスタムストリーミングアプリケーションを構築する

ADK Kotlin でカスタムライブストリーミングアプリケーションを構築するには、`@OptIn(ExperimentalLiveApi::class)` でオプトインし、`LiveRequestQueue` と `RunConfig(live = LiveRunConfig(...))` のように `LiveRunConfig` 設定を含む `RunConfig` を指定して `runner.runLive()` を呼び出します。Kotlin でのマイクとスピーカーを使用した完全なサンプルについては、`google/adk-kotlin` リポジトリの [`LiveAgentDemo.kt`](https://github.com/google/adk-kotlin/blob/v1.6.0/examples/src/main/kotlin/com/google/adk/kt/examples/live/LiveAgentDemo.kt) を参照してください。

ライブエージェントの概念やサーバー設計の詳細については、同じランナーおよびライフサイクルパターンを Python の例で解説している次のガイドを参照してください。

- [セッション](/ja/live/sessions/) では、ライブアプリケーションのライフサイクルとセッション再開について説明します。
- [イベント](/ja/live/events/) では、ライブ実行から返されるイベントについて説明します。
- [カスタムサーバーの構築](/ja/live/custom-server/) では、WebSocket クライアントをライブエージェントランナーに接続する方法を解説します。
