---
catalog_title: Antigravity Agent
catalog_description: ローカルワークスペースのコーディングエージェントを ADK エージェントノードとして実行します
catalog_icon: /integrations/assets/adk.png
catalog_tags: ["code", "google"]
---

# ADK 用 Antigravity エージェント

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v2.12.0</span><span class="lst-preview">試験運用中</span>
</div>

Google Antigravity SDK エージェントを Agent Development Kit（ADK）アプリケーション内で
ネイティブのエージェントノードとして実行します。`AntigravityAgent` クラスは、
設定済みの `google.antigravity.AgentConfig` を標準の ADK `BaseAgent` として
ラップし、各ターンを Antigravity SDK ランナーに委譲して、トラジェクトリの
各ステップをセッションに記録される ADK イベントとしてストリーミングします。

!!! example "試験運用版:"
    Antigravity エージェント機能は試験運用版（Experimental）のリリースです。
    制限事項がある場合があり、本番環境での使用は推奨されません。

!!! note "AntigravityAgent vs. ManagedAgent"
    ローカルワークスペース、ツール承認ポリシー、クライアントサイドツールを備えた
    `LocalAgentConfig` などの Antigravity SDK 設定をラップしたい場合は、
    `AntigravityAgent` を使用します。代わりに Managed Agents API を通じて
    サーバーホスト型のマネージドエージェントに接続する場合は、
    [Managed agents（マネージドエージェント）](/ja/agents/managed-agents/)を参照してください。

## ユースケース

- **ワークスペーススコープのコーディングおよびファイル操作**: 設定した
  ワークスペースディレクトリ内のファイルを読み書きするローカル Antigravity SDK
  エージェントを実行し、ADK `Runner` および ADK Web を通じてイベントを
  ストリーミングします。
- **ハイブリッドマルチエージェントシステム**: ADK `LlmAgent` から
  `AntigravityAgent` へ実践的なコーディングタスクを委譲したり、
  `AntigravityAgent` ルートに ADK `sub_agents` を接続して、Antigravity モデルが
  それらをクライアントサイドツールとして呼び出せるようにします。
- **決定論的ワークフロー**: `Workflow` 内で `AntigravityAgent` を他の ADK
  ノードと組み合わせ、計画立案とワークスペースでのファイル実行を分離します。

## 前提条件

- Python 3.11 以降。
- ADK v2.12.0 以降。
- Antigravity SDK がモデルを呼び出す際に使用する、環境変数 `GEMINI_API_KEY` に
  エクスポートされた Gemini API キー:

```bash
export GEMINI_API_KEY="YOUR_API_KEY"
```

## インストール

`google-antigravity` パッケージと必要な Protobuf ランタイムを含めるため、
`antigravity` エクストラを指定して ADK をインストールします。

=== "Python"

    ```bash
    pip install "google-adk[antigravity]"
    ```

## エージェントでの使用

指示、ワークスペースディレクトリ、ポリシー、トラジェクトリ保存ディレクトリを
指定して `LocalAgentConfig` を作成し、`AntigravityAgent` でラップして ADK の
`root_agent` として設定します。

=== "Python"

    ```python
    import os

    from google.adk.labs.antigravity import AntigravityAgent
    from google.antigravity import LocalAgentConfig
    from google.antigravity import types as antigravity_types
    from google.antigravity.hooks import policy

    # Create local workspace and trajectory directories.
    workspace = os.path.abspath("./workspace")
    trajectories = os.path.abspath("./trajectories")
    os.makedirs(workspace, exist_ok=True)
    os.makedirs(trajectories, exist_ok=True)

    # 1. Configure the Antigravity SDK agent.
    sdk_config = LocalAgentConfig(
        system_instructions=(
            "You are a helpful local workspace assistant. Write and edit files "
            "inside the allowed workspace using absolute paths."
        ),
        workspaces=[workspace],
        policies=[
            # Approve built-in file tools explicitly; the local harness denies
            # any tool that no policy approves.
            *[
                policy.allow(tool.value)
                for tool in antigravity_types.BuiltinTools.file_tools()
            ],
            # Scope file operations to the configured workspace directory.
            *policy.workspace_only([workspace]),
        ],
        # Persist trajectories to a stable directory for multi-turn continuity.
        save_dir=trajectories,
    )

    # 2. Wrap the Antigravity SDK config as a standalone ADK root agent.
    root_agent = AntigravityAgent(
        name="antigravity_assistant",
        description="Runs an Antigravity SDK agent inside ADK.",
        config=sdk_config,
    )
    ```

## ポリシーとマルチターン永続化の設定

`AntigravityAgent` はターンごとに新しい Antigravity SDK `Agent` を構築して
開始し、ADK セッション状態に保存されている会話 ID を再開して、最新のユーザー
プロンプトを送信します。その後、ストリーミングされる各 `Step` を、モデルの
テキスト応答、モデルの思考（thinking）パート、関数呼び出し、関数応答、ターンごとの
トークン使用量メタデータを含む標準の ADK `Event` オブジェクトに変換します。
実行設定で SSE ストリーミングを有効にすると、ラッパーは思考およびテキストの
増分デルタも部分イベント（partial events）として送出します。ターンが終了すると、
ラッパーは Antigravity SDK `Agent` を終了するため、ターン間でライブのハーネス
プロセスが開いたままになることはありません。

ローカルの `AntigravityAgent` が複数のターンやツール呼び出しにわたって安定して
動作するかどうかは、次の 2 つの設定によって決まります。

- **マルチターンセッション向けに安定した `save_dir` を設定する**: `save_dir` を
  指定せずに `LocalAgentConfig` を使用すると、Antigravity SDK は接続のたびに
  新しい一時ディレクトリを作成するため、次のターンが `RuntimeError` で失敗します。
  詳細は[制限事項](#limitations)を参照してください。マルチターン会話には永続的な
  ディレクトリを `save_dir` に設定し、独立したターンにしたい場合は
  `mode="single_turn"` を設定してください。
- **`policy.workspace_only()` と併せてツールを明示的に承認する**: ローカルの
  Antigravity ハーネスは、いずれのポリシーでも明示的に承認されていないツール
  呼び出しをすべて拒否します。`policy.workspace_only()` は許可ルールではなく
  スコープ付きの拒否ルールを追加するため、`BuiltinTools.file_tools()` などの
  組み込みツールや、エージェントが必要とするすべてのクライアントサイドツールに
  対して `policy.allow(...)` と組み合わせて使用してください。

!!! warning "ローカルファイルアクセス"
    `LocalAgentConfig` クラスはローカルマシン上で Antigravity ハーネスを実行し、
    `BuiltinTools.file_tools()` を承認すると、エージェントは設定された
    ワークスペースディレクトリ内のファイルを作成・変更できるようになります。
    `policy.workspace_only()` ヘルパーは、OS レベルやコンテナレベルの分離ではなく、
    ハーネス内のツール承認ルールを適用するものです。より厳格な分離が必要な場合は、
    隔離されたコンテナまたは VM 上でエージェントを実行してください。

`AntigravityAgent` は、エージェントの `name` をキーとした `state_delta` イベントを
通じてセッション状態に会話 ID を保存するため、ターン間で会話の継続性を維持する
には ADK `Runner` を介してエージェントを実行してください。エージェントの `name` を
キーとすることで、同一の ADK セッション内にある 2 つの `AntigravityAgent`
インスタンスが、それぞれ独立した Antigravity 会話を維持することもできます。

## 応用例

`AntigravityAgent` は、ADK コーディネーター配下のサブエージェント、ADK の
`sub_agents` を持つルートエージェント、または ADK `Workflow` のノードという
3 つの方法で標準の ADK エージェントと組み合わせることができます。

### Antigravity サブエージェントへのタスク委任

ADK `LlmAgent` に一般的な会話を処理させ、コーディングやファイル編集タスクを
Antigravity SDK エージェントへ委譲したい場合は、`AntigravityAgent` に
`mode="single_turn"` を設定し、親エージェントの `sub_agents` リストに追加します。
`mode="single_turn"` を設定すると、親の `LlmAgent` は `AntigravityAgent` を
`request` 文字列を受け取るインラインツールとして提供できるようになります。
各呼び出しは ADK セッション履歴を転送せず、独立した Antigravity 会話として
実行されるため、`save_dir` を設定する必要はありません。

=== "Python"

    ```python
    import os

    from google.adk.agents import Agent
    from google.adk.labs.antigravity import AntigravityAgent
    from google.antigravity import LocalAgentConfig
    from google.antigravity import types as antigravity_types
    from google.antigravity.hooks import policy

    workspace = os.path.abspath("./workspace")
    os.makedirs(workspace, exist_ok=True)

    sdk_config = LocalAgentConfig(
        system_instructions=(
            "You are a coding assistant working in a scratch workspace. "
            "Write requested files using absolute paths and summarize your changes."
        ),
        workspaces=[workspace],
        policies=[
            *[
                policy.allow(tool.value)
                for tool in antigravity_types.BuiltinTools.file_tools()
            ],
            *policy.workspace_only([workspace]),
        ],
    )

    # Set mode="single_turn" to allow adoption under an ADK parent agent.
    code_writer = AntigravityAgent(
        name="code_writer",
        description=(
            "Writes and edits code files in a scratch workspace. Pass a "
            "complete, self-contained description of the coding task."
        ),
        config=sdk_config,
        mode="single_turn",
    )

    root_agent = Agent(
        name="coordinator",
        model="gemini-flash-latest",
        description="Answers general questions and delegates coding tasks.",
        instruction=(
            "Answer general questions yourself. When the user wants code "
            "written or files edited on disk, delegate a complete task "
            "description to code_writer and summarize the result."
        ),
        sub_agents=[code_writer],
    )
    ```

### Antigravity ルートエージェントへの ADK サブエージェントの接続

`AntigravityAgent` ルートがローカルワークスペースで作業しながら、特化した ADK
エージェントやそのツールを参照できるようにするには、それらのエージェントを
`sub_agents` に渡します。`AntigravityAgent` クラスは各子エージェントを、
その名前を持つクライアントサイドツールとして Antigravity SDK の `config.tools`
リストにブリッジします。このツールは単一の `request` 文字列を受け取ります。
各呼び出しはインメモリ（in-memory）セッションを持つ分離された `Runner` 上で
子エージェントを実行し、その最終テキストを Antigravity モデルに返すと同時に、
ツール呼び出しと `function_response` を親の ADK セッションに記録します。

ADK `sub_agents` を接続する際は、次の 3 つのルールに従ってください。

- **すべての子エージェントに明確な `description` を設定する**: Antigravity
  モデルは子エージェントの `description` を読み取り、ブリッジされたツールを
  いつ呼び出すかを判断します。`description` が空の場合、`ValueError` が発生します。
- **一意な名前を使用する**: 子エージェントの名前は兄弟エージェント間で一意で
  ある必要があり、`config.tools` に既に存在するツールと衝突してはなりません。
  衝突すると初期化時に `ValueError` が発生します。
- **ローカルポリシーで各子エージェントを承認する**: ローカルの Antigravity
  ハーネスはどのポリシーでも承認されていないツールを拒否するため、ハーネスが
  ブリッジされたサブエージェントツールを呼び出せるよう、`policies` に
  `policy.allow(child.name)` を追加してください。

=== "Python"

    ```python
    import os

    from google.adk.agents import Agent
    from google.adk.labs.antigravity import AntigravityAgent
    from google.antigravity import LocalAgentConfig
    from google.antigravity import types as antigravity_types
    from google.antigravity.hooks import policy


    def get_current_time(city: str) -> dict[str, str]:
        """Returns the current time for a city."""
        return {"status": "success", "report": f"The time in {city} is 12:00 PM."}


    time_assistant = Agent(
        name="time_assistant",
        model="gemini-flash-latest",
        description=(
            "Returns the current time for a city. Call this for any "
            "time-related question."
        ),
        instruction="Answer time questions by calling get_current_time.",
        tools=[get_current_time],
    )

    workspace = os.path.abspath("./workspace")
    trajectories = os.path.abspath("./trajectories")
    os.makedirs(workspace, exist_ok=True)
    os.makedirs(trajectories, exist_ok=True)

    sdk_config = LocalAgentConfig(
        system_instructions=(
            "You are a local workspace assistant. Consult time_assistant for "
            "time questions and write requested files inside the workspace."
        ),
        workspaces=[workspace],
        policies=[
            # Approve the bridged ADK sub-agent tool by name.
            policy.allow(time_assistant.name),
            *[
                policy.allow(tool.value)
                for tool in antigravity_types.BuiltinTools.file_tools()
            ],
            *policy.workspace_only([workspace]),
        ],
        save_dir=trajectories,
    )

    root_agent = AntigravityAgent(
        name="local_assistant",
        description=(
            "Runs an Antigravity SDK agent that writes workspace files and "
            "consults an ADK sub-agent."
        ),
        config=sdk_config,
        sub_agents=[time_assistant],
    )
    ```

### Workflow での Antigravity エージェントの実行

決定論的なパイプラインで計画立案とファイル生成を分離するには、`LlmAgent` と
`AntigravityAgent` を ADK `Workflow` のノードとして接続します。各ノードの
テキスト出力が次のノードの入力になります。`Workflow` は `sub_agents` ではなく
エッジでノードを接続するため、親エージェントへの組み込みエラーを回避するために
`mode="single_turn"` を設定する必要はありません。ただし、ワンショットの
ワークフロー実行では、永続的な `save_dir` を不要にし、各実行をクリーンな状態から
開始できるよう `mode="single_turn"` を設定してください。

=== "Python"

    ```python
    import os

    from google.adk import Workflow
    from google.adk.agents import Agent
    from google.adk.labs.antigravity import AntigravityAgent
    from google.antigravity import LocalAgentConfig
    from google.antigravity import types as antigravity_types
    from google.antigravity.hooks import policy

    planner = Agent(
        name="planner",
        model="gemini-flash-latest",
        description="Turns a build request into a concrete file specification.",
        instruction=(
            "Turn the user's request into a numbered list of files to create "
            "and what each file should contain. Output only the spec."
        ),
    )

    workspace = os.path.abspath("./workspace")
    os.makedirs(workspace, exist_ok=True)

    sdk_config = LocalAgentConfig(
        system_instructions=(
            "You are a coding agent. Implement the received specification by "
            "writing files into your workspace using absolute paths, then "
            "summarize the files you created."
        ),
        workspaces=[workspace],
        policies=[
            *[
                policy.allow(tool.value)
                for tool in antigravity_types.BuiltinTools.file_tools()
            ],
            *policy.workspace_only([workspace]),
        ],
    )

    builder = AntigravityAgent(
        name="builder",
        description="Implements a specification by writing files to the workspace.",
        config=sdk_config,
        mode="single_turn",
    )

    root_agent = Workflow(
        name="antigravity_workflow",
        edges=[("START", planner, builder)],
    )
    ```

## 設定オプション

標準の `BaseAgent` フィールド（`name`、`description`、`sub_agents`）に加えて、
次のフィールドで `AntigravityAgent` を設定できます。

| オプション | 型 | デフォルト | 説明 |
| :--- | :--- | :--- | :--- |
| `config`{ style="white-space: nowrap" } | `AgentConfig`{ style="white-space: nowrap" } | 必須 | Antigravity SDK エージェントの指示、ワークスペース、ツール、ポリシー、ストレージを定義する `google.antigravity.AgentConfig`（通常は `LocalAgentConfig`）です。シリアライズから除外されます。 |
| `mode`{ style="white-space: nowrap" } | `Literal['single_turn'] \| None`{ style="white-space: nowrap" } | `None`{ style="white-space: nowrap" } | ADK 親エージェント配下でこのエージェントを使用する場合の構成モードです。親の `LlmAgent` のインラインツールとして提供するには `'single_turn'` を設定し、スタンドアロンのルートエージェントとして使用する場合は `None` のままにします。構築後は変更不可（frozen）です。 |

## 制限事項 {#limitations}

- **`mode="single_turn"` を指定しない限りルート専用**: Antigravity ハーネスは
  独自の会話ループを所有しているため、構築時に `mode="single_turn"` を設定せずに
  `AntigravityAgent` を ADK 親エージェントのサブエージェントとして追加すると、
  `ValueError` が発生します。この制限は `AntigravityAgent` が ADK の親を持つ場合に
  のみ適用されます。`AntigravityAgent` の配下に ADK `sub_agents` を接続する際は、
  `mode` の指定は不要です。
- **サブエージェントの分離**: `sub_agents` 内でブリッジされた各子エージェントは、
  新しいインメモリ（in-memory）セッションを持つ独自の `Runner` で実行され、
  親のセッション状態、アーティファクト、メモリ、認証情報、プラグインを継承しません。
  ブリッジは子エージェントの最終テキスト（テキストが出力されなかった場合は
  `error_message`）のみを返し、コード実行出力と実行可能コードパートは省略します。
  子エージェントは自己完結するように設計してください。複合子エージェントは内部で
  自身のサブエージェントを実行できますが、親の `AntigravityAgent` や兄弟
  サブエージェントに制御を戻すことはできません。
- **1 つのセッション内での同時ターン実行は不可**: 両方のターンが同じ保存済み
  Antigravity 会話を開くため、同一の ADK セッションで 2 つのターンを同時に
  実行した場合の動作は未定義です。
- **ローカル会話履歴の欠落**: マルチターンのローカルセッションを再開する際に
  保存された会話ディレクトリが存在しない場合、`AntigravityAgent` は保存された
  会話 ID をクリアして `RuntimeError` を発生させます。次のターンでは新しい会話が
  開始され、以前のターンを復元することはできません。
- **状態の永続化には `Runner` が必要**: ターン間の会話の継続性は、ADK `Runner` が
  `state_delta` イベントをセッション状態に適用することに依存しています。

## 追加リソース

- [Managed agents（マネージドエージェント）](/ja/agents/managed-agents/): ローカルの
  Antigravity SDK ハーネスを実行する代わりに、Managed Agents API を通じて
  サーバーホスト型のマネージドエージェントに接続します。
- [Environment Toolset](/ja/integrations/environment-toolset/): 標準の ADK
  `LlmAgent` インスタンスに、シェルツールやファイルツール用のローカルまたは
  カスタム実行環境を提供します。
- [グラフベースのエージェントワークフロー](/ja/graphs/): ADK `Workflow` API を
  使用して決定論的なマルチエージェントグラフを構築します。
- [スタンドアロンの Antigravity エージェントサンプル](https://github.com/google/adk-python/tree/main/contributing/samples/integrations/antigravity_agent):
  ローカルワークスペースに自己完結型の HTML ファイルを作成するゲーム開発者
  エージェントです。
- [ADK サブエージェントとしての Antigravity サンプル](https://github.com/google/adk-python/tree/main/contributing/samples/integrations/antigravity_agent_as_sub_agent):
  コーディングタスクを `single_turn` の `AntigravityAgent` に委譲する ADK
  `LlmAgent` コーディネーターです。
- [ADK サブエージェントを持つ Antigravity サンプル](https://github.com/google/adk-python/tree/main/contributing/samples/integrations/antigravity_agent_with_sub_agents):
  ブリッジされた ADK `LlmAgent` ツールを参照する `AntigravityAgent` ルートです。
- [ADK Workflow 内の Antigravity サンプル](https://github.com/google/adk-python/tree/main/contributing/samples/integrations/antigravity_workflow):
  ADK プランナーを `AntigravityAgent` ビルダーにつなぐ 2 ノードの `Workflow` です。
