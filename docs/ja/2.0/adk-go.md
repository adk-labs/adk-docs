# ADK Go 2.0 リリース

ADK Go 2.0 は、高度な AI エージェントを構築するための強力なツールを導入し、より高い制御性、予測可能性、および信頼性を持って困難なタスクを実行するようにエージェントを構造化するのに役立ちます。ADK Go 2.0 には以下の主要機能が含まれています。

-   [**グラフベースのワークフロー**](/ja/graphs/#go): タスクのルーティングと実行方法をより細かく制御できる、決定論的なエージェント ワークフローを構築します。

-   [**動的ワークフロー**](/ja/graphs/dynamic/#go):
    反復ループや複雑な意思決定ベースの分岐を含む、より複雑なワークフローを
    コードベースのロジックで構築します。

-   [**協調ワークフロー**](/ja/workflows/collaboration/#go):
    コーディネーター エージェントと複数のサブエージェントが連携して動作する、
    複雑なエージェント アーキテクチャを構築します。

!!! tip "ADK Go v2.0.0 GA リリース"

    ADK Go 2.0 は 2026 年 6 月 30 日付で一般提供（GA）としてリリースされました。

サポートされているすべての言語における ADK 2.0 の概要については、[ADK 2.0 リリースページ](/ja/2.0/)を参照してください。

## ADK Go 1.x と 2.x の互換性

ADK Go 2.0 は、ADK Go 1.x リリースで開発されたエージェントと互換性を持つように設計されています。ただし、ADK Go 1.x プロジェクトを ADK Go 2.0 にアップグレードする前に注意すべき破壊的変更がいくつかあります。

!!! warning "破壊的変更: ADK Go 1.x から 2.0 への非互換性"

    ADK Go v2.0.0 で導入された既知の非互換性および変更点があります。アップグレードする前に、これらの変更を確認し、必要に応じて軽減手順を実行してください。

ADK Go 2.0 リリースではワークフロー ランタイム（Workflow Runtime）が導入され、ADK Go は階層型エージェント実行エンジンからグラフベースの実行エンジンへと移行しました。この新しいアーキテクチャでは、エージェント、ツール、および関数はワークフロー グラフ内の個々の *ノード（nodes）* として評価されます。ADK Go 1.x からアップグレードする場合は、以下の破壊的変更と移行手順を確認してください。

### モジュール インポート パス

ADK Go 2.0 は新しいメジャー バージョンのモジュール パスを使用します。Go ソース ファイルおよび `go.mod` ファイルのすべてのインポート パスを更新する必要があります。

*   **1.x インポート パス:** `google.golang.org/adk`
*   **2.0 インポート パス:** `google.golang.org/adk/v2`

**移行のアクション:** `go get google.golang.org/adk/v2` を実行し、ソース ファイル内のすべてのインポート文を `google.golang.org/adk/...` から `google.golang.org/adk/v2/...` に更新してください。

### エージェントの実行: カスタムエージェント

ADK Go 2.0 では、エージェントは新しいワークフロー グラフ エンジン内の個々の *ノード* としても実行できます。カスタムエージェントは 1.x と同様に動作し続けます。`agent.New` に `Run` 関数を渡すと、ADK は `agent.InvocationContext` を伴ってそれを呼び出し、その前後でエージェントの before および after コールバックを実行します。`agent.Agent` インターフェースは同じ `Run` シグネチャを維持します。

**移行のアクション:** カスタムエージェントの作成または登録方法に変更はありません。`Run` 内のコードには、上記のインポート パスの変更や、新しい `session.NewEvent` シグネチャなど、このページにあるその他の変更が引き続き必要です。[カスタムエージェント](/ja/agents/custom-agents/)を参照してください。

### イベント作成: `session.NewEvent` シグネチャの変更

`session.NewEvent` は、最初の引数として `context.Context` を必要とするようになりました。

```go
// Before (ADK Go 1.x)
ev := session.NewEvent(ctx.InvocationID())
// or
ev := session.NewEventWithContext(ctx, ctx.InvocationID())

// After (ADK Go 2.0)
ev := session.NewEvent(ctx, ctx.InvocationID())
```

イベント ID とタイムスタンプは `platform` パッケージを通じて取得されるようになり、`ctx` にインストールされた時刻または UUID プロバイダーによって制御されます。これにより、ワークフロー エンジンは決定的でリプレイ安全な（replay-safe）イベントを生成できるようになります。以前のコンテキスト パラメータなしの形式と一時的な `NewEventWithContext` ヘルパーは削除されました。

**移行のアクション:** すでにスコープ内にあるコンテキストを `session.NewEvent` の最初の引数として渡してください。エージェント、ツール、またはコールバックの `ctx`（`context.Context` を埋め込んでいます）、リクエスト コンテキスト、テストでは `t.Context()` など、どの `context.Context` でも機能します。`NewEvent` を呼び出すヘルパーがまだコンテキストを受け取っていない場合は、`ctx context.Context` パラメータを追加して呼び出し元から引き渡してください。呼び出しチェーンの途中で新しい `context.Background()` を作成することは避け、`main`、`init`、およびトップレベルのテスト セットアップ用に予約してください。

### イベント スキーマとカスタム セッション ストレージ

ADK Go 2.0 では、グラフ ルーティング、ワークフロー状態、および HITL 一時停止をサポートするために、コア ***Event*** 構造体に 5 つの新しいフィールドが追加されました。

| Go フィールド | シリアライズ名 | 目的（用途） |
|---|---|---|
| `IsolationScope string` | `isolationScope` (`json:"isolationScope,omitempty"`) | LLM プロンプト履歴でこのイベントを表示できるエージェント コンテキストを制限します。 |
| `Routes []string` | `routes` (`json:"routes,omitempty"`) | 条件付きエッジ ディスパッチを駆動するためにノードから放出されるルーティング キー。 |
| `RequestedInput *RequestInput` | `requestedInput` (`json:"requestedInput,omitempty"`) | ワークフロー ノードが人間の入力のために一時停止していることを示します。 |
| `Output any` | `output` (`json:"output,omitempty"`) | ワークフロー ノードからの汎用データ出力。 |
| `NodeInfo *NodeInfo` | `nodeInfo` (`json:"nodeInfo,omitempty"`) | イベントを放出したノードを識別するワークフロー ノード メタデータ。 |

*   **カスタム セッション ストレージ:** 固定カラムスキーマを持つ独自の SQL または NoSQL データベースにセッションを保存するなど、カスタムの `session.Service` を実装している場合は、5 つの新しいフィールドすべてに対応するように基盤となるデータベース スキーマを更新する必要があります。固定スキーマの 1.x データベース テーブルに 2.0 の ***Event*** を挿入すると、挿入やデシリアライズの失敗が発生します。*ただし、カスタム セッション サービスがイベントをシリアライズされた JSON Blob として保存している場合は、スキーマを更新する必要はありません。*

**移行のアクション:** 上記のシリアライズ名を使用して、すべての Event ペイロードで 5 つの新しいフィールドを想定して保存するように、データベース スキーマおよびダウンストリーム クライアントのバリデータを更新してください。v2.2.0 より前の ADK Go バージョンでは、`Routes`、`RequestedInput`、`Output` が Go フィールド名でシリアライズされるため、それらのバージョンで保存されたイベントではそれらのキーが使用されます。ADK Go v2.2.0 以降でもそれらのイベントは引き続きデコードされます。Go 以外のバリデータおよび固定スキーマでは、両方の形式を受け入れる必要があります。

その他の ADK Go 1.0 から ADK 2.0 への非互換性に遭遇した場合は、[イシュー トラッカー](https://github.com/google/adk-go/issues/new?template=bug_report.md&labels=v2) から報告してください。

### ADK Go 1.x のインストール {#install-go}

引き続き ADK Go 1.x を使用し、まだ ADK Go 2.0 にアップグレードする準備ができていない場合は、1.x リリース ラインに依存関係を固定してください。

```shell
go get google.golang.org/adk@v1
```

## 次のステップ

ADK 2.0 機能でエージェントを構築するための開発者ガイドを参照してください。

-   [**グラフベースのワークフロー**](/ja/graphs/#go)
-   [**協調エージェント**](/ja/workflows/collaboration/#go)
-   [**動的ワークフロー**](/ja/graphs/dynamic/#go)

テストや参考のために、以下の ADK Go 2.0 コードサンプルを確認してください。

-   [**すべてのワークフロー エージェントのサンプル**](https://github.com/google/adk-go/tree/main/examples/workflow)
-   [**協調タスクのサンプル**](https://github.com/google/adk-go/tree/main/examples/multiagent/collaboration)

ADK Go 2.0 をご覧いただきありがとうございます！[フィードバック](https://github.com/google/adk-go/issues/new)をお待ちしております。
