# APIサーバーの使用

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v0.1.0</span><span class="lst-typescript">TypeScript v0.2.0</span><span class="lst-go">Go v0.1.0</span><span class="lst-java">Java v0.1.0</span><span class="lst-kotlin">Kotlin v0.1.0</span>
</div>

エージェントをデプロイする前に、意図したとおりに動作するかどうかをテストする必要があります。ADK の API サーバーを使用して、プログラムによるテストや統合のために REST API を通じてエージェントを公開します。

![ADK API Server](../assets/adk-api-server.png)

## APIサーバーの起動

次のコマンドを使用して、ADK API サーバーでエージェントを実行します。

=== "Python"

    ```shell
    adk api_server
    ```

=== "TypeScript"

    ```shell
    npx adk api_server
    ```

=== "Go"

    ADK Go ランチャーをエージェントの `main.go` ファイルに直接組み込みます。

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

    コマンドラインで `web` と `api` サブコマンドを渡して API サーバーを起動します。

    ```shell
    go run agent.go web -port 8000 api
    ```

=== "Java"

    === "Maven"
        Maven で ADK Web サーバーをコンパイルして実行します。
        ```console
        mvn compile exec:java \
         -Dexec.args="--adk.agents.source-dir=src/main/java/agents --server.port=8000"
        ```
    === "Gradle"
        `build.gradle` または `build.gradle.kts` の `plugins` セクションに Java プラグインを追加します。

        ```groovy
        plugins {
            id('java')
            // other plugins
        }
        ```

        ビルドファイルのトップレベルに新しいタスクを作成します。

        ```groovy
        tasks.register('runADKWebServer', JavaExec) {
            dependsOn classes
            classpath = sourceSets.main.runtimeClasspath
            mainClass = 'com.google.adk.web.AdkWebServer'
            args '--adk.agents.source-dir=src/main/java/agents', '--server.port=8000'
        }
        ```

        次のコマンドを実行して API サーバーを起動します。

        ```console
        gradle runADKWebServer
        ```

=== "Kotlin"

    ビルドに ADK Web サーバーライブラリを追加し、エージェントの `main` 関数から `AdkApiServer` を起動します。

    ```kotlin title="build.gradle.kts (add to dependencies)"
    dependencies {
        implementation("com.google.adk:google-adk-kotlin-webserver:2.2.0")
        // ...
    }
    application {
        mainClass.set(
            project.findProperty("mainClass") as? String
                ?: "com.example.agent.MainKt"
        )
    }
    ```

    ```kotlin title="Main.kt"
    import com.google.adk.kt.webserver.AdkApiServer
    import com.google.adk.kt.webserver.AdkServerConfig

    fun main() {
        // ... build your agent, rootAgent ...
        // inMemory() serves rootAgent under its name, keeping session and
        // artifact state in the process.
        AdkApiServer(AdkServerConfig.inMemory(rootAgent, port = 8000)).start(wait = true)
    }
    ```

    たとえば、Gradle の `application` プラグインを使用して main クラスを実行します。

    ```shell
    gradle run
    ```

    ADK Kotlin サーバーは、リクエストでアプリ名として使用されるエージェントの `name` 配下でエージェントを提供します。

このコマンドはローカル Web サーバーを起動し、cURL コマンドを実行したり API リクエストを送信したりしてエージェントをテストできます。通常、サーバーは `http://localhost:8000` で利用できます。

!!! tip "Go と Kotlin のデフォルトポート: 8080"

    ADK Go と ADK Kotlin はどちらも、ポートを指定しない場合はデフォルトでポート `8080` を使用します。

## ローカルテスト

ローカルテストでは、ローカル Web サーバーを起動し、セッションを作成し、エージェントにクエリを送信します。まず、正しい作業ディレクトリにいることを確認してください。

TypeScript の場合は、エージェントプロジェクトディレクトリ自体の中にいる必要があります。

```console
parent_folder/
└── my_sample_agent/  <-- TypeScript の場合はここからコマンドを実行します
    └── agent.py (または Agent.java または agent.ts)
```

**新しいセッションの作成**

API サーバーを実行したまま、新しいターミナルウィンドウまたはタブを開き、以下を使用してエージェントとの新しいセッションを作成します。

```shell
curl -X POST http://localhost:8000/apps/my_sample_agent/users/u_123/sessions \
  -H "Content-Type: application/json" \
  -d '{"sessionId": "s_123", "state": {"key1": "value1", "key2": 42}}'
```

リクエストの内容を確認しましょう。

* `http://localhost:8000/apps/my_sample_agent/users/u_123/sessions`: エージェントフォルダーの名前である `my_sample_agent` に対して、ユーザー ID (`u_123`) の新しいセッションを作成します。`my_sample_agent` は実際のエージェントフォルダー名に、`u_123` は特定のユーザー ID に置き換えることができます。
* `{"sessionId": "s_123", "state": {"key1": "value1", "key2": 42}}`: このリクエストボディでは、任意の `sessionId` とエージェントの任意の初期状態（`state`）を指定します。`sessionId` を省略すると、API サーバーは `400 Bad Request` エラーを返します。

セッションが正常に作成された場合、セッション情報が返されます。出力は次のようになります。

```json
{"id":"s_123","appName":"my_sample_agent","userId":"u_123","state":{"key1":"value1","key2":42},"events":[],"lastUpdateTime":1743711430.022186}
```

!!! info

    まったく同じユーザー ID とセッション ID で複数のセッションを作成することはできません。試行した場合、`{"detail":"Session already exists: s_123"}` のようなレスポンスが返されることがあります。これを修正するには、そのセッション（例: `s_123`）を削除するか、別のセッション ID を選択します。

**クエリの送信**

POST 経由でエージェントにクエリを送信するには、`/run` または `/run_sse` の 2 つのルートがあります。

* `POST http://localhost:8000/run`: すべてのイベントをリストとして収集し、一度にまとめて返します。ほとんどのユーザーに適しています（どちらを使うべきかわからない場合は、こちらを使用することをお勧めします）。
* `POST http://localhost:8000/run_sse`: Server-Sent Events（SSE）としてイベントオブジェクトのストリームを返します。イベントが生成され次第すぐに通知を受け取りたい場合に適しています。`/run_sse` では、`streaming` を `true` に設定してトークンレベルのストリーミングを有効にすることもできます。

**`/run` の使用**

```shell
curl -X POST http://localhost:8000/run \
-H "Content-Type: application/json" \
-d '{
"appName": "my_sample_agent",
"userId": "u_123",
"sessionId": "s_123",
"newMessage": {
    "role": "user",
    "parts": [{
    "text": "Hey whats the weather in new york today"
    }]
}
}'
```

TypeScript では現在、`camelCase` のフィールド名（`appName`、`userId`、`sessionId` など）のみがサポートされています。

`/run` を使用すると、イベントの完全な出力がリストとして一度に表示されます。出力は次のようになります。

```json
[{"content":{"parts":[{"functionCall":{"id":"af-e75e946d-c02a-4aad-931e-49e4ab859838","args":{"city":"new york"},"name":"get_weather"}}],"role":"model"},"invocationId":"e-71353f1e-aea1-4821-aa4b-46874a766853","author":"weather_time_agent","actions":{"stateDelta":{},"artifactDelta":{},"requestedAuthConfigs":{}},"longRunningToolIds":[],"id":"2Btee6zW","timestamp":1743712220.385936},{"content":{"parts":[{"functionResponse":{"id":"af-e75e946d-c02a-4aad-931e-49e4ab859838","name":"get_weather","response":{"status":"success","report":"The weather in New York is sunny with a temperature of 25 degrees Celsius (41 degrees Fahrenheit)."}}}],"role":"user"},"invocationId":"e-71353f1e-aea1-4821-aa4b-46874a766853","author":"weather_time_agent","actions":{"stateDelta":{},"artifactDelta":{},"requestedAuthConfigs":{}},"id":"PmWibL2m","timestamp":1743712221.895042},{"content":{"parts":[{"text":"OK. The weather in New York is sunny with a temperature of 25 degrees Celsius (41 degrees Fahrenheit).\n"}],"role":"model"},"invocationId":"e-71353f1e-aea1-4821-aa4b-46874a766853","author":"weather_time_agent","actions":{"stateDelta":{},"artifactDelta":{},"requestedAuthConfigs":{}},"id":"sYT42eVC","timestamp":1743712221.899018}]
```

**`/run_sse` の使用**

```shell
curl -X POST http://localhost:8000/run_sse \
-H "Content-Type: application/json" \
-d '{
"appName": "my_sample_agent",
"userId": "u_123",
"sessionId": "s_123",
"newMessage": {
    "role": "user",
    "parts": [{
    "text": "Hey whats the weather in new york today"
    }]
},
"streaming": false
}'
```

`streaming` を `true` に設定してトークンレベルのストリーミングを有効にできます。これは、レスポンスが複数のチャンクで返されることを意味し、出力は次のようになります。

```shell
data: {"content":{"parts":[{"functionCall":{"id":"af-f83f8af9-f732-46b6-8cb5-7b5b73bbf13d","args":{"city":"new york"},"name":"get_weather"}}],"role":"model"},"invocationId":"e-3f6d7765-5287-419e-9991-5fffa1a75565","author":"weather_time_agent","actions":{"stateDelta":{},"artifactDelta":{},"requestedAuthConfigs":{}},"longRunningToolIds":[],"id":"ptcjaZBa","timestamp":1743712255.313043}

data: {"content":{"parts":[{"functionResponse":{"id":"af-f83f8af9-f732-46b6-8cb5-7b5b73bbf13d","name":"get_weather","response":{"status":"success","report":"The weather in New York is sunny with a temperature of 25 degrees Celsius (41 degrees Fahrenheit)."}}}],"role":"user"},"invocationId":"e-3f6d7765-5287-419e-9991-5fffa1a75565","author":"weather_time_agent","actions":{"stateDelta":{},"artifactDelta":{},"requestedAuthConfigs":{}},"id":"5aocxjaq","timestamp":1743712257.387306}

data: {"content":{"parts":[{"text":"OK. The weather in New York is sunny with a temperature of 25 degrees Celsius (41 degrees Fahrenheit).\n"}],"role":"model"},"invocationId":"e-3f6d7765-5287-419e-9991-5fffa1a75565","author":"weather_time_agent","actions":{"stateDelta":{},"artifactDelta":{},"requestedAuthConfigs":{}},"id":"rAnWGSiV","timestamp":1743712257.391317}
```
**`/run` または `/run_sse` を使用してbase64エンコードされたファイルでクエリを送信**

```shell
curl -X POST http://localhost:8000/run \
-H 'Content-Type: application/json' \
-d '{
   "appName":"my_sample_agent",
   "userId":"u_123",
   "sessionId":"s_123",
   "newMessage":{
      "role":"user",
      "parts":[
         {
            "text":"Describe this image"
         },
         {
            "inlineData":{
               "displayName":"my_image.png",
               "data":"iVBORw0KGgoAAAANSUhEUgAAAgAAAAIACAYAAAD0eNT6AAAACXBIWXMAAAsTAAALEwEAmpw...",
               "mimeType":"image/png"
            }
         }
      ]
   },
   "streaming":false
}'
```

`/run_sse` を使用している場合、各イベントは利用可能になり次第表示されます。

## インテグレーション

ADK は [コールバック](../callbacks/index.md) を使用して、サードパーティの可観測性ツールと統合します。これらのインテグレーションは、エージェントの呼び出しとインタラクションの詳細なトレースをキャプチャし、振る舞いの理解、問題のデバッグ、パフォーマンスの評価に不可欠です。

* [Comet Opik](https://github.com/comet-ml/opik) は、オープンソースの LLM 可観測性および評価プラットフォームであり、[ADK をネイティブにサポート](https://www.comet.com/docs/opik/tracing/integrations/adk)しています。

## エージェントのデプロイ

エージェントのローカルでの動作を確認したので、エージェントのデプロイに進む準備が整いました。エージェントをデプロイする方法はいくつかあります。

* [Agent Runtime](../deploy/agent-runtime/index.md) にデプロイする: ADK エージェントを Google Cloud のマネージドサービスにデプロイする最も簡単な方法です。
* [Cloud Run](../deploy/cloud-run.md) にデプロイする: Google Cloud 上のサーバーレスアーキテクチャを使用して、エージェントのスケーリングと管理を完全に制御できます。

## インタラクティブAPIドキュメント

!!! note "Python および TypeScript のみ"

    Swagger UI のインタラクティブドキュメントは、Python および TypeScript の ADK API サーバーでのみ `/docs` で提供されます。Go の API サーバーは `/docs` エンドポイントを提供していません。Go REST API を確認するには、以下のエンドポイントリファレンスを参照するか、`curl` で直接リクエストを送信してください。

API サーバーは、Swagger UI を使用してインタラクティブな API ドキュメントを自動的に生成します。これは、エンドポイントの探索、リクエスト形式の理解、ブラウザーから直接エージェントをテストするための非常に価値のあるツールです。

インタラクティブドキュメントにアクセスするには、API サーバーを起動し、Web ブラウザーで [http://localhost:8000/docs](http://localhost:8000/docs) に移動します。

利用可能なすべての API エンドポイントの完全でインタラクティブなリストが表示されます。これを展開して、パラメータ、リクエストボディ、レスポンススキーマに関する詳細情報を確認できます。「Try it out」をクリックして、実行中のエージェントにライブリクエストを送信することもできます。

## APIエンドポイント

以下のセクションでは、エージェントと対話するための主要なエンドポイントについて詳しく説明します。

!!! note "JSON命名規則"
    - **リクエストボディとレスポンスボディのどちらも**フィールド名に `camelCase` を使用します（例: `"appName"`）。

### ユーティリティエンドポイント

#### 利用可能なエージェントのリスト表示

サーバーによって検出されたすべてのエージェントアプリケーションのリストを返します。

*   **メソッド:** `GET`
*   **パス:** `/list-apps`

**リクエスト例**
```shell
curl -X GET http://localhost:8000/list-apps
```

**レスポンス例**
```json
["my_sample_agent", "another_agent"]
```

---

### セッション管理

セッションは、特定のユーザーとエージェントとの対話の状態とイベント履歴を保存します。

#### セッションの更新

既存のセッションを更新します。

ADK Go は v2.4.0 以降でこのエンドポイントを提供します。リクエストボディの `stateDelta` フィールドはセッションスコープのキーのみを変更でき、`stateDelta` が `app:`、`user:`、または `temp:` プレフィックス付きのキーを変更するとサーバーは HTTP 400 を返します。

*   **メソッド:** `PATCH`
*   **パス:** `/apps/{app_name}/users/{user_id}/sessions/{session_id}`

**リクエストボディ**
```json
{
  "stateDelta": {
    "key1": "value1",
    "key2": 42
  }
}
```

**リクエスト例**
```shell
curl -X PATCH http://localhost:8000/apps/my_sample_agent/users/u_123/sessions/s_abc \
  -H "Content-Type: application/json" \
  -d '{"stateDelta":{"visit_count": 5}}'
```

**レスポンス例**
```json
{"id":"s_abc","appName":"my_sample_agent","userId":"u_123","state":{"visit_count":5},"events":[],"lastUpdateTime":1743711430.022186}
```

#### セッションの取得

特定のセッションの詳細（現在の状態と関連するすべてのイベントを含む）を取得します。

*   **メソッド:** `GET`
*   **パス:** `/apps/{app_name}/users/{user_id}/sessions/{session_id}`

**リクエスト例**
```shell
curl -X GET http://localhost:8000/apps/my_sample_agent/users/u_123/sessions/s_abc
```

**レスポンス例**
```json
{"id":"s_abc","appName":"my_sample_agent","userId":"u_123","state":{"visit_count":5},"events":[...],"lastUpdateTime":1743711430.022186}
```

#### セッションの削除

セッションとその関連データをすべて削除します。

*   **メソッド:** `DELETE`
*   **パス:** `/apps/{app_name}/users/{user_id}/sessions/{session_id}`

**リクエスト例**
```shell
curl -X DELETE http://localhost:8000/apps/my_sample_agent/users/u_123/sessions/s_abc
```

**レスポンス例**
正常に削除されるとセッションデータは返されません。Python はボディが `null` の `200 OK`、TypeScript は `204 No Content` ステータスコード、Go は空ボディの `200 OK` を返します。

---

### エージェントの実行

これらのエンドポイントは、エージェントに新しいメッセージを送信し、レスポンスを取得するために使用されます。

#### エージェントの実行（単一レスポンス）

エージェントを実行し、実行が完了した後に生成されたすべてのイベントを単一の JSON 配列で返します。

*   **メソッド:** `POST`
*   **パス:** `/run`

**リクエストボディ**
```json
{
  "appName": "my_sample_agent",
  "userId": "u_123",
  "sessionId": "s_abc",
  "newMessage": {
    "role": "user",
    "parts": [
      { "text": "What is the capital of France?" }
    ]
  }
}
```

TypeScript では現在、`camelCase` のフィールド名（`appName`、`userId`、`sessionId` など）のみがサポートされています。

**リクエスト例**
```shell
curl -X POST http://localhost:8000/run \
  -H "Content-Type: application/json" \
  -d '{
    "appName": "my_sample_agent",
    "userId": "u_123",
    "sessionId": "s_abc",
    "newMessage": {
      "role": "user",
      "parts": [{"text": "What is the capital of France?"}]
    }
  }'
```

#### エージェントの実行（ストリーミング）

エージェントを実行し、イベントが生成されるとすぐに [Server-Sent Events（SSE）](https://developer.mozilla.org/ja/docs/Web/API/Server-sent_events) を使用してクライアントにストリーミングします。

*   **メソッド:** `POST`
*   **パス:** `/run_sse`

**リクエストボディ**
リクエストボディは `/run` と同じですが、オプションの `streaming` フラグが追加されています。
```json
{
  "appName": "my_sample_agent",
  "userId": "u_123",
  "sessionId": "s_abc",
  "newMessage": {
    "role": "user",
    "parts": [
      { "text": "What is the weather in New York?" }
    ]
  },
  "streaming": true
}
```
- `streaming`: (オプション) `true` に設定すると、モデルのレスポンスに対してトークンレベルのストリーミングが有効になります。デフォルトは `false` です。

**リクエスト例**
```shell
curl -X POST http://localhost:8000/run_sse \
  -H "Content-Type: application/json" \
  -d '{
    "appName": "my_sample_agent",
    "userId": "u_123",
    "sessionId": "s_abc",
    "newMessage": {
      "role": "user",
      "parts": [{"text": "What is the weather in New York?"}]
    },
    "streaming": false
  }'
```
