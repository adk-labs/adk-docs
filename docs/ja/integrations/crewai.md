---
catalog_title: CrewAI
catalog_description: CrewAI フレームワークのツールをラップして ADK エージェント内で再利用します
catalog_icon: /integrations/assets/toolbox.svg
catalog_tags: ["connectors"]
---

# ADK 用 CrewAI ツール

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v2.14.0</span><span class="lst-typescript">TypeScript v2.4.0</span>
</div>

`CrewaiTool` ラッパーは、[CrewAI](https://docs.crewai.com/) ツールおよび CrewAI 互換のツールオブジェクトを適合させ、Agent Development Kit（ADK）エージェントがそれらを直接呼び出せるようにします。既存のツール定義を書き換える代わりに、ツールインスタンスをラップしてエージェントの `tools` リストに登録できます。このラッパーは、パラメータスキーマをモデル互換の関数宣言に変換し、ツール名を正規化し、実行時に引数と ADK コンテキストを転送します。

## ユースケース

- **既存のツール実装の再利用**: パラメータスキーマを書き換えることなく、CrewAI ツールおよび CrewAI 互換ツールオブジェクトを ADK エージェントに組み込みます。
- **柔軟な動的引数の処理**: フレームワーク内部のパラメータを分離したまま、動的なキーワード引数を受け取るツールを実行します。
- **フレームワーク間の相互運用性**: 重複するラッパーを維持管理することなく、CrewAI ワークフローと ADK エージェント間でツール定義を共有します。

## 前提条件

- `GOOGLE_API_KEY` に設定された Gemini API キーなど、モデル認証情報が構成された ADK プロジェクト
- ADK Python の場合は Python 3.11 以降、ADK TypeScript の場合は Node.js 24.13.0 以降
- ラップする特定の CrewAI ツールで必要な API キーまたは認証情報

## インストール

以下のように、ADK パッケージとサポートライブラリを使用してこのインテグレーションをインストールします。

=== "Python"

    ```bash
    pip install "google-adk[extensions]"
    ```

    ??? note "CrewAI のビルド済みツールの使用"

        `extensions` オプションは、Python 3.11 環境では `crewai[tools]` を自動的にインストールします。CrewAI がサポートする新しい Python バージョンでは `google-adk` と `crewai` をインストールし、ビルド済みツールを使用する場合は `crewai-tools` もあわせてインストールしてください。

        ```bash
        pip install google-adk crewai crewai-tools
        ```

=== "TypeScript"

    ```bash
    npm install @google/adk @google/adk-integrations zod
    ```

## エージェントでの使用

CrewAI ツールを `CrewaiTool` でラップし、エージェントの `tools` リストに渡します。

=== "Python"

    ```python
    from crewai.tools import BaseTool
    from google.adk.agents import Agent
    from google.adk.integrations.crewai import CrewaiTool
    from pydantic import BaseModel, Field


    class SearchInput(BaseModel):
        query: str = Field(..., description="The search query string")
        limit: int | None = Field(None, description="Maximum number of results")


    class CustomSearchTool(BaseTool):
        name: str = "Custom Search"
        description: str = "Search for information with an optional result limit."
        args_schema: type[BaseModel] = SearchInput

        def _run(self, query: str, **kwargs) -> str:
            limit = kwargs.get("limit", 5)
            return f"Searching for '{query}' with limit {limit}"


    crewai_search_tool = CustomSearchTool()

    adk_search_tool = CrewaiTool(
        crewai_search_tool,
        name="search_with_filters",
        description="Search for information with an optional result limit.",
    )

    root_agent = Agent(
        model="gemini-flash-latest",
        name="crewai_search_agent",
        instruction="Help users search for information using the search_with_filters tool.",
        tools=[adk_search_tool],
    )
    ```

=== "TypeScript"

    ```typescript
    import { LlmAgent } from "@google/adk";
    import { CrewaiTool } from "@google/adk-integrations";
    import { z } from "zod";

    const searchTool = new CrewaiTool({
        name: "search_with_filters",
        description: "Search for information with an optional result limit.",
        tool: {
            name: "Custom Search",
            description: "Search for information with an optional result limit.",
            argsSchema: z.object({
                query: z.string().describe("The search query string"),
                limit: z
                    .number()
                    .int()
                    .optional()
                    .describe("Maximum number of results"),
            }),
            run: ({ query, limit }: Record<string, unknown>) => {
                const maxResults = typeof limit === "number" ? limit : 5;
                return `Searching for '${String(query)}' with limit ${maxResults}`;
            },
        },
    });

    const rootAgent = new LlmAgent({
        model: "gemini-flash-latest",
        name: "crewai_search_agent",
        instruction:
            "Help users search for information using the search_with_filters tool.",
        tools: [searchTool],
    });

    export { rootAgent };
    ```

## 利用可能なツール

このインテグレーションは、固定のエンドポイントカタログを提供する代わりに、ユーザーが提供する CrewAI ツールをラップします。Python では、`crewai-tools` の互換性のあるビルド済みツールを含め、`crewai.tools.BaseTool` のサブクラスをラップできます。TypeScript では、`CrewaiToolLike` インターフェースを満たすオブジェクトをラップできます。

このインテグレーションは、以下のクラス、関数、インターフェースをエクスポートします。

シンボル | 言語 | 説明
------ | -------- | -----------
`CrewaiTool` | Python, TypeScript | CrewAI ツールを ADK の `FunctionTool` としてラップし、スキーマを変換して呼び出しを転送します。
`CrewaiToolConfig` | Python, TypeScript | ADK Python の Agent Config ファイルまたは ADK TypeScript のコンストラクタオプションから `CrewaiTool` を作成するための設定スキーマです。
`isCrewaiTool` | TypeScript | オブジェクトが `CrewaiTool` のインスタンスであるかどうかを確認する型ガードです。
`CrewaiToolLike` | TypeScript | `name`、`description`、`argsSchema`、`run` を持つ CrewAI 互換ツールオブジェクト用の構造的インターフェースです。
`CrewaiSchemaLike` | TypeScript | 受け入れ可能なパラメータスキーマ型です。Zod スキーマ、`jsonSchema()` または `modelJsonSchema()` を提供するオブジェクト、プレーンな JSON Schema オブジェクトに対応します。

## 設定

このセクションでは、パラメータスキーマやコンテキストの設定方法を含め、CrewAI インテグレーションの設定オプションについて説明します。

### コンストラクタと設定オプション

`CrewaiTool` を作成する際、ラップされたツールの名前と説明を上書き（オーバーライド）できます。

オプション | 必須 | デフォルト | 説明
------ | -------- | ------- | -----------
`tool` | 必須 | None | ラップする CrewAI ツールインスタンスです。ADK Python の Agent Config ファイルでは、ツールインスタンスへの完全修飾インポートパスを指定してください。
`name` | Python コンストラクタ: 必須（`""` 可）; Config および TypeScript: 任意 | 正規化された `tool.name` | モデルに公開されるカスタムツール名です。空または省略された場合、ADK は `tool.name` を小文字に変換し、スペースをアンダースコアに置換します（例: `"Custom Search"` → `"custom_search"`）。ADK TypeScript では、`tool.name` も存在しない場合に `tool.run.name` または `"crewai_tool"` にフォールバックします。
`description` | 任意 | `tool.description` または `""` | モデルに公開されるカスタムツール説明です。空または省略された場合、ADK は元のツールの `description` を使用します。

### パラメータスキーマ、引数、およびコンテキスト

ツールの宣言および実行中、`CrewaiTool` はパラメータスキーマをモデルの関数宣言に変換し、引数を転送して、要求に応じて ADK の実行コンテキストを渡します。

=== "Python"

    - **スキーマ変換**: `tool.args_schema` の Pydantic モデルからモデルの関数宣言を構築します。
    - **キーワード引数（`**kwargs`）**: ラップされた呼び出し可能オブジェクト（callable）が `**kwargs` を受け取る場合、ADK は `self` などのフレームワーク内部キーを取り除いた上で、すべてのモデル引数を転送します。`**kwargs` なしで明示的なパラメータのみを宣言している場合、ADK は想定外の引数をフィルタリングして除外します。
    - **コンテキストの注入**: ラップされたツールの `run` メソッドに `tool_context` パラメータ、または `Context` で型アノテーションされた任意のパラメータを宣言すると、ADK の `Context` を受け取ることができます。

    ```python
    from crewai.tools import BaseTool
    from google.adk.agents.context import Context
    from google.adk.integrations.crewai import CrewaiTool
    from pydantic import BaseModel, Field


    class SessionSearchInput(BaseModel):
        query: str = Field(..., description="The search query string")


    class SessionSearchTool(BaseTool):
        name: str = "Session Search"
        description: str = "Search using the active session ID."
        args_schema: type[BaseModel] = SessionSearchInput

        def run(self, query: str, tool_context: Context | None = None, **kwargs) -> str:
            session_id = tool_context.session.id if tool_context else "unknown"
            return f"Searching for '{query}' in session {session_id}"

        def _run(self, query: str, **kwargs) -> str:
            return f"Searching for '{query}'"


    context_aware_tool = CrewaiTool(
        SessionSearchTool(),
        name="session_search",
    )
    ```

=== "TypeScript"

    - **スキーマ変換**: Zod スキーマ、`jsonSchema()` または `modelJsonSchema()` を公開するオブジェクト、プレーンな JSON Schema オブジェクト（`CrewaiSchemaLike`）を正規化します。
    - **コンストラクタ形式**: 単一の `CrewaiToolConfig` オブジェクト（`new CrewaiTool({ tool, name, description })`）で構築するか、ツールインスタンスに続けてオプションオブジェクトを渡す形式（`new CrewaiTool(tool, { name, description })`）で `CrewaiTool` を構築できます。
    - **コンテキストの注入**: ラップされたツールの `run` メソッドで、任意の第 2 引数として `Context` を受け取ることができます。

    ```typescript
    import type { Context } from "@google/adk";
    import { CrewaiTool } from "@google/adk-integrations";
    import { z } from "zod";

    const contextAwareTool = new CrewaiTool({
        tool: {
            name: "Session Search",
            description: "Search using the active session ID.",
            argsSchema: z.object({
                query: z.string().describe("The search query string"),
            }),
            run: (args: Record<string, unknown>, toolContext?: Context) => {
                const query = String(args.query ?? "");
                const sessionId = toolContext?.sessionId ?? "unknown";
                return `Searching for '${query}' in session ${sessionId}`;
            },
        },
    });
    ```

## Agent Config からの読み込み

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python</span>
</div>

ADK Python では、`CrewaiTool.from_config` および `CrewaiToolConfig` を使用して、[Agent Config](/ja/agents/config/) YAML ファイルから `CrewaiTool` をインスタンス化できます。`tool` には、既存の CrewAI ツールインスタンスへの完全修飾 Python パスを指定してください。

```yaml
tools:
  - name: google.adk.integrations.crewai.CrewaiTool
    args:
      tool: my_package.my_tools.crewai_search_tool
      name: search_with_filters
      description: Search for information with an optional result limit.
```

## 追加リソース

- [ADK カスタムツール](/ja/tools-custom/)
- [CrewAI ツール kwargs サンプル（Python）](https://github.com/google/adk-python/tree/main/contributing/samples/integrations/crewai_tool_kwargs)
- [CrewAI ツール ドキュメント](https://docs.crewai.com/en/concepts/tools)
- [GitHub の CrewAI](https://github.com/crewAIInc/crewAI)
- [PyPI の google-adk](https://pypi.org/project/google-adk/)
- [npm の @google/adk-integrations](https://www.npmjs.com/package/@google/adk-integrations)
