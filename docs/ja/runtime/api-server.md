# APIサーバーの使用

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v0.1.0</span><span class="lst-typescript">TypeScript v0.2.0</span><span class="lst-go">Go v0.1.0</span><span class="lst-java">Java v0.1.0</span>
</div>

エージェントをデプロイする前に、意図したとおりに動作するかどうかをテストする必要があります。開発環境でエージェントをテストする最も簡単な方法は、ADK APIサーバーを使用することです。

=== "Python"

    ```py
    adk api_server
    ```

=== "Go"

    ```go
    go run agent.go web api
    ```

=== "Java"

    ポート番号を更新してください。
    === "Maven"
        MavenでADK Webサーバーをコンパイルして実行します。
        ```console
        mvn compile exec:java \
         -Dexec.args="--adk.agents.source-dir=src/main/java/agents --server.port=8080"
        ```
    === "Gradle"
        Gradleの場合、`build.gradle` または `build.gradle.kts` ビルドファイルのプラグインセクションに、次のJavaプラグインが必要です。

        ```groovy
        plugins {
            id('java')
            // 他のプラグイン
        }
        ```
        次に、ビルドファイルの別の場所、トップレベルに新しいタスクを作成します。

        ```groovy
        tasks.register('runADKWebServer', JavaExec) {
            dependsOn classes
            classpath = sourceSets.main.runtimeClasspath
            mainClass = 'com.google.adk.web.AdkWebServer'
            args '--adk.agents.source-dir=src/main/java/agents', '--server.port=8080'
        }
        ```

        最後に、コマンドラインで次のコマンドを実行します。
        ```console
        gradle runADKWebServer
        ```


    Javaでは、Dev UIとAPIサーバーは一緒にバンドルされています。

このコマンドはローカルWebサーバーを起動し、cURLコマンドを実行したりAPIリクエストを送信したりしてエージェントをテストできます。

!!! tip "高度な使用法とデバッグ"

    利用可能なすべてのエンドポイント、リクエスト/レスポンス形式、およびデバッグのヒント（インタラクティブAPIドキュメントの使用方法を含む）に関する完全なリファレンスについては、以下の **ADK APIサーバーガイド** を参照してください。

## ローカルテスト

ローカルテストでは、ローカルWebサーバーを起動し、セッションを作成し、エージェントにクエリを送信します。まず、正しい作業ディレクトリにいることを確認してください。

```console
parent_folder/
└── my_sample_agent/
    └── agent.py (または Agent.java)
```

**ローカルサーバーの起動**

次に、上記のコマンドを使用してローカルサーバーを起動します。

出力は次のようになります。

=== "Python"

    ```shell
    INFO:     Started server process [12345]
    INFO:     Waiting for application startup.
    INFO:     Application startup complete.
    INFO:     Uvicorn running on http://localhost:8000 (Press CTRL+C to quit)
    ```

=== "TypeScript"

    ```shell
    +-----------------------------------------------------------------------------+
    | ADK Web Server started                                                      |
    |                                                                             |
    | For local testing, access at http://localhost:8000.                         |
    +-----------------------------------------------------------------------------+
    ```

=== "Go"

    ```shell
    2025/01/01 00:00:00 Starting the web server: &{port:8080 ...}
    2025/01/01 00:00:00 Web servers starts on http://localhost:8080
    2025/01/01 00:00:00        api:  you can access API using http://localhost:8080/api
    2025/01/01 00:00:00        api:      for instance: http://localhost:8080/api/list-apps
    ```

    !!! note "Go: デフォルトのポートとパスプレフィックス"

        Go API サーバーはデフォルトでポート **8080**（8000 ではありません）を使用し、すべての REST エンドポイントをデフォルトで **`/api`** パスプレフィックス配下で提供します。以下のすべてのサンプル `curl` コマンドをそれに応じて調整してください:

    | Python/TypeScript/Java | Go |
    |---|---|
    | `http://localhost:8000/list-apps` | `http://localhost:8080/api/list-apps` |
    | `http://localhost:8000/apps/…` | `http://localhost:8080/api/apps/…` |
    | `http://localhost:8000/run` | `http://localhost:8080/api/run` |
    | `http://localhost:8000/run_sse` | `http://localhost:8080/api/run_sse` |

    ポートは `web` サブコマンドの `-port` フラグで変更でき、プレフィックスは `api` サブコマンドの `-path_prefix` フラグで変更できます。例:

    ```shell
    go run agent.go web -port 8000 api -path_prefix ""
    ```

=== "Java"

    ```shell
    2025-05-13T23:32:08.972-06:00  INFO 37864 --- [ebServer.main()] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port 8080 (http) with context path '/'
    2025-05-13T23:32:08.980-06:00  INFO 37864 --- [ebServer.main()] com.google.adk.web.AdkWebServer          : Started AdkWebServer in 1.15 seconds (process running for 2.877)
    2025-05-13T23:32:08.981-06:00  INFO 37864 --- [ebServer.main()] com.google.adk.web.AdkWebServer          : AdkWebServer application started successfully.
    ```

これでサーバーがローカルで実行されています。後続のすべてのコマンドで正しい **_ポート番号_** を使用するようにしてください。

**新しいセッションの作成**

APIサーバーを実行したまま、新しいターミナルウィンドウまたはタブを開き、以下を使用してエージェントとの新しいセッションを作成します。

```shell
curl -X POST http://localhost:8000/apps/my_sample_agent/users/u_123/sessions \
  -H "Content-Type: application/json" \
  -d '{"sessionId": "s_123", "state": {"key1": "value1", "key2": 42}}'
```

リクエストの内容を確認しましょう。

* `http://localhost:8000/apps/my_sample_agent/users/u_123/sessions`: エージェントフォルダーの名前である `my_sample_agent` に対して、ユーザー ID (`u_123`) の新しいセッションを作成します。`my_sample_agent` は実際のエージェントフォルダー名に、`u_123` は特定のユーザー ID に置き換えることができます。
* `{"sessionId": "s_123", "state": {"key1": "value1", "key2": 42}}`: このリクエストボディでは、任意の `sessionId` とエージェントの任意の初期状態（`state`）を指定します。`sessionId` を省略すると、API サーバーは `400 Bad Request` エラーを返します。

セッションが正常に作成された場合、セッション情報が返されるはずです。出力は次のようになります。

```json
{"id":"s_123","appName":"my_sample_agent","userId":"u_123","state":{"key1":"value1","key2":42},"events":[],"lastUpdateTime":1743711430.022186}
```

!!! info

    まったく同じユーザーIDとセッションIDで複数のセッションを作成することはできません。試行した場合、`{"detail":"Session already exists: s_123"}` のようなレスポンスが表示されることがあります。これを修正するには、そのセッション (例: `s_123`) を削除するか、別のセッションIDを選択します。

**クエリの送信**

POST経由でエージェントにクエリを送信するには、`/run` または `/run_sse` の2つのルートがあります。

* `POST http://localhost:8000/run`: すべてのイベントをリストとして収集し、一度にまとめて返します。ほとんどのユーザーに適しています（どちらを使うべきかわからない場合は、こちらを使用することをお勧めします）。
* `POST http://localhost:8000/run_sse`: Server-Sent Events（SSE）としてイベントオブジェクトのストリームを返します。イベントが生成され次第すぐに通知を受け取りたい場合に適しています。`/run_sse` では、`streaming` を `true` に設定してトークンレベルのストリーミングを有効にすることもできます。

**`/run` の使用**

```shell
curl -X POST http://localhost:8000/run \
-H "Content-Type: application/json" \
-d '{
"app_name": "my_sample_agent",
"user_id": "u_123",
"session_id": "s_123",
"new_message": {
    "role": "user",
    "parts": [{
    "text": "Hey whats the weather in new york today"
    }]
}
}'
```

`/run`を使用すると、イベントの完全な出力がリストとして一度に表示されます。出力は次のようになります。

```json
[{"content":{"parts":[{"functionCall":{"id":"af-e75e946d-c02a-4aad-931e-49e4ab859838","args":{"city":"new york"},"name":"get_weather"}}],"role":"model"},"invocationId":"e-71353f1e-aea1-4821-aa4b-46874a766853","author":"weather_time_agent","actions":{"stateDelta":{},"artifactDelta":{},"requestedAuthConfigs":{}},"longRunningToolIds":[],"id":"2Btee6zW","timestamp":1743712220.385936},{"content":{"parts":[{"functionResponse":{"id":"af-e75e946d-c02a-4aad-931e-49e4ab859838","name":"get_weather","response":{"status":"success","report":"The weather in New York is sunny with a temperature of 25 degrees Celsius (41 degrees Fahrenheit)."}}}],"role":"user"},"invocationId":"e-71353f1e-aea1-4821-aa4b-46874a766853","author":"weather_time_agent","actions":{"stateDelta":{},"artifactDelta":{},"requestedAuthConfigs":{}},"id":"PmWibL2m","timestamp":1743712221.895042},{"content":{"parts":[{"text":"OK. The weather in New York is sunny with a temperature of 25 degrees Celsius (41 degrees Fahrenheit).\n"}],"role":"model"},"invocationId":"e-71353f1e-aea1-4821-aa4b-46874a766853","author":"weather_time_agent","actions":{"stateDelta":{},"artifactDelta":{},"requestedAuthConfigs":{}},"id":"sYT42eVC","timestamp":1743712221.899018}]
```

**`/run_sse` の使用**

```shell
curl -X POST http://localhost:8000/run_sse \
-H "Content-Type: application/json" \
-d '{
"app_name": "my_sample_agent",
"user_id": "u_123",
"session_id": "s_123",
"new_message": {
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
--H 'Content-Type: application/json' \
--d '{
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

!!! info

    `/run_sse` を使用している場合、各イベントは利用可能になり次第表示されます。

## インテグレーション

ADKは [コールバック](../callbacks/index.md) を使用して、サードパーティの可観測性ツールと統合します。これらのインテグレーションは、エージェントの呼び出しとインタラクションの詳細なトレースをキャプチャし、これは振る舞いの理解、問題のデバッグ、パフォーマンスの評価に不可欠です。

* [Comet Opik](https://github.com/comet-ml/opik) は、オープンソースのLLM可観測性および評価プラットフォームであり、[ADKをネイティブにサポート](https://www.comet.com/docs/opik/tracing/integrations/adk)しています。

## エージェントのデプロイ

エージェントのローカルでの動作を確認したので、エージェントのデプロイに進む準備ができました！エージェントをデプロイする方法はいくつかあります。

* [Agent Runtime](../deploy/agent-runtime/index.md) にデプロイする: ADK エージェントを Google Cloud のマネージド Agent Platform サービスにデプロイする最も簡単な方法です。
* [Cloud Run](../deploy/cloud-run.md) にデプロイする: Google Cloud上のサーバーレスアーキテクチャを使用して、エージェントのスケーリングと管理を完全に制御できます。


## ADK APIサーバー

ADK APIサーバーは、エージェントをRESTful APIを介して公開する、事前にパッケージ化された [FastAPI](https://fastapi.tiangolo.com/) Webサーバーです。これはローカルテストと開発のための主要なツールであり、デプロイ前にエージェントとプログラムで対話できます。

## サーバーの実行

サーバーを起動するには、プロジェクトのルートディレクトリから次のコマンドを実行します。

```shell
adk api_server
```

デフォルトでは、サーバーは `http://localhost:8000` で実行されます。サーバーが起動したことを確認する出力が表示されます。

```shell
INFO:     Uvicorn running on http://localhost:8000 (Press CTRL+C to quit)
```

## インタラクティブAPIドキュメントによるデバッグ

!!! note "Python および TypeScript のみ"

    Swagger UI のインタラクティブドキュメントは、Python および TypeScript の ADK API サーバーでのみ `/docs` で提供されます。Go の API サーバーは `/docs` エンドポイントを提供していません。Go REST API を確認するには、以下のエンドポイントリファレンスを参照するか、`curl` で直接リクエストを送信してください。

APIサーバーは、Swagger UIを使用してインタラクティブなAPIドキュメントを自動的に生成します。これは、エンドポイントの探索、リクエスト形式の理解、ブラウザーから直接エージェントをテストするための非常に価値のあるツールです。

インタラクティブドキュメントにアクセスするには、APIサーバーを起動し、Webブラウザーで [http://localhost:8000/docs](http://localhost:8000/docs) に移動します。

利用可能なすべてのAPIエンドポイントの完全でインタラクティブなリストが表示されます。これを展開して、パラメータ、リクエストボディ、レスポンススキーマに関する詳細情報を確認できます。「Try it out」をクリックして、実行中のエージェントにライブリクエストを送信することもできます。

## APIエンドポイント

以下のセクションでは、エージェントと対話するための主要なエンドポイントについて詳しく説明します。

!!! note "JSON命名規則"
    - **リクエストボディとレスポンスボディのどちらも**フィールド名に `camelCase` を使用します（例: `"appName"`）。なお、Python の API サーバーはリクエストで `snake_case`（例: `"app_name"`）も受け付けます。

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

エージェントを実行し、実行が完了した後に生成されたすべてのイベントを単一のJSON配列で返します。

*   **メソッド:** `POST`
*   **パス:** `/run`

**リクエストボディ**
```json
{
  "app_name": "my_sample_agent",
  "user_id": "u_123",
  "session_id": "s_abc",
  "new_message": {
    "role": "user",
    "parts": [
      { "text": "What is the capital of France?" }
    ]
  }
}
```

**リクエスト例**
```shell
curl -X POST http://localhost:8000/run \
  -H "Content-Type: application/json" \
  -d '{
    "app_name": "my_sample_agent",
    "user_id": "u_123",
    "session_id": "s_abc",
    "new_message": {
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
  "app_name": "my_sample_agent",
  "user_id": "u_123",
  "session_id": "s_abc",
  "new_message": {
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
    "app_name": "my_sample_agent",
    "user_id": "u_123",
    "session_id": "s_abc",
    "new_message": {
      "role": "user",
      "parts": [{"text": "What is the weather in New York?"}]
    },
    "streaming": false
  }'
```
