# Web インターフェースの使用

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v0.1.0</span><span class="lst-typescript">TypeScript v0.2.0</span><span class="lst-go">Go v0.1.0</span><span class="lst-java">Java v0.1.0</span><span class="lst-kotlin">Kotlin v0.1.0</span>
</div>

ADK Web インターフェースを使用すると、ブラウザーからエージェントを直接テストできます。このツールは、エージェントを対話型で開発およびデバッグするための簡単な方法を提供します。

![ADK Web Interface](../../assets/adk-web-dev-ui-chat.png)

!!! warning "注意: ADK Web は開発専用です"

    ADK Web は***本番環境へのデプロイでの使用を意図して設計されていません***。
    ADK Web は開発およびデバッグ目的でのみ使用してください。

ADK Web インターフェースの主な機能は次のとおりです。

- **チャット インターフェース**: エージェントにメッセージを送信し、リアルタイムの応答を確認
- **セッション管理**: セッションの作成と切り替え
- **状態の検査**: 開発中にセッション状態を検査および変更
- **イベント履歴**: エージェントの実行中に生成されたすべてのイベントを検査
- **Visual Builder**: ドラッグ＆ドロップのワークフローエディターと AI 搭載アシスタントでエージェントを視覚的に設計（Python のみ、[詳細を見る](/ja/visual-builder/)）

## Web インターフェースの起動

次のコマンドを使用して、ADK Web インターフェースを起動します。

=== "Python"

    ```shell
    adk web
    ```

=== "TypeScript"

    ```shell
    npx adk web
    ```

=== "Go"

    ADK Go では、Web インターフェースはスタンドアロンの CLI ツールではありません。代わりに、ランチャーをエージェントの `main.go` に直接組み込み、実行時に引数を渡します。`full.NewLauncher()` ヘルパーは、Web サーバー、REST API、Web UI を単一のバイナリにバンドルします。

    ```go title="main.go"
    import (
        "google.golang.org/adk/v2/cmd/launcher"
        "google.golang.org/adk/v2/cmd/launcher/full"
    )

    func main() {
        // ... build your agent and config ...
        l := full.NewLauncher()
        if err := l.Execute(ctx, config, os.Args[1:]); err != nil {
            log.Fatalf("Run failed: %v\n\n%s", err, l.CommandLineSyntax())
        }
    }
    ```

    次に、コマンドラインで `web`、`api`、`webui` サブコマンドを渡して Web インターフェースを起動します。

    ```shell
    go run agent.go web api webui
    ```

=== "Java"

      ADK Java では、Web インターフェースと API サーバーが一緒にバンドルされています。

    === "Maven"
        Maven を使用して ADK Web サーバーをコンパイルして実行します。
        ```console
        mvn compile exec:java \
         -Dexec.args="--adk.agents.source-dir=src/main/java/agents --server.port=8000"
        ```

    === "Gradle"
        Gradle を使用する場合、`build.gradle` または `build.gradle.kts` ビルド ファイルの plugins セクションに次の Java プラグインが必要です。

        ```groovy
        plugins {
            id('java')
            // other plugins
        }
        ```
        次に、ビルド ファイルのトップレベル領域に新しいタスクを作成します。

        ```groovy
        tasks.register('runADKWebServer', JavaExec) {
            dependsOn classes
            classpath = sourceSets.main.runtimeClasspath
            mainClass = 'com.google.adk.web.AdkWebServer'
            args '--adk.agents.source-dir=src/main/java/agents', '--server.port=8000'
        }
        ```

        最後に、コマンドラインから次のコマンドを実行します。
        ```console
        gradle runADKWebServer
        ```

=== "Kotlin"

    ADK Kotlin では、Web インターフェースはスタンドアロンの CLI ツールではありません。[Kotlin クイックスタート](/ja/get-started/kotlin/#run-with-web-interface) に示すように `build.gradle.kts` に `google-adk-kotlin-webserver` の依存関係を追加し、`application` プラグインを設定して Web エントリポイントを起動します。

    ```kotlin title="WebMain.kt"
    package com.example.agent

    import com.google.adk.kt.webserver.AdkServerConfig
    import com.google.adk.kt.webserver.dev.AdkDevServer

    fun main() {
        // inMemory() はエージェントローダーとセッションおよびアーティファクトサービスを提供し、
        // 状態をプロセス内に保持します。
        val server = AdkDevServer(AdkServerConfig.inMemory(HelloTimeAgent.rootAgent))

        println("Starting ADK dev server on http://localhost:8080")
        server.start(wait = true)
    }
    ```

    Gradle の `-PmainClass` プロパティで Web エントリポイントを指定し、コマンドラインから Web サーバーを起動します。

    ```console
    gradle run -PmainClass=com.example.agent.WebMainKt
    ```

## 共通オプション

次の表に、Web インターフェースの構成でよく使用されるオプションを示します。

=== "Python"

    | オプション | 説明 | デフォルト |
    |--------|-------------|---------|
    | `--port` | サーバーを実行するポート | `8000` |
    | `--host` | ホスト バインディング アドレス | `127.0.0.1` |
    | `--session_service_uri` | カスタム セッション ストレージ URI | `<agents_dir>/<agent>/.adk/session.db` のエージェントごとの SQLite |
    | `--artifact_service_uri` | カスタム アーティファクト ストレージ URI | `<agents_dir>/<agent>/.adk/artifacts` のエージェントごとのディレクトリ |
    | `--reload/--no-reload` | コード変更時の自動リロードを有効化 | `true` |

=== "TypeScript"

    | オプション | 説明 | デフォルト |
    |--------|-------------|---------|
    | `--port` | サーバーを実行するポート | `8000` |
    | `--host` | ホスト バインディング アドレス | `127.0.0.1` |
    | `--session_service_uri` | カスタム セッション ストレージ URI | インメモリ |
    | `--artifact_service_uri` | カスタム アーティファクト ストレージ URI | ローカル `.adk/artifacts` |
    | `--reload/--no-reload` | コード変更時の自動リロードを有効化 | `true` |

=== "Go"

    オプションは `web`、`api`、`webui` サブコマンドに分割されています。関連するサブコマンド キーワードの後に設定を渡します。

    **`web` サブコマンド フラグ** (`web` の直後に渡す):

    | オプション | 説明 | デフォルト |
    |--------|-------------|---------|
    | `-host` | ホストのバインドアドレス。コンテナ内などすべてのネットワークインターフェースでリッスンする場合は `0.0.0.0` を使用します（ADK Go v2.5.0 以降。それ以前のリリースではデフォルトですべてのインターフェースでリッスンします）。 | `127.0.0.1` |
    | `-port` | HTTP サーバーのポート | `8080` |
    | `-write-timeout` | HTTP 応答書き込みタイムアウト | `15s` |
    | `-read-timeout` | HTTP リクエスト読み取りタイムアウト | `15s` |
    | `-idle-timeout` | キープアライブ アイドル接続タイムアウト | `60s` |
    | `-shutdown-timeout` | グレースフル シャットダウン待機時間 | `15s` |
    | `-otel_to_cloud` | OpenTelemetry データを GCP にエクスポート | `false` |
    | `-h2c` | 事前知識（prior knowledge）による平文 HTTP/2（h2c）を提供します。信頼できないネットワークには公開しないでください（ADK Go v2.2.0 以降）。 | `false` |
    | `-max_request_body_size` | 最大リクエストボディサイズ（バイト単位、ADK Go v2.5.0 以降）。 | 10 MiB |

    **`api` サブコマンド フラグ** (`api` の後に渡す):

    | オプション | 説明 | デフォルト |
    |--------|-------------|---------|
    | `-webui_address` | ブラウザーから見た ADK Web インターフェースの CORS 許可オリジン。ADK Go v2.5.0 以降では、REST API はその他のクロスオリジンのブラウザーリクエストも HTTP 403 で拒否します。値 `*` を指定するとすべてのオリジンが許可され、このチェックと DNS リバインディングチェックの両方が無効になるため、公開サービスでは使用しないでください。 | `localhost:8080` |
    | `-path_prefix` | REST API の URL パス プレフィックス | `/api` |
    | `-sse-write-timeout` | SSE (ストリーミング) 応答のタイムアウト | `120s` |
    | `-trace_capacity` | 保持する最大インメモリ トレース数 | `10000` |
    | `-include_debug_api` | Web インターフェースの Traces パネルおよびエージェント構造パネルに必要なデバッグトレース・エージェントグラフのエンドポイントを提供します。本番環境では有効にしないでください（ADK Go v2.3.0 以降）。 | `false` |

    ADK Go v2.5.0 以降では、`-host` と `-webui_address` の値は REST API の DNS リバインディング対策にも使用されます。`-host` がループバックアドレスの場合、REST API は `Host` ヘッダーがループバックアドレスでも `-webui_address` のホストでもないリクエストを HTTP 403 で拒否します。

    **`webui` サブコマンド フラグ** (`webui` の後に渡す):

    | オプション | 説明 | デフォルト |
    |--------|-------------|---------|
    | `-api_server_address` | ブラウザーから見た REST API URL | `http://localhost:8080/api` |

=== "Kotlin"

    Kotlin のオプションは `AdkServerConfig` の設定で構成します。

    **`AdkServerConfig` プロパティ:**

    | プロパティ | 説明 | デフォルト |
    |----------|-------------|---------|
    | `port` | サーバーを実行するポート (`AdkServerConfig.DEFAULT_PORT`) | `8080` |
    | `host` | ホストのバインドアドレス (`AdkServerConfig.DEFAULT_HOST`) | `127.0.0.1` |
    | `sessionService` | セッションストレージの実装（例: `InMemorySessionService`） | 必須（`inMemory()` による `InMemorySessionService`） |
    | `artifactService` | アーティファクトストレージの実装（例: `InMemoryArtifactService`） | 必須（`inMemory()` による `InMemoryArtifactService`） |
    | `appLoader` | 提供する `App` インスタンスを供給するローダー（例: `InMemoryAppLoader`） | 必須（`inMemory()` による `InMemoryAppLoader`） |
    | `captureMessageContent` | Dev UI のトレースビューに表示できるように、テレメトリスパンにプロンプトと応答のコンテンツを記録します（ローカル開発専用） | `false` |
    | `webUiEnabled` | Development UI をマウントするかどうか。`adk.web.ui.enabled` JVM システムプロパティ（`true`/`false`）でオーバーライドされます | `AdkDevServer` では `true` |
    | `allowOrigins` | 同一オリジンリクエストに加えて許可するクロスオリジンのブラウザーオリジン（リテラルオリジン、`"*"`、または `"regex:<pattern>"`）。信頼できるローカル開発環境以外では `"*"` の使用を避けてください | `emptyList()` |
    | `allowRemoteRequests` | 非ループバックのピアおよびプロキシ経由・トンネル経由のリクエストを許可するかどうか。`AdkDevServer` は `host` を広げてもデフォルトでリモートからの呼び出しを拒否します | `AdkDevServer` では `false` |


## 使用状況テレメトリ

ADK Web UI は、機能の採用状況を理解し、使いやすさの問題を発見し、全体的な開発者エクスペリエンスを向上させるために、匿名の使用状況テレメトリ データを収集します。データ収集は、明示的に有効にすることを選択するまで、デフォルトでオフ (OFF) になっています。

Web UI の画面右上にあるユーザー アイコン (User Settings) に移動することで、いつでも使用状況テレメトリを有効または無効にできます。この設定は、ローカル マシンの `~/.adk/config.json` に保存されている単一の統一された設定を更新します。必要に応じて、このファイルを直接編集して `telemetry` 属性を `false` に設定することにより、データ収集を手動で非アクティブ化することもできます。

```json
{
  "telemetry": false
}
```

**収集されるデータ**

有効にすると、Web UI テレメトリは次の標準ページ イベントと機能の操作をキャプチャします。

- **標準ナビゲーション**: ページ ビュー、セッションの開始、アクティブなセッションの継続時間。
- **環境**: ADK バージョンとランタイム言語。
- **機能の使用**: ビルダー モード機能の使用、エージェント チャットの使用、実行トレースまたはイベント ログ ビューアの切り替え、評価セットの作成、エージェント構造グラフ ビューのクリック。

**収集されないデータ**

Web UI は、機密データ、プライベート データ、または個人データを収集しません。具体的には以下が含まれます。

- エージェントのプロンプト、システム指示、または LLM 応答のコンテンツ。
- ユーザー認証情報、ユーザー名、API キー、OAuth トークン、またはシークレット。
- Google Cloud プロジェクト ID または Cloud アカウントの詳細。
- 個人を特定できる情報 (PII)。
