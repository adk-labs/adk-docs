# ADK TypeScript 2.0 リリース

ADK TypeScript 2.0 は、高度な AI エージェントを構築するための強力なツールを導入し、より高い制御性、予測可能性、および信頼性を持って困難なタスクを実行するようにエージェントを構造化するのに役立ちます。ADK TypeScript 2.0 には以下の主要機能が含まれています。

-   [**グラフベースのワークフロー**](/ja/graphs/#typescript): タスクのルーティングと実行方法をより細かく制御できる、決定論的なエージェント ワークフローを構築します。

-   [**動的ワークフロー**](/ja/graphs/dynamic/#typescript):
    反復ループや複雑な意思決定ベースの分岐を含む、より複雑なワークフローを
    コードベースのロジックで構築します。

-   [**協調ワークフロー**](/ja/workflows/collaboration/#typescript):
    コーディネーター エージェントと複数のサブエージェントが連携して動作する、
    複雑なエージェント アーキテクチャを構築します。

!!! tip "ADK TypeScript v2.0.0 GA リリース"

    ADK TypeScript 2.0 は 2026 年 8 月 21 日付で一般提供（GA）としてリリースされました。

サポートされているすべての言語における ADK 2.0 の概要については、[ADK 2.0 リリースページ](/ja/2.0/)を参照してください。

## ADK TypeScript 1.x と 2.x の互換性

ADK TypeScript 2.0 は、ADK TypeScript 1.x リリースで開発されたエージェントと互換性があるように設計されています。ただし、ADK TypeScript 1.x プロジェクトを ADK TypeScript 2.0 にアップグレードする前に注意すべきいくつかの互換性を破る変更（breaking changes）があります。

!!! warning "破壊的変更: ADK TypeScript 1.x から 2.0 への非互換性"

    ADK TypeScript v2.0.0 で導入された既知の非互換性と破壊的変更がいくつかあります。アップグレードする前に、これらの変更を確認し、必要に応じて軽減手順を実行してください。

ADK TypeScript 2.0 リリースではワークフロー ランタイム（Workflow Runtime）が導入され、ADK TypeScript は階層的なエージェント実行エンジンからグラフベースの実行エンジンへと移行しました。この新しいアーキテクチャでは、エージェント、ツール、および関数はワークフロー グラフ内の個々の *ノード（nodes）* として評価されます。ADK TypeScript 1.x からアップグレードする場合は、以下の互換性を破る変更と移行手順を確認してください。

### イベント スキーマとカスタム セッション ストレージ

ADK TypeScript 2.0 では、グラフ ルーティング、ワークフロー出力、およびマルチエージェント分離をサポートするために、コアの ***Event*** インターフェースに 4 つのオプション フィールドを追加します。

| フィールド | 型 | 目的（用途） |
|---|---|---|
| `output` | `unknown` | 送信ノードによって生成された構造化出力。 |
| `route` | `Route` | ルーティング ノードによって送信されるルート キー。一致する送信エッジを選択するために使用されます。 |
| `nodeInfo` | `NodeInfo` | どのノードがイベントを送信したかを識別するワークフロー ノードのメタデータ。 |
| `isolationScope` | `string` | LLM プロンプト履歴でどのエージェント コンテキストがこのイベントを表示できるかを制限します。 |

4 つのフィールドはすべてオプションであり、それぞれ上記の名前にシリアライズされます。

*   **カスタム セッション ストレージ:** 固定カラムスキーマを持つ独自の SQL または NoSQL データベースにセッションを保存するなど、カスタム セッション サービスを実装している場合、4 つの新しいフィールドに対応するために基盤となるデータベース スキーマを更新する必要があります。固定スキーマの 1.x データベース テーブルに 2.0 の ***Event*** を挿入すると、挿入またはデシリアライズのエラーが発生します。*ただし、カスタム セッション サービスがイベントをシリアライズされた JSON として保存している場合は、スキーマを更新する必要はありません。*

**移行のアクション:** すべての Event ペイロードで 4 つの新しいフィールドを想定して保存するように、データベース スキーマと下流のクライアント バリデータを更新してください。

### エージェント実行: BaseAgent が BaseNode を拡張

ADK TypeScript 1.x では、`BaseAgent` はスタンドアロンのクラスでした。ADK TypeScript 2.0 では、すべてのエージェントがワークフロー グラフ内のノードとして実行できるように、`BaseAgent` が `BaseNode` を拡張します。サブクラスは、`rerunOnResume`、`waitForOutput`、`retryConfig`、`timeout`、`inputSchema`、`outputSchema`、および `stateSchema` メンバーを継承するようになりました。

*   **メンバー名の衝突:** これらのいずれかの名前を使用して独自のフィールドを宣言するサブクラスは、継承されたメンバーと衝突し、コンパイルに失敗します。
*   **`description` のデフォルト値:** `description` メンバーの型が `string` になり、デフォルトで空の文字列になります。ADK TypeScript 1.x では設定されていない場合は `undefined` だったため、`agent.description === undefined` などのチェックは一致しなくなります。

**移行のアクション:** 継承されたメンバーと衝突するサブクラス フィールドの名前を変更してください。`description` が `undefined` かどうかのチェックを、空文字列かどうかのチェックに置き換えてください。

### コンテキスト: `InvocationContext.agent` はオプションです

ワークフロー ノードはそれを囲むエージェントなしで実行できるため、`InvocationContext` の `agent` プロパティが `BaseAgent` から `BaseAgent | undefined` に変更されました。`undefined` を処理せずにこのプロパティを読み取るコードは、`strict` モードではコンパイルできなくなります。

```typescript
// Before (ADK TypeScript 1.x)
const name = ctx.agent.name;

// After (ADK TypeScript 2.0), inside an agent's own execution
const name = requireAgent(ctx).name;

// After (ADK TypeScript 2.0), outside an agent's own execution
const name = ctx.agent?.name;
```

**移行のアクション:** エージェント自身の実行内部では `requireAgent(ctx)` を呼び出します。これにより、エージェントが返されるか、呼び出しがノードを直接実行していることを説明するエラーがスローされます。それ以外の場所では、`undefined` のケースを処理します。

### 非推奨: SequentialAgent、ParallelAgent、および LoopAgent

`SequentialAgent`、`ParallelAgent`、または `LoopAgent` を構築すると、クラスごと、プロセスごとに 1 回非推奨の警告がログに出力されるようになりました。これらのクラスはそれ以外は変更されておらず、ADK TypeScript 2.0 でも引き続き動作します。

**移行のアクション:** すぐに対応する必要はありません。警告を停止し、ルーティングをより詳細に制御するには、同じシーケンス、ファンアウト、またはループを [グラフ ワークフロー](/ja/graphs/#typescript) として表現します。

その他の ADK TypeScript 1.x から ADK 2.0 への非互換性が発生した場合は、[イシュー トラッカー](https://github.com/google/adk-js/issues/new?template=bug_report.md&labels=v2) から報告してください。

### ADK TypeScript 1.x のインストール {#install-ts}

引き続き ADK TypeScript 1.x を使用し、まだ ADK TypeScript 2.0 にアップグレードする準備ができていない場合は、依存関係を 1.x リリース ラインに固定してください。

```shell
npm install @google/adk@^1.6.0
```

## 次のステップ

ADK 2.0 機能でエージェントを構築するための開発者ガイドを参照してください。

-   [**グラフベースのワークフロー**](/ja/graphs/#typescript)
-   [**協調エージェント**](/ja/workflows/collaboration/#typescript)
-   [**動的ワークフロー**](/ja/graphs/dynamic/#typescript)

テストや参考のために、以下の ADK TypeScript 2.0 コードサンプルを確認してください。

-   [**ワークフローのサンプル**](https://github.com/google/adk-js/tree/main/samples/workflows)

ADK TypeScript 2.0 をご覧いただきありがとうございます！[フィードバック](https://github.com/google/adk-js/issues/new)をお待ちしております。
