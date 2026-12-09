# ADK Kotlin 2.0 リリース

ADK Kotlin 2.0 は、高度な AI エージェントを構築するための強力なツールを導入し、より高い制御性、予測可能性、および信頼性を持って困難なタスクを実行するようにエージェントを構造化するのに役立ちます。ADK Kotlin 2.0 には以下の主要機能が含まれています。

-   [**グラフベースのワークフロー**](/ja/graphs/#kotlin): ルーティング、並列分岐、ループ、リトライ、およびユーザー入力を使用して、エージェント、ツール、および独自の Kotlin 関数を接続するワークフローを構築します。

-   [**動的ワークフロー**](/ja/graphs/dynamic/#kotlin):
    ノードから `Context.runNode` を呼び出すことで、反復ループや複雑な意思決定ベースの分岐を含む、より複雑なワークフローを
    コードベースのロジックで構築します。

-   [**協調ワークフロー**](/ja/workflows/collaboration/#kotlin):
    サブエージェントの `mode` を `AgentMode.TASK` または `AgentMode.SINGLE_TURN` に設定することで、
    コーディネーター エージェントと複数のサブエージェントが連携して動作する複雑なエージェント アーキテクチャを構築します。

-   [**ライブ ワークフロー**](/ja/live/get-started/streaming-kotlin/):
    単一の接続とイベント ストリームを通じてエージェントやコード ノードを順次実行しながら、
    1 つのリアルタイム会話内でワークフロー全体を実行します。

!!! tip "ADK Kotlin v2.0.0 GA リリース"

    ADK Kotlin 2.0 は、2026 年 12 月 7 日付で一般提供（GA）としてリリースされました。

サポートされているすべての言語における ADK 2.0 の概要については、[ADK 2.0 リリースページ](/ja/2.0/)を参照してください。

## ワークフローの導入

ワークフローはエージェントと同じ `App`、ランナー、および Web サーバー上で実行されます。アプリのエントリポイントとしてワークフローを使用するには、`rootAgent` の代わりに `rootNode` として `App` に渡します。

```kotlin
// Agent-rooted app, unchanged from 1.x.
val agentApp = App(appName = "assistant", rootAgent = assistant)

// Workflow-rooted app: pass the workflow as rootNode.
val pipeline = workflow("pipeline") {
  // Nodes can be LlmAgents, node<In, Out> functions, tools via asNode(), or nested workflows.
  chain(Start, triageAgent, lookupOrder, replyAgent)
}
val workflowApp = App(appName = "pipeline", rootNode = pipeline)

// Both run the same way: via runAsync, runLive, or the web server.
val runner = InMemoryRunner(app = workflowApp)
AdkDevServer(AdkServerConfig.inMemory(workflowApp)).start(wait = true)
```

Java では、`App.builder().appName("pipeline").rootNode(pipeline).build()` でアプリを構築します。`LlmAgent` もルートノードとして機能でき（`App(appName = "assistant", rootNode = assistant)`）、`mode` を設定したエージェントを含むエージェントツリーはすべてこの方法でルートを指定する必要があります。

## ADK Kotlin 1.x と 2.x の互換性

ADK Kotlin 2.0 は、ADK Kotlin 1.x リリースで開発されたエージェントとの互換性を保つように設計されています。`App(appName = ..., rootAgent = agent)` や `InMemoryRunner(agent)` で構築されたエージェントルート型アプリは、2.0 でも変更なしで動作します。互換性を破る変更（breaking changes）は、以前に非推奨（deprecated）または試験運用版（experimental）とされていた API と、`AdkServerConfig.inMemory(agent)` におけるアプリ名検証の厳格化に限定されています。

!!! warning "互換性を破る変更: ADK Kotlin 1.x から 2.0 への非互換性"

    ADK Kotlin v2.0.0 では、いくつかの既知の非互換性と互換性を破る変更が導入されています。
    アップグレードする前にこれらの変更を確認し、必要に応じて移行措置を講じてください。

### アプリの読み込み: `AgentLoader` の削除

ADK Kotlin 1.4.0 から非推奨となっていた `AgentLoader` が、`SingleAgentLoader`、`MultiAgentLoader`、`AdkServerConfig.agentLoader`、および `AdkServerConfig.Builder.agentLoader()` とともに削除されました。`AdkServerConfig` では第 1 コンストラクタパラメータとして非 null の `appLoader` が必須となり、省略すると `Builder.build()` が `IllegalStateException` をスローします。

```kotlin
// Before (ADK Kotlin 1.x)
val config = AdkServerConfig(
  agentLoader = SingleAgentLoader(agent),
  sessionService = sessionService,
  artifactService = artifactService,
)

// After (ADK Kotlin 2.0)
val config = AdkServerConfig(
  appLoader = InMemoryAppLoader(App(appName = agent.name, rootAgent = agent)),
  sessionService = sessionService,
  artifactService = artifactService,
)
```

**移行手順:** `AppLoader` を介してアプリを提供します。`SingleAgentLoader(agent)` または `MultiAgentLoader(...)` を `InMemoryAppLoader(App(appName = agent.name, rootAgent = agent), ...)` に置き換えてください。ADK Kotlin 1.x では各エージェントをその名前で提供していたため、有効なアプリ名でない場合を除き（次のセクションを参照）、アプリの URL と保存されたセッションを維持するにはその名前を `appName` として使用します。カスタムの `AgentLoader` 実装は、`listApps()` と `App` を返す `loadApp(appName)` を実装する `AppLoader` に移行してください。

### `AdkServerConfig.inMemory(agent)` におけるアプリ名の検証

`AdkServerConfig.inMemory(agent)` メソッドは、エージェントの名前が有効な形式でない場合に `IllegalArgumentException` をスローするようになりました。アプリ名は英字で始める必要があり、英字、数字、アンダースコア（`_`）、またはハイフン（`-`）のみを含めることができます。

**移行手順:** 代わりに有効な名前を持つ `App` を渡してください。

```kotlin
AdkServerConfig.inMemory(App(appName = "support_bot", rootAgent = agent))
```

### セッションステート: `State.getREMOVED()` の削除

ADK Kotlin 1.6.0 から非推奨となっていた `State.getREMOVED()` メソッドが削除されました。

**移行手順:** Java では、`State.getREMOVED()` を呼び出す代わりに `State.REMOVED` フィールドを読み取ってください。

### オプトインアノテーション: `@ExperimentalWorkflowApi` と `@ExperimentalLiveApi` の削除

ワークフロー API とライブ API ではオプトインが不要になり、`ExperimentalWorkflowApi` および `ExperimentalLiveApi` アノテーションは削除されました。参照が残っているとコンパイルエラーになるか、`-opt-in` コンパイラオプションで「unresolved marker」警告が発生します。

**移行手順:** `@OptIn` 引数、インポート、および `-opt-in` コンパイラオプションを含め、これらのアノテーションへの参照をすべて削除してください。`@ExperimentalClassifierApi` など他のオプトインマーカーは引き続き残ります。

### ワークフローのエッジ: 厳格な数値型の一致

ADK Kotlin 1.x では、ワークフロー API は試験運用版でした。2.0 では、グラフの検証により、`Int` や `Long` などの `INTEGER` 出力から `Double` などの `NUMBER` 入力へのエッジが拒否されます。

**移行手順:** 生成元のノードで値を `Double` に変換するか、受け取り側のノードの入力型を `Any?` に設定してください。

ADK Kotlin 1.x から ADK 2.0 へのその他の非互換性が見つかった場合は、[Issue トラッカー](https://github.com/google/adk-kotlin/issues/new)からご報告ください。

### ADK Kotlin 1.x のインストール {#install-kotlin}

ADK Kotlin 1.x を継続して使用したい場合や、まだ ADK Kotlin 2.0 へアップグレードする準備ができていない場合は、`build.gradle.kts` ファイルで依存関係を 1.x リリースラインに固定してください。

```kotlin
dependencies {
    implementation("com.google.adk:google-adk-kotlin-core:1.7.0")
    ksp("com.google.adk:google-adk-kotlin-processor:1.7.0")
}
```

1.x ユーザーの皆様には 2.x へのアップグレードを推奨しています。1.x ブランチへのバグ修正のバックポートは、リクエストがあった場合にのみ検討されます。修正をリクエストするには、バグの内容を記載し、1.x への移植を明示的に依頼する [Issue を作成](https://github.com/google/adk-kotlin/issues)してください。

## 次のステップ

ADK 2.0 機能でエージェントを構築するための開発者ガイドをお読みください。

-   [**グラフベースのワークフロー**](/ja/graphs/#kotlin)

テストや実装の参考として、以下の ADK Kotlin 2.0 コードサンプルをご覧ください。

-   [**Kotlin ワークフローサンプル**](https://github.com/google/adk-kotlin/tree/main/examples/src/main/kotlin/com/google/adk/kt/examples/workflow)
-   [**Java ワークフローサンプル**](https://github.com/google/adk-kotlin/tree/main/examples/java/src/main/java/com/google/adk/kt/examples/workflow)
-   [**Spring Boot サンプル**](https://github.com/google/adk-kotlin/tree/main/examples/spring-boot)
-   [**ライブワークフローサンプル**](https://github.com/google/adk-kotlin/blob/main/examples/src/main/kotlin/com/google/adk/kt/examples/live/LiveWorkflow.kt)

ADK Kotlin 2.0 をご覧いただきありがとうございます！皆様の[フィードバック](https://github.com/google/adk-kotlin/issues/new)をお待ちしております。
