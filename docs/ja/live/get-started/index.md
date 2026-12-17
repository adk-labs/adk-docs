# ライブエージェントを使ってみる

クイックスタートでは、マイクをキャプチャし、エージェントの応答を再生し、文字起こし（transcript）をレンダリングするブラウザクライアントがすでに同梱されている `adk web` でエージェントを実行します。エージェントを作成してモデルを選択するだけで、クライアントコードを記述する必要はありません。

エージェントには、双方向ストリーミング接続を維持できるモデルが必要です。現在のリストと設定方法については、[サポート対象モデル](../models.md) を参照してください。

## 言語の選択

<div class="grid cards" markdown>

-   :fontawesome-brands-python:{ .lg .middle } **Python**

    ---

    ADK をセットアップし、音声エージェントを構築して、`adk web` で対話します。

    [:octicons-arrow-right-24: Python クイックスタート](streaming-python.md)

-   :fontawesome-brands-golang:{ .lg .middle } **Go**

    ---

    Go モジュールをセットアップし、音声エージェントを構築して、ADK Web で対話します。

    [:octicons-arrow-right-24: Go クイックスタート](streaming-go.md)

-   :fontawesome-brands-java:{ .lg .middle } **Java**

    ---

    Maven をセットアップし、音声エージェントを構築して、`adk web` またはカスタムオーディオアプリで実行します。

    [:octicons-arrow-right-24: Java クイックスタート](streaming-java.md)

-   :simple-kotlin:{ .lg .middle } **Kotlin**

    ---

    Gradle をセットアップし、音声エージェントを構築して、`AdkDevServer` で実行します。

    [:octicons-arrow-right-24: Kotlin クイックスタート](streaming-kotlin.md)

</div>

## 次のステップ

- **[設定](../configuration.md)** — 音声、言語、文字起こし、ターン検出を設定します。
- **[ツール](../tools.md)** — 実行中に結果をストリーミングで返すツールを含め、会話の途中で呼び出せるツールをエージェントに提供します。
- **[セッション](../sessions.md)** と **[イベント](../events.md)** — `run_live()` ループと、そこから返されるすべてのイベント。
- **[評価](../evaluation.md)** — リリース前に音声会話をスコアリングします。
- **[カスタムサーバーの構築](../custom-server.md)** — `adk web` は開発用クライアントであるため、独自のサーバーとクライアントの背後でライブエージェントを実行する方法を解説します。