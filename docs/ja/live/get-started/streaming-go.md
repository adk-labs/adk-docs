# Go でライブストリーミングエージェントを構築する

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-go">Go v2.0.0</span><span class="lst-preview">実験的</span>
</div>

このクイックスタートでは、Agent Development Kit（ADK）を使用して、Gemini Live API 経由でリアルタイムの双方向音声通信を行う Go エージェントを構築する方法を学びます。ADK Go をインストールし、Google 検索エージェントを作成して、ADK Web インターフェースでライブストリーミングをテストします。

!!! note "前提条件"
    Go 1.26.10 以降がインストールされていることを確認してください。

## 音声ストリーミングでサポートされているモデル {#supported-models}

音声ストリーミングには、Gemini Live API をサポートする Gemini モデルが必要です。ライブストリーミングをサポートするモデル ID は、以下のドキュメントで確認できます。

- [ライブエージェントでサポートされているモデル](../models.md)
- [Google AI Studio: Gemini Live API](https://ai.google.dev/gemini-api/docs/models#audio-models)
- [Agent Platform: Gemini Live API](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/live-api)

!!! note "モデルのサポートバージョン"
    Agent Platform で Gemini 3.8 Live を使用するには、`google.golang.org/adk/v2` v2.8.0 以降が必要です。`go get google.golang.org/adk/v2` を実行すると、最新リリースがインストールされます。

## 環境設定と ADK Go のインストール {#setup-environment-install-adk}

プロジェクトディレクトリを作成し、Go モジュールを初期化します。

=== "macOS & Linux"
    ```bash
    mkdir -p adk-streaming/app
    cd adk-streaming/app
    go mod init adk-streaming
    ```
=== "Windows PowerShell"
    ```powershell
    New-Item -ItemType Directory -Force -Path adk-streaming/app
    cd adk-streaming/app
    go mod init adk-streaming
    ```

ADK Go 2.0 を依存関係として追加します。

```bash
go get google.golang.org/adk/v2
```

## プロジェクト構造 {#project-structure}

`adk-streaming/` プロジェクトディレクトリに以下のファイルを作成します。

```console
adk-streaming/          # Project folder
└── app/                # Application folder
    ├── .env            # Environment variables (API key or Google Cloud project)
    ├── go.mod          # Go module definition
    └── agent.go        # Agent definition and web launcher
```

### `agent.go` ファイルの作成

`adk-streaming/app/agent.go` に以下のコードを追加します。

`gemini.NewModel` に渡すモデル名には、[音声ストリーミングでサポートされているモデル](#supported-models)から Gemini Live API をサポートするモデル ID を入力してください。

```go title="app/agent.go"
package main

import (
	"context"
	"log"
	"os"

	"google.golang.org/adk/v2/agent"
	"google.golang.org/adk/v2/agent/llmagent"
	"google.golang.org/adk/v2/cmd/launcher"
	"google.golang.org/adk/v2/cmd/launcher/full"
	"google.golang.org/adk/v2/model/gemini"
	"google.golang.org/adk/v2/tool"
	"google.golang.org/adk/v2/tool/geminitool"
	"google.golang.org/genai"
)

func main() {
	ctx := context.Background()

	// Fill in the latest model ID that supports the Gemini Live API from:
	// https://adk.dev/live/get-started/streaming-go/#supported-models
	model, err := gemini.NewModel(ctx, "...", &genai.ClientConfig{})
	if err != nil {
		log.Fatalf("Failed to create model: %v", err)
	}

	rootAgent, err := llmagent.New(llmagent.Config{
		// A unique name for the agent.
		Name: "basic_search_agent",
		// The LLM that the agent uses.
		Model: model,
		// A short description of the agent's purpose.
		Description: "Agent to answer questions using Google Search.",
		// Instructions to set the agent's behavior.
		Instruction: "You are an expert researcher. You always stick to the facts.",
		// Add the GoogleSearch tool to ground responses with Google Search.
		Tools: []tool.Tool{
			geminitool.GoogleSearch{},
		},
	})
	if err != nil {
		log.Fatalf("Failed to create agent: %v", err)
	}

	config := &launcher.Config{
		AgentLoader: agent.NewSingleLoader(rootAgent),
	}

	l := full.NewLauncher()
	if err := l.Execute(ctx, config, os.Args[1:]); err != nil {
		log.Fatalf("Run failed: %v\n\n%s", err, l.CommandLineSyntax())
	}
}
```

`agent.go` ファイルはエージェントを定義し、ADK ランチャーに接続することで、コマンドラインから直接 ADK Web インターフェースを起動できるようにします。`&genai.ClientConfig{}` を空にしておくと、`google.golang.org/genai` が環境変数からバックエンドと認証情報を読み取るため、同じコードが Google AI Studio と Google Cloud Agent Platform の両方で動作します。

`llmagent.New` コンストラクタと `geminitool.GoogleSearch{}` ツールが LLM とのやり取りおよび [Google 検索によるグラウンディング（Grounding）](https://ai.google.dev/gemini-api/docs/grounding?lang=go)を処理するため、開発者はエージェントの目的と動作の定義に集中できます。

![ユーザー入力が basic_search エージェントに流れ、エージェントが google_search ツールと Google Search API を呼び出して結果を返す様子を示す図。](../../assets/quickstart-streaming-tool.png)

`adk-streaming/app/` ディレクトリからモジュールの依存関係を解決します。

```bash
go mod tidy
```

## プラットフォームの設定 {#set-up-the-platform}

エージェントを実行するには、Google AI Studio または Google Cloud Agent Platform のいずれかのプラットフォームを選択します。

=== "Gemini - Google AI Studio"
    1. [Google AI Studio](https://aistudio.google.com/apikey) から API キーを取得します。
    2. macOS または Linux の場合は、`adk-streaming/app/` に `.env` ファイルを作成し、次の変数を追加します。`.env` ファイルはソース管理にコミットしないでください。Windows の場合は、代わりに次のセクションで PowerShell にこれらの変数を設定します。

        ```bash title="app/.env"
        export GOOGLE_GENAI_USE_ENTERPRISE=FALSE
        export GOOGLE_API_KEY="PASTE_YOUR_ACTUAL_API_KEY_HERE"
        ```

    3. `PASTE_YOUR_ACTUAL_API_KEY_HERE` を実際の API キーに置き換えます。

=== "Gemini - Google Cloud Agent Platform"
    1. 既存の [Google Cloud](https://cloud.google.com/) アカウントとプロジェクトを使用するか、新しく作成します。
        * [Google Cloud プロジェクト](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/start)を設定します。
        * [gcloud CLI](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/start) をインストールします。
        * `gcloud auth application-default login` を実行して、アプリケーションのデフォルト認証情報（ADC）で認証します。
        * [Agent Platform API を有効化](https://console.cloud.google.com/flows/enableapi?apiid=aiplatform.googleapis.com)します。
    2. macOS または Linux の場合は、`adk-streaming/app/` に `.env` ファイルを作成し、次の変数を追加してプロジェクト ID とリージョンを更新します。`.env` ファイルはソース管理にコミットしないでください。Windows の場合は、代わりに次のセクションで PowerShell にこれらの変数を設定します。

        ```bash title="app/.env"
        export GOOGLE_GENAI_USE_ENTERPRISE=TRUE
        export GOOGLE_CLOUD_PROJECT="PASTE_YOUR_ACTUAL_PROJECT_ID"
        export GOOGLE_CLOUD_LOCATION="us-central1"
        ```

ADK エージェントから Google Cloud に接続する方法の詳細については、[Google Cloud と Agent Platform への接続](../../get-started/google-cloud.md)を参照してください。

## ADK Web でエージェントを試す {#try-the-agent-with-adk-web}

`adk-streaming/app/` ディレクトリから環境変数を読み込み、ADK Web を起動します。

=== "macOS & Linux"
    ```bash
    source .env
    go run agent.go web api webui
    ```

=== "Windows PowerShell"
    ```powershell
    # Google AI Studio:
    $env:GOOGLE_GENAI_USE_ENTERPRISE = "FALSE"
    $env:GOOGLE_API_KEY = "PASTE_YOUR_ACTUAL_API_KEY_HERE"

    # Or Google Cloud Agent Platform:
    # $env:GOOGLE_GENAI_USE_ENTERPRISE = "TRUE"
    # $env:GOOGLE_CLOUD_PROJECT = "PASTE_YOUR_ACTUAL_PROJECT_ID"
    # $env:GOOGLE_CLOUD_LOCATION = "us-central1"

    go run agent.go web api webui
    ```

!!! warning "注意: ADK Web は開発専用です"

    本番デプロイでは ADK Web を使用しないでください。ADK Web は開発とデバッグの用途にのみ使用してください。

ターミナルに表示された URL `http://localhost:8080` をブラウザで直接開きます。`http://localhost:8080/ui/` にリダイレクトされます。ADK Web サーバーは `localhost` 上でローカルに実行されます。`basic_search_agent` を選択してください。

### 音声で試す

音声で試すには、ブラウザタブを再読み込みし、マイクボタンをクリックして音声入力を有効にしてから、次の質問を声に出して尋ねてください。エージェントは `geminitool.GoogleSearch` ツールを呼び出して最新情報を取得し、ストリーミング音声で応答します。

* What is the weather in New York?
* What is the time in New York?
* What is the weather in Paris?
* What is the time in Paris?

!!! caution "Live モデルではテキスト入力はサポートされていません"
    Gemini Live モデルを含むネイティブ音声（native-audio）およびライブ専用（live-only）モデルでは、テキスト入力を使用しないでください。ADK Web でメッセージを入力すると `/run_sse` に非ライブのリクエストが送信され、ライブ専用モデルによって拒否されます。

### サーバーの停止

ターミナルで `Ctrl-C` を押して ADK Web を停止します。

これで、ADK Go を使用して最初のライブストリーミングエージェントを構築して実行できました。

## 次のステップ: カスタムストリーミングアプリの構築

`controllers.RuntimeAPIController` と `RunLiveHandler` または `Runner.RunLive` を使用して、WebSocket クライアントをライブエージェントに接続するカスタム Go Web サーバーを構築するには、[ADK Go 双方向ストリーミングの例](https://github.com/google/adk-go/tree/main/examples/bidi)を参照してください。ライブエージェントの概念についてさらに学ぶには、[セッション](../sessions.md)、[イベント](../events.md)、および[カスタムサーバーの構築](../custom-server.md)を参照してください。
