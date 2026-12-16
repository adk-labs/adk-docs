---
catalog_title: TypeSafe
catalog_description: TypeSafe の意思決定モデルで入力を分類し、ワークフローをルーティングします
catalog_icon: /integrations/assets/adk.png
catalog_tags: ["connectors"]
---

# ADK 向け TypeSafe Jev 分類器モデル

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v2.13.0</span><span class="lst-go">Go v2.7.0</span><span class="lst-preview">実験的機能</span>
</div>

TypeSafe 分類器インテグレーションは、Agent Development Kit (ADK) エージェントを [TypeSafe](https://typesafe.ai) の Jev 意思決定モデルに接続します。Jev モデルは、「このチケットはどのチームが対応すべきですか？」といった入力に対する型付きの質問に回答し、取り得る各回答の確率を返します。TypeSafe によると、Jev はテキストを生成する代わりに単一のフォワードパス（forward pass）で回答を計算します。この分類器は ADK 分類器インターフェースを実装しているため、直接呼び出すことも、分類器ノードで使用してグラフワークフローをルーティングすることもできます。

!!! example "実験的機能"
    TypeSafe 分類器インテグレーションは実験的リリースです。制限事項がある場合があり、本番環境での使用は推奨されません。このインターフェースおよび実装している ADK 分類器インターフェースは、リリース間で変更される可能性があります。

## ユースケース

-   **トリアージ:** サポートチケットを請求（billing）チームまたは技術（technical）チームに振り分けます。
-   **ゲート制御:** オンコールエンジニアを呼び出す前に、リクエストが障害（outage）について記述しているかを確認します。
-   **評価:** 緊急度を低から高まで分類するなど、順序付けられたスケール上にメッセージを位置づけます。

## 前提条件

-   `TYPESAFE_API_KEY` 環境変数に保存された TypeSafe API キー:

    ```bash
    export TYPESAFE_API_KEY="YOUR_TYPESAFE_API_KEY"
    ```

-   ADK Python v2.13.0 以降、または ADK Go v2.7.0 以降。分類器は両言語のコア ADK パッケージに含まれているため、追加でインストールするものはありません。

## 入力を分類する

次の例では、サポートチケットに対して 1 つの `Choice` 質問を行い、選択されたラベルと各ラベルの確率を読み取ります。

=== "Python"

    ```python
    import asyncio

    from google.adk.integrations.typesafe import TypesafeClassifier
    from google.adk.labs.classifiers import Choice

    classifier = TypesafeClassifier()  # Reads TYPESAFE_API_KEY.

    async def main():
        response = await classifier.classify(
            input="My invoice was charged twice.",
            questions={
                "department": Choice(
                    instructions="Which team should handle this support ticket?",
                    criteria={
                        "billing": "Invoices, refunds, or subscription charges",
                        "technical": "Bugs, errors, outages, or API problems",
                    },
                ),
            },
        )
        answer = response.answers["department"]
        print(answer.choice)         # billing
        print(answer.probabilities)  # {'billing': 0.97, 'technical': 0.03}

    asyncio.run(main())
    ```

=== "Go"

    ```go
    import (
        "context"
        "fmt"

        "google.golang.org/adk/v2/exp/classifier"
        "google.golang.org/adk/v2/exp/classifier/typesafe"
    )

    func classifyTicket(ctx context.Context) error {
        // Classify reads TYPESAFE_API_KEY on each call.
        clf, err := typesafe.New(typesafe.Config{})
        if err != nil {
            return err
        }

        resp, err := clf.Classify(ctx, "My invoice was charged twice.",
            map[string]classifier.Question{
                "department": classifier.Choice{
                    Instructions: "Which team should handle this support ticket?",
                    Criteria: map[string]any{
                        "billing":   "Invoices, refunds, or subscription charges",
                        "technical": "Bugs, errors, outages, or API problems",
                    },
                },
            })
        if err != nil {
            return err
        }

        answer := resp.Answers["department"].(classifier.ChoiceAnswer)
        fmt.Println(answer.Choice)        // billing
        fmt.Println(answer.Probabilities) // map[billing:0.97 technical:0.03]
        return nil
    }
    ```

分類器はすべての質問を 1 つのリクエストで送信し、指定した名前のもとで質問ごとに 1 つの回答を返します。同じ入力に対して複数の質問を行う場合は、質問ごとに呼び出すのではなく、同じ呼び出しにまとめて追加してください。

## エージェントで使用する

分類結果に基づいて[グラフワークフロー](/ja/graphs/routes/)を分岐させるには、TypeSafe 分類器を分類器ノードに渡します。ノードは入力に対して 1 つの `Choice` または `Binary` 質問を行い、その回答（`Choice` の場合は選択されたラベル、`Binary` の場合は `true` または `false`）がルートになります。ノードは入力を変更せずにそのまま出力するため、次のノードは分類器が見たのと同じデータを受け取ります。

=== "Python"

    ```python
    from google.adk import Workflow
    from google.adk.agents import Agent
    from google.adk.integrations.typesafe import TypesafeClassifier
    from google.adk.labs.classifiers import Choice, ClassifierNode

    triage = ClassifierNode(
        name="triage",
        classifier=TypesafeClassifier(),
        question=Choice(
            instructions="Which team should handle this support ticket?",
            criteria={
                "billing": "Invoices, refunds, or subscription charges",
                "technical": "Bugs, errors, outages, or API problems",
            },
        ),
    )

    billing_agent = Agent(
        model="gemini-flash-latest",
        name="billing_agent",
        instruction="You are a billing specialist.",
    )
    technical_agent = Agent(
        model="gemini-flash-latest",
        name="technical_agent",
        instruction="You are a support engineer.",
    )

    root_agent = Workflow(
        name="triage_workflow",
        edges=[
            ("START", triage),
            (triage, {"billing": billing_agent, "technical": technical_agent}),
        ],
    )
    ```

=== "Go"

    ```go
    import (
        "google.golang.org/adk/v2/agent"
        "google.golang.org/adk/v2/agent/workflowagent"
        "google.golang.org/adk/v2/exp/classifier"
        "google.golang.org/adk/v2/exp/classifier/typesafe"
        "google.golang.org/adk/v2/workflow"
    )

    func newTriageWorkflow() (agent.Agent, error) {
        clf, err := typesafe.New(typesafe.Config{})
        if err != nil {
            return nil, err
        }

        triage, err := classifier.NewNode(classifier.NodeConfig{
            Name:       "triage",
            Classifier: clf,
            Question: classifier.Choice{
                Instructions: "Which team should handle this support ticket?",
                Criteria: map[string]any{
                    "billing":   "Invoices, refunds, or subscription charges",
                    "technical": "Bugs, errors, outages, or API problems",
                },
            },
        })
        if err != nil {
            return nil, err
        }

        billing := workflow.NewFunctionNode("billing",
            func(_ agent.Context, ticket string) (string, error) {
                return "Sent to billing: " + ticket, nil
            }, workflow.NodeConfig{})
        technical := workflow.NewFunctionNode("technical",
            func(_ agent.Context, ticket string) (string, error) {
                return "Sent to engineering: " + ticket, nil
            }, workflow.NodeConfig{})

        return workflowagent.New(workflowagent.Config{
            Name: "triage_workflow",
            Edges: []workflow.Edge{
                {From: workflow.Start, To: triage},
                {From: triage, To: billing, Route: workflow.StringRoute("billing")},
                {From: triage, To: technical, Route: workflow.StringRoute("technical")},
            },
        })
    }
    ```

`criteria` のラベルがそのままルートになるため、分類器ノードに続く各エッジではいずれかのラベルを使用します。ADK はワークフローを構築する際、デフォルトルートや無条件エッジが残りのラベルを捕捉しない限り、すべてのルートが質問内のラベルであること、およびすべてのラベルに対応するエッジがあることを検証します。

`Binary` 質問では、ノードが `true` にルーティングするタイミングを制御するためにしきい値（`threshold`）を設定します。デフォルトは `0.5` で、より可能性の高い回答にルーティングされます。オンコールエンジニアの呼び出しなど、誤った `true` 判定のコストが誤った `false` 判定よりも高い場合はしきい値を上げてください。ノードはこのしきい値を分類器が返した `true` の確率と比較します。後続のノードが確率を読み取れるようにするには、回答キー（`answer_key`）を設定すると、ノードが完全な回答をそのキーでセッション状態に保存します。

=== "Python"

    ```python
    from google.adk.labs.classifiers import Binary, ClassifierNode

    is_urgent = ClassifierNode(
        name="is_urgent",
        classifier=TypesafeClassifier(),
        question=Binary(
            instructions="Does this ticket describe an outage?",
            criteria="The customer cannot use the product in production.",
        ),
        threshold=0.7,
        answer_key="urgency_answer",
    )
    ```

=== "Go"

    ```go
    threshold := 0.7
    isUrgent, err := classifier.NewNode(classifier.NodeConfig{
        Name:       "is_urgent",
        Classifier: clf,
        Question: classifier.Binary{
            Instructions: "Does this ticket describe an outage?",
            Criteria:     "The customer cannot use the product in production.",
        },
        Threshold: &threshold,
        AnswerKey: "urgency_answer",
    })
    ```

## TypeSafe 向けの質問を作成する

この分類器は 3 つの ADK 質問タイプをサポートしています。各質問タイプは異なる種類の回答を返します。

| 質問 | 尋ねる内容 | 回答 |
| :--- | :--- | :--- |
| `Choice` | 2 つ以上のラベルのうちどれが該当するか | 選択されたラベルと各ラベルの確率 |
| `Binary` | 記述が真であるかどうか | 記述が真である確率 |
| `Score` | レベル 0 から始まり、レベルごとに説明がある順序付きスケール上で入力がどこに該当するか | 期待レベルと各レベルの確率 |

ルートは固定された値の集合のいずれかである必要があるため、分類器ノードは `Choice` と `Binary` の質問のみを受け付けます。スケールに基づいてルーティングするには、`low` と `high` のように対象の範囲をラベルとして持つ `Choice` を使用してください。

Jev から有用な回答を得るには、次のガイドラインに従ってください。

-   **常に指示（`instructions`）を設定する:** TypeSafe に送信するすべての質問には、何を判断するかを示す指示が必要です。分類器はリクエストを送信する前に、指示のない質問を拒否します。
-   **各ラベルを説明する:** `Choice` では、各ラベルがいつ適用されるかの説明をマッピングします。説明は任意ですが、類似したラベル間の境界がどこにあるかをモデルに伝えるのに役立ちます。`Binary` では、`criteria` が真として扱う条件を記述し、それ以外はすべて偽として扱われます。
-   **判断に必要なコンテキストを含める:** 分類器はステートレスであり、セッション履歴を参照しません。判断が過去のターンに依存する場合は、テキストとして、またはロール（`role`）とテキスト（`text`）のオブジェクトのリストなどの JSON として入力に含めてください。

## 設定

モデル、認証情報、エンドポイント、タイムアウト、およびリトライを設定できます。すべてのオプションにはデフォルト値があります。

=== "Python"

    これらのオプションは `TypesafeClassifier` コンストラクタの引数として設定します。

    | オプション | 型 | デフォルト | 説明 |
    | :--- | :--- | :--- | :--- |
    | `model` | `str` | `"jev-latest"` | `"jev-latest"` や、`"jev-1.13"` のような固定バージョンなどの Jev モデル。 |
    | `api_key` | `str` | `TYPESAFE_API_KEY` | TypeSafe API キー。未設定の場合、分類器は呼び出しごとに `TYPESAFE_API_KEY` を読み取ります。 |
    | `base_url` | `str` | 説明を参照 | API のベース URL。デフォルトは `http_client` のベース URL、次に `TYPESAFE_BASE_URL` 環境変数、次に `https://api.typesafe.ai` の順で適用されます。 |
    | `timeout` | `float` | `30.0` | 各リクエストの待機秒数。`http_client` が設定されている場合、デフォルトはそのクライアントのタイムアウトになります。 |
    | `max_attempts` | `int` | `3` | 初回を含む 1 回の呼び出しあたりの試行回数。1 以上である必要があります。 |
    | `http_client` | `httpx.AsyncClient` | `None` | プロキシを設定したクライアントなど、リクエストの送信に使用するクライアント。未設定の場合、呼び出しごとに独自のクライアントを開閉します。 |

=== "Go"

    これらのオプションは `typesafe.New` に渡す `typesafe.Config` のフィールドとして設定します。

    | オプション | 型 | デフォルト | 説明 |
    | :--- | :--- | :--- | :--- |
    | `Model` | `string` | `"jev-latest"` | `"jev-latest"` や、`"jev-1.13"` のような固定バージョンなどの Jev モデル。 |
    | `APIKey` | `string` | `TYPESAFE_API_KEY` | TypeSafe API キー。空の場合、分類器は呼び出しごとに `TYPESAFE_API_KEY` を読み取ります。 |
    | `BaseURL` | `string` | 説明を参照 | API のベース URL。デフォルトは `TYPESAFE_BASE_URL` 環境変数、未設定の場合は `https://api.typesafe.ai` です。 |
    | `Timeout` | `time.Duration` | `30s` | 呼び出し全体ではなく、各試行のタイムアウト。`HTTPClient` が設定されている場合、デフォルトはそのクライアントのタイムアウトになります。 |
    | `MaxAttempts` | `int` | `3` | 初回を含む 1 回の呼び出しあたりの試行回数。リトライを無効にするには `1` を設定します。 |
    | `HTTPClient` | `*http.Client` | 共有クライアント | リクエストの送信に使用するクライアント。デフォルトクライアントはリダイレクトをたどりません。 |

質問に回答するモデルを制御するには、`jev-1.13` のようにモデルバージョンを固定（pin）します。TypeSafe が報告する場合、レスポンスには回答を生成したモデルバージョンが含まれます。プロキシなど TypeSafe 以外のエンドポイントをベース URL に指定する場合は、分類器が `TYPESAFE_API_KEY` 内のキーをそのエンドポイントに送信しないよう、API キーを明示的に設定してください。

## エラーハンドリング

分類器は、HTTP ステータス 429 のレート制限レスポンス、HTTP ステータス 529 の過負荷レスポンス、タイムアウト、および接続切断をリトライします。最大試行回数まで試行間に指数バックオフ（exponential backoff）で待機し、その他のエラーはリトライしません。

=== "Python"

    -   `ValueError` は分類器自身が検出した問題を報告します。API キーの欠落、指示のない質問、テキスト以外のパートを含む入力、または質問と一致しないレスポンスが該当します。
    -   `RuntimeError` は、最後の試行後も継続する 429 または 529 レスポンスを含め、TypeSafe からの HTTP エラーを報告します。メッセージにはステータスコードとレスポンスボディの先頭が含まれます。
    -   `httpx` のタイムアウトまたはネットワーク例外は、最後の試行後も継続するトランスポート障害を報告します。

=== "Go"

    `Classify` メソッドはセンチネル（sentinel）値をラップするエラーを返すため、`errors.Is` で確認できます。TypeSafe からの 2xx 以外のレスポンスは `*typesafe.APIError` であり、レスポンスボディなしでステータスコードとリクエスト ID を保持します。

    ```go
    _, err := clf.Classify(ctx, input, questions)
    var apiErr *typesafe.APIError
    switch {
    case errors.Is(err, typesafe.ErrMissingAPIKey):
        log.Fatal("set TYPESAFE_API_KEY")
    case errors.Is(err, typesafe.ErrRateLimited), errors.Is(err, typesafe.ErrOverloaded):
        // Retries are exhausted. Fall back or try again later.
    case errors.As(err, &apiErr):
        log.Printf("TypeSafe returned %d (request %s)", apiErr.StatusCode, apiErr.RequestID)
    }
    ```

    `typesafe` パッケージでは `ErrInvalidConfig`、`ErrAuthentication`、`ErrBadRequest`、`ErrMalformedResponse`、`ErrAPIStatus` も定義されています。無効な質問または入力は、`classifier.ErrInvalidQuestion` または `classifier.ErrInvalidInput` をラップします。

## 制限事項

-   **テキストおよび JSON 入力のみ:** 分類器は画像、ファイル、およびその他のテキスト以外のコンテンツを拒否します。
-   **指示が必須:** ADK の質問タイプでは任意ですが、TypeSafe ではすべての質問に指示が必要です。
-   **分類器ノードごとに 1 つの質問:** ノードは 1 つのルートのみを出力するため、独立した 2 つの質問で分岐するには 2 つのノードが必要です。
-   **外部サービス:** `base_url` が別の場所を指していない限り、すべての呼び出しは入力を TypeSafe のサーバーに送信し、TypeSafe API キーを必要とします。データを送信する前に、環境外へ持ち出しても問題ないか確認してください。

## 関連リソース

-   [エージェントワークフローのグラフルートを構築する](/ja/graphs/routes/)
-   [`ClassifierNode` ユニットガイド（Python）](https://github.com/google/adk-python/blob/v2.13.0/docs/guides/labs/classifiers/classifier_node/index.md)
-   [分類器ルーティングサンプル（Python）](https://github.com/google/adk-python/tree/v2.13.0/contributing/samples/workflows/classifier_node)
-   [`TypesafeClassifier` ソース（Python）](https://github.com/google/adk-python/tree/v2.13.0/src/google/adk/integrations/typesafe)
-   [`typesafe` パッケージソース（Go）](https://github.com/google/adk-go/tree/v2.7.0/exp/classifier/typesafe)
