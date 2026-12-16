---
catalog_title: TypeSafe
catalog_description: TypeSafe 의사결정 모델로 입력을 분류하고 워크플로를 라우팅합니다
catalog_icon: /integrations/assets/adk.png
catalog_tags: ["connectors"]
---

# ADK용 TypeSafe Jev 분류기 모델

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v2.13.0</span><span class="lst-go">Go v2.7.0</span><span class="lst-preview">실험적 기능</span>
</div>

TypeSafe 분류기 통합은 Agent Development Kit(ADK) 에이전트를 [TypeSafe](https://typesafe.ai)의 Jev 의사결정 모델에 연결합니다. Jev 모델은 "이 티켓을 어느 팀이 처리해야 하나요?"와 같이 입력에 대한 타입이 지정된(typed) 질문에 답하고, 가능한 각 답변의 확률을 반환합니다. TypeSafe에 따르면 Jev는 텍스트를 생성하는 대신 단일 순전파(forward pass)로 답변을 계산합니다. 이 분류기는 ADK 분류기 인터페이스를 구현하므로 직접 호출하거나 그래프 워크플로의 분류기 노드에서 실행 경로를 라우팅하는 데 사용할 수 있습니다.

!!! example "실험적 기능"
    TypeSafe 분류기 통합은 실험적(experimental) 릴리스입니다. 제한 사항이 있을 수 있으므로 프로덕션 환경에서의 사용은 권장하지 않습니다. 이 통합의 인터페이스와 구현하는 ADK 분류기 인터페이스는 릴리스 간에 변경될 수 있습니다.

## 사용 사례

-   **수신 요청 분류(트리아지):** 지원 티켓을 결제(billing) 팀 또는 기술(technical) 팀으로 보냅니다.
-   **게이팅(Gating):** 온콜(on-call) 엔지니어를 호출하기 전에 요청이 서비스 장애(outage)를 설명하는지 확인합니다.
-   **등급 평가(Rating):** 긴급도를 낮음에서 높음까지 분류하는 것처럼 정렬된 척도에 따라 메시지를 평가합니다.

## 사전 요구 사항

-   `TYPESAFE_API_KEY` 환경 변수에 저장된 TypeSafe API 키:

    ```bash
    export TYPESAFE_API_KEY="YOUR_TYPESAFE_API_KEY"
    ```

-   ADK Python v2.13.0 이상 또는 ADK Go v2.7.0 이상. 분류기는 두 언어 모두 핵심 ADK 패키지에 포함되어 있으므로 별도로 설치할 항목은 없습니다.

## 입력 분류하기

다음 예제는 지원 티켓에 대해 하나의 `Choice` 질문을 수행하고, 선택된 레이블과 각 레이블의 확률을 읽어옵니다.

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

분류기는 모든 질문을 하나의 요청으로 전송하고, 사용자가 지정한 이름으로 질문당 하나의 답변을 반환합니다. 동일한 입력에 대해 여러 질문을 하려면 질문마다 별도로 호출하지 말고 같은 호출에 모두 추가하세요.

## 에이전트와 함께 사용하기

분류 결과를 기준으로 [그래프 워크플로](/ko/graphs/routes/)를 분기하려면 TypeSafe 분류기를 분류기 노드에 전달하세요. 노드는 입력에 대해 하나의 `Choice` 또는 `Binary` 질문을 수행하며, 그 답변(`Choice`의 경우 선택된 레이블, `Binary`의 경우 `true` 또는 `false`)이 라우트가 됩니다. 노드는 입력을 변경하지 않고 그대로 출력하므로, 다음 노드는 분류기가 본 것과 동일한 데이터를 전달받습니다.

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

`criteria`의 레이블이 곧 라우트이므로 분류기 노드 다음의 각 엣지는 레이블 중 하나를 사용합니다. ADK는 워크플로를 빌드할 때 기본 라우트나 무조건적(unconditional) 엣지가 나머지 레이블을 처리하지 않는 한, 모든 라우트가 질문의 레이블인지 그리고 모든 레이블에 엣지가 있는지 검사합니다.

`Binary` 질문의 경우 노드가 `true`로 라우팅할 시점을 제어하려면 임계값(`threshold`)을 설정하세요. 기본값은 `0.5`이며 더 확률이 높은 답변으로 라우팅합니다. 온콜 엔지니어를 호출하는 것처럼 잘못된 `true` 판정의 비용이 잘못된 `false` 판정보다 큰 경우에는 임계값을 높이세요. 노드는 이 임계값을 분류기가 반환한 `true` 확률과 비교합니다. 후속 노드가 확률을 읽을 수 있게 하려면 답변 키(`answer_key`)를 설정하세요. 그러면 노드가 전체 답변을 해당 키로 세션 상태에 저장합니다.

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

## TypeSafe용 질문 작성하기

이 분류기는 세 가지 ADK 질문 타입을 지원합니다. 각 질문 타입은 서로 다른 종류의 답변을 반환합니다.

| 질문 | 묻는 내용 | 답변 |
| :--- | :--- | :--- |
| `Choice` | 둘 이상의 레이블 중 어느 것이 해당하는지 | 선택된 레이블과 각 레이블의 확률 |
| `Binary` | 진술이 참인지 여부 | 진술이 참일 확률 |
| `Score` | 수준 `0`부터 시작하여 수준별 설명이 있는 정렬된 척도에서 입력이 어디에 해당하는지 | 기댓값 수준과 각 수준의 확률 |

라우트는 고정된 값 집합 중 하나여야 하므로 분류기 노드는 `Choice`와 `Binary` 질문만 허용합니다. 척도를 기준으로 라우팅하려면 `low`와 `high`처럼 원하는 범위를 레이블로 지정한 `Choice`를 사용하세요.

Jev에서 유용한 답변을 얻으려면 다음 가이드라인을 따르세요.

-   **항상 지침(`instructions`)을 설정하세요.** TypeSafe로 전송하는 모든 질문에는 무엇을 결정할지 명시하는 지침이 필요합니다. 분류기는 요청을 보내기 전에 지침이 없는 질문을 거부합니다.
-   **각 레이블을 설명하세요.** `Choice`에서는 각 레이블이 언제 적용되는지 설명에 매핑하세요. 설명은 선택 사항이지만, 비슷한 레이블 사이의 경계가 어디인지 모델에 알려줍니다. `Binary`에서는 기준(`criteria`)이 참으로 간주되는 조건을 설명하며, 그 외의 모든 경우는 거짓으로 간주됩니다.
-   **의사결정에 필요한 컨텍스트를 포함하세요.** 분류기는 상태 비저장(stateless)이므로 세션 기록을 보지 못합니다. 판단이 이전 턴에 의존하는 경우, 텍스트 형태나 역할(`role`)과 텍스트(`text`) 객체 리스트 같은 JSON 형태로 이전 턴을 입력에 포함하세요.

## 구성

모델, 자격 증명, 엔드포인트, 타임아웃 및 재시도를 구성할 수 있습니다. 모든 옵션에는 기본값이 있습니다.

=== "Python"

    `TypesafeClassifier` 생성자 인자로 다음 옵션을 설정하세요.

    | 옵션 | 타입 | 기본값 | 설명 |
    | :--- | :--- | :--- | :--- |
    | `model` | `str` | `"jev-latest"` | `"jev-latest"` 또는 `"jev-1.13"`처럼 고정된 버전과 같은 Jev 모델입니다. |
    | `api_key` | `str` | `TYPESAFE_API_KEY` | TypeSafe API 키입니다. 설정하지 않으면 호출할 때마다 `TYPESAFE_API_KEY`를 읽습니다. |
    | `base_url` | `str` | 설명 참조 | API 기본 URL입니다. `http_client`의 기본 URL, 그다음 `TYPESAFE_BASE_URL` 환경 변수, 그다음 `https://api.typesafe.ai` 순으로 기본값이 적용됩니다. |
    | `timeout` | `float` | `30.0` | 각 요청을 대기할 시간(초)입니다. `http_client`가 설정된 경우 클라이언트의 타임아웃을 기본값으로 사용합니다. |
    | `max_attempts` | `int` | `3` | 첫 번째 시도를 포함한 호출당 시도 횟수입니다. 최소 1 이상이어야 합니다. |
    | `http_client` | `httpx.AsyncClient` | `None` | 프록시가 구성된 클라이언트 등 요청을 보낼 때 사용할 클라이언트입니다. 설정하지 않으면 호출마다 자체 클라이언트를 열고 닫습니다. |

=== "Go"

    `typesafe.New`에 전달하는 `typesafe.Config` 필드로 다음 옵션을 설정하세요.

    | 옵션 | 타입 | 기본값 | 설명 |
    | :--- | :--- | :--- | :--- |
    | `Model` | `string` | `"jev-latest"` | `"jev-latest"` 또는 `"jev-1.13"`처럼 고정된 버전과 같은 Jev 모델입니다. |
    | `APIKey` | `string` | `TYPESAFE_API_KEY` | TypeSafe API 키입니다. 비어 있으면 호출할 때마다 `TYPESAFE_API_KEY`를 읽습니다. |
    | `BaseURL` | `string` | 설명 참조 | API 기본 URL입니다. `TYPESAFE_BASE_URL` 환경 변수를 기본값으로 사용하고, 설정되지 않으면 `https://api.typesafe.ai`를 사용합니다. |
    | `Timeout` | `time.Duration` | `30s` | 전체 호출이 아닌 각 시도의 타임아웃입니다. `HTTPClient`가 설정된 경우 클라이언트의 타임아웃을 기본값으로 사용합니다. |
    | `MaxAttempts` | `int` | `3` | 첫 번째 시도를 포함한 호출당 시도 횟수입니다. 재시도를 끄려면 `1`로 설정하세요. |
    | `HTTPClient` | `*http.Client` | 공유 클라이언트 | 요청을 보낼 때 사용할 클라이언트입니다. 기본 클라이언트는 리다이렉트를 따라가지 않습니다. |

질문에 답하는 모델을 제어하려면 `jev-1.13`처럼 모델 버전을 고정(pin)하세요. TypeSafe가 보고하는 경우 응답에 답변을 생성한 모델 버전이 포함됩니다. 프록시처럼 TypeSafe 이외의 엔드포인트로 기본 URL을 지정하는 경우, 분류기가 `TYPESAFE_API_KEY`의 키를 해당 엔드포인트로 전송하지 않도록 API 키를 명시적으로 설정하세요.

## 오류 처리

분류기는 HTTP 상태 429의 속도 제한(rate-limited) 응답, HTTP 상태 529의 과부하(overloaded) 응답, 타임아웃 및 연결 끊김을 재시도합니다. 최대 시도 횟수까지 시도 사이에 지수 백오프(exponential backoff)로 대기하며, 다른 오류는 재시도하지 않습니다.

=== "Python"

    -   `ValueError`는 분류기가 자체적으로 발견한 문제를 보고합니다. API 키 누락, 지침이 없는 질문, 텍스트가 아닌 파트가 포함된 입력, 또는 질문과 일치하지 않는 응답이 여기에 해당합니다.
    -   `RuntimeError`는 마지막 시도 후에도 지속되는 429 또는 529 응답을 포함하여 TypeSafe에서 반환한 HTTP 오류를 보고합니다. 메시지에는 상태 코드와 응답 본문의 시작 부분이 포함됩니다.
    -   `httpx` 타임아웃 또는 네트워크 예외는 마지막 시도 후에도 지속되는 전송(transport) 실패를 보고합니다.

=== "Go"

    `Classify` 메서드는 센티널(sentinel) 값을 래핑하는 오류를 반환하므로 `errors.Is`로 확인할 수 있습니다. TypeSafe의 비-2xx 응답은 응답 본문 없이 상태 코드와 요청 ID를 포함하는 `*typesafe.APIError`입니다.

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

    `typesafe` 패키지는 `ErrInvalidConfig`, `ErrAuthentication`, `ErrBadRequest`, `ErrMalformedResponse`, `ErrAPIStatus`도 정의합니다. 유효하지 않은 질문이나 입력은 `classifier.ErrInvalidQuestion` 또는 `classifier.ErrInvalidInput`을 래핑합니다.

## 제한 사항

-   **텍스트 및 JSON 입력만 지원:** 분류기는 이미지, 파일 및 기타 텍스트가 아닌 콘텐츠를 거부합니다.
-   **지침 필수:** ADK 질문 타입에서는 선택 사항이지만, TypeSafe에서는 모든 질문에 지침이 필요합니다.
-   **분류기 노드당 하나의 질문:** 노드는 하나의 라우트를 내보내므로, 독립적인 두 질문으로 분기하려면 두 개의 노드가 필요합니다.
-   **외부 서비스:** `base_url`이 다른 곳을 가리키지 않는 한, 모든 호출은 입력을 TypeSafe 서버로 전송하며 TypeSafe API 키가 필요합니다. 데이터를 전송하기 전에 환경 외부로 반출해도 되는지 확인하세요.

## 추가 리소스

-   [에이전트 워크플로를 위한 그래프 라우트 구축하기](/ko/graphs/routes/)
-   [`ClassifierNode` 단위 가이드 (Python)](https://github.com/google/adk-python/blob/v2.13.0/docs/guides/labs/classifiers/classifier_node/index.md)
-   [분류기 라우팅 샘플 (Python)](https://github.com/google/adk-python/tree/v2.13.0/contributing/samples/workflows/classifier_node)
-   [`TypesafeClassifier` 소스 (Python)](https://github.com/google/adk-python/tree/v2.13.0/src/google/adk/integrations/typesafe)
-   [`typesafe` 패키지 소스 (Go)](https://github.com/google/adk-go/tree/v2.7.0/exp/classifier/typesafe)
