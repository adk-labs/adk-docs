---
catalog_title: Discovery Engine Search
catalog_description: エンタープライズデータストアや検索エンジンにクエリを実行し、チャンクまたはドキュメントの結果を取得します
catalog_icon: /integrations/assets/agent-platform.svg
catalog_tags: ["search", "google"]
---

# ADK 用 Discovery Engine Search ツール

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v1.16.0</span><span class="lst-preview">プレビュー</span>
</div>

`DiscoveryEngineSearchTool` クラスは、Agent Development Kit（ADK）エージェントを
Google Cloud Discovery Engine Search API（v1beta）に接続し、エンタープライズ
データストアや検索エンジンにクエリを実行できるようにします。
[`VertexAiSearchTool`](/ja/integrations/agent-search/) によるサーバー側
グラウンディング（Grounding）とは異なり、`DiscoveryEngineSearchTool` は標準の
ADK `FunctionTool` として実行されます。そのため、同じエージェント内で他のツールと
組み合わせることができ、関数呼び出し（function calling）をサポートするあらゆる
モデルで動作し、非構造化チャンク検索と構造化ドキュメント検索の両方をサポートします。

!!! example "プレビュー"

    Discovery Engine Search ツールはプレビューリリースです。制限事項がある場合が
    あり、本番環境での使用は推奨されません。

## ユースケース

- **マルチツールのエンタープライズ検索**: 3.0 より前の Gemini モデルにおける
  エージェントあたりの単一ツールグラウンディング制限を発生させることなく、
  1 つのエージェント内でエンタープライズ検索を関数ツール、Model Context
  Protocol（MCP）ツール、その他のマルチツール互換ツールと組み合わせます。
- **構造化および非構造化データストア**: 自動モード検出または明示的な
  `SearchResultMode` の指定により、非構造化ドキュメントコレクションのチャンク抜粋と
  構造化データストアのドキュメントフィールドの両方を検索します。
- **1 つのエージェントで複数のデータストアを利用**: カスタムの `name` と
  `description` を設定した複数の `DiscoveryEngineSearchTool` インスタンスを登録し、
  どのナレッジベースを検索するかをモデルに選択させます。

## 前提条件

- Python 3.11 以降および ADK Python のインストール（基本利用は `v1.16.0` 以降、
  ドキュメントに記載されたすべてのオプションを利用するには `v2.14.0` 以降が必要:
  `v1.28.0` の `SearchResultMode` と `location`、`v2.13.0` の `name` と
  `description`、辞書形式の `data_store_specs`、ADK 2.x の `google-adk[gcp]`
  extra を含む）。
- Discovery Engine API が有効になっており、既存のデータストアまたは検索エンジンが
  存在する Google Cloud プロジェクト。データストアを作成してリソース ID を確認する
  方法については、[カスタム検索を始める](https://cloud.google.com/generative-ai-app-builder/docs/try-enterprise-search)を
  参照してください。
- Discovery Engine Search API を呼び出す権限を持つ
  [アプリケーションのデフォルト認証情報（ADC）](https://cloud.google.com/docs/authentication/application-default-credentials)が
  環境に設定されていること（例: ローカルで `gcloud auth application-default login` を
  実行する、または Google Cloud でサービスアカウントをアタッチする）。
- Gemini API キーや Google Cloud 認証情報など、エージェント用のモデル認証情報が
  設定されていること。

## インストール

`DiscoveryEngineSearchTool` に必要な `google-cloud-discoveryengine` クライアント
ライブラリを含む `gcp` extra を指定して ADK をインストールします。

```bash
pip install "google-adk[gcp]"
```

## エージェントでの使用

`data_store_id` または `search_engine_id` のいずれかを指定して
`DiscoveryEngineSearchTool` をインスタンス化し、エージェントの `tools` リストに
渡します。

```python
from google.adk.agents import Agent
from google.adk.tools import DiscoveryEngineSearchTool

DATA_STORE_ID = (
    "projects/YOUR_PROJECT_ID/locations/global/"
    "collections/default_collection/dataStores/YOUR_DATA_STORE_ID"
)

search_tool = DiscoveryEngineSearchTool(
    data_store_id=DATA_STORE_ID,
    max_results=5,
)

root_agent = Agent(
    model="gemini-flash-latest",
    name="discovery_engine_search_agent",
    instruction=(
        "Answer user questions using the discovery_engine_search tool to "
        "retrieve information from the internal knowledge base. Cite the "
        "title and URL of the returned results when available."
    ),
    tools=[search_tool],
)
```

### 検索結果モードの選択

`search_result_mode` と `SearchResultMode` を使用して、Discovery Engine が結果を
返す方法を制御します。

- **自動検出（`search_result_mode=None`、デフォルト）**: 初回の検索呼び出し時に
  ツールは `SearchResultMode.CHUNKS` を試行します。データストアまたはエンジンに
  構造化データが含まれているため API がチャンクモードを拒否した場合、ツールは自動的に
  `SearchResultMode.DOCUMENTS` で再試行し、検出されたモードをそのツールインスタンスの
  以降のクエリ用にキャッシュします。
- **`SearchResultMode.CHUNKS`**: チャンクテキストを含む `content` と `title`、
  `url` を持つドキュメントチャンクを返します。チャンキングが有効な非構造化データ
  ストアで動作します。
- **`SearchResultMode.DOCUMENTS`**: `title`、`url`、`content` を持つドキュメント結果を
  返します。構造化データストアでは、残りの `struct_data` フィールドを JSON シリアライズ
  した文字列が `content` に格納されます。非構造化データストアでは、抽出されたスニペット
  （API がスニペットを返さない場合は抽出回答）が `content` に格納されます。構造化
  データストアでは必須です。

`search_result_mode` を明示的に設定すると、構造化データストアでの初回のプローブ
往復（round-trip）を回避できます。

```python
from google.adk.agents import Agent
from google.adk.tools import DiscoveryEngineSearchTool, SearchResultMode

DATA_STORE_ID = (
    "projects/YOUR_PROJECT_ID/locations/global/"
    "collections/default_collection/dataStores/YOUR_STRUCTURED_DATA_STORE_ID"
)

structured_search_tool = DiscoveryEngineSearchTool(
    data_store_id=DATA_STORE_ID,
    search_result_mode=SearchResultMode.DOCUMENTS,
    filter='category: ANY("engineering")',
    max_results=10,
)

root_agent = Agent(
    model="gemini-flash-latest",
    name="structured_search_agent",
    instruction=(
        "Search the engineering catalog with discovery_engine_search and "
        "answer user questions using the returned documents."
    ),
    tools=[structured_search_tool],
)
```

### データストア仕様とカスタムツール名でエンジンを検索

Discovery Engine 検索エンジン（`search_engine_id`）を検索する場合、
`data_store_specs` を使用してクエリの対象を特定のデータストアとストアごとの
フィルタに絞り込むことができます。また、カスタムの `name` と `description` を
設定することで、1 つのエージェントで複数の `DiscoveryEngineSearchTool`
インスタンスを並べて使用できます。

```python
from google.adk.agents import Agent
from google.adk.tools import DiscoveryEngineSearchTool
from google.genai import types

SEARCH_ENGINE_ID = (
    "projects/YOUR_PROJECT_ID/locations/eu/"
    "collections/default_collection/engines/YOUR_ENGINE_ID"
)
POLICY_DATA_STORE_ID = (
    "projects/YOUR_PROJECT_ID/locations/eu/"
    "collections/default_collection/dataStores/YOUR_POLICY_DATA_STORE_ID"
)

policy_search = DiscoveryEngineSearchTool(
    search_engine_id=SEARCH_ENGINE_ID,
    data_store_specs=[
        types.VertexAISearchDataStoreSpec(
            data_store=POLICY_DATA_STORE_ID,
            filter='status: ANY("active")',
        )
    ],
    name="search_company_policies",
    description="Search active company policy documents in the EU data store.",
)

root_agent = Agent(
    model="gemini-flash-latest",
    name="policy_assistant",
    instruction=(
        "Use search_company_policies to answer questions about active company "
        "policies."
    ),
    tools=[policy_search],
)
```

`SEARCH_ENGINE_ID` に `/locations/eu/` が含まれているため、ツールは自動的に
EU の Discovery Engine API エンドポイント（`eu-discoveryengine.googleapis.com`）へ
リクエストをルーティングします。

## 選択ガイダンス

検索を実行する方法に応じて、`DiscoveryEngineSearchTool` と
[`VertexAiSearchTool`](/ja/integrations/agent-search/) のどちらを使用するか
選択してください。

- **`DiscoveryEngineSearchTool` を使用する場合:** 同じエージェント内で検索を他の
  ツールと組み合わせる必要がある場合、Gemini 以外のモデルを使用する場合、
  `SearchResultMode.CHUNKS` または `SearchResultMode.DOCUMENTS` を明示的に選択する
  場合、または複数のデータストアにわたってツール名や説明をカスタマイズする場合。
- **`VertexAiSearchTool` を使用する場合:** 組み込みの `grounding_metadata` 引用と
  帰属情報を含む Gemini サーバー側グラウンディングが必要な場合。エージェントに
  複数のツールやエージェント転送が含まれる場合、`VertexAiSearchTool` で
  `bypass_multi_tools_limit=True` を設定すると自動的に `DiscoveryEngineSearchTool`
  に置き換えられます。この場合 `google-adk[gcp]` が必要で、`grounding_metadata` なしで
  実行されます。

## 利用可能なツール

| ツール名 | クラス | 説明 |
| :--- | :--- | :--- |
| `discovery_engine_search`（`name` で上書き可能） | `DiscoveryEngineSearchTool` | 設定された Discovery Engine データストアまたは検索エンジンに対して `query: str` 検索を実行し、`{"status": "success", "results": [{"title": "...", "url": "...", "content": "..."}, ...]}` または `{"status": "error", "error_message": "..."}` を返します。 |

このモジュールは、`google.adk.tools` と
`google.adk.tools.discovery_engine_search_tool` の両方から利用できる
`SearchResultMode`（`CHUNKS`、`DOCUMENTS`）もエクスポートします。

## 設定

`DiscoveryEngineSearchTool` のコンストラクタは次のパラメータを受け取ります。

| パラメータ | 型 | デフォルト | 説明 |
| :--- | :--- | :--- | :--- |
| `data_store_id` | `str \| None` | `None` | 完全な Discovery Engine データストアのリソース ID（`projects/{project}/locations/{location}/collections/{collection}/dataStores/{dataStore}`）。`data_store_id` と `search_engine_id` のどちらか一方のみを指定します。 |
| `data_store_specs` | `list[types.VertexAISearchDataStoreSpec] \| None` | `None` | エンジン内で検索する特定のデータストアと任意のストア別フィルタ。`search_engine_id` が必須です。Discovery Engine の `DataStoreSpec` 形式に一致する辞書を渡すこともできます。 |
| `search_engine_id` | `str \| None` | `None` | 完全な Discovery Engine 検索エンジンのリソース ID（`projects/{project}/locations/{location}/collections/{collection}/engines/{engine}`）。`search_engine_id` と `data_store_id` のどちらか一方のみを指定します。 |
| `filter` | `str \| None` | `None` | 検索リクエストに適用するフィルタ式。[構造化データの検索フィルタリング](https://cloud.google.com/generative-ai-app-builder/docs/filter-search-metadata)を参照してください。 |
| `max_results` | `int \| None` | `None` | 1 回の検索呼び出しで返す最大結果数（`page_size` にマップされます）。 |
| `search_result_mode` | `SearchResultMode \| None` | `None` | キーワード専用。結果形式（`SearchResultMode.CHUNKS` または `SearchResultMode.DOCUMENTS`）。`None` の場合、最初に `CHUNKS` を試し、構造化データストアでは `DOCUMENTS` にフォールバックして自動検出します。 |
| `location` | `str \| None` | `None` | キーワード専用。`"global"`、`"us"`、`"eu"` などの任意の API エンドポイントロケーションの上書き。省略すると `data_store_id` または `search_engine_id` からロケーションを推測し、デフォルトは `"global"` になります。リソース ID 内のロケーションと競合すると `ValueError` が発生します。 |
| `name` | `str \| None` | `None` | キーワード専用。モデルに公開されるカスタムツール名。デフォルトは `"discovery_engine_search"` です。 |
| `description` | `str \| None` | `None` | キーワード専用。モデルに公開されるカスタムツール説明。デフォルトは `discovery_engine_search` の docstring です。 |

## 制限事項

- **モデル `grounding_metadata` はなし**: このツールは Gemini のサーバー側
  グラウンディングではなくクライアント側 `FunctionTool` として実行されるため、
  `event.grounding_metadata` に設定されるのではなく、ツール出力の辞書内に検索結果が
  返されます。
- **デフォルトのサービング設定と認証情報**: このツールは常に `default_config`
  サービング設定にクエリを実行し、ユーザーごとの OAuth トークンではなく
  アプリケーションのデフォルト認証情報（ツールのインスタンス化時に即座に解決される
  ため、認証情報が不足していると起動時に失敗します）で認証します。

## その他のリソース

- [ADK 用 Agent Search ツール](/ja/integrations/agent-search/)
- [エージェント向けの検索によるグラウンディング](/ja/grounding/grounding_with_search/)
- [ADK ツールの制限事項](/ja/tools/limitations/#one-tool-one-agent)
- [Discovery Engine ドキュメント](https://cloud.google.com/generative-ai-app-builder/docs/introduction)
- [検索フィルタメタデータの構文](https://cloud.google.com/generative-ai-app-builder/docs/filter-search-metadata)
- [Discovery Engine のロケーション](https://cloud.google.com/generative-ai-app-builder/docs/locations)
