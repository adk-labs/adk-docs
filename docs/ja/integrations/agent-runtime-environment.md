---
catalog_title: Agent Runtime Environment
catalog_description: 分離されたクラウドサンドボックスでシェルコマンドやリモートブラウザを実行します
catalog_icon: /integrations/assets/agent-platform.svg
catalog_tags: ["code", "google"]
---

# ADK 用 Agent Runtime Environment

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v2.13.0</span><span class="lst-preview">試験運用中</span>
</div>

Agent Runtime Environment インテグレーション（`google.adk.integrations.vmaas`）は、
Agent Development Kit（ADK）エージェントを Google Cloud Agent Platform の
[Agent Runtime](https://cloud.google.com/vertex-ai/generative-ai/docs/agent-engine/overview) 上でホストされる
マネージドサンドボックスに接続します。
このインテグレーションを使用すると、信頼できないコードやブラウザ自動化をローカルマシンで実行することなく、
永続的なリモート Linux シェルワークスペースまたはリモート Chromium ブラウザをエージェントに提供できます。
ユーザーごとの分離に関するガイダンスは、[制限事項](#limitations)を参照してください。

このモジュールは、2 種類のサンドボックスバックエンドと低レベルクライアントを提供します。
エージェントのタスクに合ったオプションを選択してください。

| タスク | クラス | 組み合わせるツール |
| :--- | :--- | :--- |
| 永続的な Linux コンテナでシェルコマンドを実行しファイルを管理する | `AgentEngineEnvironment` | [Environment Toolset](/ja/integrations/environment-toolset/)（`EnvironmentToolset`） |
| クリック、入力、スクリーンショットでホストされた Chromium ブラウザを自動化する | `AgentEngineSandboxComputer` | [Computer Use](/ja/integrations/computer-use/)（`ComputerUseToolset`） |
| ブラウザサンドボックスに生の Chrome DevTools Protocol（CDP）コマンドを送信する | `SandboxClient` | Agent Platform SDK を使用したカスタムクライアントコード |

シェルツールやリモートブラウザ自動化ではなく、モデルが生成したコードブロックのインライン実行のみが必要な場合は、
[Agent Runtime Code Execution ツール](/ja/integrations/code-exec-agent-runtime/)
（`AgentEngineSandboxCodeExecutor`）を代わりに使用してください。

!!! example "試験運用版およびプレビュー"

    `AgentEngineEnvironment` クラスは、デフォルトで有効になっている
    `AGENT_ENGINE_SANDBOX_ENVIRONMENT` 機能フラグで制御される試験運用版リリースです。
    `ComputerUseToolset` および Gemini Computer Use モデルもプレビュー段階です。
    これらの機能には制限事項があるため、本番環境では使用しないでください。
    Google Cloud の[リリース段階の説明](https://cloud.google.com/products#product-launch-stages)を参照してください。

## ユースケース

- **分離されたシェルとスクリプト実行**: ローカルホストではなく Google Cloud プロジェクト内の
  マネージド Linux サンドボックスコンテナで、エージェントが生成したスクリプト、ビルド、ファイル操作を実行します。
- **一時停止をまたぐ永続ワークスペース**: ターン間でファイルを保持し、アイドル時にサンドボックスを一時停止して
  アクティブなコンピュート使用量を停止しながら、次回の実行に向けてファイルシステムを保持します。
- **ホストされたブラウザ自動化**: セッションごとに自動作成されるサンドボックスと自動アクセストークン更新機能により、
  マネージドなリモートブラウザ内で複数ステップの Web ワークフローを自動化します。

## 前提条件

- `AgentEngineEnvironment` の場合は ADK Python `v2.13.0` 以降がインストールされた Python 3.11 以降、
  使用後に環境を pickle 化する場合は `v2.15.0` 以降。
- Agent Platform API（`aiplatform.googleapis.com`）が有効になっている Google Cloud プロジェクト。
- [アプリケーションのデフォルト認証情報（ADC）](https://cloud.google.com/docs/authentication/provide-credentials-adc)
  （`gcloud auth application-default login`）で認証が構成されていること、または `roles/aiplatform.user` など、
  Agent Runtime リソースとサンドボックスを作成・管理する権限を持つサービスアカウント。
  詳細は[Google Cloud と Agent Platform への接続](/ja/get-started/google-cloud/)を参照してください。
- `AgentEngineSandboxComputer` の場合: サンドボックスアクセストークンを生成するための
  `roles/iam.serviceAccountTokenCreator` ロール（プロジェクト全体ではなくそのサービスアカウントにスコープ設定）を持つサービスアカウント、
  および [Computer Use](/ja/integrations/computer-use/) をサポートする Gemini モデル。

## インストール

Agent Platform SDK（`google-cloud-agentplatform[agent_engines]`）をインストールする `gcp` extra を指定して ADK をインストールします。

```bash
pip install "google-adk[gcp]"
```

## エージェントでの使用方法

シェルとファイルのワークフローには `AgentEngineEnvironment` と `EnvironmentToolset` を、
リモートブラウザの自動化には `AgentEngineSandboxComputer` と `ComputerUseToolset` を選択してください。

### `AgentEngineEnvironment` を使用したシェルワークスペース

`AgentEngineEnvironment` を作成し、`EnvironmentToolset` に渡します。
ツールセットは、最初のツール呼び出し（invocation）時に遅延初期化でサンドボックスを初期化します。

```python
from google.adk.agents import Agent
from google.adk.integrations.vmaas import AgentEngineEnvironment
from google.adk.tools.environment import EnvironmentToolset

environment = AgentEngineEnvironment(
    project_id="my-project",
    location="us-central1",
    agent_engine_name=(
        "projects/my-project/locations/us-central1/reasoningEngines/1234"
    ),
)

root_agent = Agent(
    model="gemini-flash-latest",
    name="sandbox_worker",
    description="An agent that runs code in a remote sandbox.",
    instruction=(
        "You have a Linux sandbox with a persistent filesystem. Use it to "
        "write files, run scripts, and verify outputs."
    ),
    tools=[EnvironmentToolset(environment=environment)],
)
```

`agent_engine_name` の指定は任意ですが、2 回以上起動するエージェントでは必ず指定してください。
サンドボックステンプレートは Agent Runtime リソースに属するため、同じ `agent_engine_name` を再利用することで、
以降の実行では新しいテンプレートの作成を待たずに既存のシェルテンプレートを再利用できます。

実行可能な完全なエージェントの例については、
[AgentEngineEnvironment サンプル](https://github.com/google/adk-python/tree/main/contributing/samples/environment_and_skills/agent_engine_environment)を
参照してください。

### `AgentEngineSandboxComputer` を使用したリモートブラウザ

`AgentEngineSandboxComputer` を作成し、`ComputerUseToolset` に渡します。
各エージェントセッションには独自のリモートブラウザサンドボックスが割り当てられますが、`sandbox_name` を指定して既存のサンドボックスに接続することもできます。

```python
from google.adk.agents import Agent
from google.adk.integrations.vmaas import AgentEngineSandboxComputer
from google.adk.tools.computer_use.computer_use_toolset import ComputerUseToolset

computer = AgentEngineSandboxComputer(
    project_id="my-project",
    location="us-central1",
    service_account_email="sa@my-project.iam.gserviceaccount.com",
)

root_agent = Agent(
    model="gemini-2.5-computer-use-preview-10-2025",
    name="sandbox_browser_agent",
    description="An agent that operates a remote browser in an Agent Runtime sandbox.",
    instruction="Use the browser tools to navigate web pages and complete user tasks.",
    tools=[ComputerUseToolset(computer=computer)],
)
```

サポートされている Computer Use モデルとブラウザツールの詳細については、
[Computer Use](/ja/integrations/computer-use/) および
[AgentEngineSandboxComputer サンプル](https://github.com/google/adk-python/tree/main/contributing/samples/integrations/sandbox_computer_use)を
参照してください。

## 利用可能なツール

このインテグレーションは、スタンドアロンツールではなくサンドボックスバックエンドを提供します。

- `AgentEngineEnvironment` を
  [Environment Toolset](/ja/integrations/environment-toolset/#file-operations) と組み合わせて、
  リモートサンドボックス内で `Execute`、`ReadFile`、`WriteFile`、`EditFile` を提供します。
- `AgentEngineSandboxComputer` を [Computer Use](/ja/integrations/computer-use/)
  （`ComputerUseToolset`）と組み合わせて、ナビゲーション、クリック、入力、スクロール、待機、検索、
  スクリーンショットを含むホストされた Chromium ブラウザ自動化ツールを提供します。

## 仕組み

ADK がテンプレートをプロビジョニングし、サンドボックスを一時停止し、セッションをスコープ設定する仕組みを理解することで、
コールドスタートのレイテンシや予期しない状態の損失を回避できます。

### シェルサンドボックスのライフサイクル（`AgentEngineEnvironment`）

1. **テンプレートの再利用**: Agent Runtime は、Agent Runtime リソース配下のシェルサンドボックステンプレートから
   各シェルサンドボックスを作成します。初回使用時、ADK は設定された Agent Runtime 内でアクティブな ADK シェルテンプレートを検索し、
   存在しない場合にのみ新しく作成します。新しいテンプレートの作成には、既存のテンプレートからサンドボックスを作成する場合よりも
   大幅に長い時間（多くの場合数分）がかかります。
2. **遅延作成**: `initialize()` を呼び出すと、環境インスタンスに対して 1 つのサンドボックスが作成されます。
   `EnvironmentToolset` は最初のツール呼び出し時に `initialize()` を呼び出すため、
   環境ツールを一度も呼び出さないエージェントはサンドボックスを作成しません。
3. **一時停止と自動再開**: `close()` を呼び出すと、サンドボックスを削除せずに一時停止し、
   ファイルを保持したままアクティブなコンピュート使用量を停止します。`Runner.close()` がツールセットをシャットダウンするときも、
   環境を閉じてサンドボックスを一時停止します。次回の `initialize()` 呼び出しで、一時停止されたサンドボックスが再開されます。
   別のプロセスやサービスによってサンドボックスが一時停止されている間にコマンドが到着した場合、
   ADK はサンドボックスが再開されるまで待機し、コマンドを自動的に再試行します。
4. **タイムアウトと作業ディレクトリ**: `EnvironmentToolset` は `Execute` コマンドに 30 秒のタイムアウトを設定します。
   `AgentEngineEnvironment.execute()` を直接呼び出す場合、ADK はサンドボックスサービスの上限未満に収めるため
   明示的なタイムアウトを最大 570 秒に制限し、タイムアウトを指定しない場合はサービスのデフォルト値に従います。
   相対ファイルパスは `working_dir` が返す `/workspace` を基準に解決されます。ADK Python `v2.16.0` 以降では、
   `..` を使用して `/workspace` の外に出る相対パスまたは `/workspace` プレフィックス付きパスを指定すると `ValueError` が発生します
   （`/workspace` 外の明示的な絶対パスおよび `Execute` 経由で実行されるシェルコマンドからは、引き続きサンドボックスコンテナ内の他のパスにアクセスできます）。

### ブラウザサンドボックスのライフサイクル（`AgentEngineSandboxComputer`）

`ComputerUseToolset` は、各ブラウザ操作の前に `prepare(tool_context)` を呼び出し、
コンピュータインスタンスへの同時呼び出しを直列化（シリアライズ）します。
各セッションには、アプリ名、ユーザー ID、セッション ID をキーとして独自のブラウザサンドボックスが割り当てられます
（既存のサンドボックスに接続するために明示的に `sandbox_name` を渡した場合を除く）。
`close()` の呼び出しは何も行わず（no-op）、サンドボックスのクリーンアップはサービスの有効期限（TTL）に委ねられるため、
サンドボックスを一時停止することなく TTL 期間内の再起動後もブラウザの状態を維持できます。

## 高度な使用方法

### 後続のプロセスでシェル作業を継続する

`initialize()` の実行後、`environment.sandbox_name` にサンドボックスのリソース名が保持されます。
この名前を保存し、後続のプロセスに `sandbox_name` として渡すことで、同じサンドボックスを再開してファイルを保持できます。

```python
from google.adk.integrations.vmaas import AgentEngineEnvironment


async def run_and_remember(store: dict[str, str]) -> None:
    environment = AgentEngineEnvironment(
        project_id="my-project",
        sandbox_name=store.get("sandbox_name"),
    )
    await environment.initialize()
    await environment.write_file("notes.txt", "step one done")
    if environment.sandbox_name is not None:
        store["sandbox_name"] = environment.sandbox_name
    await environment.close()
```

`sandbox_name` で明示的に指定したサンドボックスを、環境が警告なしで別のサンドボックスに置き換えることはありません。
指定したサンドボックスが期限切れまたは削除されている場合、`initialize()` は `RuntimeError` を発生させるため、
アプリケーション側で状態の損失を検出し、必要に応じて新しいサンドボックスを作成できます。

### `SandboxClient` を使用した直接 CDP アクセス

`ComputerUseToolset` を使わずにカスタムのブラウザ自動化を行う場合は、`google.adk.integrations.vmaas` から
`SandboxClient` をインポートし、`SandboxClient(vertexai_client, sandbox, access_token)` を直接インスタンス化して
ブラウザヘルパー呼び出しや生の Chrome DevTools Protocol（CDP）リクエストを送信してください。
`sandbox` には文字列のリソース名ではなく、Agent Platform SDK の `SandboxEnvironment` オブジェクトを渡します。
利用可能なメソッドについては、
[`google.adk.integrations.vmaas` API リファレンス](/ja/api-reference/python/google-adk.html#module-google.adk.integrations.vmaas)を
参照してください。

## 設定

### `AgentEngineEnvironment` オプション

以下のキーワード専用（keyword-only）パラメータを使用して `AgentEngineEnvironment` を設定します。

| オプション | 型 | デフォルト | 説明 |
| :--- | :--- | :--- | :--- |
| `project_id` | `str \| None` | `None` | Agent Runtime およびサンドボックスの Google Cloud プロジェクト ID。デフォルトはアプリケーションのデフォルト認証情報（ADC）のプロジェクトです。 |
| `location` | `str` | `"us-central1"` | Agent Runtime サンドボックスが利用可能な Google Cloud リージョン。 |
| `agent_engine_name` | `str \| None` | `None` | テンプレートとサンドボックスを所有する完全な Agent Runtime リソース名（`projects/{project}/locations/{location}/reasoningEngines/{id}`）。`None` の場合、初回使用時に ADK が新しい Agent Runtime を作成します。 |
| `sandbox_name` | `str \| None` | `None` | 新しく作成する代わりに接続する既存のシェルサンドボックスリソース名（`projects/{project}/locations/{location}/reasoningEngines/{id}/sandboxEnvironments/{id}`）。 |
| `sandbox_template_name` | `str \| None` | `None` | サンドボックスの作成元となるシェルサンドボックステンプレートリソース名（`projects/{project}/locations/{location}/reasoningEngines/{id}/sandboxEnvironmentTemplates/{id}`）。テンプレートの親 Agent Runtime が `agent_engine_name` より優先されます。 |
| `sandbox_ttl_seconds` | `int \| None` | `None` | 作成されたサンドボックスの有効期限（秒単位、一時停止時間を含む）。`None` の場合はサービスのデフォルト値が使用されます。 |
| `vertexai_client` | `agentplatform.Client \| None` | `None` | 複数の環境で再利用する事前構成済みの Agent Platform クライアント。`None` の場合、ADK は `project_id` と `location` から遅延作成します。 |

カスタムの `vertexai_client` を渡すと、エージェントのデプロイ時などに `AgentEngineEnvironment` を pickle 化できなくなります。
シリアライズ可能な環境が必要な場合は、代わりに `project_id` と `location` を渡してください。

### `AgentEngineSandboxComputer` オプション

以下のキーワード専用パラメータを使用して `AgentEngineSandboxComputer` を設定します。

| オプション | 型 | デフォルト | 説明 |
| :--- | :--- | :--- | :--- |
| `project_id` | `str \| None` | `None` | Google Cloud プロジェクト ID。デフォルトはアプリケーションのデフォルト認証情報（ADC）のプロジェクトです。 |
| `location` | `str` | `"us-central1"` | Agent Runtime およびサンドボックスの Google Cloud リージョン。 |
| `service_account_email` | `str \| None` | `None` | サンドボックスアクセストークンの生成に使用されるサービスアカウントのメールアドレス（プロジェクト全体ではなくそのサービスアカウントにスコープ設定された `roles/iam.serviceAccountTokenCreator` が必要）。`None` の場合はアプリケーションのデフォルト認証情報（ADC）のサービスアカウントにフォールバックします。 |
| `sandbox_name` | `str \| None` | `None` | BYOS（Bring-Your-Own-Sandbox）モード用の既存の Computer Use サンドボックスリソース名。設定すると直接接続され、`sandbox_template_name` と `sandbox_snapshot_name` は無視されます。 |
| `sandbox_template_name` | `str \| None` | `None` | 新しいブラウザサンドボックスを作成するためのサンドボックステンプレートリソース名（`projects/{project}/locations/{location}/reasoningEngines/{id}/sandboxEnvironmentTemplates/{id}`）。親 Agent Runtime を自動的に抽出し、`sandbox_snapshot_name` より優先されます。 |
| `sandbox_snapshot_name` | `str \| None` | `None` | 保存されたブラウザサンドボックスの状態を復元するためのサンドボックススナップショットリソース名（`projects/{project}/locations/{location}/reasoningEngines/{id}/sandboxEnvironmentSnapshots/{id}`）。親 Agent Runtime を自動的に抽出します。 |
| `sandbox_ttl_seconds` | `int` | `3600` | インスタンスに保持される設定済み TTL 値（秒単位）。ADK Python `v2.16.0` 時点では、`AgentEngineSandboxComputer` はサンドボックス作成時にこのパラメータを転送しないため、サービスのデフォルト TTL が適用されます。 |
| `search_engine_url` | `str` | `"https://www.google.com"` | エージェントが `search` ツールを呼び出したときに開く URL。 |
| `vertexai_client` | `agentplatform.Client \| None` | `None` | 事前構成済みの Agent Platform クライアント。`None` の場合、ADK は `project_id` と `location` から遅延作成します。 |

## 制限事項 {#limitations}

- **環境インスタンスごとの共有シェルサンドボックス**: 各 `AgentEngineEnvironment` インスタンスは
  1 つのサンドボックスを所有するため、そのインスタンスを使用するすべてのセッションが同じファイルシステムを共有します。
  ファイルを分離する必要がある場合は、ユーザーまたはセッションごとに別の環境インスタンスを作成してください。
- **ファイルサイズと出力の制限**: `write_file()` メソッドは、64 MiB を超えるファイルに対して
  `ValueError` を発生させます。サンドボックスサービスは約 2 MB を超えるコマンドレスポンスを拒否するため、
  大きなコマンド出力はファイルにリダイレクトしてください。
- **コールドスタートのレイテンシ**: 新規作成または再開されたシェルサンドボックスに送信される最初のコマンドには、
  ルーティングの初期化に伴う追加の遅延が発生します。後続のコマンドではこの初期化オーバーヘッドは発生しません。
- **一時停止中も TTL が適用**: 一時停止中のシェルサンドボックスでも有効期限（TTL）はカウントされます。
  環境が所有するサンドボックスが一時停止中に期限切れになった場合、次回の `initialize()` 呼び出しは
  警告をログに記録し、新しい空のサンドボックスを作成します。
- **デフォルトのシェルサンドボックスでのアウトバウンドインターネット制限**: デフォルトのシェルサンドボックスには
  インターネットアクセスがないため、スクリプトは実行時に外部データをダウンロードしたり、公開レジストリからパッケージをインストールしたりできません。
- **Computer Use サンドボックスの制約**: `AgentEngineSandboxComputer` の画面サイズは
  `1280x720` に固定されており、インメモリ（in-memory）のセッションとサンドボックスのマッピングは
  サーバープロセスあたり最大 1,024 セッションを保持します。マルチインスタンスのデプロイメントでは、
  別のサーバーインスタンスが同じセッションに対して別のサンドボックスを作成します。
  各ツール呼び出しの前に `prepare()` がセッションをバインドできるよう、必ず `ComputerUseToolset` を通じて
  `AgentEngineSandboxComputer` を操作してください。
  `sandbox_name` を設定する（BYOS モード）と、そのインスタンスを使用するすべてのセッションが同じブラウザ状態
  （Cookie やログイン済みセッションなど）を共有するため、信頼できないユーザーや異なるユーザー間で
  固定の `sandbox_name` を共有しないでください。

## その他のリソース

- [ADK 用 Environment Toolsets](/ja/integrations/environment-toolset/)
- [ADK 用 Gemini API Computer Use ツール](/ja/integrations/computer-use/)
- [ADK 用 Agent Runtime Code Execution ツール](/ja/integrations/code-exec-agent-runtime/)
- [Agent Runtime の概要](https://cloud.google.com/vertex-ai/generative-ai/docs/agent-engine/overview)
- [Agent Runtime Code Execution の概要](https://cloud.google.com/vertex-ai/generative-ai/docs/agent-engine/code-execution/overview)
- [ADK Python `google.adk.integrations.vmaas` API リファレンス](/ja/api-reference/python/google-adk.html#module-google.adk.integrations.vmaas)
- [AgentEngineEnvironment サンプルエージェント（Python）](https://github.com/google/adk-python/tree/main/contributing/samples/environment_and_skills/agent_engine_environment)
- [AgentEngineSandboxComputer サンプルエージェント（Python）](https://github.com/google/adk-python/tree/main/contributing/samples/integrations/sandbox_computer_use)
