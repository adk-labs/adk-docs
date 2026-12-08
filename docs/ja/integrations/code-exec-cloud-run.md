---
catalog_title: Cloud Run Sandbox
catalog_description: 分離されたコンテナサンドボックス内で生成された Python コードを実行します
catalog_icon: /integrations/assets/gemini-spark.svg
catalog_tags: ["code", "google"]
---

# ADK 向け Cloud Run Sandbox ツール

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v2.7.0</span><span class="lst-preview">Preview</span>
</div>

Agent Development Kit（ADK）Python の `CloudRunSandboxCodeExecutor` クラスは、デプロイされた Cloud Run コンテナ内の [Cloud Run サンドボックス](https://docs.cloud.google.com/run/docs/code-execution) でモデルが生成した Python コードを実行します。各サンドボックスはエージェントコンテナと同じ第 2 世代 Cloud Run インスタンス内で実行されるため、実行ごとに個別の仮想マシンやクラスターをプロビジョニングする必要はありません。

!!! example "プレビュー"

    Cloud Run サンドボックス統合はプレビューリリースであり、Cloud Run サンドボックスもプレビュー段階です。この機能には制限がある可能性があり、本番環境での使用は推奨されません。詳細は、Google Cloud の[リリース ステージ](https://cloud.google.com/products#product-launch-stages)を参照してください。

## ユースケース

- **分離された計算およびデータ処理**: デフォルトでホストコンテナの書き込み可能なファイルシステム、環境変数、および Google Cloud メタデータサーバーから分離されたサンドボックス内で、生成された Python の計算、変換、およびスクリプトを実行します。
- **Cloud Run 上のインスタンス内エージェントコード実行**: 個別の Google Kubernetes Engine（GKE）クラスターやリモートサンドボックスインフラストラクチャを管理することなく、Cloud Run にデプロイされたエージェントと並行して生成されたコードを直接実行します。
- **構成可能なネットワークエグレス（egress）**: コード実行中のアウトバウンドネットワークトラフィックをデフォルトでブロックするか、ワークフローが外部エンドポイントに到達する必要がある場合にのみエグレスをオプトインします。

## 前提条件

- `google-adk` 経由でインストールされた ADK Python v2.7.0 以降および Python 3.11 以降。
- Cloud Run が有効になっており、[gcloud CLI](https://docs.cloud.google.com/sdk/docs) がインストールおよび設定されている Google Cloud プロジェクト。`--with_cloud_run_sandbox` を使用する場合は、`gcloud components install beta` を実行して `beta` コンポーネントをインストールしてください。
- ADK コマンドラインインターフェース（CLI）の `--with_cloud_run_sandbox`、または `gcloud beta run deploy` の `--sandbox-launcher` を使用して、サンドボックスランチャーを有効にした Cloud Run サービスへのデプロイ。

## インストール

コアの ADK パッケージをインストールします。`CloudRunSandboxCodeExecutor` クラスには追加のパッケージは不要です。

```bash
pip install google-adk
```

## エージェントでの使用

エージェントの `code_executor` フィールドに `CloudRunSandboxCodeExecutor` を設定し、サンドボックスランチャーを有効にして Cloud Run にエージェントをデプロイします。

### エージェントの設定

`CloudRunSandboxCodeExecutor` を設定するエージェントモジュール（`my_agent/agent.py` など）を作成します。

```python
from google.adk.agents import Agent
from google.adk.integrations.cloud_run import CloudRunSandboxCodeExecutor

root_agent = Agent(
    model="gemini-flash-latest",
    name="cloud_run_sandbox_agent",
    instruction=(
        "You are a helpful assistant that writes and executes Python code to "
        "solve problems and answer questions. Print the output of your code so "
        "you can verify the result before replying."
    ),
    code_executor=CloudRunSandboxCodeExecutor(
        timeout_seconds=120,
        allow_egress=False,
    ),
)
```

### Cloud Run へのデプロイ

`--with_cloud_run_sandbox` を指定して ADK CLI でエージェントをデプロイします。このフラグを設定すると、ADK Python は `--sandbox-launcher` を付けて `gcloud beta run deploy` を実行し、Cloud Run 第 2 世代実行環境にデプロイして、コンテナ内の `/usr/local/gcp/bin/sandbox` に `sandbox` バイナリをマウントします。

```bash
adk deploy cloud_run \
  --project=$GOOGLE_CLOUD_PROJECT \
  --region=$GOOGLE_CLOUD_LOCATION \
  --service_name=my-sandbox-agent \
  --with_cloud_run_sandbox \
  ./my_agent
```

ADK CLI の代わりに `gcloud` で独自のコンテナイメージを直接デプロイする場合は、`gcloud beta run deploy` コマンドに `--sandbox-launcher` を含めてください。すべてのデプロイオプションについては、[Cloud Run へのデプロイ](/ja/deploy/cloud-run/) および [Cloud Run サービスのサンドボックスの構成](https://docs.cloud.google.com/run/docs/configuring/services/sandboxes) を参照してください。

## 仕組み

モデルが Python コードブロックを出力すると、ADK Python はコードを抽出して `CloudRunSandboxCodeExecutor.execute_code` を呼び出します。

1. **ワンショット（one-shot）サンドボックス起動**: ADK Python は、`sys.executable` から取得した現在のプロセスの Python 実行可能ファイルパスを指定して `<sandbox_bin> do` を呼び出し（`allow_egress=True` の場合は `--allow-egress` を追加）、生成された Python コードを標準入力経由でパイプします。
2. **分離された実行**: Cloud Run は、ホストコンテナのルートファイルシステムを読み取り専用としてマウントした一時的なサンドボックス内で Python インタープリターを実行するため、コンテナイメージにインストールされているのと同じ Python ランタイムとパッケージを実行コードから利用できます。
3. **出力のキャプチャとクリーンアップ**: ADK Python は `stdout`、フィルタリングされた `stderr`、およびプロセスの `exit_code` を `CodeExecutionResult` にキャプチャし、実行が完了すると Cloud Run がサンドボックスを破棄します。実行時間が `timeout_seconds` を超えた場合、ADK Python はサンドボックスプロセスを終了し、タイムアウトエラーまたはキャプチャされた `stderr` とともに部分的な出力を返します。

## 設定

以下のパラメータを使用して `CloudRunSandboxCodeExecutor` を設定します。`error_retry_attempts` やコードブロックの区切り文字などの継承されたベースオプションについては、[`CloudRunSandboxCodeExecutor` API リファレンス](/ja/api-reference/python/google-adk.html#google.adk.integrations.cloud_run.CloudRunSandboxCodeExecutor)を参照してください。

| オプション | 型 | デフォルト | 説明 |
| :--- | :--- | :--- | :--- |
| `sandbox_bin` | `str` | `"/usr/local/gcp/bin/sandbox"` | コンテナ内の Cloud Run `sandbox` CLI バイナリへの絶対パス。 |
| `allow_egress` | `bool` | `False` | `True` の場合、`sandbox do` に `--allow-egress` を渡し、実行されるコードがアウトバウンドネットワークリクエストを行えるようにします。ワークフローでネットワークアクセスが必要な場合を除き、`False` のままにしてください。 |
| `timeout_seconds` | `int \| None` | `300` | 1 回のコード実行に対する実時間（ウォールクロック）タイムアウト（秒）。このオプションを `None` に設定すると無期限に待機するため、信頼できないコードや生成されたコードには推奨されません。 |

!!! warning "信頼できないコードに対するセキュリティ上の考慮事項"

    `allow_egress=True` を有効にすると、生成されたコードが外部ホストや、Cloud Run サービスからアクセス可能な内部 VPC エンドポイントに到達できるようになります。また、サンドボックスはホストコンテナのルートファイルシステムを読み取り専用としてマウントするため、コンテナファイルシステム上のファイルにシークレットや認証情報を保存しないでください。詳細は、Cloud Run の[信頼できないコードのセキュリティ境界](https://docs.cloud.google.com/run/docs/code-execution#security-boundaries-for-untrusted-code)を参照してください。

## 制限事項

- **Cloud Run ランタイムが必須**: `CloudRunSandboxCodeExecutor` クラスは Cloud Run が提供するローカルのゲスト `sandbox` バイナリを呼び出すため、ローカルワークステーションからリモートでコードを実行することはできません。
- **ステートレス実行のみ**: 各コードブロックは新しい一時サンドボックスで実行されます。変数、インポート、一時ファイルは実行間で保持されません。`stateful=True` を設定すると `ValueError` が発生します。
- **自動データファイル最適化の非対応**: `optimize_data_file=True` を設定すると `ValueError` が発生します。
- **キャプチャされる出力ファイルなし**: `CloudRunSandboxCodeExecutor` クラスは常に空の `output_files` リストを返します。エージェントが結果を読み取れるように、`stdout` に結果を出力してください。
- **共有コンテナリソース**: サンドボックスは Cloud Run コンテナインスタンスに割り当てられた CPU とメモリを共有します。エージェントと同時実行されるサンドボックスの両方をカバーできるよう、サービスの CPU とメモリ制限を適切に設定してください。

## 関連リソース

- [Cloud Run へのデプロイ](/ja/deploy/cloud-run/)
- [Cloud Run でのコード実行](https://docs.cloud.google.com/run/docs/code-execution)
- [Cloud Run サービスのサンドボックスの構成](https://docs.cloud.google.com/run/docs/configuring/services/sandboxes)
- [ADK 向け Agent Runtime Code Execution ツール](/ja/integrations/code-exec-agent-runtime/)
- [ADK 向け GKE Code Executor ツール](/ja/integrations/gke-code-executor/)
- [ADK Python `CloudRunSandboxCodeExecutor` API リファレンス](/ja/api-reference/python/google-adk.html#google.adk.integrations.cloud_run.CloudRunSandboxCodeExecutor)
