---
catalog_title: Google MCP servers
catalog_description: BigQuery、Cloud Logging、Maps、その他の Google サービスを呼び出します
catalog_icon: /integrations/assets/developer-tools-color.svg
catalog_tags: ["google", "mcp", "connectors"]
---

# ADK 用 Google MCP ツール

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python</span>
</div>

Google は、BigQuery、Cloud Logging、Cloud Storage などの Google Cloud サービスや、
Maps Grounding Lite、Developer Knowledge などの Google 製品向けに
[リモート MCP サーバー](https://docs.cloud.google.com/mcp/supported-products)をホストしています。
エージェントは Streamable HTTP 経由でサーバーのエンドポイント URL に接続し、
Google の認証情報で認証します。ユーザー側で何かをインストールしたり実行したりする必要はありません。

固定のエンドポイント URL を使用する代わりに実行時に MCP サーバーを検出するには、
[Google Cloud Agent Registry](/ja/integrations/agent-registry/) を参照してください。

## ユースケース

- **データ分析**: エージェントに BigQuery のデータセットを一覧表示させ、SQL クエリを実行させます。
- **運用とトラブルシューティング**: Cloud Logging のログエントリや Cloud Monitoring のメトリクスを読み取り、インシデントを調査します。
- **リソース管理**: Cloud Run サービス、Compute Engine インスタンス、GKE クラスタなどのリソースを検査・管理します。
- **製品 API**: Google Maps の場所やルートに基づいて回答をグラウンディング（Grounding）したり、Google の開発者向けドキュメントを検索したりします。

## 前提条件

- 使用したいサービスが有効になっている [Google Cloud プロジェクト](https://docs.cloud.google.com/resource-manager/docs/creating-managing-projects)。
  サービスを有効にすると、そのサービスの MCP サーバーも有効になります。

    ```bash
  gcloud services enable bigquery.googleapis.com logging.googleapis.com
    ```

- Google Cloud サーバーの場合、エージェントが実行されるアカウントに対する MCP Tool User ロール（`roles/mcp.toolUser`）と、
  BigQuery Data Viewer、BigQuery Job User、Logs Viewer など、ツールがサービス自体で必要とするロール。

    ```bash
    gcloud projects add-iam-policy-binding PROJECT_ID \
        --member=user:EMAIL --role=roles/mcp.toolUser
    ```

- [アプリケーションのデフォルト認証情報（ADC）](https://docs.cloud.google.com/docs/authentication/provide-credentials-adc)。
  ローカル開発の場合は `gcloud auth application-default login` を実行してください。
  これらのサーバーが受け入れるその他の認証方法については、
  [MCP サーバーの認証設定](https://docs.cloud.google.com/mcp/set-up-authentication-mcp-servers)を参照してください。
- MCP extra を指定してインストールされた ADK:

    ```bash
    pip install "google-adk[mcp]"
    ```

## エージェントでの使用方法

以下の例では、エージェントを BigQuery および Cloud Logging の MCP サーバーに接続します。
同じヘルパー関数は、以下の表にあるどのエンドポイントでも動作します。
ヘッダープロバイダーは各リクエストの前に実行されるため、アクセストークンが期限切れ（約 1 時間後）になると
ヘルパーがトークンを更新し、長時間実行されるエージェントも動作し続けます。

=== "Python"

    === "Remote MCP Server"

        ```python
        import asyncio
        import google.auth
        from google.auth.transport.requests import Request

        from google.adk.agents import Agent
        from google.adk.tools.mcp_tool import McpToolset, StreamableHTTPConnectionParams

        PROJECT_ID = "YOUR_PROJECT_ID"
        _credentials = None


        async def google_auth_headers(context):
            global _credentials
            if _credentials is None:
                _credentials, _ = await asyncio.to_thread(
                    google.auth.default,
                    scopes=["https://www.googleapis.com/auth/cloud-platform"],
                )
            if not _credentials.valid:
                await asyncio.to_thread(_credentials.refresh, Request())
            return {
                "Authorization": f"Bearer {_credentials.token}",
                "x-goog-user-project": PROJECT_ID,
            }


        def google_mcp_toolset(url):
            return McpToolset(
                connection_params=StreamableHTTPConnectionParams(url=url),
                header_provider=google_auth_headers,
            )


        root_agent = Agent(
            model="gemini-flash-latest",
            name="cloud_ops_agent",
            instruction=(
                "Help users investigate their Google Cloud project. Use the"
                " BigQuery tools for data questions and the Cloud Logging tools"
                " for log questions."
            ),
            tools=[
                google_mcp_toolset("https://bigquery.googleapis.com/mcp"),
                google_mcp_toolset("https://logging.googleapis.com/mcp"),
            ],
        )
        ```

## 利用可能なツール

各サーバーは独自のツールセットを提供します。Google Cloud の主な例は以下のとおりです。

サービス | エンドポイント
------- | --------
BigQuery | `https://bigquery.googleapis.com/mcp`
Cloud Logging | `https://logging.googleapis.com/mcp`
Cloud Monitoring | `https://monitoring.googleapis.com/mcp`
Cloud Storage | `https://storage.googleapis.com/storage/mcp`
Cloud Run | `https://run.googleapis.com/mcp`
Compute Engine | `https://compute.googleapis.com/mcp`
Google Kubernetes Engine | `https://container.googleapis.com/mcp`

その他の Google 製品でも同じ接続およびヘッダーパターンを使用します（一部の非 Cloud API では `cloud-platform` の代わりに製品固有の OAuth スコープが必要です。[設定](#configuration)を参照してください）。

製品 | エンドポイント
------- | --------
Android Management | `https://androidmanagement.googleapis.com/mcp`
Design | `https://design.googleapis.com/mcp`
Developer Knowledge | `https://developerknowledge.googleapis.com/mcp`
Google Home Developer | `https://homedevelopers.googleapis.com/mcp`
Google Pay and Wallet | `https://paydeveloper.googleapis.com/mcp`
Maps Code Assist | `https://mapscodeassist.googleapis.com/mcp`
Maps Grounding Lite | `https://mapstools.googleapis.com/mcp`
Stitch | `https://stitch.googleapis.com/mcp`

Developer Knowledge および Maps Grounding Lite サーバーでは、トークンの代わりに API キーを使用することもできます。
詳細については、[Google Developer Knowledge](/ja/integrations/google-developer-knowledge/) および
[MCP ツール](/ja/tools-custom/mcp-tools/)を参照してください。

Gmail や Google Drive などの Google Workspace サーバーは個人のデータに対して動作するため、
ここに示されている認証情報ではなくエンドユーザーの OAuth が必要です。

全一覧については、[サポートされている製品](https://docs.cloud.google.com/mcp/supported-products)を参照してください。
特定のサーバーが提供するツールを確認するには、そのページからリンクされているツールリファレンスを使用してください。

## 設定 {#configuration}

- **ツールの制限**: 一部のサーバーは、リソースを変更するツールを含め、多数のツールを提供しています。
  `McpToolset` に `tool_filter` を渡して、エージェントに必要なツールのみを公開してください
  （例: `tool_filter=["list_dataset_ids", "execute_sql_readonly"]`）。
  一部のサーバーでは、独自のエンドポイント URL を持つより小さなツールセットである
  [ツールセット（toolsets）](https://docs.cloud.google.com/mcp/configure-mcp-ai-application#toolsets)も提供されています。
- **割り当てプロジェクト**: `x-goog-user-project` ヘッダーは、割り当ておよび課金に使用されるプロジェクトを設定します
  （`gcloud auth application-default login` のユーザー認証情報で認証する場合に必須です）。
- **スコープ**: `cloud-platform` スコープは Google Cloud MCP サーバーをカバーします。
  Android Management などの一部の非 Cloud 製品 API では、製品固有の OAuth スコープが必要です。
- **本番環境での ID**: 本番環境では、ユーザーアカウントではなく専用のサービスアカウントまたはエージェント ID としてエージェントを実行し、
  ツールに必要なロールのみを付与してください。
  詳細は[認証 ID](https://docs.cloud.google.com/mcp/configure-mcp-ai-application#authentication-identities)を参照してください。

## その他のリソース

- [Google Cloud MCP サーバーの概要](https://docs.cloud.google.com/mcp/overview)
- [サポートされている製品](https://docs.cloud.google.com/mcp/supported-products)
- [AI アプリケーションでの MCP の設定](https://docs.cloud.google.com/mcp/configure-mcp-ai-application)
- [MCP サーバーの認証設定](https://docs.cloud.google.com/mcp/set-up-authentication-mcp-servers)
- [ADK の MCP ツール](/ja/tools-custom/mcp-tools/)
