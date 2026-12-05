---
catalog_title: LangChain ツール
catalog_description: サードパーティのツールとスキーマをラップして ADK エージェント内で再利用
catalog_icon: /integrations/assets/toolbox.svg
catalog_tags: ["connectors"]
---

# ADK 用 LangChain ツール

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python</span><span class="lst-typescript">TypeScript</span>
</div>

`LangchainTool` ラッパーは、[LangChain](https://docs.langchain.com/) のツールおよび LangChain 互換のツールオブジェクトを ADK エージェントから直接呼び出せるように適合させるアダプターです。既存のツール定義を書き直す代わりに、ツールインスタンスをラップしてエージェントの `tools` リストに登録するだけで利用できます。このアダプターはパラメータスキーマをモデル互換の関数宣言に変換し、ツールのメタデータを保持したまま実行時に引数を転送します。

## ユースケース

- **既存の LangChain ツールの再利用**: 実行ロジックやパラメータスキーマを書き直すことなく、組み込みおよびカスタムの LangChain ツールを ADK エージェントに組み込めます。
- **構造化パラメータの検証**: Pydantic モデル、Zod スキーマ、または JSON Schema 定義に基づく構造化ツールをラップし、型付きの引数宣言をモデルに渡せます。
- **ツール応答の直接返却**: ラップされたツールでパラメータ `return_direct=True` が設定されている場合、モデルによる追加の要約ステップを挟まずにツールの生の出力を呼び出し元へ直接返します。

## 前提条件

- ADK Python の場合は Python 3.11 以降、ADK TypeScript の場合は Node.js 20.19 以降
- `GOOGLE_API_KEY` に設定した Gemini API キーなど、モデルの認証情報が構成された ADK プロジェクト
- ラップする特定の LangChain ツールに必要な API キーまたは追加の依存関係

## インストール

以下の手順に従って、このインテグレーションをインストールしてください。

=== "Python"


    ```bash
    pip install google-adk langchain-core
    ```

=== "TypeScript"


    ```bash
    npm install @google/adk @google/adk-integrations @langchain/core zod
    ```

!!! tip "LangChain コミュニティツールパッケージ"
    LangChain コミュニティツールパッケージを使用する場合は、ADK エージェントの開発環境にもそれらのパッケージをインストールしてください。

## エージェントでの使用

LangChain ツールを `LangchainTool` でラップし、エージェントの `tools` リストに渡します。

=== "Python"

    ```python
    from google.adk.agents import Agent
    from google.adk.integrations.langchain import LangchainTool
    from langchain_core.tools import tool


    @tool
    def calculate_order_total(unit_price: float, quantity: int) -> float:
        """Calculate the total price for an order."""
        return unit_price * quantity


    adk_order_tool = LangchainTool(tool=calculate_order_total)

    root_agent = Agent(
        model="gemini-flash-latest",
        name="langchain_tool_agent",
        instruction="Help users calculate order totals using the available tool.",
        tools=[adk_order_tool],
    )
    ```

=== "TypeScript"

    ```typescript
    import { LlmAgent } from "@google/adk";
    import { LangchainTool } from "@google/adk-integrations";
    import { tool } from "@langchain/core/tools";
    import { z } from "zod";

    const calculateOrderTotal = tool(
        async ({ unitPrice, quantity }) => unitPrice * quantity,
        {
            name: "calculate_order_total",
            description: "Calculate the total price for an order.",
            schema: z.object({
                unitPrice: z.number().describe("Price per unit"),
                quantity: z.number().int().describe("Number of units"),
            }),
        },
    );

    const adkOrderTool = new LangchainTool(calculateOrderTotal);

    const rootAgent = new LlmAgent({
        model: "gemini-flash-latest",
        name: "langchain_tool_agent",
        instruction: "Help users calculate order totals using the available tool.",
        tools: [adkOrderTool],
    });

    export { rootAgent };
    ```

## 利用可能なツール

このインテグレーションは、固定のエンドポイントカタログを提供するのではなく、ユーザーが指定したサポート対象の LangChain ツールをラップします。ツールの要件と制約については、[制限事項](#limitations)を参照してください。ADK Python では、`StructuredTool` や `@tool` デコレータ付き関数を含む任意の `langchain_core.tools.BaseTool` インスタンス、または `run` もしくは `_run` メソッドを実装した任意のオブジェクトをラップできます。ADK TypeScript では、`@langchain/core/tools` で作成したツールを含め、`LangchainToolLike` 型を満たす任意のオブジェクトをラップできます。

このインテグレーションは、次のクラス、関数、および型をエクスポートします。

シンボル | 言語 | 説明
------ | -------- | -----------
`LangchainTool`{ style="white-space: nowrap" } | Python, TypeScript | LangChain ツールを ADK の `FunctionTool` としてラップし、スキーマの変換と呼び出しの転送を行います。
`LangchainToolConfig`{ style="white-space: nowrap" } | Python, TypeScript | ADK Python で Agent Config ファイルから、または ADK TypeScript でコンストラクタオプションから `LangchainTool` を作成するための構成スキーマです。
`isLangchainTool`{ style="white-space: nowrap" } | TypeScript | オブジェクトが `LangchainTool` のインスタンスかどうかをチェックする型ガードです。
`LangchainToolLike`{ style="white-space: nowrap" } | TypeScript | オプションの `name`、`description`、`argsSchema`、`schema`、`args` と、ランナーメソッド（`invoke`、`call`、`run`、`func`、`_run`、または `_call`）を持つ LangChain 互換ツールオブジェクトの構造型です。
`LangchainSchemaLike`{ style="white-space: nowrap" } | TypeScript | 受け入れられるパラメータスキーマ型です。Zod スキーマなどの ADK `SchemaLike`、`toJsonSchema()` / `jsonSchema()` / `modelJsonSchema()` を持つオブジェクト、またはプレーンな JSON Schema オブジェクトに対応します。

## 構成

`name` と `description` をオーバーライドすることで、ラップされたツールを LangChain ツールがエージェントにどのように提供するかを構成できます。デフォルトでは、ADK はラップされたツールからメタデータとパラメータスキーマを継承し、非同期呼び出し、`return_direct`、ランナー解決、コンテキスト転送などの実行動作を ADK ランタイムに合わせて調整します。

### コンストラクタと構成オプション

`LangchainTool` を作成する際に、ラップされたツールの名前と説明をオーバーライドします。

| オプション | 必須 | デフォルト | 説明 |
| --- | --- | --- | --- |
| `tool` | 必須 | なし | ラップする LangChain ツールインスタンス、または ADK Python Agent Config ファイルにおける完全修飾インポートパス。 |
| `name` | 任意 | `tool.name`{ style="white-space: nowrap" } | モデルに公開されるカスタムツール名。省略時はラップされた関数の名前（TypeScript では `"langchain_tool"`）にフォールバックします。 |
| `description`{ style="white-space: nowrap" } | 任意 | `tool.description`{ style="white-space: nowrap" } | モデルに公開されるカスタムツールの説明。省略時は Python ではラップされた関数の docstring にフォールバックし、存在しない場合は `""` になります。 |

ADK Python の Agent Config ファイルでは、`LangchainToolConfig` は省略された `name` および `description` フィールドのデフォルトを `""` としてラップされたツールのメタデータを上書きするため、YAML で両方のフィールドを明示的に指定してください。

### 構造化スキーマと実行動作

ツールの宣言および実行時に、`LangchainTool` は LangChain のスキーマと実行規約を ADK に適合させます。

=== "Python"

    - **構造化ツールと非同期関数**: 同期の `func` または非同期の `coroutine` と Pydantic の `args_schema` を持つ `StructuredTool` インスタンスをラップします。ADK は `args_schema` からモデルの関数宣言を構築し、LangChain 内部の `run_manager` パラメータは無視します。
    - **直接返却**: ラップされたツールで `return_direct=True` が設定されている場合、呼び出し成功後に ADK が `tool_context.actions.skip_summarization = True` を設定し、生の結果がそのまま返されます。引数不足エラーなどのようにツールが truthy な `"error"` キーを含むエラー辞書を返した場合、ADK は要約を有効のまま維持し、モデルがエラーを確認して再試行できるようにします。
    - **正規のインポートパス**: `LangchainTool` は `google.adk.integrations.langchain` からインポートしてください。以前の `google.adk.tools.langchain_tool` パスは非推奨です。

    ```python
    from google.adk.integrations.langchain import LangchainTool
    from langchain_core.tools.structured import StructuredTool
    from pydantic import BaseModel, Field


    class AddInput(BaseModel):
        x: int = Field(..., description="First integer")
        y: int = Field(..., description="Second integer")


    async def add_numbers(x: int, y: int) -> int:
        return x + y


    structured_tool = StructuredTool.from_function(
        coroutine=add_numbers,
        name="add_numbers",
        description="Adds two integers together.",
        args_schema=AddInput,
    )

    adk_add_tool = LangchainTool(
        tool=structured_tool,
        name="sum_two_integers",
        description="Compute the sum of two integers.",
    )
    ```

=== "TypeScript"

    - **コンストラクタ形式**: ツールインスタンスと任意のオーバーライドオブジェクトを渡す `new LangchainTool(tool, { name, description })`、または単一の `LangchainToolConfig` オブジェクトを渡す `new LangchainTool({ tool, name, description })` のいずれかで `LangchainTool` を構築します。
    - **ランナーの解決**: ADK はツールの実行メソッドを `invoke`、`call`、`run`、`func`、`_run`、`_call` の順に解決します。LangChain による入力検証が 1 回で済むように、利用可能な場合は `invoke` や `call` などの公開エントリポイントを優先してください。
    - **スキーマソース**: ADK は `tool.args`、`tool.argsSchema`、または `tool.schema` からパラメータ定義を抽出します。Zod スキーマ、`toJsonSchema()` / `jsonSchema()` / `modelJsonSchema()` を持つオブジェクト、およびプレーンな JSON Schema オブジェクトをサポートしています。
    - **コンテキスト転送**: ADK は `invoke`、`call`、`run`、`_run`、または `_call` を呼び出す際、第 2 引数として任意の ADK `Context` を渡します。`func` のみを持つ `DynamicTool` をラップする場合は、引数オブジェクトのみを渡します。

    ```typescript
    import type { Context } from "@google/adk";
    import { LangchainTool } from "@google/adk-integrations";
    import { z } from "zod";

    const sessionLookupTool = new LangchainTool({
        name: "lookup_session_note",
        description: "Look up a note scoped to the current session.",
        tool: {
            argsSchema: z.object({
                key: z.string().describe("Note key to look up"),
            }),
            _run: (args: Record<string, unknown>, toolContext?: Context) => {
                const sessionId = toolContext?.sessionId ?? "unknown";
                return `Fetched '${String(args.key)}' for session ${sessionId}`;
            },
        },
    });
    ```

### Agent Config からの読み込み

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python</span>
</div>

`LangchainTool.from_config` と `LangchainToolConfig` を使用して、[Agent Config](/ja/agents/config/) YAML ファイルから `LangchainTool` を読み込みます。`tool` には既存の LangChain ツールインスタンスの完全修飾 Python インポートパスを指定し、ADK によって空文字列で上書きされないように `name` と `description` を明示的に指定してください。

```yaml
tools:
  - name: google.adk.integrations.langchain.LangchainTool
    args:
      tool: my_package.my_tools.calculate_order_total
      name: calculate_order_total
      description: Calculate the total price for an order.
```

## 制限事項 {#limitations}

- **必須の実行メソッド**: LangChain ツールが ADK エージェントで適切に動作するには、特定の構文を含める必要があります。
    -   **ADK Python:** ラップされたオブジェクトは `run` または `_run` メソッドを定義する必要があり、`StructuredTool` は `func`、`coroutine`、またはサブクラスでの `_run` オーバーライドを定義する必要があります。そうでない場合、初期化時に `ValueError` が発生します。
    -   **ADK TypeScript:** ラップされたオブジェクトは `invoke`、`call`、`run`、`func`、`_run`、または `_call` を定義する必要があり、そうでない場合、初期化時に `TypeError` がスローされます。

- **LangChain ランタイム注入パラメータ**: `ToolRuntime` や `Command` によるステート更新など、LangGraph 固有のランタイム注入に依存する LangChain ツールには LangGraph 実行ランタイムが必要であり、`LangchainTool` はそれらのパラメータを自動的に設定しません。

## 追加リソース

- [ADK カスタムツール](/ja/tools-custom/)
- [LangChain StructuredTool サンプル (Python)](https://github.com/google/adk-python/tree/main/contributing/samples/integrations/langchain_structured_tool_agent)
- [LangChain YouTube 検索サンプル (Python)](https://github.com/google/adk-python/tree/main/contributing/samples/integrations/langchain_youtube_search_agent)
- [LangChain Tools ドキュメント (Python)](https://docs.langchain.com/oss/python/langchain/tools)
- [LangChain Tools ドキュメント (JavaScript/TypeScript)](https://docs.langchain.com/oss/javascript/langchain/tools)
- [npm の @google/adk-integrations](https://www.npmjs.com/package/@google/adk-integrations)
