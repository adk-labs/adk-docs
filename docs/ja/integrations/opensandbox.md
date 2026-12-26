---
catalog_title: OpenSandbox
catalog_description: 永続的なリモートサンドボックスワークスペースでコマンドを実行し、ファイルを編集します
catalog_icon: /integrations/assets/adk.png
catalog_tags: ["code"]
---

# ADK 用 OpenSandbox 環境

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v2.13.0</span><span class="lst-preview">試験運用中</span>
</div>

***OpenSandboxEnvironment*** クラスは、Agent Development Kit（ADK）エージェントを
[OpenSandbox](https://open-sandbox.ai) サンドボックスに接続し、ローカル環境で
直接操作する代わりに、分離されたサンドボックスワークスペースでシェルコマンドを
実行したり、ファイルを読み書きしたりできるようにします。ワークスペースは
複数のエージェントリクエストにまたがって保持されるため、環境がサンドボックスを
閉じるまで、エージェントが作成したファイルやインストールしたパッケージを
引き続き利用できます。
OpenSandbox は、Docker 上のローカル環境や Kubernetes クラスターなどのリモート
デプロイメントとして自身でホストするサンドボックスランタイムです。分離レベルは、
OpenSandbox サーバーのデプロイおよび設定方法によって異なります。

***OpenSandboxEnvironment*** は、ファイル操作やコマンド実行用のエージェントツールを
提供する [Environment Toolset](/ja/integrations/environment-toolset/) と組み合わせて
使用します。

!!! example "試験運用版"
    OpenSandbox 環境機能は試験運用版リリースです。
    制限事項がある場合があり、本番環境での使用は推奨されません。
    フィードバックを共有するには、
    [Issue を作成してください](https://github.com/google/adk-python/issues/new?template=feature_request.md)。

## ユースケース

-   **サンドボックスで生成コードを実行:** AI が生成したコードをローカル環境で直接
    実行することなく、スクリプトを作成・実行して実際の出力を報告します。
-   **データファイルの操作:** データファイルを作成し、サンドボックス内のスクリプトで
    処理します。
-   **ランタイムの制御:** ワークスペースのコンテナイメージ、環境変数、ネットワーク
    ポリシーを選択します。

## 前提条件

-   OpenSandbox サーバー。Docker でローカルサーバーを実行する方法については、
    [OpenSandbox スタートガイド](https://github.com/opensandbox-group/OpenSandbox#getting-started)を
    参照してください。ローカルサーバーはデフォルトで `localhost:8080` で待機します。
-   リモートの OpenSandbox デプロイメントを使用する場合は、サーバードメインと API キー。

## インストール

`opensandbox` extra を指定して ADK をインストールします。

```bash
pip install "google-adk[opensandbox]"
```

リモートの OpenSandbox デプロイメントを使用する場合は、ドメインと API キーを
環境変数として設定します。`localhost:8080` のローカルサーバーではこれらの設定は
不要です。

```bash
export OPEN_SANDBOX_DOMAIN="https://sandbox.example.com"
export OPEN_SANDBOX_API_KEY="your-api-key"
```

エージェントは各サンドボックスの実行エンドポイントにも到達できる必要があります。
別マシン上の Docker ベースサーバーのように、エージェントホストから到達できない
エンドポイントが返される場合は、サーバーの ingress を設定するか、サーバー経由で
ルーティングする接続設定を渡してください。

```python
from google.adk.integrations.opensandbox import OpenSandboxEnvironment
from opensandbox.config import ConnectionConfig

environment = OpenSandboxEnvironment(
    connection_config=ConnectionConfig(
        domain="sandbox.example.com",
        api_key="your-api-key",
        protocol="https",
        use_server_proxy=True,
    ),
)
```

`protocol="https"` を明示的に設定してください。ドメイン内のスキームは
ライフサイクル API にのみ適用され、サンドボックスエンドポイントには適用されません。

## エージェントでの使用

***OpenSandboxEnvironment*** インスタンスを指定した ***EnvironmentToolset*** を
エージェントのツールに追加します。デフォルトでは、エージェントがツールセットを
初めて使用するときに `python:3.11` イメージからサンドボックスが作成され、
ツールセットが閉じられるとサンドボックスは破棄されます。

```python
from google.adk.agents import Agent
from google.adk.integrations.opensandbox import OpenSandboxEnvironment
from google.adk.tools.environment import EnvironmentToolset

root_agent = Agent(
    model="gemini-flash-latest",
    name="opensandbox_coding_agent",
    instruction="""
    You are a coding assistant. Work only through the environment tools,
    which run inside an OpenSandbox workspace. Write the smallest
    script needed to solve the request, run it, and use its actual output
    in your answer. If a command fails, read stderr, fix the problem, and
    retry.
    """,
    tools=[
        EnvironmentToolset(
            environment=OpenSandboxEnvironment(
                image="python:3.11",
                timeout=300,
            ),
        ),
    ],
)
```

完全な実装については、
[OpenSandbox 環境サンプル](https://github.com/google/adk-python/tree/main/contributing/samples/environment_and_skills/opensandbox_environment)を
参照してください。

### エージェントで試す

エージェントとの対話セッションで、次のプロンプトを試してください。

```none
Write a Python script that prints the first 20 Fibonacci numbers,
run it, and report the output.
```

エージェントはサンドボックスワークスペースにスクリプトを書き込み、***Execute***
ツールで実行して、サンドボックスから返された出力を報告します。

## 利用可能なツール

***EnvironmentToolset*** は、サンドボックスワークスペース上で動作する次のツールを
エージェントに提供します。

ツール | 説明
---- | -----------
`Execute` | サンドボックス内でシェルコマンドを実行します
`ReadFile` | サンドボックスからファイルを読み込みます
`WriteFile` | サンドボックスにファイルを作成または上書きします
`EditFile` | サンドボックス内の既存ファイルを編集します

## サンドボックスのライフサイクル管理

サンドボックスの有効期間と所有権の設定方法によって、コマンド間やエージェント停止後に
エージェントのワークスペース状態が保持されるかどうかが決まります。

### サンドボックスの有効期間

`timeout` パラメータは、環境が作成するサンドボックスの有効期間を秒単位で設定します。
デフォルトは 300 秒、最小値は 60 秒です。エージェントが各コマンドを実行する前に
環境が有効期間を更新するため、アクティブに使用されているサンドボックスは期限切れに
なりません。ファイルの読み書きでは有効期間は更新されず、期限切れのサンドボックスも
再作成されないため、次のコマンドが実行されるまでファイル操作は失敗します。

コマンドを実行しない期間が過ぎてサンドボックスが期限切れになると、次のコマンドで
新しいサンドボックスが作成されます。新しいサンドボックスには、期限切れになった
サンドボックスのファイルやインストール済みパッケージは含まれません。エージェントが
ワークスペース状態を保持する必要がある場合は、リクエスト間にユーザーが結果を
確認する時間など、想定されるアイドル期間よりも `timeout` を長く設定してください。

### 既存のサンドボックスにアタッチする

ADK の外部で作成・管理しているサンドボックスを再利用するには、`sandbox_id`
パラメータでその ID を渡します。環境は新規作成する代わりにそのサンドボックスに
接続します。ツールセットを閉じると、環境は接続を解放し、サンドボックスを実行したまま
残します。

```python
environment = OpenSandboxEnvironment(sandbox_id="existing-sandbox-id")
```

既存のサンドボックスにアタッチした場合、環境は有効期間の更新や期限切れ後の再作成を
行いません。`image`、`snapshot_id`、`network_policy`、`secure_access` は環境が
サンドボックスを新規作成するときにのみ適用されるため、`sandbox_id` と併用することは
できません。

### ファイルパス

サンドボックス内のエージェントの作業ディレクトリは `/workspace` です。相対ファイルパスは
`/workspace` 配下で解決され、コマンドもそのディレクトリから実行されます。エージェントが
ファイルを書き込む際、存在しない親ディレクトリは環境によって自動的に作成されます。

## 設定

***OpenSandboxEnvironment*** クラスは次のパラメータをサポートしています。

| オプション | 型 | デフォルト | 説明 |
| :--- | :--- | :--- | :--- |
| `image` | `str` または `SandboxImageSpec` | `"python:3.11"` | `snapshot_id` が `None` の場合に新しいサンドボックスで使用するコンテナイメージ。`snapshot_id` とは併用できません。 |
| `snapshot_id` | `str` | `None` | イメージの代わりに新しいサンドボックスを作成するためのスナップショット。 |
| `sandbox_id` | `str` | `None` | 新規作成する代わりにアタッチする既存サンドボックスの ID。 |
| `timeout` | `int` | `300` | 環境が作成するサンドボックスの有効期間（秒）。60 以上である必要があります。 |
| `ready_timeout` | `float` | `30` | サンドボックスの作成または接続時に、準備完了を待機する最大秒数。 |
| `env_vars` | `dict[str, str]` | `None` | 新しいサンドボックスと各コマンドに適用する環境変数。 |
| `metadata` | `dict[str, str]` | `None` | 新しいサンドボックスに追加するメタデータ。 |
| `connection_config` | `ConnectionConfig` | `None` | OpenSandbox SDK の接続設定。省略すると `OPEN_SANDBOX_DOMAIN` と `OPEN_SANDBOX_API_KEY` を読み込みます。ドメインにスキームが含まれる場合を除き、ドメインが未設定または `localhost`、`127.0.0.1`、`::1` の場合は HTTP を、それ以外のホストでは HTTPS を使用します。 |
| `network_policy` | `NetworkPolicy` | `None` | 新しいサンドボックスのネットワークポリシー。 |
| `secure_access` | `bool` | `False` | 新しいサンドボックスで OpenSandbox のセキュアアクセスモードを有効にするかどうか。詳細は [OpenSandbox ドキュメント](https://open-sandbox.ai)を参照してください。 |

次の例では、カスタム環境変数と長めの有効期間を指定してサンドボックスを作成します。

```python
environment = OpenSandboxEnvironment(
    image="python:3.11",
    timeout=900,
    env_vars={"LOG_LEVEL": "DEBUG"},
)
```

## 制限事項

-   環境が作成したサンドボックスが期限切れになると、代替のサンドボックスは空の状態で
    起動します。期限切れのサンドボックス内のファイルとインストール済みパッケージは
    失われます。
-   ***Execute*** ツールは 30 秒を超えて実行されるコマンドを停止します。大規模な
    パッケージインストールなど時間のかかるコマンドはタイムアウトする場合があります。
-   作業ディレクトリは `/workspace` に固定されています。

## その他のリソース

-   [Environment Toolset](/ja/integrations/environment-toolset/): 環境内でエージェントが
    利用できるツールと、カスタム環境を構築する方法を確認できます。
-   [OpenSandbox ドキュメント](https://open-sandbox.ai): OpenSandbox サーバーの
    セットアップとデプロイ方法を確認できます。
