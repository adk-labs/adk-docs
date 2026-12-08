# Managed agents (マネージドエージェント)

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v2.4.0</span><span class="lst-preview">Preview</span>
</div>

Managed agents（マネージドエージェント）を使用すると、Managed Agents API を基盤とする、標準ですぐに利用可能な Google ファーストパーティ製のエージェントを ADK フロー内から使用できます。Managed agents は、[Gemini API](https://ai.google.dev/gemini-api/docs/agents) および [Agent Platform](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/managed-agents) を通じて提供されます。`ManagedAgent` クラスは、専用のサーバーサイド実行環境で実行されるマネージドエージェント（Antigravity エージェントなど）に接続するため、サンドボックスの管理やクライアントサイドの関数宣言の作成を行うことなく、強力な組み込み機能を利用できます。

`ManagedAgent` は、他の ADK エージェントと同じ `BaseAgent` 契約を実装しているため、スタンドアロンで使用することも、ADK フローに直接組み込むこともできます。この環境を自分で構築して運用するのではなく、専用の組み込みツールを備えた堅牢なサーバーホスト型のエージェントが必要な場合に適しています。

## Managed agents とは

*Managed agent（マネージドエージェント）*とは、独自の ADK プロセスで実行されるのではなく、Managed Agents API を通じて Google が推論、ツール、および実行環境をホストして運用するエージェントのことです。`ManagedAgent` は、標準の `generate_content` 呼び出しを発行する代わりに、サーバーサイドの*インタラクション（interaction）*を作成し、結果を ADK フローにストリーミングして送り返します。Managed agents には、いくつかの組み込みのメリットがあります。

- **標準で利用可能なファーストパーティ製エージェント:** 既製のエージェント（Antigravity エージェントなど）の `agent_id` を参照して接続します。
- **組み込みのサーバーサイド実行:** Web 検索やコード実行などの機能がサーバー上のマネージドサンドボックスで実行されるため、ローカルサンドボックスのプロビジョニングやセキュリティ保護は不要です。
- **クライアントサイドの関数宣言なし:** サーバーサイドのツールはマネージドエージェント上で構成されるため、ローカルで宣言または実行することはありません。
- **インラインツールとして構成可能:** `mode='single_turn'` を設定し、マネージドエージェントを親 `LlmAgent` の `sub_agents` に追加します。これにより、ADK は自動的にインラインのシングルターンツールとして提供します。これは `AgentTool` でラップする方法に代わる推奨手段です。

## 自分で構築する場合と Managed agents を使用する場合の比較

Managed agents と ADK エージェントは、それぞれ異なる問題を解決します。どちらを選択するかは、主にすぐに使える組み込み機能の便利さと、きめ細かな制御との間のトレードオフになります。

- **Managed agents** は、強力なエージェントをすぐに利用できるように提供しますが、柔軟性は限られています。ツールセットは事前定義されたサーバーサイドのものであり、エージェントはマネージド環境でのみ動作します。サーバーサイドのリモート MCP サーバーはサポートされていますが、クライアント実行ツールはサポートされていません。
- **ADK エージェント**（[`LlmAgent`](/ja/agents/llm-agents/) など）は、モデル、指示、ツール（カスタム関数ツールや MCP ツールを含む）、および実行の場所に対するきめ細かな制御を提供します。

## 前提条件

`ManagedAgent` は 2 つのバックエンドをサポートしています。使用する予定のバックエンドの前提条件を完了し、認証情報（credentials）と `agent_id` を取得してください。

### Gemini API バックエンド {#gemini-api-backend}

- **認証:** Gemini API キーを取得し、それを `GEMINI_API_KEY` 環境変数として設定します。
- **エージェント ID:** 接続先の `agent_id` が必要です。次のいずれかを行います。
    - [Gemini API エージェントのドキュメント](https://ai.google.dev/gemini-api/docs/agents)に従って、新しいエージェントを作成します。
    - 以下の例で使用されている `antigravity-preview-09-2026` などの、標準提供のエージェント ID を使用します。

### Agent Platform バックエンド

- **認証:** Agent Platform には Google Cloud の認証情報が必要です。[Agent Platform のセットアップ手順](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/managed-agents/create-manage#before-you-begin)に従って、ローカル環境を認証します（例: `gcloud auth application-default login` を使用）。
- **ロケーション:** Managed Agents API は `global` ロケーションからのみ提供されます。`ManagedAgent` は、Agent Platform バックエンドで `global` への接続を強制します。
- **エージェント ID:** Gemini API と同様に `agent_id` が必要です。[エージェントの作成と管理ガイド](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/managed-agents/create-manage)を介して作成するか、プロジェクトで利用可能な既製のエージェント ID を使用します。

## はじめに

次の例では、2 つのマネージドエージェントを作成します。1 つは Web 検索を使用して質問に回答し、もう 1 つはサーバーサイドでコードを実行して計算問題を解決します。どちらもマネージド環境（`environment={'type': 'remote'}`）でツールを実行します。

=== "Python"

    ```python
    import os
    from google.adk.agents import ManagedAgent
    from google.adk.tools import google_search
    from google.genai import types

    # MANAGED_AGENT_ID と適切な環境設定があることを確認してください。
    _AGENT_ID = os.environ.get('MANAGED_AGENT_ID', 'antigravity-preview-09-2026')

    managed_search_agent = ManagedAgent(
        name='managed_search_agent',
        description='Answers questions that need fresh, grounded information from the web.',
        agent_id=_AGENT_ID,
        environment={'type': 'remote'},
        tools=[google_search],
    )

    # 生の types.Tool を使用するマネージドコード実行エージェント
    managed_code_execution_agent = ManagedAgent(
        name='managed_code_execution_agent',
        description='Solves computational questions by running code server-side.',
        agent_id=_AGENT_ID,
        environment={'type': 'remote'},
        tools=[types.Tool(code_execution=types.ToolCodeExecution())],
    )
    ```

## 仕組み

`ManagedAgent` を呼び出すと、ADK は [Interactions API](https://ai.google.dev/gemini-api/docs/interactions-overview) を介してリクエストをマネージドエージェントに送信し、中間および最終的な結果をリアルタイムで ADK フローにストリーミングして戻します。推論、ツール、および実行はすべて、ADK プロセスではなく Google のマネージド環境で実行されます。

!!! note "`ManagedAgent` が Managed Agents API にどのようにマッピングされるか"

    ADK `ManagedAgent` は、新しいマネージドエージェントリソースを作成または登録しません。バックエンドに既に存在するエージェント（`agent_id` で指定されたもの）に接続し、その設定（`tools` や `environment` など）を実行時のインタラクションごとのオーバーライドとして適用します。Managed Agents API の用語で言えば、ADK は完全にデータプレーン（Interactions API）のみで動作し、コントロールプレーン（エージェントリソースを作成および管理する Agents API）には触れません。これら 2 つのプレーンの違いについては、[Managed Agents API のシステムアーキテクチャ](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/managed-agents)を参照してください。

### ローカルセッションとリモート状態

`ManagedAgent` はローカルに状態をほとんど保持しません。ADK セッションは、送出するイベント上で `interaction_id` とサンドボックスの `environment_id` の 2 つの値のみを永続化します。新しいターンが発生するたびに、エージェントは以前のセッションイベントをスキャンしてこれら両方の値を復元し、バックエンドに送り返すことで会話とサンドボックスを継続します。

それ以外のすべてはサーバーサイドに存在します。Managed Agents API がサンドボックス環境と完全なインタラクション履歴を所有し、ローカルセッションではなく、そのリモートインタラクションが会話を継続するための真実のソース（source of truth）となります。応答テキストはローカルの ADK イベントとリモートのインタラクション履歴の両方に表示されますが、ADK はリモートの状態を復元して再利用するために必要な ID のみを保存し、以前のターンを再送信することはありません。

## リモート MCP サーバーに接続する

ADK Python では、`RemoteMcpServer` クラスを使用して `ManagedAgent` をリモートの Model Context Protocol（MCP）サーバーに接続します。ローカルの ADK プロセスから接続してツールを実行する標準 ADK エージェント向けの `McpToolset` とは異なり、`RemoteMcpServer` は実行を Managed Agents バックエンドに委任します。ADK エージェントは必要なヘッダーを解決し、サーバー URL、ヘッダー、およびオプションのツール許可リスト（allowlist）をバックエンドに送信します。バックエンドは Streamable HTTP を介して MCP セッションを開き、リモートでツールを実行します。

!!! note "`RemoteMcpServer` と `McpToolset` の使い分け"

    Managed Agents バックエンドから HTTPS 経由でリモートホストされた MCP サーバーに接続し、ツールを実行したい場合は、`ManagedAgent` とともに `RemoteMcpServer` を使用してください。`LlmAgent` を使用している場合や、ローカルの MCP サーバー（`stdio` や `localhost` など）に接続する必要がある場合は、代わりに `LlmAgent` と `McpToolset` を使用してください。

### 要件

- **Gemini API バックエンド:** サーバーサイドのリモート MCP には、`GEMINI_API_KEY` が設定された Gemini API バックエンドが必要です（`GOOGLE_GENAI_USE_VERTEXAI` または `GOOGLE_GENAI_USE_ENTERPRISE` が有効になっていないこと）。Agent Platform バックエンドは現在サーバーサイドのリモート MCP をサポートしていません。以下の例を実行する前に、[Gemini API バックエンド](#gemini-api-backend)の前提条件を完了してください。
- **リモートから到達可能な HTTPS エンドポイント:** Managed Agents バックエンドは、HTTPS 経由で MCP サーバーに到達できる必要があります。バックエンドは `npx` や `python3` などのローカルの `stdio` コマンドや、`localhost` URL には接続できません。

### 動的ヘッダーを使用して `RemoteMcpServer` を構成する

1 つ以上の `RemoteMcpServer` インスタンスを `ManagedAgent` の `tools` リストに渡します。Gemini API バックエンドの要件に従い、`name` には小文字の英数字、アンダースコア（`_`）、ハイフン（`-`）に一致する正規表現 `^[a-z0-9_-]+$` の一意なサーバーラベルを設定してください。起動時に認証情報をハードコーディングするのではなく、実行時に認証ヘッダーを生成するには `header_provider` を使用します。

ADK は、ツールの解決中にターンごとに 1 回 `header_provider` コールバックを呼び出します。このコールバックは `ReadonlyContext` オブジェクトを受け取り（`ctx.state` からユーザーごとの認証情報を取得するために使用可能）、環境変数やシークレットマネージャーから値を読み取って、同期または非同期でヘッダーの辞書を返すことができます。このコールバックは `McpToolset.header_provider` と同じ契約に従います。

次の例では、`ManagedAgent` を Maps Experience エージェントツール（旧称: Maps Grounding Lite）に接続し、すべてのターンで API キーを注入します。

=== "Python"

    ```python
    import os
    from google.adk.agents import ManagedAgent
    from google.adk.agents.readonly_context import ReadonlyContext
    from google.adk.tools import RemoteMcpServer

    MAPS_MCP_URL = 'https://mapstools.googleapis.com/mcp'


    def get_maps_headers(ctx: ReadonlyContext) -> dict[str, str]:
      """Mint authentication headers at request time."""
      api_key = os.environ.get('GOOGLE_MAPS_API_KEY')
      if not api_key:
        raise ValueError('Set GOOGLE_MAPS_API_KEY before running the agent.')
      return {'X-Goog-Api-Key': api_key}


    root_agent = ManagedAgent(
        name='managed_maps_agent',
        agent_id=os.environ.get(
            'MANAGED_AGENT_ID', 'antigravity-preview-09-2026'
        ),
        tools=[
            RemoteMcpServer(
                name='maps_grounding_lite',
                url=MAPS_MCP_URL,
                header_provider=get_maps_headers,
                allowed_tools=['search_places', 'lookup_weather'],
            )
        ],
    )
    ```

!!! tip "静的ヘッダーとツールのスコープ設定"

    ターン間でローテーションしない静的 HTTP ヘッダーには `headers` フィールドを設定してください。`headers` と `header_provider` の両方を設定した場合、ADK はすべてのターンで両方の辞書をマージし、`header_provider` が `headers` 内の重複するキーを上書きします。リモートサーバーから特定のツールのみを公開するには、`allowed_tools` フィールドを設定してください。すべてのフィールド定義については、[`RemoteMcpServer` API リファレンス](https://adk.dev/api-reference/python/google-adk.html#google.adk.tools.RemoteMcpServer)を参照してください。

### 例を実行する

以下の手順に従って API キーを設定し、ADK Web でローカルに `managed_maps_agent` を起動します。完了すると、位置情報に基づくプロンプトをエージェントに送信し、Google Maps リモート MCP サーバーから回答を取得できるようになります。

1. Google Cloud プロジェクトで [Maps Experience エージェントツール](https://developers.google.com/maps/ai/maps-experience-agent-tools)（旧称: Maps Grounding Lite）を有効にし、API キーを取得します。
2. 上記のコードを `./managed_maps_agent/agent.py` のような新しいエージェントフォルダに保存し、次の内容を含む `./managed_maps_agent/__init__.py` ファイルを同じフォルダに作成します。

    ```python
    from . import agent
    ```

3. 必要な環境変数をエクスポートします（デフォルトの `antigravity-preview-09-2026` エージェント ID を上書きする場合は、オプションで `MANAGED_AGENT_ID` を設定してください）。

    ```bash
    export GEMINI_API_KEY="YOUR_GEMINI_API_KEY"
    export GOOGLE_MAPS_API_KEY="YOUR_MAPS_API_KEY"
    ```

4. `managed_maps_agent/` の親ディレクトリから ADK Web を起動します。

    ```bash
    adk web
    ```

5. `managed_maps_agent` を選択し、*"Find a few coffee shops near Golden Gate Park."* のようにリモート MCP サーバーを呼び出すプロンプトを送信します。

実行可能な完全なサンプルについては、[Managed Agent Remote MCP サンプル](https://github.com/google/adk-python/tree/main/contributing/samples/managed_agent/remote_mcp)を参照してください。

## 制限事項

- **ロケーションの固定（Agent Platform のみ）:** Agent Platform バックエンドの場合、Managed Agents API は現在 `global` ロケーションからのみ提供されます。リージョナルエンドポイントはエラーを発生させます。
- **サーバーサイドツールのみ:** クライアントで実行されるツール（Python 関数、呼び出し可能オブジェクト）および生の `types.Tool` MCP 設定（`types.Tool.mcp_servers`）はサポートされておらず、`NotImplementedError` を発生させます。サーバーサイドのリモート MCP サーバーはサポートされており、`tools` に `google.adk.tools.RemoteMcpServer` 仕様として宣言します。
- **ストリーミングのみ:** エージェントはストリーミングインタラクション（`stream=True`）を使用します。バックグラウンドポーリング実行および厳密な非ストリーミング接続は、まだ完全にはサポートされていません。
- **バックエンドの違い:** Gemini API と Agent Platform バックエンドは、現在、動作パターンが若干異なります。使用する予定の特定のバックエンドに対してテストを行ってください。

## 次のステップ

- **サンプル:** [Managed Agent Basic](https://github.com/google/adk-python/tree/main/contributing/samples/managed_agent/basic)、[Managed Agent Code Execution](https://github.com/google/adk-python/tree/main/contributing/samples/managed_agent/code_execution)、[Managed Agent Remote MCP](https://github.com/google/adk-python/tree/main/contributing/samples/managed_agent/remote_mcp)、[Managed Agent Single Turn](https://github.com/google/adk-python/tree/main/contributing/samples/managed_agent/single_turn)、および [Managed Agent System Instruction](https://github.com/google/adk-python/tree/main/contributing/samples/managed_agent/system_instruction)。
- **バックエンドドキュメント:** [Gemini API エージェント](https://ai.google.dev/gemini-api/docs/agents) および [Agent Platform Managed Agents](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/managed-agents)。
- **関連する ADK トピック:** [エージェント向けのモデル](/ja/agents/models/)、[マルチエージェントワークフロー](/ja/workflows/)、[カスタムツール](/ja/tools-custom/)。
