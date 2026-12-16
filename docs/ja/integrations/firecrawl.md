---
catalog_title: Firecrawl
catalog_description: Web の検索、スクレイピング、操作を行い、エージェントにライブコンテキストを提供します
catalog_icon: /integrations/assets/firecrawl.png
catalog_tags: ["mcp"]
---

# ADK 向け Firecrawl MCP ツール

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python</span><span class="lst-typescript">TypeScript</span>
</div>

[Firecrawl MCP Server](https://github.com/firecrawl/firecrawl-mcp-server) は、
ADK エージェントを大規模に Web の検索、スクレイピング、操作を行うためのコンテキスト API である
[Firecrawl](https://www.firecrawl.dev/) に接続します。Search はソースを検索し、
Scrape はページをクリーンな Markdown や JSON に変換し、Interact は
動的なページ操作の背後にある情報にアクセスします。エージェントはたとえば「エージェントのメモリに関する
最新の投稿を 3 つ見つけてそれぞれ要約して」といった自然言語を使ってこれらのツールを呼び出すことができます。

ホスト型サーバーは Streamable HTTP 経由で `https://mcp.firecrawl.dev/v2/mcp` で稼働しています。
`npx` を使用してローカルでサーバーを実行することもできます。

## ユースケース

- **ライブソースを用いたリサーチ**: トピックについて Web を検索し、重要なページを
  エージェントが読み取って引用できる Markdown としてスクレイピングします。

- **ページからの構造化データの抽出**: ページをスクレイピングし、料金プラン、製品仕様、
  連絡先情報など、定義したスキーマに一致する JSON を返します。

- **ページ操作の背後にあるコンテンツへのアクセス**: ライブブラウザセッションを開いてメニューをクリックしたり、
  セクションを展開したり、フォームに入力したりしてから、それらの操作後にのみ表示されるコンテンツを読み取ります。

- **サイト全体の取り込み**: サイトの URL をマッピングし、必要なページをクロールして
  ナレッジベースや検索インデックスに格納します。

## 前提条件

- Python の場合、MCP エクストラを指定して ADK をインストールします。
  `pip install "google-adk[mcp]"`
- TypeScript の場合、ADK と MCP SDK のピア依存関係をインストールします。
  `npm install @google/adk @modelcontextprotocol/sdk`
- フルツールセットを使用するには、[Firecrawl アカウント](https://www.firecrawl.dev/signin)を作成し、
  [Firecrawl ダッシュボード](https://www.firecrawl.dev/app/api-keys)から API キーを生成します。
- ローカルサーバーの場合は、Node.js 22 以降をインストールします。

ホスト型サーバーは API キーなしでの接続も受け付けます。このモードでは、利用制限付きで
`firecrawl_search`、`firecrawl_scrape`、`firecrawl_parse` を公開します。
キーなしで試すには、Remote MCP Server のサンプルから `headers`（Python）または
`transportOptions`（TypeScript）を削除してください。フルツールセットのロックを解除するには、
API キーを Bearer トークンとして送信します。

## エージェントでの使用

=== "Python"

    === "Local MCP Server"

        ```python
        from google.adk.agents import Agent
        from google.adk.tools.mcp_tool import McpToolset
        from google.adk.tools.mcp_tool.mcp_session_manager import StdioConnectionParams
        from mcp import StdioServerParameters

        FIRECRAWL_API_KEY = "YOUR_FIRECRAWL_API_KEY"

        root_agent = Agent(
            model="gemini-flash-latest",
            name="firecrawl_agent",
            instruction="Help users research topics and read web pages",
            tools=[
                McpToolset(
                    connection_params=StdioConnectionParams(
                        server_params=StdioServerParameters(
                            command="npx",
                            args=[
                                "-y",
                                "firecrawl-mcp",
                            ],
                            env={
                                "FIRECRAWL_API_KEY": FIRECRAWL_API_KEY,
                            }
                        ),
                        timeout=30,
                    ),
                )
            ],
        )
        ```

    === "Remote MCP Server"

        ```python
        from google.adk.agents import Agent
        from google.adk.tools.mcp_tool import McpToolset
        from google.adk.tools.mcp_tool.mcp_session_manager import StreamableHTTPConnectionParams

        FIRECRAWL_API_KEY = "YOUR_FIRECRAWL_API_KEY"

        root_agent = Agent(
            model="gemini-flash-latest",
            name="firecrawl_agent",
            instruction="Help users research topics and read web pages",
            tools=[
                McpToolset(
                    connection_params=StreamableHTTPConnectionParams(
                        url="https://mcp.firecrawl.dev/v2/mcp",
                        headers={
                            "Authorization": f"Bearer {FIRECRAWL_API_KEY}",
                        },
                    ),
                )
            ],
        )
        ```

=== "TypeScript"

    === "Local MCP Server"

        ```typescript
        import { LlmAgent, MCPToolset } from "@google/adk";

        const FIRECRAWL_API_KEY = "YOUR_FIRECRAWL_API_KEY";

        const rootAgent = new LlmAgent({
            model: "gemini-flash-latest",
            name: "firecrawl_agent",
            instruction: "Help users research topics and read web pages",
            tools: [
                new MCPToolset({
                    type: "StdioConnectionParams",
                    serverParams: {
                        command: "npx",
                        args: ["-y", "firecrawl-mcp"],
                        env: {
                            FIRECRAWL_API_KEY: FIRECRAWL_API_KEY,
                        },
                    },
                }),
            ],
        });

        export { rootAgent };
        ```

    === "Remote MCP Server"

        ```typescript
        import { LlmAgent, MCPToolset } from "@google/adk";

        const FIRECRAWL_API_KEY = "YOUR_FIRECRAWL_API_KEY";

        const rootAgent = new LlmAgent({
            model: "gemini-flash-latest",
            name: "firecrawl_agent",
            instruction: "Help users research topics and read web pages",
            tools: [
                new MCPToolset({
                    type: "StreamableHTTPConnectionParams",
                    url: "https://mcp.firecrawl.dev/v2/mcp",
                    transportOptions: {
                        requestInit: {
                            headers: {
                                Authorization: `Bearer ${FIRECRAWL_API_KEY}`,
                            },
                        },
                    },
                }),
            ],
        });

        export { rootAgent };
        ```

## 利用可能なツール

### 検索と読み取り

ツール | 説明
---- | -----------
`firecrawl_search` | Web、ニュース、または画像ソースを検索し、ハイライト付きのランク付けされた結果を返します
`firecrawl_scrape` | 1 つの URL をスクレイピングし、Markdown、HTML、リンク、スクリーンショット、またはスキーマに一致する JSON を返します
`firecrawl_map` | 各ページを取得せずに、Web サイト配下の URL を一覧表示します

### クロール

ツール | 説明
---- | -----------
`firecrawl_crawl` | 開始 URL からパス、深さ、ページ数の制限に従って Web サイトをクロールし、収集したページを返します
`firecrawl_check_crawl_status` | 既存のクロールのステータス、進行状況、結果を確認します

### 操作とリサーチ

ツール | 説明
---- | -----------
`firecrawl_interact` | ライブサイト上でブラウザセッションを開き、ナビゲート、クリック、フィールドへの入力、またはブラウザコードの実行を行います
`firecrawl_interact_stop` | ライブの操作セッションを停止し、リソースを解放します
`firecrawl_agent` | URL が不明な場合に複数のソースを検索して読み取るリサーチジョブを開始し、ジョブ ID を返します
`firecrawl_agent_status` | リサーチジョブの進行状況を確認するか、最終的な JSON 結果を取得します

### ドキュメントと開発者ソース

ツール | 説明
---- | -----------
`firecrawl_parse` | PDF、Word、スプレッドシート、またはその他のドキュメントファイルを Markdown または JSON に解析します
`firecrawl_developer_search` | プログラミングに関する質問のために、公開リポジトリ、GitHub の Issue、マージされたプルリクエスト、コードドキュメントを検索します

ホスト型サーバーはローカルファイルを読み取れません。`firecrawl_parse` の場合は、
代わりにファイル用のアップロードコマンドを返しますが、エージェントはこのツールセットだけでは
そのコマンドを実行できません。ローカルファイルを直接解析するには、セルフホスト型の
Firecrawl インスタンス（`FIRECRAWL_API_URL`）を指定した Local MCP Server が必要です。
公開ドキュメントの URL には、代わりに `firecrawl_scrape` を使用してください。

このサーバーはさらに、ページの変更監視、研究論文の検索、データプロバイダの閲覧、
クレジット使用量の確認、結果に対するフィードバック送信のためのツールも公開しています。
各ツールの詳細については、[Firecrawl MCP ツールリファレンス](https://docs.firecrawl.dev/mcp-server/tools)を
参照してください。

## 設定

ローカルサーバーは次の環境変数を読み込みます。

- `FIRECRAWL_API_KEY`: Firecrawl API キーです。Firecrawl クラウド API に必要です。
- `FIRECRAWL_API_URL`（任意）:
  [セルフホスト型 Firecrawl インスタンス](https://docs.firecrawl.dev/contributing/self-host)のベース URL です。
  Firecrawl クラウド API を使用する場合は設定せずに空のままにしてください。

## 追加リソース

- [Firecrawl MCP Server ドキュメント](https://docs.firecrawl.dev/mcp-server)
- [Firecrawl MCP Server リポジトリ](https://github.com/firecrawl/firecrawl-mcp-server)
- [Firecrawl ドキュメント](https://docs.firecrawl.dev/)
