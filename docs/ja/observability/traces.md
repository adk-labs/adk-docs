# エージェントアクティビティトレース

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v1.17.0</span><span class="lst-go">Go v1.0.0</span><span class="lst-java">Java v0.6.0</span><span class="lst-kotlin">Kotlin v0.1.0</span>
</div>

Agent Development Kit (ADK) は、リクエストがエージェントのアーキテクチャを通過する際のエンドツーエンドのプロセスを視覚化するのに役立つ分散トレース機能を提供します。メトリクスはプロセスにかかった「時間」を示し、ログは「何が起こった」かを示しますが、トレースはこれらのイベントを結び付けて、時間が費やされた正確な「場所」と、LLM 推論、ツール呼び出し、外部 API の間の階層関係を示します。

## トレース哲学

ADK のトレースへのアプローチは、既存の可観測性スタックとのシームレスな統合を保証するために、標準プロトコルに基づいて構築されています。

* **OpenTelemetry セマンティック規則:** ADK は OpenTelemetry (OTel) [Semantic Conventions for GenAI](https://github.com/open-telemetry/semantic-conventions/blob/main/docs/gen-ai/gen-ai-agent-spans.md) を実装します。これにより、トレース スパンと属性が標準の予測可能な名前で記録されるようになります。
* **OTLP ワイヤ形式:** ADK は標準の OTLP 形式を使用してデータを送信し、トレースが OTel 互換のバックエンド (例: Google Cloud Trace、Jaeger、Grafana Tempo、Datadog) にシームレスに統合されるようにします。
* **階層的な視覚化:** トレースは「スパン」に編成されます。エージェントの実行はルート スパンであり、これには LLM 操作の子スパンが含まれ、さらにツール実行の子スパンが含まれる場合もあります。これにより、エージェントの推論ループの明確な「ウォーターフォール」ビューが作成されます。
* **コンテキストの伝播:** ADK は、プロセス境界を越えてトレース コンテキストを自動的に渡し、エージェントがツール経由で外部マイクロサービスを呼び出す場合、そのサービスのスパンがエージェントのルート トレースにリンクされるようにします。

## トレーススキーマ

トレースが有効な場合、ADK はエージェントの OpenTelemetry GenAI セマンティック規則に従ってキー操作を自動的に計測します。典型的なトレース ウォーターフォールには次のスパンが含まれます。

| スパン名 | タイプ | 説明 | 主要な属性 |
| :--- | :--- | :--- | :--- |
| **[`invoke_agent {agent.name}`](https://github.com/open-telemetry/semantic-conventions/blob/main/docs/gen-ai/gen-ai-agent-spans.md#invoke-agent-client-span)** | クライアント/内部スパン | リモート サービスまたはローカルでの GenAI エージェントの呼び出しについて説明します。エージェント対話のライフサイクルを表します。| `gen_ai.operation.name`, `gen_ai.agent.name`, `gen_ai.agent.description`, `gen_ai.conversation.id` |
| **[`invoke_workflow {workflow.name}`](https://github.com/open-telemetry/semantic-conventions/blob/main/docs/gen-ai/gen-ai-agent-spans.md#invoke-workflow-span)** | 子スパン | 複数ステップのエージェントワークフローの呼び出しについて説明します。 | `gen_ai.operation.name`, `gen_ai.workflow.name`, `gen_ai.conversation.id`, `gen_ai.workflow.nested` (ネストされたワークフローのみ) |
| **[`execute_tool {tool.name}`](https://github.com/open-telemetry/semantic-conventions/blob/main/docs/gen-ai/gen-ai-agent-spans.md#execute-tool-span)** | 子スパン | GenAI システムによって要求された特定のツールまたは関数呼び出しの実行を表します。| `gen_ai.operation.name`, `gen_ai.tool.name`, `gen_ai.tool.description`, `gen_ai.tool.type`, `gen_ai.tool.call.id`, `error.type` |
| **[`generate_content {model.name}`](https://github.com/open-telemetry/semantic-conventions/blob/main/docs/gen-ai/gen-ai-spans.md)** | 内部スパン | コンテンツを生成するための、(GenAI SDK を介した) 基礎となる言語モデルの呼び出しを表します。リクエストパラメータ、レスポンスの詳細、使用状況メトリクスを追跡します。 | `gen_ai.operation.name`, `gen_ai.system`, `gen_ai.request.model`, `gen_ai.agent.name`, `gen_ai.conversation.id`, `gen_ai.response.finish_reasons`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens` |

## ADK Web でトレースをエクスポートする

`adk web` または `adk api_server` CLI コマンドを使用してエージェントを実行している場合は、トレース エクスポートを構成できます。

### OTLP エクスポート

トレースを OTLP 互換バックエンドにエクスポートするには、標準の OTel 環境変数を設定します。

```bash
export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT="http://your-collector:4318/v1/traces"
adk web path/to/your/agents_dir
```

> **注:** トレースに加えてメトリクスとログを同じエンドポイントに送信したい場合は、一般的な `OTEL_EXPORTER_OTLP_ENDPOINT` 環境変数を設定することもできます。


### Google Cloud エクスポート

Google Cloud Trace へのトレースのエクスポートを有効にするには、`--otel_to_cloud` フラグを使用します。

```bash
adk web --otel_to_cloud path/to/your/agents_dir
```

## プログラムによるセットアップ

アプリケーション コードでプログラム的にトレース エクスポートを構成することもできます。

### OTLP エクスポートのセットアップ

トレースを有効にし、プログラムでスパンを OpenTelemetry Collector にエクスポートするには、次の手順を実行します。

=== "Python"

    ```python
    from google.adk.telemetry.setup import maybe_set_otel_providers
    import os

    os.environ["OTEL_EXPORTER_OTLP_TRACES_ENDPOINT"] = "http://your-collector:4318/v1/traces"
    os.environ["OTEL_SERVICE_NAME"] = "your-adk-agent"
    os.environ["OTEL_RESOURCE_ATTRIBUTES"] = "key1=value1,key2=value2"
    maybe_set_otel_providers()
    ```

    > **注:** ADK Python v1.27.0 以降で `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT` を `SPAN_ONLY` または `SPAN_AND_EVENT` に設定すると、OTLP および Google Cloud Trace へエクスポートされるスパンにプロンプトと応答のコンテンツが含まれる可能性があり、機密データや個人を特定できる情報が含まれることがあります。`true`、`1`、`EVENT_ONLY` の値はログイベントにのみコンテンツを記録します。ライブの `send_data` スパン、OpenTelemetry セマンティック規則のレガシー スキーマ v1 スパン、および v2.13.0 より前のリリースでデフォルト有効のコンテンツキャプチャを無効にするには、`ADK_CAPTURE_MESSAGE_CONTENT_IN_SPANS=false` を設定してください。詳細は [プロンプトコンテンツのキャプチャ](/ja/observability/logging/#capture-prompt-content-in-adk-web) を参照してください。

=== "Go"

    ADK Go ランチャーでエージェントを実行する場合は、このセットアップをスキップしてください。ランチャーは同じ環境変数からプロバイダーを登録し、`-otel_to_cloud` フラグで Google Cloud エクスポートを有効にします。

    それ以外の場合は、ADK Go v2 で `telemetry.New` を呼び出す前に標準の OpenTelemetry 環境変数を設定してください。

    ```go
    package main

    import (
    	"context"
    	"log"
    	"os"
    	"time"

    	"google.golang.org/adk/v2/telemetry"
    )

    func main() {
    	ctx := context.Background()

    	os.Setenv("OTEL_EXPORTER_OTLP_TRACES_ENDPOINT", "http://your-collector:4318/v1/traces")
    	os.Setenv("OTEL_SERVICE_NAME", "your-adk-agent")
    	os.Setenv("OTEL_RESOURCE_ATTRIBUTES", "key1=value1,key2=value2")

    	providers, err := telemetry.New(ctx)
    	if err != nil {
    		log.Fatal(err)
    	}
    	defer func() {
    		shutdownCtx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    		defer cancel()
    		if err := providers.Shutdown(shutdownCtx); err != nil {
    			log.Printf("failed to shut down telemetry: %v", err)
    		}
    	}()
    	providers.SetGlobalOtelProviders()

    	// Create and run your agent here.
    }
    ```

    > **注:** ADK Go v2.3.0 以降で `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT` を `SPAN_ONLY` または `SPAN_AND_EVENT` に設定すると、OTLP および Google Cloud Trace へエクスポートされるスパンにプロンプトと応答のコンテンツが含まれる可能性があり、機密データや個人を特定できる情報が含まれることがあります。`true`、`1`、`EVENT_ONLY` の値はログイベントにのみコンテンツを記録します。詳細は [プロンプトコンテンツのキャプチャ](/ja/observability/logging/#capture-prompt-content-in-adk-web) を参照してください。

=== "Java"

    ADK は `GlobalOpenTelemetry` インスタンスを使用してトレースをエクスポートします。エージェントを起動する前に、OpenTelemetry SDK を構成してグローバルに登録してください。

    ```java
    --8<-- "examples/java/snippets/src/main/java/observability/SetupExample.java:full_example"
    ```

    > **注:** ADK Java v1.14.0 以降では、トレース内の完全なメッセージコンテンツのキャプチャはデフォルトで無効になっています。有効にするには、アプリケーションを起動する前に `ADK_CAPTURE_MESSAGE_CONTENT_IN_SPANS=true` を設定してください（本番環境では慎重に使用してください）。ADK Java v0.6.0–v1.13.0 ではメッセージコンテンツのキャプチャがデフォルトで有効になっているため、機密データがエクスポートされないよう本番環境では明示的に `ADK_CAPTURE_MESSAGE_CONTENT_IN_SPANS=false` を設定してください。

=== "Kotlin"

    ADK は `GlobalOpenTelemetry` インスタンスを使用してトレースをエクスポートします。エージェントを起動する前に、OpenTelemetry SDK を構成してグローバルに登録してください。

    ```kotlin
    --8<-- "examples/kotlin/snippets/observability/SetupExample.kt:full_example"
    ```

### Google Cloud エクスポートのセットアップ

トレースをプログラムで Google Cloud Trace にエクスポートするには:

=== "Python"

    ```python
    from google.adk.telemetry.google_cloud import get_gcp_exporters
    from google.adk.telemetry.setup import maybe_set_otel_providers
    import os

    gcp_exporters = get_gcp_exporters(
      enable_cloud_tracing = True,
    )
    os.environ["OTEL_SERVICE_NAME"] = "your-adk-agent"
    os.environ["OTEL_RESOURCE_ATTRIBUTES"] = "key1=value1,key2=value2"
    maybe_set_otel_providers([gcp_exporters])
    ```

=== "Go"

    `telemetry.New` に `telemetry.WithOtelToCloud(true)` を渡してください。このオプションは Google Cloud へのメトリクスエクスポートも有効にし、Google Cloud の認証情報とプロジェクト ID が必要です。完全な例については [Cloud Trace](/ja/integrations/cloud-trace/#use-telemetry-modules) を参照してください。
