# エージェントのモデルフォールバックオプションを設定する

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v2.9.0</span><span class="lst-go">Go v2.9.0</span><span class="lst-preview">試験運用</span>
</div>

モデルプロバイダーは、リクエストにレート制限を適用したり、一時的な障害を
発生させたりすることがあります。回復パスがなければ、1 回の HTTP `429` または
`503` レスポンスでエージェントの実行が終了してしまう可能性があります。モデル
フォールバックを使用すると、順序付けられたモデルのシーケンスを設定し、現在の
モデルが再試行可能なエラーを返したときに Agent Development Kit (ADK) が
自動的に次のモデルへ切り替えることができます。

一般的な信頼性シナリオでエージェントの応答性を維持するために、モデル
フォールバックを活用してください:

*   **レート制限と障害の吸収:** プライマリモデルが HTTP `429`（Too Many
    Requests）または `503`（Service Unavailable）エラーを返したときに、
    バックアップモデルへ切り替えます。
*   **ティア別のグレースフルデグラデーション:** ピークトラフィック時に、
    フラッグシップ推論モデルを別のクォータプールやティアのバックアップモデルと
    組み合わせます。
*   **プロバイダー間のフェイルオーバー:** Gemini モデルから Claude モデルへの
    フォールバックなど、異なるプロバイダーのバックアップモデルを設定します。

フォールバックモデルは標準の ADK モデルインターフェースを実装しているため、
ツール、セッション、コールバック、またはワークフローを変更することなく、
エージェントのモデルとして直接渡すことができます。

!!! example "試験運用"

    モデルフォールバックのサポートは試験運用リリースです。[制限事項](#limitations)が
    ある場合があり、本番環境での使用は推奨されません。

## はじめに

プライマリモデルを先頭に、1 つ以上のバックアップモデルをその後に配置して
フォールバックモデルを設定し、エージェントに渡します:

=== "Python"

    ```python
    from google.adk.agents import LlmAgent
    from google.adk.models import FallbackModel

    root_agent = LlmAgent(
        name="reliable_agent",
        model=FallbackModel(
            models=["gemini-pro-latest", "gemini-flash-latest"],
        ),
        instruction="You are a helpful assistant.",
    )
    ```

=== "Go"

    ```go
    package main

    import (
    	"context"
    	"log"
    	"os"

    	"google.golang.org/adk/v2/agent/llmagent"
    	"google.golang.org/adk/v2/exp/fallbackmodel"
    	"google.golang.org/adk/v2/model"
    	"google.golang.org/adk/v2/model/gemini"
    	"google.golang.org/genai"
    )

    func main() {
    	ctx := context.Background()
    	cfg := &genai.ClientConfig{APIKey: os.Getenv("GOOGLE_API_KEY")}

    	primary, err := gemini.NewModel(ctx, "gemini-pro-latest", cfg)
    	if err != nil {
    		log.Fatalf("Failed to create primary model: %v", err)
    	}
    	backup, err := gemini.NewModel(ctx, "gemini-flash-latest", cfg)
    	if err != nil {
    		log.Fatalf("Failed to create backup model: %v", err)
    	}

    	llm, err := fallbackmodel.New(fallbackmodel.Config{
    		Models: []model.LLM{primary, backup},
    	})
    	if err != nil {
    		log.Fatalf("Failed to create fallback model: %v", err)
    	}

    	reliableAgent, err := llmagent.New(llmagent.Config{
    		Name:        "reliable_agent",
    		Model:       llm,
    		Instruction: "You are a helpful assistant.",
    	})
    	if err != nil {
    		log.Fatalf("Failed to create agent: %v", err)
    	}
    	_ = reliableAgent
    }
    ```

プライマリモデルが再試行可能な HTTP ステータスコードを返すと、ADK は失敗した
試行の変更を引き継ぐことなく、リスト内の次のモデルへクリーンなリクエストを
送信します。

## モデルフォールバックを設定する

ADK は設定された各モデルを順番に試行し、ターンごとに各モデルを 1 回ずつ
試行します。各バックアップモデルは元のリクエスト状態を受け取るため、失敗した
試行におけるプロバイダー固有のヘッダーや設定が後続の呼び出しに漏れることは
ありません。信頼性の高い結果を得るために、フォールバックチェーンを設計する際は
以下の実装上の判断を考慮してください。

### 再試行可能な HTTP ステータスコードのカスタマイズ {#customize-retriable-http-status-codes}

デフォルトでは、ADK はプロバイダーエラーに `429`（Too Many Requests）、
`500`（Internal Server Error）、`502`（Bad Gateway）、`503`（Service
Unavailable）、または `504`（Gateway Timeout）のいずれかの HTTP ステータス
コードが含まれている場合にのみフェイルオーバーします。ADK は、HTTP `408`
（Request Timeout）や、接続リセット、DNS エラー、キャンセルされたコンテキストなど
HTTP ステータスコードを持たないエラーをデフォルトのフェイルオーバーから意図的に
除外しています。タイムアウトや接続の切断では、最初のプロバイダーがすでに
リクエストを処理したかどうかを ADK が判断できないため、自動的にフェイルオーバー
すると同じプロンプトが 2 回実行される可能性があるためです。

たとえば、`429` のみでフェイルオーバーするようにステータスコードのセットを
絞り込んだり、HTTP `529` のようなプロバイダー固有の過負荷コードを追加して
デフォルトを拡張したりできます:

=== "Python"

    `FallbackModel.DEFAULT_STATUS_CODES` を拡張するか、カスタムの `frozenset` を
    `retriable_status_codes` に渡します:

    ```python
    from google.adk.models import FallbackModel

    model = FallbackModel(
        models=["gemini-pro-latest", "gemini-flash-latest"],
        retriable_status_codes=FallbackModel.DEFAULT_STATUS_CODES | {529},
    )
    ```

=== "Go"

    呼び出しごとに新しいスライスを返す `fallbackmodel.DefaultStatusCodes()` に
    コードを追加し、`RetriableStatusCodes` に渡します。オプションで `Logger` を
    渡して、各フェイルオーバーを `DEBUG` レベルで記録することもできます:

    ```go
    import (
    	"log/slog"

    	"google.golang.org/adk/v2/exp/fallbackmodel"
    	"google.golang.org/adk/v2/model"
    	"google.golang.org/adk/v2/model/anthropicmodel"
    )

    func newFallbackModel(primary, backup model.LLM) (model.LLM, error) {
    func newFallbackModel(primary, backup model.LLM) (model.LLM, error) {
    	codes := append(fallbackmodel.DefaultStatusCodes(), anthropicmodel.StatusOverloaded)

    	return fallbackmodel.New(fallbackmodel.Config{
    		Models:               []model.LLM{primary, backup},
    		RetriableStatusCodes: codes,
    		Logger:               slog.Default(), // Ensure the handler level allows DEBUG logs.
    	})
    }
    	})
    }
    ```

### モデルごとの設定とクロスプロバイダーのバックアップを組み合わせる

モデルフォールバックは各エントリを 1 回ずつ試行し、単一モデルでの再試行は個別の
モデル設定に委ねます。再試行をモデル層に任せることで、独立した 2 つの層にまたがって
再試行回数が乗算されるのを防ぎます。プライマリモデルまたはバックアップモデルに
独自の再試行ポリシー、クライアント設定、またはプロバイダークラスが必要な場合は、
プレーンなモデル名の代わりに設定済みのモデルインスタンスを渡してください:

=== "Python"

    ```python
    from google.adk.agents import LlmAgent
    from google.adk.models import FallbackModel
    from google.adk.models.google_llm import Gemini
    from google.genai import types

    root_agent = LlmAgent(
        name="reliable_agent",
        model=FallbackModel(
            models=[
                Gemini(
                    model="gemini-pro-latest",
                    retry_options=types.HttpRetryOptions(attempts=3),
                ),
                "gemini-flash-latest",
            ],
        ),
        instruction="You are a helpful assistant.",
    )
    ```

    LiteLLM 経由でアクセスするプロバイダーをラップするには、`FallbackModel` 内の
    エントリとして [`LiteLlm`](litellm.md) インスタンスを含めることもできます。

=== "Go"

    ```go
    import (
    	"context"
    	"os"

    	"google.golang.org/adk/v2/agent"
    	"google.golang.org/adk/v2/agent/llmagent"
    	"google.golang.org/adk/v2/exp/fallbackmodel"
    	"google.golang.org/adk/v2/model"
    	"google.golang.org/adk/v2/model/anthropicmodel"
    	"google.golang.org/adk/v2/model/gemini"
    	"google.golang.org/genai"
    )

    func newCrossProviderAgent(ctx context.Context) (agent.Agent, error) {
    	primary, err := gemini.NewModel(ctx, "gemini-pro-latest", &genai.ClientConfig{
    		APIKey: os.Getenv("GOOGLE_API_KEY"),
    	})
    	if err != nil {
    		return nil, err
    	}

    	maxRetries := 2
    	backup, err := anthropicmodel.NewModel(ctx, "claude-sonnet-4-6", anthropicmodel.ClientConfig{
    		APIKey:     os.Getenv("ANTHROPIC_API_KEY"),
    		MaxRetries: &maxRetries,
    	})
    	if err != nil {
    		return nil, err
    	}

    	llm, err := fallbackmodel.New(fallbackmodel.Config{
    		Models: []model.LLM{primary, backup},
    	})
    	if err != nil {
    		return nil, err
    	}

    	return llmagent.New(llmagent.Config{
    		Name:        "reliable_agent",
    		Model:       llm,
    		Instruction: "You are a helpful assistant.",
    	})
    }
    ```

    Go では、各モデルを明示的に構築するか、名前パターンを登録している場合は
    `model.NewLLM` を使用し、得られた `model.LLM` の値を `Config.Models` に渡します。

固定の順序でフェイルオーバーするのではなく、入力内容や複雑さに基づいてリクエスト
ごとに動的にモデルを選択する必要がある場合は、サポートされている言語で
[モデルルーティング](routing.md)を使用してください。

### すべてのモデルが失敗した場合のエラー処理

フォールバックシーケンス内のすべてのモデルが失敗すると、ADK は最後のモデルの
エラーをエージェントフローに伝播します。ADK は再試行不可能なエラーも伝播し、
モデルがすでに最初のレスポンスチャンクを返した後に発生したストリーミングエラーも
伝播します。2 つの異なるモデルの出力を 1 つのターンに繋ぎ合わせるとレスポンスが
破損するためです。

エラーで実行を終了する代わりにユーザーフレンドリーなメッセージを返すには、
[モデルエラーコールバック](/ja/callbacks/types-of-callbacks/)または同等の
[プラグイン](/ja/plugins/)フックでエラーをインターセプトします。

## 設定オプション

以下のオプションは、サポートされている各言語で、順序付けられたモデルリスト、
フェイルオーバーステータスコード、およびオプションの診断を制御します。

=== "Python"

    `google.adk.models.FallbackModel` を以下のフィールドで設定します:

    | オプション | 型 | デフォルト | 説明 |
    | :--- | :--- | :--- | :--- |
    | `models` | `list[str \| BaseLlm]` | 必須 | 試行するモデル名または `BaseLlm` インスタンスの順序付きリスト。少なくとも 1 つのエントリを含める必要があり、最初のエントリがプライマリモデルになります。 |
    | `retriable_status_codes` | `frozenset[int]` | `FallbackModel.DEFAULT_STATUS_CODES` (`{429, 500, 502, 503, 504}`) | 次のモデルへのフェイルオーバーをトリガーする HTTP ステータスコード。フェイルオーバーを無効にするには空の `frozenset()` を渡します。 |

    ADK は `models` の最初のエントリから継承された `model` 属性を自動的に導出する
    ため、`FallbackModel` コンストラクタに `model` を渡さないでください。ADK は
    各フェイルオーバーを `google_adk` ロガーに `WARNING` レベルで記録します。

=== "Go"

    `google.golang.org/adk/v2/exp/fallbackmodel.Config` を設定し、
    `fallbackmodel.New` に渡します:

    | オプション | 型 | デフォルト | 説明 |
    | :--- | :--- | :--- | :--- |
    | `Models` | `[]model.LLM` | 必須 | 試行する `model.LLM` インスタンスの順序付きスライス。少なくとも 1 つのエントリを含める必要があり、`nil` のエントリは許可されません。最初のエントリがプライマリモデルになります。 |
    | `RetriableStatusCodes` | `[]int` | `fallbackmodel.DefaultStatusCodes()` (`429`, `500`, `502`, `503`, `504`) | 次のモデルへのフェイルオーバーをトリガーする HTTP ステータスコード。空の場合、ADK は `DefaultStatusCodes()` を使用します。 |
    | `Logger` | `*slog.Logger` | `nil` | 各フェイルオーバー時に `DEBUG` レコード（`model`、`status_code`、`next_model`）を受信するオプションの構造化ロガー。`nil` の場合、ADK はフォールバックレコードを記録しません。 |

    返された `model.LLM` は呼び出しごとの状態を保持しないため、ラップされたモデルが
    並行使用に対して安全であれば、並行使用に対して安全です。

## 制限事項 {#limitations}

モデルフォールバックを使用する際は、以下の制限事項を考慮してください:

*   **試験運用ステータスと機能フラグ:** API は今後のリリースで変更される可能性が
    あります。Python では `FallbackModel` はデフォルトで有効になっており、初回
    構築時に試験運用版の警告を出力し、`ADK_DISABLE_FALLBACK_MODEL` 環境変数を
    設定するとエラーを発生させます。
*   **ステータスベースのフェイルオーバーのみ:** 到達不能なホスト、切断された
    ソケット、DNS エラー、キャンセルされたコンテキストなど、認識可能な HTTP
    ステータスコードを持たないエラーは、フォールバックせずにそのまま伝播します。
    [再試行可能な HTTP ステータスコードのカスタマイズ](#customize-retriable-http-status-codes)を
    参照してください。
*   **ストリーム途中でのフェイルオーバー不可:** 1 つのターンでモデルが最初の
    レスポンスを返すと、そのターンはそのモデルに固定され、それ以降のエラーは
    伝播します。
*   **機能（capabilities）はプライマリモデルから取得:** ADK はいずれかのモデルを
    呼び出す前に、プライマリモデルが報告する機能（Go の場合は Google バックエンドの
    バリアントも含む）を使用して各リクエストを構築します。ツールと出力スキーマの
    組み合わせなど、プライマリモデルが必要とする機能とバックアップモデルが互換性を
    保つようにしてください。
*   **ライブセッションの制約:** Python では、`FallbackModel.connect()` は新しい
    ライブ接続を確立する間にのみフェイルオーバーします。接続が開かれた後のエラーは
    伝播し、セッション再開（resumption）の再接続は元のモデルに固定されたままに
    なります。Go では、`fallbackmodel` パッケージはライブセッション（`RunLive`）を
    サポートしていません。
*   **Python での遅延モデル解決:** ADK は `models` 内の文字列エントリを初回使用時に
    解決するため、バックアップモデル名のスペルミスはフェイルオーバーがそのエントリに
    到達したときにのみ失敗します。Go では、`fallbackmodel.New` を呼び出す前に
    すべてのエントリを構築します。

## 次のステップ

*   ルーティング関数を使用してリクエストごとに動的にモデルを選択するには、
    [モデル間でルーティングする](routing.md)を参照してください。
*   Gemini モデル、認証、およびクライアントオプションを設定するには、
    [Google Gemini モデル](google-gemini/index.md)を参照してください。
*   モデルエラーコールバックでモデルエラーをインターセプトするには、
    [コールバックの種類](/ja/callbacks/types-of-callbacks/)を参照してください。
