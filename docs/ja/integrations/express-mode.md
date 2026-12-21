---
catalog_title: Google Cloud Express Mode
catalog_description: Google Cloud サービスを無料で試しながら開発できます
catalog_icon: /integrations/assets/agent-platform.svg
catalog_tags: ["google"]
---

# ADK 向け Google Cloud Express モード

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v0.1.0</span><span class="lst-java">Java v0.1.0</span><span class="lst-preview">プレビュー</span>
</div>

Google Cloud Express モードはプロトタイピングや開発向けの無料アクセス階層を提供しており、
本格的な Google Cloud プロジェクトを作成せずに Google Cloud サービスを利用できます。
このサービスでは、以下のような強力な Gemini プラットフォームサービスを利用できます。

- [Agent Runtime SessionService](#agent-runtime-session-service)
- [Agent Runtime MemoryBankService](#memory-bank)

Google アカウントを使用して Express モードアカウントに登録し、ADK で使用する API キーを取得できます。
API キーは [Google Cloud コンソール](https://console.cloud.google.com/expressmode) から取得してください。
詳細については、[Google Cloud Express モード](https://cloud.google.com/vertex-ai/generative-ai/docs/start/express-mode/overview) をご覧ください。

!!! example "プレビューリリース"
    Google Cloud Express モード機能はプレビューリリースです。詳細については、
    [リリース段階の説明](https://cloud.google.com/products#product-launch-stages) を参照してください。

??? info "Google Cloud Express モードの制限事項"

    Google Cloud Express モードプロジェクトは 90 日間のみ有効で、限られた割り当てで一部のサービスのみ利用できます。
    例えば、Agent Runtime インスタンスの数は 10 個に制限されており、Agent Runtime へのデプロイには有料アクセスが必要です。
    割り当て制限を解除して Google Cloud のすべてのサービスを利用するには、Express モードプロジェクトに請求先アカウントを追加してください。

## Agent Runtime コンテナの構成

Google Cloud Express モードを使用する場合は、`AgentEngine` オブジェクトを作成し、
`Session` や `Memory` などのエージェントコンポーネントを Google Cloud で管理できるようにします。
このアプローチでは、`Session` オブジェクトは `AgentEngine` オブジェクトの子として扱われます。
エージェントを実行する前に、以下のように環境変数が正しく設定されていることを確認してください。

```env title="agent/.env"
GOOGLE_GENAI_USE_ENTERPRISE=TRUE
GOOGLE_API_KEY=PASTE_YOUR_ACTUAL_EXPRESS_MODE_API_KEY_HERE
```

次に、Gemini プラットフォーム SDK を使用して Agent Runtime インスタンスを作成します。

1. Gemini プラットフォーム SDK をインポートします。

    ```py
    import vertexai
    from vertexai import agent_engines
    ```

2. API キーで Gemini プラットフォーム SDK クライアントを初期化し、エージェントエンジンインスタンスを作成します。

    ```py
    # Create Agent Runtime with Gen AI SDK
    client = vertexai.Client(
      api_key="YOUR_API_KEY",
    )

    agent_engine = client.agent_engines.create(
      config={
        "display_name": "Demo Agent Runtime",
        "description": "Agent Runtime for Session and Memory",
      })
    ```

3. メモリおよびセッションで使用するため、レスポンスから Agent Runtime の名前と ID を取得します。

    ```py
    APP_ID = agent_engine.api_resource.name.split('/')[-1]
    ```

## `VertexAiSessionService` によるセッション管理 {#agent-runtime-session-service}

[`VertexAiSessionService`](/ja/sessions/session#sessionservice-implementations) は
Google Cloud Express モードの API キーと互換性があります。プロジェクトやロケーションを指定せずにセッションオブジェクトを初期化できます。

```py
# Requires: pip install google-adk[gcp]
# Plus environment variable setup:
# GOOGLE_GENAI_USE_ENTERPRISE=TRUE
# GOOGLE_API_KEY=PASTE_YOUR_ACTUAL_EXPRESS_MODE_API_KEY_HERE
from google.adk.sessions import VertexAiSessionService

# The app_name used with this service should be the Reasoning Engine ID or name
APP_ID = "your-reasoning-engine-id"

# Project and location are not required when initializing with Agent Platform express mode
session_service = VertexAiSessionService(agent_engine_id=APP_ID)
# Use REASONING_ENGINE_APP_ID when calling service methods, e.g.:
# session = await session_service.create_session(app_name=APP_ID, user_id= ...)
```

!!! info "セッションサービスの割り当て"

    無料の Express モードプロジェクトでは、`VertexAiSessionService` に以下の割り当てが適用されます。

    - Agent Runtime セッションの作成、削除、更新：毎分 10 回
    - Agent Runtime セッションへのイベント追加：毎分 30 回

## `VertexAiMemoryBankService` によるメモリ管理 {#memory-bank}

[`VertexAiMemoryBankService`](/ja/sessions/memory/#memory-bank) クラスは
Google Cloud Express モードの API キーと互換性があります。プロジェクトやロケーションを指定せずにメモリオブジェクトを初期化できます。

```py
# Requires: pip install google-adk[gcp]
# Plus environment variable setup:
# GOOGLE_GENAI_USE_ENTERPRISE=TRUE
# GOOGLE_API_KEY=PASTE_YOUR_ACTUAL_EXPRESS_MODE_API_KEY_HERE
from google.adk.memory import VertexAiMemoryBankService

# The app_name used with this service should be the Reasoning Engine ID or name
APP_ID = "your-reasoning-engine-id"

# Project and location are not required when initializing with express mode
memory_service = VertexAiMemoryBankService(agent_engine_id=APP_ID)
# Generate a memory from that session so the Agent can remember relevant details about the user
# memory = await memory_service.add_session_to_memory(session)
```

!!! info "メモリサービスの割り当て"

    無料の Express モードプロジェクトでは、`VertexAiMemoryBankService` に以下の割り当てが適用されます。

    - Agent Runtime メモリリソースの作成、削除、更新：毎分 10 回
    - Agent Runtime Memory Bank からの単一取得（Get）、一覧表示、または取得（Retrieve）：毎分 10 回

### コードサンプル：セッションとメモリ機能を持つ天気エージェント

このコードサンプルでは、コンテキスト管理に `VertexAiSessionService` と `VertexAiMemoryBankService` の
両方を使用し、エージェントがユーザーの好みや会話を記憶できる天気エージェントを紹介します。

*   Google Cloud Express モードを使用した [セッションとメモリ機能を持つ天気エージェント](https://github.com/google/adk-docs/blob/main/examples/python/notebooks/express-mode-weather-agent.ipynb)
