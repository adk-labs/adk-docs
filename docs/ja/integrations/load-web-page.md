---
catalog_title: Load Web Page
catalog_description: 公開 URL を取得し、読み取り可能なテキストコンテンツを抽出します
catalog_icon: /integrations/assets/adk.png
catalog_tags: ["google", "connectors", "data"]
---

# ADK 向け Load Web Page ツール

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v0.1.0</span><span class="lst-typescript">TypeScript v1.5.0</span>
</div>

Load Web Page は、単一の公開 HTTP または HTTPS Web ページを取得し、読み取り可能なプレーンテキストを返す Agent Development Kit（ADK）の組み込みツールです。HTML マークアップや短いノイズ行を取り除くため、ユーザーが指定した記事やドキュメントページ、ワークフロー中に見つけた参照 URL をエージェントが読み取ることができます。アプリケーション内で標準の関数ツールとして動作するため、ツール呼び出し（tool calling）に対応したあらゆる ADK サポートモデルで利用でき、サーバーサイドリクエストフォージェリ（SSRF）を緩和するための組み込み URL 検証チェックも適用されます。

## ユースケース

- **ページの要約**: 記事、ブログ記事、またはドキュメントの URL を取得し、要点をユーザー向けに要約します。
- **リファレンス参照**: 特定のリリースノート、仕様書、または FAQ ページを読み取り、最新のページテキストに基づいて質問に回答します。
- **マルチステップの Web リサーチ**: URL 取得を検索ツールと組み合わせて、エージェントが関連リンクを見つけたうえで各ページを詳しく読み取れるようにします。

## 前提条件

- サポートされているランタイム: Python 3.11 以降、または Node.js 20.19 以降。ADK TypeScript ツールは Node.js ネットワーキングモジュールを必要とするため、Node.js 環境でのみ動作します。
- ADK 用に設定されたモデル認証情報（`GOOGLE_API_KEY` に設定した Gemini API キー、または Gemini platform API（`aiplatform.googleapis.com`）を有効にした Google Cloud プロジェクトなど）。

## インストール

使用するランタイムに応じて、ADK と必要な HTML パーサーの依存関係をインストールします。

=== "Python"

    `load_web_page` 関数には `beautifulsoup4` と `lxml` が必要ですが、ベースの `google-adk` パッケージには含まれていません。`extensions` extra を指定して ADK をインストールしてください。

    ```bash
    pip install "google-adk[extensions]"
    ```

    `extensions` extra 全体をインストールしたくない場合は、`google-adk` とともにパーサーパッケージを直接インストールしてください。

    ```bash
    pip install google-adk beautifulsoup4 lxml
    ```

=== "TypeScript"

    コアの `@google/adk` パッケージには Load Web Page ツールが含まれており、追加の依存関係は不要です。

    ```bash
    npm install @google/adk
    ```

## エージェントでの使用

モデルが必要に応じて公開 URL を取得できるよう、エージェントの `tools` リストにツールを追加します。

=== "Python"

    トップレベルの `google.adk.tools` パッケージは `load_web_page` を再エクスポートしていません。関数を `tools` に直接渡すと、自動的に `FunctionTool` としてラップされます。

    ```python
    from google.adk.agents import Agent
    from google.adk.tools.load_web_page import load_web_page

    root_agent = Agent(
        model="gemini-flash-latest",
        name="web_reader_agent",
        instruction=(
            "You are a helpful assistant that reads public web pages. "
            "Use the load_web_page tool to fetch a URL and answer questions "
            "based on its text."
        ),
        tools=[load_web_page],
    )
    ```

=== "TypeScript"

    ```typescript
    import { LlmAgent, LOAD_WEB_PAGE } from "@google/adk";

    const rootAgent = new LlmAgent({
      model: "gemini-flash-latest",
      name: "web_reader_agent",
      instruction:
        "You are a helpful assistant that reads public web pages. " +
        "Use the load_web_page tool to fetch a URL and answer questions " +
        "based on its text.",
      tools: [LOAD_WEB_PAGE],
    });

    export { rootAgent };
    ```

### 直接呼び出しまたはカスタムタイムアウトの設定 {#call-directly-or-set-a-custom-timeout}

アプリケーションコードから fetch 関数を直接呼び出すか、ランタイムがサポートしている場合はリクエストタイムアウトをカスタマイズできます。

=== "Python"

    ```python
    from google.adk.tools.load_web_page import load_web_page

    page_text = load_web_page("https://example.com")
    print(page_text)
    ```

=== "TypeScript"

    `loadWebPage` に `LoadWebPageOptions` を渡して、カスタムのリクエストタイムアウトを設定します。

    ```typescript
    import { loadWebPage } from "@google/adk";

    async function fetchSummarySource() {
      const pageText = await loadWebPage("https://example.com", {
        timeoutMs: 10_000,
      });
      console.log(pageText);
    }

    fetchSummarySource();
    ```

    エージェントでカスタムタイムアウトを使用するには、`loadWebPage` を `FunctionTool` でラップします。パッケージマネージャーが推移的依存関係（transitive dependencies）をホイストしない場合は、プロジェクトに `zod` をインストールしてください。

    ```typescript
    import { FunctionTool, LlmAgent, loadWebPage } from "@google/adk";
    import { z } from "zod";

    const customLoadWebPage = new FunctionTool({
      name: "load_web_page",
      description:
        "Fetches the content at the given URL and returns the readable text extracted from the page.",
      parameters: z.object({
        url: z.string().describe("The URL to fetch and extract text from."),
      }),
      execute: ({ url }) => loadWebPage(url, { timeoutMs: 10_000 }),
    });

    const rootAgent = new LlmAgent({
      model: "gemini-flash-latest",
      name: "web_reader_agent",
      instruction: "Fetch public web pages and summarize them for the user.",
      tools: [customLoadWebPage],
    });

    export { rootAgent };
    ```

## 利用可能なツール

この統合を追加すると、エージェントに単一のツールが提供されます。

| ツール | パラメータ | 説明 |
| :--- | :--- | :--- |
| `load_web_page`{ style="white-space: nowrap" } | `url` (`string`) | 公開 HTTP または HTTPS URL を取得し、ページから抽出されたプレーンテキストを返します。 |

## 設定

リクエスト制限とタイムアウトオプションはランタイムによって異なります。

=== "Python"

    `load_web_page(url: str) -> str` 関数は、タイムアウト設定がモデルの関数呼び出しスキーマに含まれないよう `url` 引数のみを提供します。このツールは、30 秒の接続およびチャンク間ソケットタイムアウト、60 秒のボディ全体読み取り期限、および 10 MiB のストリーミングレスポンスサイズ制限を適用します。

=== "TypeScript"

    `loadWebPage` 関数は、任意の `LoadWebPageOptions` オブジェクトを受け取ります。

    | オプション | 型 | デフォルト | 説明 |
    | :--- | :--- | :--- | :--- |
    | `timeoutMs`{ style="white-space: nowrap" } | `number` | `30000` | ミリ秒単位のリクエストタイムアウトです。デフォルトは 30 秒です。 |

    事前設定された `LOAD_WEB_PAGE` ツールは、デフォルトの 30 秒タイムアウトを使用します。エージェントに別のタイムアウトを設定するには、[直接呼び出しまたはカスタムタイムアウトの設定](#call-directly-or-set-a-custom-timeout)に示されているように `loadWebPage` をカスタムの `FunctionTool` でラップしてください。

## リクエスト検証と抽出動作

モデルは信頼できない URL を渡す可能性があるため、Load Web Page ツールはサーバーサイドリクエストフォージェリ（SSRF）を緩和する URL 検証チェックを適用し、エージェントに返す前に出力を正規化します。

!!! note "多層防御（Defense in depth）"

    組み込みの URL および IP チェックはアプリケーションレベルの制御であり、完全なネットワークサンドボックスではありません。本番環境や制限された環境では、このツールをネットワークレベルのエグレス（egress）ポリシーと併用し、取得した Web ページのテキストはエージェントに対する信頼できない入力として扱ってください。ADK Python `v1.31.0` 以下および `v2.11.0` より前のリリースでは、これらの SSRF チェック、タイムアウト、レスポンスサイズ制限は適用されません。

- **公開 HTTP および HTTPS URL のみ許可**: グローバルにルーティング可能なパブリック IP アドレスに解決される `http` および `https` URL のみを受け付けます。接続前に、`file://` などの非 HTTP スキーム、ループバックおよびプライベートネットワーク、クラウドメタデータエンドポイント、`localhost` などの内部ホスト名を拒否します。
- **テキスト抽出**: HTML マークアップを取り除き、ナビゲーションリンク、短い見出し、ボイラープレートのラベルを除外するために 3 語以下の行を削除します。
- **統一された失敗レスポンス**: ブロックされたターゲット、サポートされていないスキーム、200 以外の HTTP ステータス、タイムアウト、サイズ超過のレスポンス、またはネットワークエラーが発生した場合、例外を発生させる代わりに `"Failed to fetch url: <url>"` を返します。

## 制限事項

Load Web Page ツールには、ランタイム全体で次の一般的な制約があります。

- **静的 HTML のみ対応**: JavaScript を実行せずに生の HTTP レスポンスを取得するため、クライアントサイドレンダリング（CSR）のページでは不完全なテキストや空のテキストが返される場合があります。
- **リダイレクトおよび認証の非対応**: `http://` から `https://` へのリダイレクトや短縮 URL などの HTTP `3xx` リダイレクトには追従せず、カスタムヘッダーや Cookie も送信しません。200 以外のレスポンスはすべて失敗文字列を返します。

### ランタイム固有の動作と制限事項

ランタイム固有の検証、抽出、およびネットワーキングの詳細を確認してください。

=== "Python"

    - **追加のブロック対象ホスト名**: 接続前に `metadata`、`metadata.goog`、`*.local`、`*.internal`、`*.metadata.goog` のホスト名を拒否します。
    - **分かち書きのない文字体系**: 中国語、日本語、タイ語などの分かち書きのない文字体系では文字を個別にカウントするため、これらの言語のページでもテキスト抽出時に内容が保持されます。
    - **パーサー依存関係の不足**: `beautifulsoup4` または `lxml` がインストールされていない場合、`ImportError` を送出します。
    - **アウトバウンドプロキシの動作**: 直接接続時は検証済みの IP アドレスに接続先を固定（pinning）します。`HTTP_PROXY` や `HTTPS_PROXY` などを通じてアウトバウンドプロキシを設定した場合、プロキシがリモートでホスト名を解決するため、接続 IP の固定は適用されません。プロキシ専用のホスト名については、プロキシポリシーでエグレスルールを適用してください。

=== "TypeScript"

    - **Node.js 専用**: Node.js でのみ動作し、ブラウザビルドでは動作しません。
    - **DNS リバインディングとレスポンスサイズ**: グローバルの `fetch` が接続時に独自の DNS ルックアップを実行するため、DNS リバインディング（DNS-rebinding）の余地が残り、レスポンスボディのバイト数上限も適用されません。
    - **空白区切りの単語カウント**: 空白文字で単語数をカウントするため、中国語、日本語、タイ語などの分かち書きのない文字体系の行がフィルタリングされて除外される場合があります。

## 関連リソース

- [ADK 向け Google Search ツール](/ja/integrations/google-search/)
- [ADK 向け Enterprise Web Search ツール](/ja/integrations/enterprise-web-search/)
- [ADK エージェントを MCP サーバーとして構成する][mcp-server]: Model Context Protocol（MCP）経由で `load_web_page` を公開する例が含まれています。
- [Python API リファレンス: `google.adk.tools.load_web_page`][python-api]
- [TypeScript API リファレンス: `LOAD_WEB_PAGE`][typescript-api]

[mcp-server]: /ja/tools-custom/mcp-tools/agent-as-server/
[python-api]: /ja/api-reference/python/google-adk.html#google-adk-tools-load-web-page-module
[typescript-api]: /ja/api-reference/typescript/variables/LOAD_WEB_PAGE.html
