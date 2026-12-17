# ADK에서 분류기 모델 사용하기

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v2.13.0</span><span class="lst-go">Go v2.7.0</span><span class="lst-java">Java v1.15.0</span><span class="lst-kotlin">Kotlin v1.6.0</span><span class="lst-preview">실험적 기능</span>
</div>

Agent Development Kit(ADK)의 분류기(classifier) 모델을 사용하면 AI 모델에 입력에 대한 타입이 지정된(typed) 질문을 던지고, 자유 형식 텍스트 대신 구조화된 확률 분포를 받을 수 있습니다. JSON 구조화 출력을 지원하는 모든 AI 모델을 `LlmClassifier`로 감싸면, 모델의 응답을 사용자가 정의한 레이블, 불리언(boolean) 확률, 또는 점수(score) 수준으로 제한할 수 있습니다. 또한 분류기 노드를 사용하여 분류기를 그래프 워크플로에 직접 연결하면 반환된 레이블이나 확률 임계값을 기준으로 실행 경로를 분기할 수 있습니다.

분류기 모델을 활용하면 다음과 같은 일반적인 작업에서 에이전트의 의사결정 로직을 구조화할 수 있습니다.

-   **수신 요청 분류(트리아지):** 지원 티켓을 사전 정의된 팀 레이블로 분류하고, 해당하는 전문 에이전트로 바로 라우팅합니다.
-   **위험한 도구 호출 제어:** 민감한 작업을 실행하기 전에 구조화된 도구 페이로드에 대해 참/거짓 질문으로 평가하고, 확률 임계값을 사용해 호출을 플래그로 표시하거나 사용자 승인을 요청할 시점을 결정합니다.
-   **대규모 작업 우선순위 지정:** 정렬된 긴급도 또는 심각도 수준에 따라 입력을 평가하여 후속 로직에 사용할 수치 점수를 계산합니다.

!!! warning "분류기를 유일한 안전장치로 사용하지 마세요"

    적대적 입력(adversarial input)은 분류기 모델의 답변에 영향을 미칠 수 있습니다.
    파괴적이거나 보안에 민감한 작업의 실행을 방지하는 유일한 안전장치로
    분류기 모델에만 의존하지 마세요.
    자세한 내용은 [제한 사항](#limitations)을 참고하세요.

!!! example "실험적 기능"

    분류기 모델 기능은 실험적(experimental) 릴리스입니다.
    [제한 사항](#limitations)이 있을 수 있으므로 프로덕션 환경에서의 사용은 권장하지 않습니다.

## 시작하기 {#get-started}

다음 예제는 비분류기(non-classifier) 모델을 기반으로 `LlmClassifier`를 생성하고, 지원 티켓에 대해 단일 `Choice` 질문을 수행합니다. 질문 맵(map)의 키는 사용자가 지정한 이름이며, 응답에서도 동일한 키를 사용하여 각 답변을 반환합니다.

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

## 타입이 지정된 질문하기

`classify`를 호출할 때마다 입력과 모든 질문이 하나의 비스트리밍(non-streaming) 요청으로 전송되며, 생성된 JSON 응답 스키마를 사용해 모델의 출력을 사용자가 정의한 레이블이나 수준으로 제한합니다. 입력으로는 일반 텍스트, JSON 객체 또는 배열, 그리고 기반 모델이 지원하는 경우 이미지가 포함된 모델 콘텐츠 객체를 전달할 수 있습니다.

다음 표는 세 가지 질문 타입과 `LlmClassifier`가 각 답변을 계산하는 방식을 요약한 것입니다.

| 질문 타입 | 답변 타입 | `LlmClassifier`의 답변 계산 방식 |
| :--- | :--- | :--- |
| `Choice` | `ChoiceAnswer` | 음수 값을 `0`으로 고정(clamp)하고 확률의 합이 `1`이 되도록 정규화한 뒤, 가장 확률이 높은 레이블을 선택된 레이블로 설정합니다. 최소 두 개 이상의 레이블이 필요합니다. |
| `Binary` | `BinaryAnswer` | 모델이 반환한 `true`의 확률을 그대로 반환하며, 값이 `[0, 1]` 범위에 있는지 검증합니다. |
| `Score` | `ScoreAnswer` | 음수 값을 `0`으로 고정하고 수준별 확률의 합이 `1`이 되도록 정규화한 뒤, `0`부터 시작하는 수준 인덱스에 확률을 가중합하여 기댓값 점수를 계산합니다. 최소 두 개 이상의 수준이 필요합니다. |

모델이 잘못된 형식의 출력을 반환하거나, 질문 또는 옵션을 누락하거나, 출력 토큰이 부족하면 `LlmClassifier`는 레이블을 임의로 추측하지 않고 오류를 발생시킵니다. 일부 전용 의사결정 모델(dedicated decision model)은 같은 호출 내에서 나머지 질문에는 답변하면서도 거부된 개별 질문에 대해서는 거부 응답(refusal answer)을 반환할 수 있습니다.

### 질문 타입 선택 및 일괄 호출(batch call)

분류 요청을 설계할 때는 다음 구현 사항을 고려하세요.

-   **의사결정에 맞는 질문 타입 선택:** 입력이 상호 배타적인 여러 범주 중 하나에 속할 때는 `Choice`, 조정 가능한 임계값을 갖춘 예/아니오 확인이 필요할 때는 `Binary`, 순서가 있는 평가 기준표(rubric)에 따라 연속적인 등급을 매겨야 할 때는 `Score`를 사용하세요. 모델이 인접한 레이블을 명확히 구분할 수 있도록 기준 설명(criteria description)을 구체적으로 작성하세요.
-   **한 번의 호출로 여러 질문하기:** 동일한 입력에 대한 독립적인 질문들은 하나의 `classify` 요청으로 묶으세요. 그러면 모델이 각 질문마다 별도의 요청을 처리하는 대신 입력을 한 번만 처리합니다.
-   **구조화된 페이로드 직접 전달:** 도구 인자나 데이터베이스 레코드를 분류할 때는 별도의 문장으로 포맷팅하지 말고 맵, 리스트 또는 JSON 구조를 그대로 전달하세요.

다음 예제는 한 번의 호출로 `Choice`, `Score`, `Binary` 질문을 함께 수행합니다.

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

## 분류기 노드로 워크플로 라우팅하기

분류기 노드(Python, Java, Kotlin에서는 `ClassifierNode`, Go에서는 `classifier.Node`)를 사용하면 분류기의 답변에 따라 [그래프 워크플로](/ko/graphs/routes/)를 직접 분기할 수 있습니다. 레이블을 출력하는 LLM 에이전트와 그 레이블을 라우트로 변환하는 함수 노드를 따로 구축하는 대신, 그래프에 분류기 노드 하나만 배치하면 됩니다.

워크플로에 분류기 노드를 추가할 때 고려해야 할 주요 동작은 다음과 같습니다.

-   **패스스루(pass-through) 출력:** 분류기 노드는 선택된 라우트를 연결하면서 입력 데이터를 변경하지 않고 그대로 출력으로 전달합니다. 후속 에이전트나 함수는 분류 레이블이 아니라 원본 입력 데이터를 전달받습니다.
-   **빌드 시점 그래프 검증:** 분류기 노드에서 나가는 라우팅된 엣지를 포함하는 워크플로를 빌드할 때, ADK는 모든 나가는 라우트가 `Choice` 질문의 레이블 또는 `Binary` 질문의 불리언 `true`/`false` 라우트와 일치하는지 검사합니다. 또한 기본 폴백 라우트나 무조건적(unconditional) 엣지를 제공하지 않은 상태에서 가능한 답변에 일치하는 엣지가 없으면 ADK가 워크플로 빌드를 거부합니다.
-   **Binary 임계값 및 답변 저장:** `Binary` 질문의 경우 확률이 설정된 임계값(기본값 `0.5`) 이상이면 `true`로 라우팅합니다. 온콜(on-call) 엔지니어를 호출하는 것처럼 오탐(false positive)의 비용이 큰 경우에는 임계값을 높이고, 검토를 위해 콘텐츠를 플래그로 표시하는 것처럼 양성 사례를 놓치는 비용이 큰 경우에는 임계값을 낮추세요. 후속 노드가 정확한 확률 값을 읽을 수 있도록 답변 키(`answer_key`)를 설정하여 세션 상태에 전체 답변 맵을 저장할 수 있습니다.

다음 예제는 2단계 지원 트리아지 워크플로를 구축합니다. `Choice` 노드가 티켓을 결제(billing), 기술(technical) 또는 기본 일반(general) 핸들러로 라우팅하고, 기술 티켓은 임계값 `0.7`을 사용하며 답변을 세션 상태에 저장하는 연쇄 `Binary` 노드로 전달됩니다.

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

    ADK Go에서는 `Choice` 레이블에 `workflow.StringRoute`를, `Binary` 답변에 `workflow.BoolRoute`를, 폴백 분기에 `workflow.Default`를 사용합니다. `Binary` 노드에서 `workflow.StringRoute("true")`를 사용하면 `workflowagent.New` 실행 시 검증에 실패합니다.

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

    ADK Java에서는 `Workflow.builder().edges(...)`를 사용하여 분류기 노드를 연결합니다. `Choice` 레이블에는 `r.on("label")`, `Binary` 답변에는 `r.on(true)` 및 `r.on(false)`, 폴백 라우트에는 `r.otherwise(...)`를 사용합니다.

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

    ADK Kotlin에서는 `workflow` 빌더 내부에서 분류기 노드를 연결합니다. `Choice` 레이블에는 문자열 키를, `Binary` 답변에는 불리언 키 `on(true)` 및 `on(false)`를, 폴백 분기에는 `otherwise(...)`를 사용합니다.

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

## 구성 옵션

옵션 이름은 각 언어의 명명 규칙을 따릅니다. Python에서는 `snake_case`, Go에서는 `PascalCase`, Java와 Kotlin에서는 `camelCase`를 사용합니다.

### LLM 분류기 옵션

다음 옵션을 사용하여 `LlmClassifier`를 구성하세요.

| 옵션 | 타입 | 기본값 | 설명 |
| :--- | :--- | :--- | :--- |
| `model` | 모델 이름 또는 모델 인스턴스 | 필수 | 분류 질문에 답할 모델입니다. JSON 구조화 출력 스키마를 지원해야 합니다. Go와 Kotlin은 생성된 모델 인스턴스가 필요하며, Python과 Java는 등록된 모델 이름도 허용합니다. |
| `generate_content_config` | `GenerateContentConfig` 또는 null | `None` / `null` | 온도(temperature), 출력 토큰 제한, thinking 설정과 같은 추가 생성 매개변수입니다. 시스템 지침이나 응답 스키마를 설정해서는 안 됩니다. Go에서는 도구, 도구 설정 또는 비-JSON 응답 MIME 타입도 설정하지 마세요. |

### 분류기 노드 옵션

설명, 재시도 정책, 타임아웃 및 스키마와 같은 기본 워크플로 노드 옵션 외에도 다음 옵션을 사용하여 분류기 노드를 구성하세요.

| 옵션 | 타입 | 기본값 | 설명 |
| :--- | :--- | :--- | :--- |
| `name` | String | 필수 | 워크플로 그래프 내에서 노드를 식별하는 고유 식별자입니다. |
| `classifier` | Classifier 인스턴스 | 필수 | 노드의 질문에 답할 수 있는 모든 분류기 구현체입니다. |
| `question` | `Choice` 또는 `Binary` | 필수 | 나가는 라우트를 선택하는 단일 질문입니다. 분류기 노드는 생성 시점에 `Score` 질문을 거부합니다. |
| `threshold` | `[0, 1]` 범위의 숫자 | `0.5` | `Binary` 질문이 `true`로 라우팅되는 확률 기준치입니다. `Choice` 질문에 이 옵션을 설정하면 검증에 실패합니다. |
| `answer_key` | String 또는 null | `None` / `null` | 노드가 직렬화된 전체 답변 맵을 저장할 세션 상태 키입니다. 생략하면 노드는 세션 상태를 수정하지 않습니다. |

## 고급 활용

이 섹션에서는 분류기 교체, 입력 구조화, 생성 출력 튜닝 등 분류기 모델의 고급 활용 방법을 설명합니다.

### 분류기 구현체 교체

`LlmClassifier`는 공통 분류기 인터페이스(Python에서는 `BaseClassifier`, Go, Java, Kotlin에서는 `Classifier`)를 구현하므로, 이미 구성된 LLM으로 시작한 뒤 나중에 후속 코드나 워크플로 노드를 변경하지 않고도 전용 의사결정 모델이나 직접 만든 커스텀 분류기 구현체로 교체할 수 있습니다. 전용 의사결정 모델은 자유 형식 텍스트를 생성하지 않고 분류 답변을 반환합니다. 내장 전용 의사결정 모델 구현체는 언어별 SDK에 따라 다르며, 공통 분류기 인터페이스를 직접 구현할 수도 있습니다. 예를 들어 [Gemini Decisions API 분류기](/ko/agents/models/classifiers/gemini-decisions/)와 [TypeSafe Jev 분류기 모델](/ko/agents/models/classifiers/typesafe-jev/)은 ADK 에이전트에서 사용할 수 있는 전용 의사결정 모델입니다.

### 구조화된 입력 분류 및 생성 설정 튜닝

도구 호출, 레코드 또는 멀티턴(multi-turn) 대화 기록을 분류하려면 구조화된 JSON 입력을 사용하세요. 분류기는 상태 비저장(stateless)이므로, 판단이 이전 메시지에 의존하는 경우 이전 대화 턴을 입력에 포함해야 합니다(예: `{"role": ..., "text": ...}` 객체 리스트).

한 번에 많은 질문을 분류할 때는 생성 구성을 전달하여 출력 토큰 제한을 높이거나 온도(temperature) 같은 샘플링 매개변수를 조정하세요. thinking 모델에서는 thinking 토큰도 출력 토큰 제한에 포함되므로, thinking 예산을 낮추면 답변이 잘리는 현상을 방지하는 데 도움이 됩니다. `LlmClassifier`는 질문을 기반으로 시스템 지침과 응답 스키마를 자동으로 생성하고 이를 지정한 구성을 거부하므로, 생성 구성에 시스템 지침이나 응답 스키마를 설정하지 마세요.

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

## 제한 사항 {#limitations}

-   **표시된 확률:** `LlmClassifier` 클래스는 보정된(calibrated) 빈도나 토큰 로그 확률(log-probability)이 아니라 언어 모델이 생성한 확률을 보고하므로 과신(overconfident)될 수 있습니다. 임계값에 의존하기 전에 평가 데이터셋으로 검증하세요.
-   **호출당 전체 모델 턴 소모:** 각 `LlmClassifier` 호출은 생성된 프롬프트 지침과 응답 스키마를 포함한 전체 모델 요청을 수행하므로, 지연 시간(latency)과 토큰 사용량이 동일 모델의 다른 비스트리밍 호출과 비슷합니다. 전용 의사결정 모델은 자유 형식 텍스트를 생성하지 않고도 분류 질문에 답할 수 있습니다.
-   **프롬프트 인젝션 위험:** `LlmClassifier`가 모델에게 입력을 엄격히 데이터로만 취급하도록 지시하더라도, 적대적 입력이 모델의 답변에 여전히 영향을 줄 수 있습니다. 파괴적이거나 보안에 민감한 작업의 유일한 안전장치로 분류기를 사용하지 마세요.
-   **JSON 구조화 출력 필수:** JSON 응답 스키마를 지원하지 않는 기반 모델은 실패하거나 `LlmClassifier`가 거부하는 출력을 생성합니다.
-   **분류기 노드당 단일 이산 질문:** 각 분류기 노드는 정확히 하나의 `Choice` 또는 `Binary` 질문만 수행합니다. 수치 척도를 기준으로 라우팅하려면 레이블이 지정된 범위가 있는 `Choice` 질문을 사용하거나 커스텀 함수 노드 내부에서 `classify`를 직접 호출하세요.
-   **실험적 API 안정성:** 분류기 API는 실험적 기능이며 릴리스 간에 변경될 수 있습니다. 실험적 패키지 경로나 옵트인(opt-in) 어노테이션은 [시작하기](#get-started)의 언어 탭을 확인하세요.

## 다음 단계

-   [ADK용 Gemini Decisions API 분류기](/ko/agents/models/classifiers/gemini-decisions/)
-   [ADK용 TypeSafe Jev 분류기 모델](/ko/agents/models/classifiers/typesafe-jev/)
-   [에이전트 워크플로를 위한 그래프 라우트 구축하기](/ko/graphs/routes/)
-   [ADK 에이전트용 AI 모델](/ko/agents/models/)
-   [워크플로 노드 및 에이전트의 데이터 처리](/ko/graphs/data-handling/)
