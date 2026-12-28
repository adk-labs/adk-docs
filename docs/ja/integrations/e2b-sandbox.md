---
catalog_title: E2B Sandbox
catalog_description: リモート環境でコマンドの実行、ファイル管理、パッケージのインストールを行います
catalog_icon: /integrations/assets/toolbox.svg
catalog_tags: ["code"]
---

# ADK 向け E2B サンドボックス

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v2.16.0</span>
</div>

`E2BEnvironment` クラスは、アイドル期限切れまたは `close()` が呼び出されるまで複数のターンにまたがって状態が保持される、[E2B](https://e2b.dev/) サンドボックスを利用したリモートワークスペースを提供します。このクラスは Agent Development Kit（ADK）の `BaseEnvironment` インターフェースを実装しているため、エージェントはローカルホストのファイルシステムから分離されたリモート Linux サンドボックス内でシェルコマンドを実行し、ファイルの読み書きを行い、必要なソフトウェアを動的にインストールできます。サンドボックスの分離を提供するのは ADK ではなく E2B です。

通常、一般的なファイル操作やシェルワークフローでは `E2BEnvironment` を [EnvironmentToolset](/ja/integrations/environment-toolset/) に渡し、スキルスクリプトをリモートで実行する場合は [SkillToolset](/ja/skills/) に渡します。

## ユースケース

- **リモートコード実行**: 信頼できないスクリプトやモデルが生成したスクリプト、シェルコマンドをローカルマシンではなくリモート E2B サンドボックス内で実行します。サンドボックスの分離を提供するのは ADK ではなく E2B です。`Execute` は確認プロンプトなしでコマンドを実行するため、E2B のドキュメントを確認して分離モデルとネットワークアクセスがセキュリティ要件を満たしていることを検証し、必要に応じて承認制御を追加してください。
- **必要なパッケージを動的にインストールするデータ分析**: 実行時にデータセットをダウンロードし、`pip install` や `apt install` などで Python パッケージやシステムパッケージをインストールして、アクティブな間はターンをまたいで状態が保持されるワークスペースで分析スクリプトを実行します。
- **リモートスキルスクリプトの実行**: `E2BEnvironment` と `SkillToolset` を組み合わせて、スキルリソースをリモートサンドボックスに配置し、同梱されたスクリプトを実行します。

## 前提条件

- Python 3.11 以降。
- [E2B](https://e2b.dev/) アカウントおよび [E2B Console](https://console.e2b.dev/?tab=keys) で取得した API キー。
- `GOOGLE_API_KEY` に設定された Gemini API キーなど、モデル認証情報が構成された ADK プロジェクト。

!!! note "サードパーティサービス"
    `E2BEnvironment` クラスは、コマンド、ファイルの内容、配置されたスキルリソース、および設定された `env_vars` を E2B の外部サービスに送信します。これらのデータは E2B の利用規約およびプライバシーポリシーに従って処理されます。

## インストール

`e2b` extra とともに ADK をインストールします。

```bash
pip install "google-adk[e2b]"
```

ソースコードに `api_key` をハードコードせず、`E2B_API_KEY` 環境変数に E2B API キーをエクスポートして、`E2BEnvironment` が自動的に認証できるようにしてください。

```bash
export E2B_API_KEY="e2b_your_api_key"
```

## エージェントでの使用

エージェントのワークフローで `E2BEnvironment` をツールセットに接続するか、非同期コードで直接管理します。

### EnvironmentToolset で使用する

`E2BEnvironment` インスタンスを `EnvironmentToolset` に渡すことで、エージェントがリモートサンドボックス内でコマンドを実行したりファイルを管理したりできるようになります。

```python
from google.adk.agents import Agent
from google.adk.integrations.e2b import E2BEnvironment
from google.adk.tools.environment import EnvironmentToolset

# アイドルタイムアウトを 10 分に設定して環境を構成
environment = E2BEnvironment(timeout=600)

root_agent = Agent(
    model="gemini-flash-latest",
    name="e2b_sandbox_agent",
    instruction=(
        "You have access to a remote Linux sandbox. Use it to download "
        "datasets, install needed Python packages, and run analysis scripts."
    ),
    tools=[EnvironmentToolset(environment=environment)],
)
```

### SkillToolset で使用する

同梱された[スキル](/ja/skills/)スクリプトを E2B サンドボックス内で実行するには、`SkillToolset` に `E2BEnvironment` を渡します。

```python
import pathlib

from google.adk.agents import Agent
from google.adk.integrations.e2b import E2BEnvironment
from google.adk.skills import load_skills_from_dir
from google.adk.tools.skill_toolset import SkillToolset

skills = load_skills_from_dir(pathlib.Path(__file__).parent / "skills")

skill_toolset = SkillToolset(
    skills=skills,
    environment=E2BEnvironment(),
)

root_agent = Agent(
    model="gemini-flash-latest",
    name="e2b_skill_agent",
    instruction=(
        "Use your available skills to complete tasks and execute skill "
        "scripts in the remote sandbox."
    ),
    tools=[skill_toolset],
)
```

### 環境を直接使用する

非同期 Python コードで `BaseEnvironment` のメソッド（`initialize()`、`execute()`、`read_file()`、`read_file_stream()`、`write_file()`、`close()`）および `working_dir` プロパティを使用して、`E2BEnvironment` を直接管理することもできます。操作を実行する前に必ず `initialize()` を呼び出し、完了したら `close()` を呼び出してサンドボックスを終了してください。

```python
import asyncio

from google.adk.integrations.e2b import E2BEnvironment


async def run_in_sandbox() -> None:
    env = E2BEnvironment(image="base", timeout=300)
    await env.initialize()
    try:
        await env.execute("pip install pandas")
        result = await env.execute(
            "python -c 'import pandas; print(pandas.__version__)'"
        )
        print(result.stdout)
    finally:
        await env.close()


asyncio.run(run_in_sandbox())
```

## 利用可能なツール

`E2BEnvironment` を `EnvironmentToolset` に接続すると、ADK はエージェントに次のツールを提供します。

| ツール | 説明 |
| :--- | :--- |
| `Execute` | E2B サンドボックス内でシェルコマンド、インストーラー、スクリプトを実行します。 |
| `ReadFile` | サンドボックスのファイルシステムからファイルの内容を読み取ります。 |
| `EditFile` | 既存のサンドボックスファイル内の指定したテキストを置換します。 |
| `WriteFile` | サンドボックスのファイルシステムにファイルを作成または上書きします。 |

## 構成

次のキーワード専用パラメータを使用して `E2BEnvironment` を構成します。

| オプション | 型 | デフォルト | 説明 |
| :--- | :--- | :--- | :--- |
| `image` | `str` | `"base"` | サンドボックスの作成に使用する E2B テンプレート名または ID。 |
| `timeout` | `int` | `300` | サンドボックスの TTL（有効期間、秒単位）。操作が行われるたびにリセットされます。 |
| `api_key` | `str \| None` | `None` | E2B API キー。省略すると `E2B_API_KEY` 環境変数が使用されます。 |
| `env_vars` | `dict[str, str] \| None` | `None` | サンドボックス内に設定する環境変数。 |

### サンドボックスのライフサイクルとパスの処理

- **自動キープアライブ**: `initialize()` を呼び出すと 1 つのサンドボックスが起動し（`EnvironmentToolset` と `SkillToolset` は環境を使用する最初のツール呼び出しで自動的に呼び出します）、`close()` を呼び出すと停止します。`execute()`、`read_file()`、`read_file_stream()`、`write_file()` を呼び出すたびにサンドボックスの TTL が `timeout` 秒にリセットされるため、作業中にアクティブなワークスペースが期限切れになることはありません。
- **作業ディレクトリとパスの検証**: `working_dir` プロパティは常に `/home/user` です。`read_file()`、`read_file_stream()`、`write_file()` メソッドは、相対パスおよび `/home/user` 配下のパスに対してディレクトリトラバーサルを検証して `ValueError` を送出し、`EnvironmentToolset` はそれをツールエラー応答として返します。`/tmp/data.csv` など `/home/user` 外の明示的な絶対パスは変更されずにそのまま渡されます。パス検証では、サンドボックス内のシンボリックリンクの解決や、`Execute` を通じて実行されるシェルコマンドの制限は行われません。
- **コマンドの実行結果とタイムアウト**: 終了コードが 0 以外のコマンドやタイムアウトしたコマンドは、例外を送出するのではなく `ExecutionResult` を返します。`E2BEnvironment` の `timeout` パラメータはコマンド単位のタイムアウトではなくサンドボックスのアイドル TTL を設定します。`E2BEnvironment.execute()` を直接呼び出す場合のデフォルトは `timeout=None` で、`EnvironmentToolset` の `Execute` ツールは 30 秒のコマンドタイムアウトを強制し、`max_output_chars` によって `stdout` と `stderr` をそれぞれデフォルトで 30,000 文字で切り捨てます。`SkillToolset` はデフォルトで 300 秒の `script_timeout` を使用します。戻り値のフィールドの詳細については、[E2BEnvironment.execute() Python API リファレンス](/api-reference/python/google-adk.html#google.adk.integrations.e2b.E2BEnvironment.execute)をご覧ください。

## 制限事項

- **アイドル期限切れ後の揮発性状態**: サンドボックスが `timeout` 秒を超えてアイドル状態のままになると、E2B によって回収されます。次の操作時に `E2BEnvironment` は警告をログに出力し、構成済みの `image` から新しいサンドボックスを透過的に作成するため、以前にインストールしたパッケージやファイルは失われます。
- **共有環境のスコープ**: `E2BEnvironment` クラスは `BaseEnvironment` から `EnvironmentScope.SHARED` を継承します。同じ `E2BEnvironment` インスタンスを共有するエージェントの実行は、ファイルシステム、実行中のプロセス、`env_vars` を含む 1 つのリモートサンドボックスを共有します。マルチユーザーまたはマルチセッションのデプロイでは、ユーザーまたはセッションごとに個別の `E2BEnvironment` インスタンスを作成し、信頼できないコードやモデルが生成したコードを実行するときは `env_vars` に機密認証情報を渡さないでください。

## 追加リソース

- [ADK 向け Environment Toolset](/ja/integrations/environment-toolset/)
- [ADK エージェント向けスキル](/ja/skills/)
- [E2BEnvironment Python API リファレンス](/api-reference/python/google-adk.html#google.adk.integrations.e2b.E2BEnvironment)
- [E2B 環境サンプルエージェント](https://github.com/google/adk-python/tree/main/contributing/samples/environment_and_skills/e2b_environment)
- [E2B SkillToolset サンプルエージェント](https://github.com/google/adk-python/tree/main/contributing/samples/environment_and_skills/e2b_env_skill_toolset)
- [E2B ドキュメント](https://docs.e2b.dev)
- [GitHub の E2B](https://github.com/e2b-dev/E2B)
- [PyPI の google-adk](https://pypi.org/project/google-adk/)
