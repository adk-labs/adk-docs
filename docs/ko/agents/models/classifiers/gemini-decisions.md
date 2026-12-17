# ADK에서 Gemini Decisions API 사용하기

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v2.16.0</span><span class="lst-preview">실험적</span>
</div>

Agent Development Kit(ADK)으로 구축한 에이전트 애플리케이션에서는 지원 티켓을 적절한 팀으로 라우팅하거나, 데이터를 수정하기 전에 도구 호출을 검사하거나, 고객 요청의 긴급도를 점수로 매기는 등 고정된 결과 집합에서 구조화된 의사결정을 내려야 하는 경우가 많습니다. 이러한 검사를 위해 생성형 모델에 텍스트 생성을 요청하는 대신 전용 의사결정 모델을 사용할 수 있습니다.

Gemini Decisions API 분류기를 사용하면 에이전트가 단일 요청으로 입력에 대한 하나 이상의 타입이 지정된 질문을 평가하고 출력 토큰을 생성하지 않고도 보정된(calibrated) 확률을 반환받을 수 있습니다. 이 분류기는 `BaseClassifier` 인터페이스를 구현하므로 직접 호출하거나, 워크플로의 `ClassifierNode`와 함께 사용하거나, 도구 콜백 내부에서 실행할 수 있으며 주변 코드를 변경하지 않고도 다른 분류기로 교체할 수 있습니다.

!!! warning "분류기를 유일한 안전장치로 사용하지 마세요"

    확률적 분류는 신뢰할 수 있는 보안 경계가 아닙니다. 파괴적이거나 보안에 민감한 작업에는 분류기 검사와 함께 결정론적 권한 제어 또는 사용자 확인을 병행하세요.

!!! example "실험적 기능"

    Gemini Decisions API 분류기 기능은 실험적 릴리스입니다. 제한 사항이 있을 수 있고 릴리스 간에 인터페이스가 변경될 수 있으며, 프로덕션 환경에서의 사용은 권장되지 않습니다.

## 시작하기

분류기를 실행하기 전에 환경 변수에 Gemini API 키를 설정하세요.

```bash
export GOOGLE_API_KEY="your-api-key"
```

`google-adk` 외에 추가 패키지를 설치할 필요는 없습니다. 다음 예제와 같이 `GeminiDecisionsClassifier` 인스턴스를 생성하고 입력과 타입이 지정된 질문을 `classify()`에 전달하세요.

=== "Python"

    ```python
    import asyncio

    from google.adk.labs.classifiers import Choice
    from google.adk.labs.classifiers import ChoiceAnswer
    from google.adk.labs.classifiers import GeminiDecisionsClassifier
    from google.adk.labs.classifiers import RefusalAnswer


    async def main() -> None:
      classifier = GeminiDecisionsClassifier()

      response = await classifier.classify(
          input='I was charged twice for my subscription this month.',
          questions={
              'team': Choice(
                  instructions='Which team should handle this support ticket?',
                  criteria={
                      'billing': 'Invoices, refunds, or subscription charges',
                      'technical': 'Bugs, errors, outages, or API problems',
                  },
              ),
          },
      )

      answer = response.answers['team']
      if isinstance(answer, RefusalAnswer):
        print('The input was blocked; escalate for human review.')
      elif isinstance(answer, ChoiceAnswer):
        print(f'Choice: {answer.choice}')
        print(f'Probabilities: {answer.probabilities}')
        print(f'Confidence: {answer.confidence}')


    asyncio.run(main())
    ```

`questions`의 키는 사용자가 지정하는 이름이며, 분류기는 `response.answers`에 동일한 이름으로 결과를 반환합니다. `Choice` 질문의 경우 `criteria`의 키가 모델이 선택할 수 있는 레이블이 됩니다. Decisions 모델은 질문 이름을 볼 수 없으므로 모든 질문에는 `instructions`가 필수입니다.

## 질문 설계 및 답변 평가

`classify()`를 호출하면 분류기는 입력과 모든 질문을 단일 요청으로 `gemini-decision-1` 모델에 전송하고, 반환된 모든 답변을 질문 스키마에 따라 검증합니다. Decisions API는 단일 요청에서 모든 질문을 평가하며 생성된 텍스트 대신 보정된 확률 분포를 반환합니다. 에이전트 애플리케이션에서 분류기가 얼마나 안정적으로 동작하는지는 세 가지 설계 결정에 달려 있습니다. 올바른 질문 타입 선택, 안전 거부(refusal) 및 오류 처리, 그리고 아키텍처 내 분류기 배치 위치입니다.

### 올바른 질문 타입 선택

ADK Python은 `google.adk.labs.classifiers`에 세 가지 타입이 지정된 질문 클래스를 제공합니다. 애플리케이션이 내려야 하는 의사결정에 맞는 타입을 선택하세요.

| 질문 타입 | 답변 타입 | 사용 시점 | 주요 답변 필드 |
| :--- | :--- | :--- | :--- |
| `Choice` | `ChoiceAnswer` | 상호 배타적인 2개 이상의 카테고리 중 하나의 레이블을 선택할 때 사용합니다. | `choice`(가장 가능성 높은 레이블), `probabilities`(각 레이블과 확률의 맵), `confidence` |
| `Binary` | `BinaryAnswer` | 예/아니오 진술이 참일 확률을 추정할 때 사용합니다. | `probability`(진술이 참일 확률, `0`에서 `1` 사이), `confidence` |
| `Score` | `ScoreAnswer` | `0`부터 시작하는 2개 이상의 순서가 있는 루브릭(rubric) 수준에서 입력의 위치를 평가할 때 사용합니다. | `score`(확률 가중 기댓값 수준), `probabilities`(정수 수준 인덱스와 확률의 맵), `confidence` |

거부가 아닌 모든 답변(`ChoiceAnswer`, `BinaryAnswer`, `ScoreAnswer`)에는 최종 선택된 결과의 확률을 나타내는 `0`과 `1` 사이의 `confidence` 값도 포함됩니다. 이는 `Choice`의 경우 선택된 레이블의 확률, `Score`의 경우 가장 가능성 높은 수준의 확률, `Binary`의 경우 `max(p, 1 - p)`입니다. `confidence` 또는 `probability` 임계값을 사용하여 자동으로 조치를 취할 시점과 대체 경로(fallback)로 넘기거나 사람 검토자에게 에스컬레이션할 시점을 결정하세요.

질문을 작성할 때는 다음 지침을 따르세요.

*   **모든 질문에 명확한 `instructions` 제공:** 지침을 선택 사항으로 둘 수 있는 `google.adk.labs.classifiers`의 다른 분류기와 달리, `GeminiDecisionsClassifier`는 모든 질문에 `instructions`를 필수로 요구하며 하나라도 누락되면 `ValueError`를 발생시킵니다.
*   **각 기준을 간결하게 설명:** `Choice`의 경우 각 레이블이 적용되는 조건을 짧게 설명한 문자열에 매핑하거나, 레이블 자체로 의미가 명확하면 `None`으로 지정하세요. `Binary`의 경우 선택적 `criteria` 필드를 사용하여 참으로 간주되는 기준을 정의하세요. `Score`의 경우 `0`부터 시작하는 각 수준에 대한 설명을 순서대로 리스트로 전달하세요.
*   **필요한 경우 구조화된 데이터 전달:** `input`과 질문의 `instructions` 또는 `criteria` 모두 일반 텍스트나 JSON 객체 및 배열을 허용하며, 분류기는 요청을 보내기 전에 이를 JSON 텍스트로 직렬화합니다.

### 거부(refusal) 및 오류 처리

입력 안전 필터가 요청을 차단하면 분류기는 예외를 발생시키는 대신 모든 질문에 대해 `RefusalAnswer`를 반환합니다. 타입별 필드를 읽기 전에 먼저 `RefusalAnswer`인지 확인하여 에이전트가 fail-closed로 동작하거나 요청을 대체 경로로 라우팅할 수 있도록 하세요.

=== "Python"

    ```python
    from google.adk.labs.classifiers import ChoiceAnswer
    from google.adk.labs.classifiers import RefusalAnswer

    answer = response.answers['team']
    if isinstance(answer, RefusalAnswer):
      # Input was blocked by safety filters; escalate instead of proceeding.
      route_to_human()
    elif (
        isinstance(answer, ChoiceAnswer)
        and answer.confidence is not None
        and answer.confidence >= 0.8
    ):
      route_to_team(answer.choice)
    else:
      # Low confidence; request manual triage.
      route_to_human()
    ```

잘못된 입력, API 실패 또는 응답 불일치가 발생하면 `classify()`는 신뢰할 수 없는 답변을 반환하는 대신 예외를 발생시킵니다.

*   **잘못된 입력 또는 구성:** API 키가 구성되지 않았거나, `questions`가 비어 있거나, 질문에 `instructions`가 누락되었거나, 멀티모달 입력에 지원되지 않는 파트 또는 MIME 타입이 없는 미디어 파트가 포함된 경우 요청을 보내기 전에 `ValueError`를 발생시킵니다.
*   **API 오류:** Decisions API가 차단된 입력 코드 외의 HTTP 오류를 반환하면 `RuntimeError`를 발생시킵니다. 오류 메시지에는 HTTP 상태 코드와 응답 본문의 앞부분이 포함되며, 이를 통해 요청이 API 제한을 초과했는지 확인할 수 있습니다.
*   **응답 불일치:** API가 답변을 누락하거나, 잘못된 답변 타입을 반환하거나, 알 수 없는 레이블을 반환하거나, 범위를 벗어난 점수 또는 확률을 반환하면 `ValueError`를 발생시킵니다.
*   **전송 오류 및 재시도:** `GeminiDecisionsClassifier` 클래스에는 내장 재시도 로직이 없으며, `httpx` 네트워크 또는 타임아웃 오류는 `RuntimeError`로 변환되지 않고 그대로 전파됩니다.

### 워크플로 또는 콜백에 분류기 배치

애플리케이션 코드에서 독립적인 의사결정이 필요할 때는 `GeminiDecisionsClassifier`를 직접 사용하고, `BaseClassifier`를 받는 ADK Python 컴포넌트에 전달할 수도 있습니다.

*   **워크플로 라우팅:** `ClassifierNode`를 사용하면 LLM을 호출하지 않고도 `Choice` 레이블이나 `Binary` 임계값에 따라 그래프 워크플로를 분기할 수 있습니다.
*   **도구 안전 게이트:** `before_tool_callback`에서 분류기를 호출하여 위험한 도구 호출이 실행되기 전에 차단하거나 사용자 승인을 요청하세요.

두 패턴 모두 `BaseClassifier`에 의존하므로 라우팅이나 콜백 코드를 다시 작성하지 않고도 `LlmClassifier` 같은 다른 분류기로 프로토타이핑하거나 대체할 수 있습니다.

## 고급 활용

다음 패턴은 여러 질문을 한 번에 처리하고, 멀티모달 콘텐츠를 분류하고, 그래프 워크플로를 라우팅하며, 위험한 도구 호출을 게이팅(gating)하고, 대화 컨텍스트를 포함하는 방법을 보여줍니다.

### 단일 요청으로 여러 질문하기

단일 `classify()` 호출에서 `Choice`, `Score`, `Binary` 질문을 함께 조합할 수 있습니다. 분류기는 입력을 한 번만 포함해 단일 HTTP 요청으로 모든 질문을 함께 전송하므로 질문마다 별도의 왕복(round trip)을 수행하지 않아도 됩니다.

=== "Python"

    ```python
    from google.adk.labs.classifiers import Binary
    from google.adk.labs.classifiers import Choice
    from google.adk.labs.classifiers import GeminiDecisionsClassifier
    from google.adk.labs.classifiers import Score

    classifier = GeminiDecisionsClassifier()


    async def triage_ticket(ticket_text: str):
      return await classifier.classify(
          input=ticket_text,
          questions={
              'team': Choice(
                  instructions='Which team should handle this ticket?',
                  criteria={
                      'billing': 'Charges and refunds',
                      'technical': 'Bugs and outages',
                  },
              ),
              'urgency': Score(
                  instructions='How urgent is this ticket?',
                  criteria=[
                      'Can wait',
                      'Needs an answer today',
                      'Production is down',
                  ],
              ),
              'angry': Binary(instructions='Is the customer angry?'),
          },
      )
    ```

### 이미지, 오디오, 동영상 및 문서 분류

텍스트와 함께 멀티모달 콘텐츠를 분류하려면 `types.Content` 객체를 `input`으로 전달하세요. 분류기는 텍스트 파트를 텍스트 블록으로 변환하고, `types.Part.from_bytes`로 생성된 인라인 데이터 파트나 `types.Part.from_uri`로 생성된 파일 URI 파트를 MIME 타입 접두사에 따라 `image`, `audio`, `video` 또는 `document` 블록으로 변환합니다. 생각(thought) 파트는 자동으로 건너뜁니다.

=== "Python"

    ```python
    from google.adk.labs.classifiers import Binary
    from google.adk.labs.classifiers import GeminiDecisionsClassifier
    from google.genai import types

    classifier = GeminiDecisionsClassifier()


    async def check_return_photo(image_path: str):
      with open(image_path, 'rb') as f:
        image_bytes = f.read()

      return await classifier.classify(
          input=types.Content(
              role='user',
              parts=[
                  types.Part.from_text(
                      text='Customer photo for return request #8821.'
                  ),
                  types.Part.from_bytes(
                      data=image_bytes,
                      mime_type='image/jpeg',
                  ),
              ],
          ),
          questions={
              'damaged': Binary(
                  instructions=(
                      'Does the photo show physical damage to the device? '
                      'Ignore the packaging.'
                  ),
              ),
          },
      )
    ```

`mime_type`에는 항상 실제 미디어 형식을 지정하세요. 분류기는 인라인 바이트를 base64로 인코딩하며, 파일 URI로는 Gemini Files API URI 또는 공개/서명된 HTTPS URL을 허용합니다.

### `ClassifierNode`로 그래프 워크플로 라우팅

`Choice` 또는 `Binary` 질문에 따라 그래프 워크플로를 라우팅하려면 `ClassifierNode`에 `GeminiDecisionsClassifier`를 전달하세요. 노드는 후속 노드가 원본 데이터를 받을 수 있도록 입력을 변경하지 않고 출력으로 그대로 전달하며, 선택적으로 `answer_key` 아래의 세션 상태에 전체 답변을 저장합니다. 분류기가 `RefusalAnswer`를 반환하면 `WorkflowDataError`를 발생시킵니다.

=== "Python"

    ```python
    from google.adk import Agent
    from google.adk import Event
    from google.adk import Workflow
    from google.adk.labs.classifiers import Binary
    from google.adk.labs.classifiers import Choice
    from google.adk.labs.classifiers import ClassifierNode
    from google.adk.labs.classifiers import GeminiDecisionsClassifier

    classifier = GeminiDecisionsClassifier()

    triage = ClassifierNode(
        name='triage',
        classifier=classifier,
        question=Choice(
            instructions='Which team should handle this support ticket?',
            criteria={
                'billing': 'Invoices, refunds, or subscription charges',
                'technical': 'Bugs, errors, outages, or API problems',
            },
        ),
        answer_key='triage_answer',
    )

    is_urgent = ClassifierNode(
        name='is_urgent',
        classifier=classifier,
        question=Binary(
            instructions='Does this ticket report a production outage?',
        ),
        threshold=0.7,
        answer_key='urgency_answer',
    )

    billing_agent = Agent(
        name='billing_agent',
        instruction='Reply to this billing ticket.',
    )


    def page_oncall(node_input: str):
      yield Event(message=f'Paged the on-call engineer: {node_input}')


    def eng_queue(node_input: str):
      yield Event(message=f'Filed in the engineering queue: {node_input}')


    root_agent = Workflow(
        name='support_triage',
        edges=[
            ('START', triage),
            (triage, {'billing': billing_agent, 'technical': is_urgent}),
            (is_urgent, {True: page_oncall, False: eng_queue}),
        ],
    )
    ```

두 개의 연결된 분류기 노드를 사용하는 전체 실행 가능 워크플로는 [`classifier_node` 샘플](https://github.com/google/adk-python/tree/main/contributing/samples/workflows/classifier_node)을 참조하세요.

### 콜백에서 위험한 도구 호출 게이팅

`before_tool_callback` 내부에서 `GeminiDecisionsClassifier`를 호출하여 각 도구 호출이 실행되기 전에 평가할 수 있습니다. 도구 이름과 인수를 JSON 객체로 전달하고, 분류기가 `RefusalAnswer`를 반환하거나 위험 확률이 임계값 이상이면 fail-closed로 차단하세요.

=== "Python"

    ```python
    from typing import Any

    from google.adk.labs.classifiers import Binary
    from google.adk.labs.classifiers import BinaryAnswer
    from google.adk.labs.classifiers import GeminiDecisionsClassifier
    from google.adk.tools.base_tool import BaseTool
    from google.adk.tools.tool_context import ToolContext

    classifier = GeminiDecisionsClassifier()


    async def gate_risky_tools(
        tool: BaseTool,
        args: dict[str, Any],
        tool_context: ToolContext,
    ) -> dict[str, Any] | None:
      response = await classifier.classify(
          input={'tool': tool.name, 'args': args},
          questions={
              'risky': Binary(
                  instructions='Would this tool call delete or change data?',
              ),
          },
      )
      answer = response.answers['risky']
      if not isinstance(answer, BinaryAnswer) or answer.probability >= 0.5:
        return {
            'error': (
                f'The call to {tool.name} was blocked because it was classified '
                'as risky.'
            )
        }
      return None
    ```

차단된 입력은 `BinaryAnswer` 대신 `RefusalAnswer`를 반환하므로 `not isinstance(answer, BinaryAnswer)`를 확인하면 거부 시에도 호출이 함께 차단됩니다. HITL(Human-in-the-Loop) 확인도 지원하는 전체 콜백 예제는 [`classifier_tool_gate` 샘플](https://github.com/google/adk-python/tree/main/contributing/samples/hitl/classifier_tool_gate)을 참조하세요.

### 이전 대화 턴 포함하기

분류기는 상태 비저장(stateless)이므로 각 `classify()` 호출에 전달된 `input`만 볼 수 있습니다. 진행 중인 대화의 컨텍스트에서 사용자 메시지를 분류하려면 `{"role": ..., "text": ...}` 객체 리스트와 같이 관련 이전 턴을 구조화된 JSON으로 `input`에 포함하세요. `types.Content` 객체 리스트나 도구 호출이 포함된 파트는 Decisions API가 허용하지 않으므로 전달하지 마세요.

## 구성 옵션

다음 필드를 사용하여 `GeminiDecisionsClassifier`를 구성하세요.

| 옵션 | 타입 | 기본값 | 설명 |
| :--- | :--- | :--- | :--- |
| `model` | `str` | `'gemini-decision-1'` | Decisions 모델 식별자입니다. |
| `api_key` | `str \| None` | `None` | Gemini API 키입니다. 설정하지 않으면 각 호출 시 `GOOGLE_API_KEY`, 이어서 `GEMINI_API_KEY`를 읽습니다. |
| `base_url` | `str \| None` | `None` | API 기본 URL입니다. `http_client`가 설정된 경우 해당 클라이언트의 기본 URL을 사용하고, 그렇지 않으면 `https://generativelanguage.googleapis.com`을 기본값으로 사용합니다. |
| `timeout` | `float \| None` | `None` | 각 요청의 대기 시간(초)입니다. `http_client`의 타임아웃을 기본값으로 사용하며, 없으면 `30.0`초를 사용합니다. |
| `http_client` | `httpx.AsyncClient \| None` | `None` | 프록시나 커스텀 전송 계층이 구성된 클라이언트 등 요청을 전송하기 위한 커스텀 `httpx.AsyncClient`입니다. |

다음 구성 동작을 유의하세요.

*   **지연된 API 키 조회 및 제외:** `api_key`를 설정하지 않으면 분류기는 생성 시점이 아니라 `classify()` 호출마다 `GOOGLE_API_KEY`와 `GEMINI_API_KEY`를 순서대로 확인하므로, 시크릿을 로드하기 전에 에이전트를 인스턴스화할 수 있습니다. 분류기는 `model_dump()` 및 `repr()` 출력에서 `api_key`를 제외합니다.
*   **연결 재사용 및 커스텀 `http_client`:** 기본적으로 분류기는 30초 타임아웃이 설정된 이벤트 루프당 하나의 `httpx.AsyncClient`를 재사용하며, `GOOGLE_API_USE_CLIENT_CERTIFICATE=true`이고 기본 클라이언트 인증서 소스를 사용할 수 있는 경우 `*.googleapis.com` 호스트에 클라이언트 인증서를 제시합니다. 프록시, 커스텀 전송 계층 또는 TLS 설정을 구성하려면 직접 `httpx.AsyncClient`를 전달하세요. 분류기는 사용자가 전달한 클라이언트를 닫지 않으므로 애플리케이션이 종료될 때 직접 닫아야 합니다. 분류기는 `model_dump()` 및 `repr()` 출력에서 `http_client`를 제외합니다.

=== "Python"

    ```python
    import httpx
    from google.adk.labs.classifiers import GeminiDecisionsClassifier

    client = httpx.AsyncClient(timeout=10.0)
    classifier = GeminiDecisionsClassifier(http_client=client)
    ```

## 제한 사항

`GeminiDecisionsClassifier`에는 다음 제한 사항이 적용됩니다.

*   **Gemini Developer API 전용:** Decisions API는 Google Cloud Agent Platform이 아니라 Gemini Developer API에서만 제공됩니다. 반드시 Gemini API 키를 제공해야 합니다.
*   **지침 필수:** 모든 질문에는 `instructions`를 지정해야 합니다. `google.adk.labs.classifiers`의 다른 분류기는 지침을 선택 사항으로 취급합니다.
*   **텍스트 전용 지침 및 기준:** 분류기는 `input`에서만 멀티모달 콘텐츠를 허용하며, 질문의 `instructions` 또는 `criteria`에서는 허용하지 않습니다.
*   **지원되는 미디어 URI만 허용:** 미디어는 인라인 데이터, Gemini Files API URI 또는 공개/서명된 HTTPS URL로 전달하세요. Decisions API는 Cloud Storage `gs://` 또는 YouTube URI를 지원하지 않습니다.
*   **API 요청 제한:** Decisions API는 요청당 질문 수, `Choice`당 옵션 수 또는 `Score`당 수준 수, 질문 이름 문자 제한과 같은 요청 제한을 적용합니다. API가 이러한 제한을 적용하고 업데이트할 수 있으므로 분류기는 최소 하나 이상의 질문이 있는지만 검증하고 API 제한 오류는 `RuntimeError`로 표면화합니다.
*   **임계값은 평가 필요:** Decisions API가 반환하는 확률은 보정되어 있지만, 최적의 기준치는 질문 내용과 오탐(false positive) 또는 미탐(false negative) 비용에 따라 달라집니다. 임계값에 의존하기 전에 평가 데이터셋으로 검증하세요.
*   **추적 또는 사용량 메타데이터 없음:** 분류기는 OpenTelemetry 스팬, `adk web` 추적 또는 토큰/사용량 메타데이터를 내보내지 않으며, `GeminiDecisionsClassifier`에서 `ClassifierResponse.model_version`은 `None`입니다.

## 다음 단계

*   [ADK 에이전트용 Google Gemini 모델](/ko/agents/models/google-gemini/): ADK에서 Gemini 인증 및 표준 생성형 모델을 구성합니다.
*   [그래프 라우트](/ko/graphs/routes/): ADK 그래프 워크플로에서 조건부 라우팅이 동작하는 방식을 알아봅니다.
*   [콜백 유형](/ko/callbacks/types-of-callbacks/): `before_tool_callback` 및 기타 라이프사이클 훅을 사용하여 에이전트 동작을 제어합니다.
*   [작업 승인](/ko/tools-custom/confirmation/): 민감한 도구를 실행하기 전에 사용자 승인을 요구합니다.
*   [ADK용 분류기 모델](/ko/agents/models/classifiers/): 에이전트에서 다른 분류기 모델을 사용해 봅니다.
