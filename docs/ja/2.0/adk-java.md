# ADK Java 2.0 リリース

ADK Java 2.0 は、高度な AI エージェントを構築するための強力なツールを導入し、より高い制御性、予測可能性、および信頼性を持って困難なタスクを実行するようにエージェントを構造化するのに役立ちます。ADK Java 2.0 は ADK Java 1.x と同じ RxJava ベースのスタック上に構築されており、以下の主要機能が含まれています。

-   [**グラフベースのワークフロー**](/ja/graphs/#java): ルーティング、並列分岐、ループ、リトライ、および人間による入力を備え、エージェント、ツール、および独自の Java 関数を接続するワークフローを構築します。

-   [**動的ワークフロー**](/ja/graphs/dynamic/#java):
    ノードから `Context.runNode` を呼び出すことで、反復ループや複雑な意思決定ベースの分岐を含む、より複雑なワークフローをコードベースのロジックで構築します。

-   [**協調ワークフロー**](/ja/workflows/collaboration/#java):
    `LlmAgent.Builder.mode(...)` でサブエージェントのモードを `AgentMode.TASK` または `AgentMode.SINGLE_TURN` に設定することにより、コーディネーターエージェントと複数のサブエージェントが連携して動作する複雑なエージェントアーキテクチャを構築します。

!!! tip "ADK Java v2.0.0 GA リリース"

    ADK Java 2.0 は 2026 年 12 月 14 日に一般提供（GA）としてリリースされました。

サポートされているすべての言語における ADK 2.0 の概要については、[ADK 2.0 リリースページ](/ja/2.0/)を参照してください。

## ワークフローの導入

ワークフローは、エージェントと同じ `App`、ランナー、および Web サーバー上で実行されます。ワークフローは同じ `Runner` を介して実行され、`runAsync` は引き続き `Flowable<Event>` を返します。ワークフローをアプリのエントリポイントとして使用するには、`rootAgent` の代わりに `rootNode` として `App` に渡します。

```java
// Agent-rooted app, unchanged from 1.x.
App agentApp = App.builder().name("assistant").rootAgent(assistant).build();

// Workflow-rooted app: pass the workflow as rootNode.
Workflow pipeline =
    Workflow.builder()
        .name("pipeline")
        // Nodes can be LlmAgents, FunctionNodes, tools via ToolNodes.asNode(), or nested workflows.
        .edges(g -> g.fromStart().chain(triageAgent, lookupOrder, replyAgent))
        .build();
App workflowApp = App.builder().name("pipeline").rootNode(pipeline).build();

// Both run the same way: via runAsync or the web server.
Runner runner = Runner.builder().app(workflowApp).build();
```

`LlmAgent` もルートノードとして機能させることができ（`App.builder().name("assistant").rootNode(assistant).build()`）、モードを設定したエージェントを含むすべてのエージェントツリーは、この方法でルート化するか、ワークフロー内に配置する必要があります。

## ADK Java 1.x と 2.x の互換性

ADK Java 2.0 は、ADK Java 1.x リリースで開発されたエージェントとの互換性を保つように設計されています。`App.builder().name(...).rootAgent(agent)` や `new InMemoryRunner(agent)` で構築されたエージェントルートのアプリは、2.0 でも変更なしで実行できます。互換性を破る変更（breaking changes）は、このリリースでセキュリティのために強化されたデフォルト設定（ファイル URI、コード実行、エージェント設定、および開発サーバー）に限定されます。

!!! warning "互換性を破る変更: ADK Java 1.x から 2.0 への非互換性"

    ADK Java v2.0.0 では、いくつかの既知の非互換性および互換性を破る変更が導入されています。アップグレードする前にこれらの変更を確認し、必要に応じて緩和策を講じてください。

### ファイル URI: デフォルトでブロック

呼び出し元やリモートエージェントからのファイル URI は、デフォルトでモデルに送信されなくなりました。呼び出し元の新しいメッセージ、ライブコンテンツ、または A2A ピアからの URI を含むファイルパートは、テキストのプレースホルダーになります。セッション自身のアーティファクトへの参照は引き続き許可されます。

**移行手順:** 信頼できる場所を許可するには、`App.Builder`、`Runner.Builder`、`AgentExecutorConfig.Builder`、または `RemoteA2AAgent.Builder` で `fileUriPolicy(FileUriPolicy.allowPrefixes("gs://my-bucket/"))` を呼び出します。`gs`、`http`、`https` URI および Gemini Files API 名に対する以前の動作を復元するには、すべての呼び出し元およびリモートエージェントがエージェント自身の認証情報を扱う上で信頼できる場合にのみ `FileUriPolicy.allowStandardUris()` を使用してください。

```java
App app =
    App.builder()
        .name("assistant")
        .rootAgent(assistant)
        .fileUriPolicy(FileUriPolicy.allowPrefixes("gs://my-bucket/"))
        .build();
```

### コード実行: `ContainerCodeExecutor` の厳格なサンドボックス

`ContainerCodeExecutor` は、デフォルトで各実行を強化された新しいコンテナ内で実行するようになりました。コンテナにはネットワークアクセスがなく、64 MiB の `/tmp` を備えた読み取り専用のルートファイルシステム、512 MiB のメモリ、128 プロセスまでの制限、60 秒のタイムアウトが設定され、すべての Linux ケーパビリティが削除されます。ADK Java 1.x では、複数の実行が 1 つの制限のないコンテナを共有していました。

**移行手順:** コードにネットワークアクセスが必要な場合は、`setNetworkEnabled(true)` を呼び出してください。信頼できるコードに対してのみ以前の共有された制限のないコンテナを復元するには、`setStrictSandbox(false)` を呼び出します。これによりサンドボックスの分離とリソース制限が無効になります。`setNetworkEnabled(true)` を使用すると、実行されたコードがクラウドメタデータサービスを含むネットワークエンドポイントに到達できるようになる点に注意してください。

### エージェント設定: `config_path` をエージェントディレクトリ内に制限

YAML エージェント設定において、`AgentTool` および `sub_agents` の `config_path` 値は以下を拒否するようになりました。

*   エージェントディレクトリ内のパスを含む絶対パス。
*   親ディレクトリ外に出る相対パス。
*   Bazel の runfiles ツリーなど、ターゲットが親ディレクトリ外に解決されるシンボリックリンク。

ADK Java 1.x では、範囲内の絶対パスや外部を指すシンボリックリンクは警告なしで読み込まれていました。範囲内のシンボリックリンクされた設定ファイルでは、ネストされた相対 `config_path` 値もシンボリックリンク先の正規（canonical）ディレクトリから解決されるようになりました。

**移行手順:** 絶対 `config_path` 値を親設定ファイルからの相対パスに置き換えてください。参照される YAML ファイルとすべてのシンボリックリンク先は、エージェントディレクトリ内に配置してください。

### 開発サーバー: ソースディレクトリと状態のデフォルト

開発サーバーでは、2 つのより厳格なデフォルトが適用されます。

*   **コンパイル済みエージェントの読み込み:** `adk.agents.confine-to-source-dir` のデフォルトが `true` になったため、`CompiledAgentLoader` はシンボリックリンクやツリー外のビルド出力ディレクトリを含め、実パスが `source-dir` の外にあるコンパイル済みクラスディレクトリをスキップします。
*   **スコープ付き状態:** HTTP クライアントは `app:` または `user:` の状態を設定できなくなりました。

**移行手順:** 信頼できる開発環境で `source-dir` 外からコンパイル済みエージェントを読み込むには、`adk.agents.confine-to-source-dir=false` を設定してください。`app:` および `user:` の状態は、HTTP リクエストからではなく、エージェント、ツール、またはコールバックのコードから設定してください。

### イベントスキーマとカスタムセッションストレージ

ADK Java 2.0 では、ワークフローと再開可能性（resumability）をサポートするために、コアの `Event` および `EventActions` クラスにフィールドが追加されています。イベントを保存する推奨方法は JSON 形式です。`Event.toJson()` を保存し、`Event.fromJson(...)` で復元してください。組み込みの `VertexAiSessionService`、`FirestoreSessionService`、および `InMemorySessionService` はアップグレード不要であり、イベントを JSON として保存するカスタムセッションサービスも同様です。

*   **カスタムセッションストレージ:** カスタム `BaseSessionService` がイベントフィールドをカラムや固定レコードに 1 つずつコピーしている場合、アプリがワークフロー（`App.Builder.rootNode(...)`）または再開可能な呼び出し（`ResumabilityConfig`）を実行するときにのみ以下のフィールドが必要になります。これらのフィールドがないと、ワークフローはターン間でノード出力やルーティング決定を失い、一時停止したワークフローは再開されずに最初からやり直されます。

ワークフローを実行するために必要なワークフローおよびノードのフィールド:

| フィールド | JSON（`Event.toJson()` の出力形式） | 推奨カラム型 | 用途 |
|---|---|---|---|
| `Event.output()` | `output`: 任意の JSON 値 | JSON、nullable | ノードが後続ノードに渡す値（`content` とは別）。 |
| `Event.nodeInfo()` | `nodeInfo`: `path`（string）、`outputFor`（string のリスト、空の場合は省略）、および `messageAsOutput`（boolean、`false` の場合は省略）を持つオブジェクト | JSON、nullable | どのノード実行がイベントを出力したか（`wf@1/a@1` など）と、どの祖先ノードがその出力を自身の出力として使用するかを指定します。 |
| `Event.isolationScope()` | `isolationScope`: string | Text、nullable | イベントが属する分離された会話（委譲されたタスクなど）。不透明（opaque）な値として扱ってください。 |
| `EventActions.route()` | `actions.route`: string、integer、または boolean のリスト | JSON、nullable | ノードが選択したルート。空のリストはどのルートも辿らないという決定であり、値が存在しない場合とは区別されます。 |

`ResumabilityConfig` が呼び出しを再開可能としてマークする場合にのみ必要な再開可能性のフィールド:

| フィールド | JSON（`Event.toJson()` の出力形式） | 推奨カラム型 | 用途 |
|---|---|---|---|
| `EventActions.agentState()` | `actions.agentState`: JSON オブジェクト | JSON、nullable | エージェントまたはワークフローのチェックポイントされた進捗状況。空のオブジェクトはチェックポイントであり、値が存在しない場合とは区別されます。 |
| `EventActions.endOfAgent()` | `actions.endOfAgent`: boolean、`false` の場合は省略 | Boolean、デフォルト `false` | エージェントまたはワークフローが完了したことを示します。 |

**移行手順:** カスタムスキーマでワークフローや再開可能性をサポートするには、イベント全体を JSON として保存するように切り替えるか、`Event.toJson()` が出力するのと同じ JSON 名および形式で上記のフィールドを永続化してください。スキーマがすでに `event.actions().toJson()` のように `actions` を 1 つの JSON カラムとして保存している場合、そのカラムにはすでに `route`、`agentState`、および `endOfAgent` が含まれています。JSON カラムについては、PostgreSQL ではキーの順序を変更し一部の浮動小数点数を書き換える `JSONB` ではなく `JSON` を使用してください。MySQL および MariaDB では `LONGTEXT` を使用し、それ以外では JSON を保持する `TEXT` を使用してください。JSON 値は書き込まれたままの形式で保存してください。整数ルートを `3.0` として読み戻すとパースに失敗するため整数は整数として保持し、空のリストや空のオブジェクトは値が存在しない場合と区別して保持してください。

ADK Java 1.x から ADK 2.0 へのその他の非互換性が見つかった場合は、[Issue トラッカー](https://github.com/google/adk-java/issues/new)からご報告ください。

### ADK Java 1.x のインストール {#install-java}

ADK Java 1.x を引き続き使用し、まだ ADK Java 2.0 へアップグレードする準備ができていない場合は、依存関係を 1.x リリースラインに固定してください。

=== "Maven"

    ```xml
    <dependency>
        <groupId>com.google.adk</groupId>
        <artifactId>google-adk</artifactId>
        <version>1.16.0</version>
    </dependency>
    ```

=== "Gradle"

    ```groovy
    dependencies {
        implementation 'com.google.adk:google-adk:1.16.0'
    }
    ```

1.x ユーザーには 2.x へのアップグレードを推奨しています。1.x ブランチへのバグ修正のバックポートは、特定のバグに対してリクエストがあった場合にのみ検討されます。修正をリクエストするには、バグの内容と影響を受ける 1.x バージョンを記載して [Issue を作成](https://github.com/google/adk-java/issues)してください。

## 次のステップ

ADK 2.0 機能でエージェントを構築するための開発者ガイドを参照してください。

-   [**グラフベースのワークフロー**](/ja/graphs/#java)
-   [**協調エージェント**](/ja/workflows/collaboration/#java)
-   [**動的ワークフロー**](/ja/graphs/dynamic/#java)

テストや参考のための ADK Java 2.0 コードサンプルもご覧ください。

-   [**ワークフローサンプル**](https://github.com/google/adk-java/tree/main/examples/workflows)

ADK Java 2.0 をお試しいただきありがとうございます！[フィードバック](https://github.com/google/adk-java/issues/new)をお待ちしております。
