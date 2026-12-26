---
catalog_title: Discovery Engine Grounding
catalog_description: 事実に基づく根拠に対してモデルの回答を検証し、引用を付与します
catalog_icon: /integrations/assets/agent-platform.svg
catalog_tags: ["google", "search"]
---

# ADK 向け Discovery Engine グラウンディングプラグイン

<div class="language-support-tag">
  <span class="lst-supported">ADK でサポート</span><span class="lst-python">Python v2.16.0</span><span class="lst-preview">実験的機能</span>
</div>

Agent Development Kit（ADK）向け Discovery Engine グラウンディング（Grounding）インテグレーションは、Google Cloud の [Discovery Engine CheckGrounding API](https://docs.cloud.google.com/generative-ai-app-builder/docs/check-grounding) を使用して、最終的なモデル応答をユーザーが指定した参照事実に対して検証し、各応答に構造化された引用を付与します。生成中にインデックス付きデータストアからドキュメントを検索する [Agent Search](/ja/integrations/agent-search/) とは異なり、このインテグレーションは完了した応答を呼び出し元が提供する根拠に対して検証します。このインテグレーションには次の 2 つのコンポーネントが含まれています。

- **`GroundingPlugin`**: ADK Python v2.16.0 で導入された `BasePlugin` のサブクラスです。グローバル、セッション、ターンの各スコープにわたって事実を管理し、`after_model_callback` で最終テキスト応答を検証して、`llm_response.grounding_metadata` に引用を付与します。
- **`CheckGroundingClient`**: ADK Python v2.15.0 で導入された非同期クライアントです。Discovery Engine CheckGrounding API を呼び出し、応答を ADK の `GroundingMetadata` にマッピングします。

!!! example "実験的機能（Experimental）"
    Discovery Engine グラウンディング機能は実験的リリースです。制限事項がある場合があり、本番環境での使用は推奨されません。

## ユースケース

- **RAG ワークフローでの事実検証**: 検索されたドキュメントから生成されたモデル応答を元の文章と照合し、裏付けのない主張や部分的にしか裏付けられていない主張を検出します。
- **構造化された引用の帰属表示**: 出典タイトル、URI、カスタムメタデータを含む ADK の `GroundingMetadata` チャンクと主張ごとのサポート情報を付与し、アプリケーションで検証可能な引用を表示できるようにします。
- **推論時のポリシー適用**: `on_result` フックで `support_score` と主張の件数を検査し、メトリクスの記録、裏付けの弱い回答のフラグ付け、裏付けのない応答の差し替えをユーザーへの返却前に行います。

## 前提条件

- Python 3.11 以降。
- `GroundingPlugin` を使用する場合は ADK Python v2.16.0 以降、`CheckGroundingClient` のみを使用する場合は v2.15.0 以降。
- Discovery Engine API（`discoveryengine.googleapis.com`）が有効になっている [Google Cloud プロジェクト](https://docs.cloud.google.com/resource-manager/docs/creating-managing-projects)。
- 対象プロジェクトに対する `discoveryengine.groundingConfigs.check` IAM 権限。この権限は、事前定義ロール [Discovery Engine Viewer](https://docs.cloud.google.com/iam/docs/roles-permissions/discoveryengine)（`roles/discoveryengine.viewer`）に含まれています。
- [アプリケーションのデフォルト認証情報（ADC）](https://docs.cloud.google.com/docs/authentication/provide-credentials-adc)（`gcloud auth application-default login`）で設定された認証情報、または事前構成済みの `GroundedGenerationServiceAsyncClient`。
- `CheckGroundingClient` に `project_id` を渡さない場合、Google Cloud プロジェクト ID を設定した環境変数 `GOOGLE_CLOUD_PROJECT`。

## インストール

必要な `google-cloud-discoveryengine` クライアントライブラリを含む `gcp` extra を指定して ADK をインストールします。

```bash
pip install 'google-adk[gcp]'
```

## エージェントでの使用

`GroundingPlugin` を作成し、ツールが根拠を取得する際に事実を登録して、プラグインを `App` にアタッチします。

```python
from google.adk.agents import Agent
from google.adk.apps import App
from google.adk.integrations.discovery_engine import Fact
from google.adk.integrations.discovery_engine import GroundingPlugin
from google.adk.tools.tool_context import ToolContext

grounding_plugin = GroundingPlugin()


def lookup_policy(topic: str, tool_context: ToolContext) -> str:
    """Look up a company policy and register it as grounding evidence."""
    text = (
        "Standard shipping takes 3 to 5 business days. "
        "Express shipping delivers within 1 to 2 business days."
    )
    grounding_plugin.register_fact(
        Fact(
            text=text,
            title="Shipping Policy",
            link="https://example.com/policies/shipping",
            attributes={"topic": topic},
        ),
        context=tool_context,
    )
    return text


root_agent = Agent(
    model="gemini-flash-latest",
    name="grounded_policy_agent",
    instruction=(
        "Answer shipping policy questions using the lookup_policy tool. "
        "Base your answer strictly on the returned policy text."
    ),
    tools=[lookup_policy],
)

app = App(
    name="grounded_policy_app",
    root_agent=root_agent,
    plugins=[grounding_plugin],
)
```

すべての最終テキスト応答に対して、`GroundingPlugin` はスコープ内のすべての事実に対して応答を検証し、`llm_response.grounding_metadata` に引用を付与します。このプラグインは、ストリーミング中の部分チャンク、ツール呼び出し応答、空の応答、思考（thought）パートのみの応答をスキップし、検証対象テキストからモデルの思考パートを除外します。`GroundingPlugin` クラスは、モデルがすでに付与したグラウンディングメタデータを保持し、その後に検証の引用を追加します。

デフォルトでは、`GroundingPlugin` は `GOOGLE_CLOUD_PROJECT` とアプリケーションのデフォルト認証情報を使用して `CheckGroundingClient` を構築します。プロジェクト、ロケーション、グラウンディング構成、または引用しきい値をカスタマイズするには、設定済みの `CheckGroundingClient` を `client=` に渡してください。

### 事実スコープの管理

事実の有効期間に応じて、3 つのスコープで事実を提供できます。

| ソース | 検証対象 | 保存先 |
| :--- | :--- | :--- |
| `GroundingPlugin(...)` の `facts=` | すべてのセッションとユーザーのすべての応答（共有ナレッジのみ） | プラグインのメモリ |
| `FactScope.SESSION`（`register_fact` のデフォルト） | 1 つのセッション内の応答 | セッション状態（事実ごとに 1 エントリ） |
| `FactScope.TURN` | 1 回の呼び出し（invocation）内の応答 | 一時（`temp:`）セッション状態（事実ごとに 1 エントリ） |

各検証では、ターン事実、セッション事実、コンストラクタ事実の順に優先順位を付け、同一のチャンクを重複排除して `limits.max_facts` で停止します。`GroundingPlugin` クラスは、`limits.max_fact_chars` より長い `Fact` を自動的にチャンクに分割し、単一の `Fact` が `limits.max_facts` チャンクを超える場合は `ValueError` を送出します。スコープが `limits.max_facts` チャンクを超えると、プラグインはそのスコープ内で最も古い事実を削除します。`id` を省略した場合、プラグインは `text`、`title`、`link`、`attributes` に基づいて同一の事実を重複排除します。

リアルタイムの在庫情報など、時間に敏感なデータには `FactScope.TURN` を使用してください。

```python
from google.adk.integrations.discovery_engine import Fact
from google.adk.integrations.discovery_engine import FactScope
from google.adk.tools.tool_context import ToolContext


def check_inventory(sku: str, tool_context: ToolContext) -> str:
    """Check current stock and ground only the current turn against it."""
    text = f"SKU {sku} has 2 units in stock."
        # Reuses grounding_plugin from the example above.
    grounding_plugin.register_fact(
        Fact(text=text, title="Inventory"),
        scope=FactScope.TURN,
        context=tool_context,
    )
    return text
```

セッションとターンの両スコープから事実を削除するには `delete_fact(fact_id, context=...)` を、スコープ全体をクリアするには `clear_facts(scope, context=...)` を使用してください。`GroundingPlugin` のコンストラクタに渡した事実は削除できません。

### `on_result` によるポリシー適用

スキップや失敗を含むすべての `GroundingResult` を検査し、必要に応じてモデル応答を差し替えるには、`on_result` フックを渡します。引用が付与された応答をそのまま保持するには `None` を返し、差し替える場合は新しい `LlmResponse` を返します。

```python
from google.adk.agents.callback_context import CallbackContext
from google.adk.integrations.discovery_engine import (
    CheckGroundingClient,
    GroundingPlugin,
    GroundingResult,
)
from google.adk.models.llm_response import LlmResponse
from google.genai import types


def enforce_grounding(
    *,
    callback_context: CallbackContext,
    llm_response: LlmResponse,
    grounding_result: GroundingResult,
) -> LlmResponse | None:
    # Fails open on skipped or failed checks; also check grounding_result.status
    # (for example, GroundingStatus.API_ERROR or REJECTED_TOO_LONG) to fail closed.
    score = grounding_result.support_score
    if grounding_result.num_claims and score is not None and score < 0.5:
        return LlmResponse(
            content=types.Content(
                role="model",
                parts=[types.Part(text="I could not verify that answer.")],
            )
        )
    return None


grounding_plugin = GroundingPlugin(
    client=CheckGroundingClient(
        project_id="my-gcp-project",
        location="global",
        citation_threshold=0.6,
    ),
    on_result=enforce_grounding,
)
```

差し替え用の `LlmResponse` を返すと、後続のプラグインおよびエージェントの `after_model_callback` フックはスキップされます。

### 単体検証とカスタムバックエンド

評価パイプラインなど、エージェントの外部から `CheckGroundingClient.check_grounding_async` を直接呼び出すこともできます。シャットダウン時には、自動作成された gRPC トランスポートを解放するために、同じイベントループ上で `await client.close()` を呼び出してください。

```python
import asyncio
from google.adk.integrations.discovery_engine import (
    CheckGroundingClient,
    FactChunk,
    GroundingStatus,
)


async def main() -> None:
    client = CheckGroundingClient(
        project_id="my-gcp-project",
        location="global",
        citation_threshold=0.6,
    )
    try:
        result = await client.check_grounding_async(
            answer_candidate="Water boils at 100 degrees Celsius at sea level.",
            facts=[
                FactChunk(
                    text="At standard atmospheric pressure, water boils at 100 degrees Celsius.",
                    title="Physics Reference",
                    link="https://example.com/physics/boiling-point",
                    attributes={"section": "thermodynamics"},
                )
            ],
        )
        if result.status is GroundingStatus.OK:
            print(f"Support score: {result.support_score}")
            print(f"Claims checked: {result.num_claims}")
            if result.metadata and result.metadata.grounding_chunks:
                for chunk in result.metadata.grounding_chunks:
                    ctx = chunk.retrieved_context
                    if ctx:
                        print(f"Cited: {ctx.title} ({ctx.uri})")
        else:
            print(f"Grounding status: {result.status} ({result.error})")
    finally:
        await client.close()


asyncio.run(main())
```

`GroundingPlugin` で別の検証バックエンドを使用するには、`GroundingClient` プロトコル（`limits` プロパティ、`async check_grounding_async(*, answer_candidate, facts) -> GroundingResult`、`async close()`）を実装する任意のオブジェクトを渡してください。`GroundingPlugin` クラスは、複数のランナー間で共有できるように、`client=` で渡されたクライアントをランナーのクローズ時に閉じません。アプリケーションのシャットダウン時に自分で閉じてください。

## 利用可能なクラスと型

`google.adk.integrations.discovery_engine` モジュールは、次の公開シンボルをエクスポートします。メソッド、プロトコル、フィールドの完全なシグネチャについては、[Python API リファレンス](/api-reference/python/google-adk.html#google-adk-integrations-discovery-engine-module)を参照してください。

| シンボル | 導入バージョン | 説明 |
| :--- | :--- | :--- |
| `GroundingPlugin` | v2.16.0 | `register_fact`、`delete_fact`、`clear_facts`、`close` メソッドを備え、`after_model_callback` で最終応答を検証する `BasePlugin` のサブクラス。 |
| `CheckGroundingClient` | v2.15.0 | Discovery Engine CheckGrounding API を呼び出し、ADK の `GroundingMetadata` を返す非同期クライアント（`check_grounding_async`、`close`、`client`、`limits`）。 |
| `GroundingClient` | v2.16.0 | `GroundingPlugin` が受け付けるバックエンドインターフェース（`limits`、`check_grounding_async`、`close`）を定義するプロトコル。 |
| `OnResult` | v2.16.0 | すべてのグラウンディング検証後に呼び出される `on_result` フックのプロトコル。 |
| `Fact` | v2.16.0 | `GroundingPlugin` に登録する根拠モデル。任意の長さのテキストおよび任意の `id`、`title`、`link`、`attributes` をサポートします。 |
| `FactChunk` | v2.15.0 | `GroundingClient` に送信される単一の根拠チャンク（`text` および任意の `title`、`link`、`attributes`）。 |
| `FactScope` | v2.16.0 | 登録された事実の有効期間を制御する列挙型（`SESSION`、`TURN`）。 |
| `GroundingLimits` | v2.15.0 | 容量制限のフローズンモデル（`max_facts`、および v2.16.0 以降では `max_fact_chars`）。 |
| `GroundingResult` | v2.15.0 | `status`、`num_facts_evaluated`、`metadata`、`support_score`、`num_claims`、`error` を含む検証結果。 |
| `GroundingStatus` | v2.15.0 | 結果の列挙型: `OK`、`SKIPPED_NO_FACTS`、`SKIPPED_EMPTY`、`REJECTED_TOO_LONG`、`API_ERROR`。 |

## 設定

### `GroundingPlugin` オプション

`GroundingPlugin` のすべてのコンストラクタ引数はキーワード専用です。

| オプション | 型 | デフォルト | 説明 |
| :--- | :--- | :--- | :--- |
| `client` | `GroundingClient \| None` | `None` | 検証に使用するグラウンディングバックエンド。`None` の場合、`GOOGLE_CLOUD_PROJECT` を使用して `CheckGroundingClient()` を構築します。 |
| `facts` | `Sequence[Fact]` | `()` | すべてのセッションおよびユーザーのすべての応答に対して検証される共有事実。すべてのユーザーに共通のナレッジのみを渡し、ユーザー固有またはセッション固有のデータには `register_fact` を使用してください。チャンク総数が `limits.max_facts` を超えると `ValueError` を送出します。 |
| `on_result` | `OnResult \| None` | `None` | すべてのグラウンディング検証後に `callback_context`、`llm_response`、`grounding_result` とともに呼び出される任意の同期または非同期フック。 |
| `agent_names` | `Set[str] \| None` | `None` | 応答を検証するエージェント名の任意のセット。`None` に設定すると、サブエージェントや `AgentTool` エージェントを含むすべてのエージェントを検証します。 |
| `name` | `str` | `"grounding_plugin"` | プラグインインスタンスの名前。 |

### `CheckGroundingClient` オプション

`CheckGroundingClient` のすべてのコンストラクタ引数はキーワード専用です。

| オプション | 型 | デフォルト | 説明 |
| :--- | :--- | :--- | :--- |
| `project_id` | `str \| None` | `None` | Google Cloud プロジェクト ID。`None` の場合は環境変数 `GOOGLE_CLOUD_PROJECT` をデフォルトとし、どちらも設定されていない場合は `ValueError` を送出します。 |
| `location` | `str` | `"global"` | グラウンディング構成の Discovery Engine ロケーション（`"global"`、`"us"`、`"eu"`）。グローバル以外のマルチリージョンは `{location}-discoveryengine.googleapis.com` を対象とし、設定時には mTLS をサポートします。 |
| `grounding_config` | `str` | `"default_grounding_config"` | `projects/{project_id}/locations/{location}/groundingConfigs/` 配下のグラウンディング構成リソース名。 |
| `citation_threshold` | `float` | `0.6` | 事実を引用するために必要な最小信頼スコア（`0.0`〜`1.0`）。`[0.0, 1.0]` の範囲外の場合は `ValueError` を送出します。 |
| `enable_claim_level_score` | `bool` | `True` | 主張ごとのサポートスコアを要求します。主張スコアは `GroundingSupport.confidence_scores` に格納され、省略された場合は `support_score` にフォールバックします。 |
| `limits` | `GroundingLimits \| None` | `None` | 容量制限。`None` の場合はデフォルトで `GroundingLimits()`（`max_facts=200`、`max_fact_chars=10000`）を使用します。`CheckGroundingClient` クラスは検証ごとに先頭の `limits.max_facts` チャンクのみを送信します。 |
| `client` | `GroundedGenerationServiceAsyncClient \| None` | `None` | カスタム認証情報などを設定した任意の事前構築済み非同期クライアント。省略した場合、ADK は初回使用時にアプリケーションのデフォルト認証情報を用いてイベントループごとに 1 つ作成します。 |

### メタデータのマッピングとエラー処理

- **事実メタデータ**: `FactChunk` を送信する際、`CheckGroundingClient` は `attributes` にすでに存在するキーを上書きせずに、`title` と `link` からデフォルトの `"title"` および `"source"` 属性を設定します。引用されたチャンクは `GroundingChunk.retrieved_context` にマッピングされます。`CheckGroundingClient` クラスは、検証が必要で少なくとも 1 つのチャンクを引用している主張を `GroundingSupport` エントリに変換し、裏付けのない主張を `grounding_supports` から除外しつつ、`GroundingResult.num_claims` には含めてカウントします。`GroundingPlugin` を経由する場合、プラグインはさらに各サポートセグメントをパート単位のバイトオフセットにリベースします。
- **エラー処理**: `GroundingPlugin` クラスはクライアントが送出した例外を捕捉して `on_result` に `GroundingStatus.API_ERROR` を報告し、`CheckGroundingClient` が返した `GroundingStatus.REJECTED_TOO_LONG` を保持するため、検証によってエージェントのターンが失敗することはありません。フェイルクローズが必要な場合は、`on_result` で差し替え用の `LlmResponse` を返してください。単体の `CheckGroundingClient` は API エラーを `GroundingResult`（`API_ERROR` または `REJECTED_TOO_LONG`）で返し、`GoogleAuthError` および API 以外の例外はそのまま伝播します。

## 制限事項

- **実験的警告と機能フラグ**: 初回使用時に 1 回限りの `UserWarning` が発生します（Python の `warnings` モジュールでフィルタ可能）。また、`CHECK_GROUNDING` 実験的機能フラグが無効になっている場合、インスタンス作成時に `RuntimeError` が送出されます。
- **API 入力制限**: Discovery Engine CheckGrounding API は、リクエストあたり最大 200 個の事実チャンク、チャンクあたり最大 10,000 文字、回答候補あたり最大 4,096 トークンをサポートします。トークン制限を超える回答は `GroundingStatus.REJECTED_TOO_LONG` を返します。
- **構造化出力**: `output_schema` で制約された応答は散文ではなく構造化データであるため、主張レベルのグラウンディングには適していません。他のツールと併用して ADK の `set_model_response` ツールフォールバックを使用するモデルでは、`GroundingPlugin` は `set_model_response` 関数呼び出しをスキップします。Google Cloud 上の Gemini モデルなど、ネイティブな構造化出力とツールサポートを備えたモデルでは、ADK が JSON テキストを直接出力するため、`agent_names` でエージェントを除外しない限り、`GroundingPlugin` はその JSON テキストを検証します。
- **サブエージェントと `AgentTool`**: デフォルトでは、`AgentTool` は親プラグインをラップされたエージェントに伝播するため、各サブエージェント応答で独自のグラウンディング検証が実行されます。検証を特定のエージェントに限定するには、`agent_names={"your_agent"}` を渡してください。`AgentTool` 内で登録されたターン事実（`FactScope.TURN`）は、`temp:` 状態が呼び出し元に伝播しないため、ラップされたエージェントにのみ適用されます。親エージェントでもその事実が必要な場合は `FactScope.SESSION` を使用してください。
- **`propagate_grounding_metadata=True` を設定したツール**: `GoogleSearchAgentTool` など、`propagate_grounding_metadata=True` を設定するツールをエージェントが使用すると、`GroundingPlugin` の実行後に ADK が `llm_response.grounding_metadata` をそのツールのメタデータで置き換えます。この構成では、`on_result` 内でグラウンディング検証の引用を読み取ってください。
- **UTF-8 バイトオフセット**: `GroundingSupport.segment` の `start_index` と `end_index` の値は、Python の文字インデックスではなく Discovery Engine API の UTF-8 バイトオフセットです。マルチバイト文字を含む文字列をスライスする場合は、オフセットを変換してください。

## 関連リソース

- [Check grounding API ドキュメント](https://docs.cloud.google.com/generative-ai-app-builder/docs/check-grounding)
- [CheckGrounding REST API リファレンス](https://docs.cloud.google.com/generative-ai-app-builder/docs/reference/rest/v1/projects.locations.groundingConfigs/check)
- [Discovery Engine の IAM ロールと権限](https://docs.cloud.google.com/iam/docs/roles-permissions/discoveryengine)
- [GroundingPlugin ユニットガイド（ADK Python）](https://github.com/google/adk-python/blob/v2.16.0/docs/guides/integrations/discovery_engine/grounding_plugin/index.md)
- [ADK のプラグイン](/ja/plugins/)
- [ADK のコールバック](/ja/callbacks/)
- [ADK のグラウンディング](/ja/grounding/)
- [Google Cloud および Agent Platform への接続](/ja/get-started/google-cloud/)
