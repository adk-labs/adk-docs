# ADK で分類器モデルを使用する

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v2.13.0</span><span class="lst-go">Go v2.7.0</span><span class="lst-java">Java v1.15.0</span><span class="lst-kotlin">Kotlin v1.6.0</span><span class="lst-preview">実験的機能</span>
</div>

Agent Development Kit (ADK) の分類器（classifier）モデルを使用すると、入力に対して型付きの質問を AI モデルに投げかけ、自由形式のテキストではなく構造化された確率分布を受け取ることができます。`LlmClassifier` を使うと、JSON 構造化出力をサポートする任意の AI モデルをラップし、定義したラベル、真偽値の確率、またはスコアレベルに応答を制約できます。また、分類器ノードを使用して分類器をグラフワークフローに直接接続し、返されたラベルや確率のしきい値に基づいて実行をルーティングすることもできます。

分類器モデルを活用することで、一般的なタスクにおけるエージェントの意思決定ロジックを構造化できます。

-   **受信リクエストのトリアージ:** サポートチケットを事前定義されたチームラベルに分類し、該当する専門エージェントへ直接ルーティングします。
-   **リスクの高いツール呼び出しのゲート制御:** 機密性の高いアクションを実行する前に、構造化されたツールペイロードを true/false の質問で評価し、確率のしきい値を使って呼び出しにフラグを立てるか、確認を求めるかを判断します。
-   **大規模な作業の優先順位付け:** 順序付けられた緊急度や重大度レベルで入力を評価し、後続のロジックで使用する数値スコアを算出します。

!!! warning "分類器を唯一のセーフガードとして使用しないでください"

    敵対的入力（adversarial input）によって分類器モデルの回答が影響を受ける可能性があります。
    破壊的なアクションやセキュリティ上機密性の高いアクションの実行を防ぐための唯一のセーフガードとして、分類器モデルに依存しないでください。
    詳細については、[制限事項](#limitations)を参照してください。

!!! example "実験的機能"

    分類器モデル機能は実験的リリースです。[制限事項](#limitations)がある場合があり、本番環境での使用は推奨されません。

## はじめに {#get-started}

以下の例では、非分類器モデルをバックエンドとする `LlmClassifier` を作成し、サポートチケットに対して単一の `Choice` 質問を行います。questions マップのキーは任意に指定でき、レスポンスも同じキーを使用して各回答を返します。

=== "Python"

    ```python
    import asyncio
    from google.adk.labs.classifiers import Choice, LlmClassifier

    async def main():
        classifier = LlmClassifier(model="gemini-flash-latest")

        response = await classifier.classify(
            input="I was charged twice for my subscription this month.",
            questions={
                "team": Choice(
                    instructions="Which team should handle this support ticket?",
                    criteria={
                        "billing": "Invoices, refunds, or subscription charges",
                        "technical": "Bugs, errors, outages, or API problems",
                    },
                ),
            },
        )

        answer = response.answers["team"]
        print(answer.choice)         # "billing"
        print(answer.probabilities)  # for example, {"billing": 0.97, "technical": 0.03}

    asyncio.run(main())
    ```

=== "Go"

    ```go
    package main

    import (
    	"context"
    	"fmt"
    	"log"

    	"google.golang.org/adk/v2/exp/classifier"
    	"google.golang.org/adk/v2/model/gemini"
    	"google.golang.org/genai"
    )

    func main() {
    	ctx := context.Background()

    	llm, err := gemini.NewModel(ctx, "gemini-flash-latest", &genai.ClientConfig{})
    	if err != nil {
    		log.Fatalf("create model: %v", err)
    	}

    	c, err := classifier.NewLLM(classifier.LLMConfig{Model: llm})
    	if err != nil {
    		log.Fatalf("create classifier: %v", err)
    	}

    	resp, err := c.Classify(
    		ctx,
    		"I was charged twice for my subscription this month.",
    		map[string]classifier.Question{
    			"team": classifier.Choice{
    				Instructions: "Which team should handle this support ticket?",
    				Criteria: map[string]any{
    					"billing":   "Invoices, refunds, or subscription charges",
    					"technical": "Bugs, errors, outages, or API problems",
    				},
    			},
    		},
    	)
    	if err != nil {
    		log.Fatalf("classify: %v", err)
    	}

    	answer := resp.Answers["team"].(classifier.ChoiceAnswer)
    	fmt.Println(answer.Choice)        // billing
    	fmt.Println(answer.Probabilities) // for example, map[billing:0.97 technical:0.03]
    }
    ```

=== "Java"

    ```java
    import com.google.adk.classifiers.Answer;
    import com.google.adk.classifiers.ClassifierRequest;
    import com.google.adk.classifiers.ClassifierResponse;
    import com.google.adk.classifiers.LlmClassifier;
    import com.google.adk.classifiers.Question;
    import java.util.Map;

    LlmClassifier classifier =
        LlmClassifier.builder().model("gemini-flash-latest").build();

    Question.Choice teamQuestion =
        Question.Choice.builder()
            .instructions("Which team should handle this support ticket?")
            .criterion("billing", "Invoices, refunds, or subscription charges")
            .criterion("technical", "Bugs, errors, outages, or API problems")
            .build();

    ClassifierRequest request =
        new ClassifierRequest(
            "I was charged twice for my subscription this month.",
            Map.of("team", teamQuestion));

    ClassifierResponse response = classifier.classify(request).blockingGet();
    Answer.ChoiceAnswer answer = (Answer.ChoiceAnswer) response.answers().get("team");
    System.out.println(answer.choice());        // billing
    System.out.println(answer.probabilities()); // for example, {billing=0.97, technical=0.03}
    ```

=== "Kotlin"

    ```kotlin
    @file:OptIn(ExperimentalClassifierApi::class)

    import com.google.adk.kt.annotations.ExperimentalClassifierApi
    import com.google.adk.kt.classifiers.Choice
    import com.google.adk.kt.classifiers.ChoiceAnswer
    import com.google.adk.kt.classifiers.ClassifierRequest
    import com.google.adk.kt.classifiers.LlmClassifier
    import com.google.adk.kt.models.Gemini

    suspend fun classifyTicket() {
      val classifier = LlmClassifier(model = Gemini(name = "gemini-flash-latest"))

      val response =
        classifier.classify(
          ClassifierRequest(
            text = "I was charged twice for my subscription this month.",
            questions =
              mapOf(
                "team" to
                  Choice(
                    instructions = "Which team should handle this support ticket?",
                    criteria =
                      mapOf(
                        "billing" to "Invoices, refunds, or subscription charges",
                        "technical" to "Bugs, errors, outages, or API problems",
                      ),
                  ),
              ),
          )
        )

      val answer = response.answers["team"] as ChoiceAnswer
      println(answer.choice)        // billing
      println(answer.probabilities) // for example, {billing=0.97, technical=0.03}
    }
    ```

## 型付きの質問を行う

`classify` を呼び出すたびに、入力とすべての質問が単一の非ストリーミングリクエストで送信され、生成された JSON レスポンススキーマによって、モデルが定義したラベルやレベルに制約されます。入力には、プレーンテキスト、JSON オブジェクトや配列、またはベースモデルがサポートしている場合は画像を含むモデルコンテンツオブジェクトを渡すことができます。

次の表は、3 つの質問タイプと `LlmClassifier` が各回答を計算する方法をまとめたものです。

| 質問タイプ | 回答タイプ | `LlmClassifier` による回答の計算方法 |
| :--- | :--- | :--- |
| `Choice` | `ChoiceAnswer` | 負の値を `0` にクランプし、確率の合計が `1` になるよう正規化して、最も確率が高いラベルを選択ラベルとして設定します。少なくとも 2 つのラベルが必要です。 |
| `Binary` | `BinaryAnswer` | モデルが返した `true` の確率をそのまま返し、`[0, 1]` の範囲内であることを検証します。 |
| `Score` | `ScoreAnswer` | 負の値を `0` にクランプし、各レベルの確率の合計が `1` になるよう正規化したうえで、`0` から始まるレベルの確率加重和として期待スコアを計算します。少なくとも 2 つのレベルが必要です。 |

モデルが不正な形式の出力を返した場合、質問やオプションを省略した場合、または出力トークンが上限に達した場合、`LlmClassifier` はラベルを推測するのではなくエラーとして失敗します。一部の専用の意思決定モデルでは、同じ呼び出し内の残りの質問には回答しつつ、辞退した個別の質問に対して拒否回答（refusal answer）を返すことができます。

### 質問タイプの選択とバッチ呼び出し

分類リクエストを設計する際は、以下の実装方針を検討してください。

-   **意思決定に合った質問タイプを選ぶ:** 入力が複数の相互排他的なカテゴリのいずれかに属する場合は `Choice`、調整可能なカットオフを持つ Yes/No チェックが必要な場合は `Binary`、順序付けられたルーブリックに基づく連続的な評価が必要な場合は `Score` を使用します。モデルが隣接するラベルを明確に区別できるよう、基準（criteria）の説明は分かりやすく記述してください。
-   **1 回の呼び出しで複数の質問をまとめる:** 同じ入力に対する独立した質問は単一の `classify` リクエストにまとめることで、質問ごとに個別のリクエストを処理する代わりに、モデルが入力を 1 回だけ処理するようにします。
-   **構造化ペイロードをそのまま送信する:** ツールの引数やデータベースレコードを分類する際は、カスタムの文章に整形するのではなく、マップ、リスト、または JSON 構造をそのまま渡します。

以下の例では、1 回の呼び出しで `Choice`、`Score`、`Binary` の各質問を同時に行います。

=== "Python"

    ```python
    import asyncio
    from google.adk.labs.classifiers import Binary, Choice, LlmClassifier, Score

    async def main():
        classifier = LlmClassifier(model="gemini-flash-latest")

        response = await classifier.classify(
            input="Production checkout has been returning 500 errors for 20 minutes!",
            questions={
                "team": Choice(
                    criteria={
                        "billing": "Charges and refunds",
                        "technical": "Bugs and outages",
                    },
                ),
                "urgency": Score(
                    instructions="How urgent is this ticket?",
                    criteria=[
                        "Can wait",
                        "Needs an answer today",
                        "Production is down",
                    ],
                ),
                "angry": Binary(instructions="Is the customer angry?"),
            },
        )

        team = response.answers["team"].choice           # "technical"
        urgency = response.answers["urgency"].score      # for example, 1.9
        angry = response.answers["angry"].probability    # for example, 0.85

    asyncio.run(main())
    ```

=== "Go"

    ```go
    resp, err := c.Classify(
    	ctx,
    	"Production checkout has been returning 500 errors for 20 minutes!",
    	map[string]classifier.Question{
    		"team": classifier.Choice{
    			Criteria: map[string]any{
    				"billing":   "Charges and refunds",
    				"technical": "Bugs and outages",
    			},
    		},
    		"urgency": classifier.Score{
    			Instructions: "How urgent is this ticket?",
    			Criteria: []any{
    				"Can wait",
    				"Needs an answer today",
    				"Production is down",
    			},
    		},
    		"angry": classifier.Binary{
    			Instructions: "Is the customer angry?",
    		},
    	},
    )
    if err != nil {
    	log.Fatalf("classify: %v", err)
    }

    team := resp.Answers["team"].(classifier.ChoiceAnswer).Choice
    urgency := resp.Answers["urgency"].(classifier.ScoreAnswer).Score
    angry := resp.Answers["angry"].(classifier.BinaryAnswer).Probability
    fmt.Printf("team=%s urgency=%.2f angry=%.2f\n", team, urgency, angry)
    ```

=== "Java"

    ```java
    import com.google.adk.classifiers.Answer;
    import com.google.adk.classifiers.ClassifierRequest;
    import com.google.adk.classifiers.ClassifierResponse;
    import com.google.adk.classifiers.Question;
    import java.util.Map;

    ClassifierRequest request =
        new ClassifierRequest(
            "Production checkout has been returning 500 errors for 20 minutes!",
            Map.of(
                "team",
                Question.Choice.builder()
                    .criterion("billing", "Charges and refunds")
                    .criterion("technical", "Bugs and outages")
                    .build(),
                "urgency",
                Question.Score.builder()
                    .instructions("How urgent is this ticket?")
                    .criteria(
                        "Can wait",
                        "Needs an answer today",
                        "Production is down")
                    .build(),
                "angry",
                Question.Binary.builder()
                    .instructions("Is the customer angry?")
                    .build()));

    ClassifierResponse response = classifier.classify(request).blockingGet();
    String team = ((Answer.ChoiceAnswer) response.answers().get("team")).choice();
    double urgency = ((Answer.ScoreAnswer) response.answers().get("urgency")).score();
    double angry = ((Answer.BinaryAnswer) response.answers().get("angry")).probability();
    ```

=== "Kotlin"

    ```kotlin
    import com.google.adk.kt.classifiers.Binary
    import com.google.adk.kt.classifiers.BinaryAnswer
    import com.google.adk.kt.classifiers.Choice
    import com.google.adk.kt.classifiers.ChoiceAnswer
    import com.google.adk.kt.classifiers.ClassifierRequest
    import com.google.adk.kt.classifiers.Score
    import com.google.adk.kt.classifiers.ScoreAnswer

    val response =
      classifier.classify(
        ClassifierRequest(
          text = "Production checkout has been returning 500 errors for 20 minutes!",
          questions =
            mapOf(
              "team" to
                Choice(
                  instructions = null,
                  criteria =
                    mapOf(
                      "billing" to "Charges and refunds",
                      "technical" to "Bugs and outages",
                    ),
                ),
              "urgency" to
                Score(
                  instructions = "How urgent is this ticket?",
                  criteria = listOf("Can wait", "Needs an answer today", "Production is down"),
                ),
              "angry" to Binary(instructions = "Is the customer angry?"),
            ),
        )
      )

    val team = (response.answers["team"] as ChoiceAnswer).choice
    val urgency = (response.answers["urgency"] as ScoreAnswer).score
    val angry = (response.answers["angry"] as BinaryAnswer).probability
    ```

## 分類器ノードでワークフローをルーティングする

分類器ノード（Python、Java、Kotlin では `ClassifierNode`、Go では `classifier.Node`）を使用すると、分類器の回答に基づいて[グラフワークフロー](/ja/graphs/routes/)を直接分岐させることができます。ラベルを出力する LLM エージェントと、そのラベルをルートに変換する別の関数ノードを構築する代わりに、グラフ内に 1 つの分類器ノードを配置するだけで済みます。

ワークフローに分類器ノードを追加する際に考慮すべき主な動作は以下のとおりです。

-   **パススルー出力:** 分類器ノードは、選択されたルートを付与しつつ、入力をそのまま変更せずに出力として渡します。後続のエージェントや関数は、分類ラベルではなく元の入力データを受け取ります。
-   **ビルド時のグラフ検証:** 分類器ノードからのルーティングエッジを含むワークフローを構築する際、ADK はすべての発信ルートが `Choice` 質問のラベル、または `Binary` 質問の真偽値 `true` / `false` ルートと一致することを確認します。また、デフォルトのフォールバックルートや無条件エッジを指定しない限り、取り得る回答に対応するエッジが存在しないワークフローは拒否されます。
-   **Binary のしきい値と回答の保存:** `Binary` 質問の場合、ノードは確率が設定されたしきい値（デフォルトは `0.5`）以上のときに `true` へルーティングします。オンコールエンジニアの呼び出しなど誤検知（false positive）のコストが高い場合はしきい値を上げ、コンテンツの審査対象フラグ付けなど陽性ケースの見逃しのコストが高い場合はしきい値を下げます。セッション状態に完全な回答マップを保存して後続のノードが正確な確率を読み取れるようにするには、`answer_key` を設定します。

以下の例では、2 段階のサポートトリアージワークフローを構築しています。`Choice` ノードがチケットを billing、technical、またはデフォルトの general ハンドラーにルーティングし、technical チケットはしきい値 `0.7` でセッション状態に回答を保存する連結された `Binary` ノードに渡されます。

=== "Python"

    ```python
    from google.adk import Agent, Context, Event, Workflow
    from google.adk.labs.classifiers import (
        Binary,
        Choice,
        ClassifierNode,
        LlmClassifier,
    )
    from google.adk.workflow import DEFAULT_ROUTE

    classifier = LlmClassifier(model="gemini-flash-latest")

    triage = ClassifierNode(
        name="triage",
        classifier=classifier,
        question=Choice(
            instructions="Which team should handle this support ticket?",
            criteria={
                "billing": "Invoices, refunds, or subscription charges",
                "technical": "Bugs, errors, outages, or API problems",
                "general": "Product questions and anything else",
            },
        ),
    )

    is_urgent = ClassifierNode(
        name="is_urgent",
        classifier=classifier,
        question=Binary(
            instructions="Does this ticket describe a production outage?",
        ),
        threshold=0.7,
        answer_key="urgency_answer",
    )

    billing_agent = Agent(
        name="billing_agent",
        model="gemini-flash-latest",
        instruction="You are a billing specialist.",
    )
    general_agent = Agent(
        name="general_agent",
        model="gemini-flash-latest",
        instruction="You answer general product questions.",
    )

    def page_oncall(node_input: str, ctx: Context):
        probability = ctx.state["urgency_answer"]["probability"]
        yield Event(message=f"Paged on-call (urgency {probability:.0%}): {node_input}")

    def eng_queue(node_input: str):
        yield Event(message=f"Filed in engineering queue: {node_input}")

    root_agent = Workflow(
        name="support_triage",
        edges=[
            ("START", triage),
            (
                triage,
                {
                    "billing": billing_agent,
                    "technical": is_urgent,
                    DEFAULT_ROUTE: general_agent,
                },
            ),
            (is_urgent, {True: page_oncall, False: eng_queue}),
        ],
    )
    ```

=== "Go"

    ADK Go では、`Choice` ラベルには `workflow.StringRoute`、`Binary` の回答には `workflow.BoolRoute`、フォールバック分岐には `workflow.Default` を使用します。`Binary` ノードで `workflow.StringRoute("true")` を使用すると、`workflowagent.New` の実行時に検証エラーとなります。

    ```go
    import (
    	"fmt"

    	"google.golang.org/adk/v2/agent"
    	"google.golang.org/adk/v2/agent/llmagent"
    	"google.golang.org/adk/v2/agent/workflowagent"
    	"google.golang.org/adk/v2/exp/classifier"
    	"google.golang.org/adk/v2/workflow"
    )

    triage, err := classifier.NewNode(classifier.NodeConfig{
    	Name:       "triage",
    	Classifier: c,
    	Question: classifier.Choice{
    		Instructions: "Which team should handle this support ticket?",
    		Criteria: map[string]any{
    			"billing":   "Invoices, refunds, or subscription charges",
    			"technical": "Bugs, errors, outages, or API problems",
    			"general":   "Product questions and anything else",
    		},
    	},
    })
    if err != nil {
    	return nil, err
    }

    threshold := 0.7
    isUrgent, err := classifier.NewNode(classifier.NodeConfig{
    	Name:       "is_urgent",
    	Classifier: c,
    	Question: classifier.Binary{
    		Instructions: "Does this ticket describe a production outage?",
    	},
    	Threshold: &threshold,
    	AnswerKey: "urgency_answer",
    })
    if err != nil {
    	return nil, err
    }

    billingAgent, err := llmagent.New(llmagent.Config{
    	Name:        "billing_agent",
    	Model:       llm,
    	Instruction: "You are a billing specialist.",
    })
    if err != nil {
    	return nil, err
    }
    billingNode, err := workflow.NewAgentNode(billingAgent, workflow.NodeConfig{})
    if err != nil {
    	return nil, err
    }

    generalAgent, err := llmagent.New(llmagent.Config{
    	Name:        "general_agent",
    	Model:       llm,
    	Instruction: "You answer general product questions.",
    })
    if err != nil {
    	return nil, err
    }
    generalNode, err := workflow.NewAgentNode(generalAgent, workflow.NodeConfig{})
    if err != nil {
    	return nil, err
    }

    pageOncall := workflow.NewFunctionNode("page_oncall",
    	func(ctx agent.Context, ticket string) (string, error) {
    		val, err := ctx.State().Get("urgency_answer")
    		if err != nil {
    			return "", err
    		}
    		prob := val.(map[string]any)["probability"].(float64)
    		return fmt.Sprintf("Paged on-call (urgency %.0f%%): %s", prob*100, ticket), nil
    	},
    	workflow.NodeConfig{},
    )
    engQueue := workflow.NewFunctionNode("eng_queue",
    	func(_ agent.Context, ticket string) (string, error) {
    		return "Filed in engineering queue: " + ticket, nil
    	},
    	workflow.NodeConfig{},
    )

    edges := workflow.Concat(
    	workflow.Chain(workflow.Start, triage),
    	[]workflow.Edge{
    		{From: triage, To: billingNode, Route: workflow.StringRoute("billing")},
    		{From: triage, To: isUrgent, Route: workflow.StringRoute("technical")},
    		{From: triage, To: generalNode, Route: workflow.Default},
    		{From: isUrgent, To: pageOncall, Route: workflow.BoolRoute(true)},
    		{From: isUrgent, To: engQueue, Route: workflow.BoolRoute(false)},
    	},
    )

    rootAgent, err := workflowagent.New(workflowagent.Config{
    	Name:  "support_triage",
    	Edges: edges,
    })
    ```

=== "Java"

    ADK Java では、`Workflow.builder().edges(...)` を使用して分類器ノードを接続します。`Choice` ラベルには `r.on("label")`、`Binary` の回答には `r.on(true)` と `r.on(false)`、フォールバックルートには `r.otherwise(...)` を使用します。

    ```java
    import com.google.adk.agents.LlmAgent;
    import com.google.adk.classifiers.Classifier;
    import com.google.adk.classifiers.ClassifierNode;
    import com.google.adk.classifiers.LlmClassifier;
    import com.google.adk.classifiers.Question;
    import com.google.adk.workflow.FunctionNodes;
    import com.google.adk.workflow.Node;
    import com.google.adk.workflow.Workflow;
    import java.util.Map;

    Classifier classifier = LlmClassifier.builder().model("gemini-flash-latest").build();

    ClassifierNode triage =
        ClassifierNode.builder()
            .name("triage")
            .classifier(classifier)
            .question(
                Question.Choice.builder()
                    .instructions("Which team should handle this support ticket?")
                    .criterion("billing", "Invoices, refunds, or subscription charges")
                    .criterion("technical", "Bugs, errors, outages, or API problems")
                    .criterion("general", "Product questions and anything else")
                    .build())
            .build();

    ClassifierNode isUrgent =
        ClassifierNode.builder()
            .name("is_urgent")
            .classifier(classifier)
            .question(
                Question.Binary.builder()
                    .instructions("Does this ticket describe a production outage?")
                    .build())
            .threshold(0.7)
            .answerKey("urgency_answer")
            .build();

    LlmAgent billingAgent =
        LlmAgent.builder()
            .name("billing_agent")
            .model("gemini-flash-latest")
            .instruction("You are a billing specialist.")
            .build();

    LlmAgent generalAgent =
        LlmAgent.builder()
            .name("general_agent")
            .model("gemini-flash-latest")
            .instruction("You answer general product questions.")
            .build();

    Node pageOncall =
        FunctionNodes.of(
            "page_oncall",
            String.class,
            String.class,
            (ctx, ticket) -> {
              Map<?, ?> answer = (Map<?, ?>) ctx.state().get("urgency_answer");
              double prob = ((Number) answer.get("probability")).doubleValue();
              return String.format("Paged on-call (urgency %.0f%%): %s", prob * 100, ticket);
            });

    Node engQueue =
        FunctionNodes.of(
            "eng_queue",
            String.class,
            String.class,
            (ctx, ticket) -> "Filed in engineering queue: " + ticket);

    Workflow supportTriage =
        Workflow.builder()
            .name("support_triage")
            .edges(g -> {
              g.fromStart()
                  .then(triage)
                  .route(r -> {
                    r.on("billing").then(billingAgent);
                    r.on("technical").then(isUrgent);
                    r.otherwise(generalAgent);
                  });
              g.from(isUrgent)
                  .route(r -> {
                    r.on(true).then(pageOncall);
                    r.on(false).then(engQueue);
                  });
            })
            .build();
    ```

=== "Kotlin"

    ADK Kotlin では、`workflow` ビルダー内で分類器ノードを接続します。`Choice` ラベルには文字列キー、`Binary` の回答には真偽値キー `on(true)` と `on(false)`、フォールバック分岐には `otherwise(...)` を使用します。

    ```kotlin
    @file:OptIn(ExperimentalClassifierApi::class)

    import com.google.adk.kt.agents.Instruction
    import com.google.adk.kt.agents.LlmAgent
    import com.google.adk.kt.annotations.ExperimentalClassifierApi
    import com.google.adk.kt.classifiers.Binary
    import com.google.adk.kt.classifiers.Choice
    import com.google.adk.kt.classifiers.ClassifierNode
    import com.google.adk.kt.classifiers.LlmClassifier
    import com.google.adk.kt.models.Gemini
    import com.google.adk.kt.workflow.Start
    import com.google.adk.kt.workflow.node
    import com.google.adk.kt.workflow.workflow

    val model = Gemini(name = "gemini-flash-latest")
    val classifier = LlmClassifier(model = model)

    val triage =
      ClassifierNode(
        name = "triage",
        classifier = classifier,
        question =
          Choice(
            instructions = "Which team should handle this support ticket?",
            criteria =
              mapOf(
                "billing" to "Invoices, refunds, or subscription charges",
                "technical" to "Bugs, errors, outages, or API problems",
                "general" to "Product questions and anything else",
              ),
          ),
      )

    val isUrgent =
      ClassifierNode(
        name = "is_urgent",
        classifier = classifier,
        question = Binary(instructions = "Does this ticket describe a production outage?"),
        threshold = 0.7,
        answerKey = "urgency_answer",
      )

    val billingAgent =
      LlmAgent(
        name = "billing_agent",
        model = model,
        instruction = Instruction("You are a billing specialist."),
      )

    val generalAgent =
      LlmAgent(
        name = "general_agent",
        model = model,
        instruction = Instruction("You answer general product questions."),
      )

    val pageOncall =
      node<String, String>("page_oncall") { ctx, ticket ->
        val answer = ctx.state["urgency_answer"] as Map<*, *>
        val prob = (answer["probability"] as Number).toDouble()
        "Paged on-call (urgency ${(prob * 100).toInt()}%): $ticket"
      }

    val engQueue =
      node<String, String>("eng_queue") { _, ticket ->
        "Filed in engineering queue: $ticket"
      }

    val supportTriage =
      workflow("support_triage") {
        chain(Start, triage).route {
          "billing" then billingAgent
          "technical" then isUrgent
          otherwise(generalAgent)
        }
        isUrgent.route {
          on(true) then pageOncall
          on(false) then engQueue
        }
      }
    ```

## 設定オプション

オプション名は各言語の命名規則に従います（Python では `snake_case`、Go では `PascalCase`、Java と Kotlin では `camelCase`）。

### LLM 分類器のオプション

`LlmClassifier` は以下のオプションで設定します。

| オプション | 型 | デフォルト | 説明 |
| :--- | :--- | :--- | :--- |
| `model` | モデル名またはモデルインスタンス | 必須 | 分類の質問に回答するモデル。JSON 構造化出力スキーマをサポートしている必要があります。Go と Kotlin では構築済みのモデルインスタンスが必要です。Python と Java では登録済みのモデル名も受け付けます。 |
| `generate_content_config` | `GenerateContentConfig` または null | `None` / `null` | temperature、出力トークン上限、thinking 設定などの追加の生成パラメータ。システム指示やレスポンススキーマを設定してはいけません。Go では、ツール、ツール設定、または JSON 以外のレスポンス MIME タイプも設定しないでください。 |

### 分類器ノードのオプション

分類器ノードは、説明、リトライポリシー、タイムアウト、スキーマなどの標準的なベースワークフローノードのオプションに加えて、以下のオプションで設定します。

| オプション | 型 | デフォルト | 説明 |
| :--- | :--- | :--- | :--- |
| `name` | 文字列 | 必須 | ワークフローグラフ内でのノードの一意な識別子。 |
| `classifier` | 分類器インスタンス | 必須 | ノードの質問に回答する任意の分類器実装。 |
| `question` | `Choice` または `Binary` | 必須 | 発信ルートを選択する回答を得るための単一の質問。分類器ノードは構築時に `Score` 質問を拒否します。 |
| `threshold` | `[0, 1]` の数値 | `0.5` | `Binary` 質問が `true` にルーティングされる確率のカットオフ値（この値以上で `true`）。`Choice` 質問にこのオプションを設定すると検証エラーになります。 |
| `answer_key` | 文字列または null | `None` / `null` | シリアライズされた完全な回答マップをノードが保存するセッション状態のキー。省略された場合、ノードはセッション状態を変更しません。 |

## 高度な応用

このセクションでは、分類器の切り替え、入力の構造化、生成出力の調整など、分類器モデルの高度な使用方法について説明します。

### 分類器の実装を切り替える

`LlmClassifier` は共通の分類器インターフェース（Python では `BaseClassifier`、Go、Java、Kotlin では `Classifier`）を実装しているため、すでに設定済みの任意の LLM から始めて、後から後続のコードやワークフローノードを変更せずに、専用の意思決定モデルや独自のカスタム分類器実装へ切り替えることができます。専用の意思決定モデルは、自由形式のテキストを生成せずに分類の回答を返します。組み込みの専用意思決定モデルの実装は言語 SDK ごとに異なりますが、共通の分類器インターフェースを直接実装することも可能です。たとえば、[Gemini Decisions API 分類器](/ja/agents/models/classifiers/gemini-decisions/)や [TypeSafe Jev 分類器モデル](/ja/agents/models/classifiers/typesafe-jev/)は、ADK エージェントで利用可能な専用の意思決定モデルです。

### 構造化入力の分類と生成設定の調整

ツール呼び出し、レコード、またはマルチターン履歴を分類するには、構造化された JSON 入力を使用します。分類器はステートレスであるため、判断が過去のメッセージに依存する場合は、たとえば `{"role": ..., "text": ...}` オブジェクトのリストとして、以前の会話ターンを入力に含めてください。

一度に多くの質問を分類する場合は、生成設定を渡して出力トークン上限を引き上げたり、temperature などのサンプリングパラメータを調整したりします。thinking モデルでは thinking トークンも出力トークン上限にカウントされるため、thinking バジェットを下げることも回答の途切れを防ぐのに役立ちます。生成設定にはシステム指示やレスポンススキーマを設定しないでください。`LlmClassifier` は質問からこれらを構築するため、指定された設定を拒否します。

=== "Python"

    ```python
    import asyncio
    from google.adk.labs.classifiers import Binary, LlmClassifier
    from google.genai import types

    async def main():
        classifier = LlmClassifier(
            model="gemini-flash-latest",
            generate_content_config=types.GenerateContentConfig(
                temperature=0.0,
                max_output_tokens=256,
            ),
        )

        response = await classifier.classify(
            input={"tool": "run_sql", "args": {"query": "DELETE FROM customers"}},
            questions={
                "risky": Binary(
                    instructions="Would this tool call delete or modify data?",
                ),
            },
        )

    asyncio.run(main())
    ```

=== "Go"

    ```go
    temp := float32(0.0)
    c, err := classifier.NewLLM(classifier.LLMConfig{
    	Model: llm,
    	GenerateContentConfig: &genai.GenerateContentConfig{
    		Temperature:     &temp,
    		MaxOutputTokens: 256,
    	},
    })
    if err != nil {
    	log.Fatalf("create classifier: %v", err)
    }

    resp, err := c.Classify(
    	ctx,
    	map[string]any{
    		"tool": "run_sql",
    		"args": map[string]any{"query": "DELETE FROM customers"},
    	},
    	map[string]classifier.Question{
    		"risky": classifier.Binary{
    			Instructions: "Would this tool call delete or modify data?",
    		},
    	},
    )
    ```

=== "Java"

    ```java
    import com.google.adk.classifiers.ClassifierContent;
    import com.google.adk.classifiers.ClassifierRequest;
    import com.google.adk.classifiers.LlmClassifier;
    import com.google.adk.classifiers.Question;
    import com.google.genai.types.GenerateContentConfig;
    import java.util.Map;

    LlmClassifier classifier =
        LlmClassifier.builder()
            .model("gemini-flash-latest")
            .generateContentConfig(
                GenerateContentConfig.builder()
                    .temperature(0.0f)
                    .maxOutputTokens(256)
                    .build())
            .build();

    ClassifierContent payload =
        ClassifierContent.parse(
            "{\"tool\":\"run_sql\",\"args\":{\"query\":\"DELETE FROM customers\"}}");

    ClassifierRequest request =
        new ClassifierRequest(
            payload,
            Map.of(
                "risky",
                Question.Binary.builder()
                    .instructions("Would this tool call delete or modify data?")
                    .build()));

    var response = classifier.classify(request).blockingGet();
    ```

=== "Kotlin"

    ```kotlin
    import com.google.adk.kt.classifiers.Binary
    import com.google.adk.kt.classifiers.ClassifierContent
    import com.google.adk.kt.classifiers.ClassifierRequest
    import com.google.adk.kt.classifiers.LlmClassifier
    import com.google.adk.kt.models.Gemini
    import com.google.adk.kt.types.GenerateContentConfig

    val classifier =
      LlmClassifier(
        model = Gemini(name = "gemini-flash-latest"),
        generateContentConfig =
          GenerateContentConfig(
            temperature = 0.0f,
            maxOutputTokens = 256,
          ),
      )

    val payload =
      ClassifierContent.parse(
        """{"tool":"run_sql","args":{"query":"DELETE FROM customers"}}"""
      )

    val response =
      classifier.classify(
        ClassifierRequest(
          input = payload,
          questions =
            mapOf(
              "risky" to Binary(instructions = "Would this tool call delete or modify data?"),
            ),
        )
      )
    ```

## 制限事項 {#limitations}

-   **自己申告の確率:** `LlmClassifier` クラスは、校正された頻度やトークンの対数確率ではなく、言語モデルが生成した確率を報告するため、過信（overconfident）になることがあります。しきい値に依存する前に、評価データセットで検証してください。
-   **呼び出しごとに 1 回のフルモデルターン:** 各 `LlmClassifier` の呼び出しは、生成されたプロンプト指示とレスポンススキーマを含む完全なモデルリクエストを行うため、レイテンシとトークン使用量は同じモデルへの他の非ストリーミング呼び出しと同等になります。専用の意思決定モデルを使用すると、自由形式のテキストを生成せずに分類の質問に回答できます。
-   **プロンプトインジェクションのリスク:** `LlmClassifier` は入力を厳密にデータとして扱うようモデルに指示しますが、敵対的入力によってモデルの回答が影響を受ける可能性は依然として残ります。破壊的なアクションやセキュリティ上機密性の高いアクションの唯一のセーフガードとして分類器を使用しないでください。
-   **JSON 構造化出力が必須:** JSON レスポンススキーマをサポートしていないベースモデルは失敗するか、`LlmClassifier` が拒否する出力を生成します。
-   **分類器ノードごとに単一の離散的な質問:** 各分類器ノードは、`Choice` または `Binary` の質問を 1 つだけ行います。数値スケールでルーティングするには、ラベル付きの範囲を持つ `Choice` 質問を使用するか、カスタム関数ノード内で `classify` を直接呼び出してください。
-   **実験的 API の安定性:** 分類器 API は実験的機能であり、リリース間で変更される可能性があります。実験的なパッケージパスやオプトインアノテーションについては、[はじめに](#get-started)の言語タブを確認してください。

## 次のステップ

-   [ADK 向け Gemini Decisions API 分類器](/ja/agents/models/classifiers/gemini-decisions/)
-   [ADK 向け TypeSafe Jev 分類器モデル](/ja/agents/models/classifiers/typesafe-jev/)
-   [エージェントワークフローのグラフルートを構築する](/ja/graphs/routes/)
-   [ADK エージェントの AI モデル](/ja/agents/models/)
-   [ワークフローノードとエージェントでのデータ処理](/ja/graphs/data-handling/)
