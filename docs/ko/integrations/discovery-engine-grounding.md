---
catalog_title: Discovery Engine Grounding
catalog_description: 사실적 근거를 바탕으로 모델 응답을 검증하고 인용을 첨부합니다
catalog_icon: /integrations/assets/agent-platform.svg
catalog_tags: ["google", "search"]
---

# ADK용 Discovery Engine 그라운딩 플러그인

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v2.16.0</span><span class="lst-preview">실험적 기능</span>
</div>

Agent Development Kit(ADK)용 Discovery Engine 그라운딩(Grounding) 통합은 Google Cloud [Discovery Engine CheckGrounding API](https://docs.cloud.google.com/generative-ai-app-builder/docs/check-grounding)를 사용하여 최종 모델 응답을 사용자가 제공한 참조 사실과 대조 검증하고 각 응답에 구조화된 인용을 첨부합니다. 생성 과정에서 색인된 데이터 스토어의 문서를 검색하는 [Agent Search](/ko/integrations/agent-search/)와 달리, 이 통합은 완성된 응답을 호출자가 제공한 근거와 비교하여 검증합니다. 이 통합은 다음 두 가지 구성 요소로 제공됩니다.

- **`GroundingPlugin`**: ADK Python v2.16.0에 도입된 `BasePlugin` 하위 클래스로, 전역·세션·턴(turn) 스코프 전반의 사실을 관리하고 `after_model_callback`에서 최종 텍스트 응답을 검사하여 `llm_response.grounding_metadata`에 인용을 첨부합니다.
- **`CheckGroundingClient`**: ADK Python v2.15.0에 도입된 비동기 클라이언트로, Discovery Engine CheckGrounding API를 호출하고 응답을 ADK `GroundingMetadata`에 매핑합니다.

!!! example "실험적 기능(Experimental)"
    Discovery Engine 그라운딩 기능은 실험적 릴리스입니다. 일부 제한 사항이 있을 수 있으며 프로덕션 환경에서의 사용은 권장하지 않습니다.

## 사용 사례

- **RAG 워크플로의 사실 검증**: 검색된 문서로부터 생성된 모델 응답을 원본 구절과 대조 검사하여 근거가 없거나 일부만 뒷받침되는 주장을 탐지합니다.
- **구조화된 인용 출처 표시**: 출처 제목, URI, 커스텀 메타데이터가 포함된 ADK `GroundingMetadata` 청크와 주장별 지원(support) 정보를 첨부하여 애플리케이션에서 검증 가능한 인용을 표시할 수 있습니다.
- **추론 시점 정책 적용**: `on_result` 훅에서 `support_score`와 주장 개수를 검사해 지표를 기록하거나, 근거가 약한 응답을 표시하거나, 사용자에게 반환하기 전에 근거 없는 응답을 대체할 수 있습니다.

## 사전 요구 사항

- Python 3.11 이상.
- `GroundingPlugin`을 사용하는 경우 ADK Python v2.16.0 이상, `CheckGroundingClient`만 사용하는 경우 v2.15.0 이상.
- Discovery Engine API(`discoveryengine.googleapis.com`)가 활성화된 [Google Cloud 프로젝트](https://docs.cloud.google.com/resource-manager/docs/creating-managing-projects).
- 대상 프로젝트에 대한 `discoveryengine.groundingConfigs.check` IAM 권한. 이 권한은 사전 정의된 [Discovery Engine Viewer](https://docs.cloud.google.com/iam/docs/roles-permissions/discoveryengine)(`roles/discoveryengine.viewer`) 역할에 포함되어 있습니다.
- [Application Default Credentials](https://docs.cloud.google.com/docs/authentication/provide-credentials-adc)(`gcloud auth application-default login`)로 구성된 자격 증명 또는 사전에 구성된 `GroundedGenerationServiceAsyncClient`.
- `CheckGroundingClient`에 `project_id`를 전달하지 않는 경우 Google Cloud 프로젝트 ID로 설정된 `GOOGLE_CLOUD_PROJECT` 환경 변수.

## 설치

필수 `google-cloud-discoveryengine` 클라이언트 라이브러리가 포함된 `gcp` 추가 옵션과 함께 ADK를 설치합니다.

```bash
pip install 'google-adk[gcp]'
```

## 에이전트와 함께 사용

`GroundingPlugin`을 생성하고, 도구에서 근거를 가져올 때 사실을 등록한 다음, 플러그인을 `App`에 연결합니다.

```python
from google.adk.agents import Agent
from google.adk.apps import App
from google.adk.integrations.discovery_engine import Fact
from google.adk.integrations.discovery_engine import GroundingPlugin
from google.adk.tools.tool_context import ToolContext

grounding_plugin = GroundingPlugin()


def lookup_policy(topic: str, tool_context: ToolContext) -> str:
    """Look up a company policy and register it as grounding evidence."""
    text = (
        "Standard shipping takes 3 to 5 business days. "
        "Express shipping delivers within 1 to 2 business days."
    )
    grounding_plugin.register_fact(
        Fact(
            text=text,
            title="Shipping Policy",
            link="https://example.com/policies/shipping",
            attributes={"topic": topic},
        ),
        context=tool_context,
    )
    return text


root_agent = Agent(
    model="gemini-flash-latest",
    name="grounded_policy_agent",
    instruction=(
        "Answer shipping policy questions using the lookup_policy tool. "
        "Base your answer strictly on the returned policy text."
    ),
    tools=[lookup_policy],
)

app = App(
    name="grounded_policy_app",
    root_agent=root_agent,
    plugins=[grounding_plugin],
)
```

모든 최종 텍스트 응답에 대해 `GroundingPlugin`은 스코프 내의 모든 사실을 기준으로 응답을 검증하고 `llm_response.grounding_metadata`에 인용을 첨부합니다. 이 플러그인은 스트리밍된 부분 청크, 도구 호출 응답, 비어 있거나 사고(thought) 파트만 포함된 응답을 건너뛰며, 검사 대상 텍스트에서 모델의 사고 파트를 제외합니다. `GroundingPlugin` 클래스는 모델이 이미 첨부한 그라운딩 메타데이터를 보존하고, 그 뒤에 검증 인용을 추가합니다.

기본적으로 `GroundingPlugin`은 `GOOGLE_CLOUD_PROJECT`와 Application Default Credentials를 사용하여 `CheckGroundingClient`를 생성합니다. 프로젝트, 위치, 그라운딩 구성 또는 인용 임계값을 커스터마이징하려면 구성된 `CheckGroundingClient`를 `client=`로 전달하세요.

### 사실 스코프 관리

사실의 유효 기간에 따라 세 가지 스코프로 사실을 제공할 수 있습니다.

| 출처 | 검증 대상 | 저장 위치 |
| :--- | :--- | :--- |
| `GroundingPlugin(...)`의 `facts=` | 모든 세션 및 사용자의 모든 응답(공유 지식 전용) | 플러그인 메모리 |
| `FactScope.SESSION` (`register_fact` 기본값) | 단일 세션의 응답 | 세션 상태(사실당 항목 하나) |
| `FactScope.TURN` | 단일 호출(invocation)의 응답 | 임시(`temp:`) 세션 상태(사실당 항목 하나) |

각 검증에서는 턴 사실, 세션 사실, 생성자 사실 순서로 우선순위를 적용하며, 동일한 청크는 중복을 제거하고 `limits.max_facts`에 도달하면 중단합니다. `GroundingPlugin` 클래스는 `limits.max_fact_chars`보다 긴 `Fact`를 자동으로 청크로 분할하며, 단일 `Fact`가 `limits.max_facts` 청크를 초과하면 `ValueError`를 발생시킵니다. 특정 스코프가 `limits.max_facts` 청크를 초과하면 플러그인은 해당 스코프에서 가장 오래된 사실을 제거합니다. `id`를 생략하면 `text`, `title`, `link`, `attributes`를 기준으로 동일한 사실의 중복을 제거합니다.

실시간 재고와 같이 시점에 민감한 데이터에는 `FactScope.TURN`을 사용하세요.

```python
from google.adk.integrations.discovery_engine import Fact
from google.adk.integrations.discovery_engine import FactScope
from google.adk.tools.tool_context import ToolContext


def check_inventory(sku: str, tool_context: ToolContext) -> str:
    """Check current stock and ground only the current turn against it."""
    text = f"SKU {sku} has 2 units in stock."
        # Reuses grounding_plugin from the example above.
    grounding_plugin.register_fact(
        Fact(text=text, title="Inventory"),
        scope=FactScope.TURN,
        context=tool_context,
    )
    return text
```

세션 및 턴 스코프 모두에서 사실을 제거하려면 `delete_fact(fact_id, context=...)`를, 특정 스코프 전체를 비우려면 `clear_facts(scope, context=...)`를 사용하세요. `GroundingPlugin` 생성자에 전달한 사실은 삭제할 수 없습니다.

### `on_result`로 정책 적용

건너뛰거나 실패한 검증을 포함한 모든 `GroundingResult`를 검사하고 필요에 따라 모델 응답을 대체하려면 `on_result` 훅을 전달하세요. 인용이 첨부된 응답을 그대로 유지하려면 `None`을 반환하고, 응답을 대체하려면 새 `LlmResponse`를 반환합니다.

```python
from google.adk.agents.callback_context import CallbackContext
from google.adk.integrations.discovery_engine import (
    CheckGroundingClient,
    GroundingPlugin,
    GroundingResult,
)
from google.adk.models.llm_response import LlmResponse
from google.genai import types


def enforce_grounding(
    *,
    callback_context: CallbackContext,
    llm_response: LlmResponse,
    grounding_result: GroundingResult,
) -> LlmResponse | None:
    # Fails open on skipped or failed checks; also check grounding_result.status
    # (for example, GroundingStatus.API_ERROR or REJECTED_TOO_LONG) to fail closed.
    score = grounding_result.support_score
    if grounding_result.num_claims and score is not None and score < 0.5:
        return LlmResponse(
            content=types.Content(
                role="model",
                parts=[types.Part(text="I could not verify that answer.")],
            )
        )
    return None


grounding_plugin = GroundingPlugin(
    client=CheckGroundingClient(
        project_id="my-gcp-project",
        location="global",
        citation_threshold=0.6,
    ),
    on_result=enforce_grounding,
)
```

대체 `LlmResponse`를 반환하면 후속 플러그인과 에이전트의 `after_model_callback` 훅을 건너뜁니다.

### 단독 검증 및 커스텀 백엔드

평가 파이프라인 등 에이전트 외부에서 `CheckGroundingClient.check_grounding_async`를 직접 호출할 수 있습니다. 종료 시 자동 생성된 gRPC 전송 계층을 해제하려면 동일한 이벤트 루프에서 `await client.close()`를 호출하세요.

```python
import asyncio
from google.adk.integrations.discovery_engine import (
    CheckGroundingClient,
    FactChunk,
    GroundingStatus,
)


async def main() -> None:
    client = CheckGroundingClient(
        project_id="my-gcp-project",
        location="global",
        citation_threshold=0.6,
    )
    try:
        result = await client.check_grounding_async(
            answer_candidate="Water boils at 100 degrees Celsius at sea level.",
            facts=[
                FactChunk(
                    text="At standard atmospheric pressure, water boils at 100 degrees Celsius.",
                    title="Physics Reference",
                    link="https://example.com/physics/boiling-point",
                    attributes={"section": "thermodynamics"},
                )
            ],
        )
        if result.status is GroundingStatus.OK:
            print(f"Support score: {result.support_score}")
            print(f"Claims checked: {result.num_claims}")
            if result.metadata and result.metadata.grounding_chunks:
                for chunk in result.metadata.grounding_chunks:
                    ctx = chunk.retrieved_context
                    if ctx:
                        print(f"Cited: {ctx.title} ({ctx.uri})")
        else:
            print(f"Grounding status: {result.status} ({result.error})")
    finally:
        await client.close()


asyncio.run(main())
```

`GroundingPlugin`에 다른 검증 백엔드를 연결하려면 `GroundingClient` 프로토콜(`limits` 속성, `async check_grounding_async(*, answer_candidate, facts) -> GroundingResult`, `async close()`)을 구현한 객체를 전달하세요. `GroundingPlugin` 클래스는 여러 러너 간에 클라이언트를 공유할 수 있도록 `client=`로 전달된 클라이언트를 러너 종료 시 닫지 않으므로, 애플리케이션 종료 시 직접 닫아야 합니다.

## 제공되는 클래스 및 타입

`google.adk.integrations.discovery_engine` 모듈은 다음 공개 심볼을 제공합니다. 메서드, 프로토콜, 필드의 전체 시그니처는 [Python API 참조](/api-reference/python/google-adk.html#google-adk-integrations-discovery-engine-module)를 참고하세요.

| 심볼 | 도입 버전 | 설명 |
| :--- | :--- | :--- |
| `GroundingPlugin` | v2.16.0 | `register_fact`, `delete_fact`, `clear_facts`, `close` 메서드를 제공하는 `BasePlugin` 하위 클래스로, `after_model_callback`에서 최종 응답을 검증합니다. |
| `CheckGroundingClient` | v2.15.0 | Discovery Engine CheckGrounding API를 호출하고 ADK `GroundingMetadata`를 반환하는 비동기 클라이언트(`check_grounding_async`, `close`, `client`, `limits`). |
| `GroundingClient` | v2.16.0 | `GroundingPlugin`이 허용하는 백엔드 인터페이스(`limits`, `check_grounding_async`, `close`)를 정의하는 프로토콜. |
| `OnResult` | v2.16.0 | 모든 그라운딩 검증 이후 호출되는 `on_result` 훅의 프로토콜. |
| `Fact` | v2.16.0 | `GroundingPlugin`에 등록하는 근거 모델로, 임의 길이의 텍스트와 선택적 `id`, `title`, `link`, `attributes`를 지원합니다. |
| `FactChunk` | v2.15.0 | `GroundingClient`로 전송되는 단일 근거 청크(`text` 및 선택적 `title`, `link`, `attributes`). |
| `FactScope` | v2.16.0 | 등록된 사실의 유지 범위를 제어하는 열거형(`SESSION`, `TURN`). |
| `GroundingLimits` | v2.15.0 | 용량 제한 불변(frozen) 모델(`max_facts` 및 v2.16.0 이상에서는 `max_fact_chars`). |
| `GroundingResult` | v2.15.0 | `status`, `num_facts_evaluated`, `metadata`, `support_score`, `num_claims`, `error`를 포함하는 검증 결과. |
| `GroundingStatus` | v2.15.0 | 결과 열거형: `OK`, `SKIPPED_NO_FACTS`, `SKIPPED_EMPTY`, `REJECTED_TOO_LONG`, `API_ERROR`. |

## 구성

### `GroundingPlugin` 옵션

`GroundingPlugin`의 모든 생성자 인수는 키워드 전용입니다.

| 옵션 | 타입 | 기본값 | 설명 |
| :--- | :--- | :--- | :--- |
| `client` | `GroundingClient \| None` | `None` | 검증에 사용할 그라운딩 백엔드. `None`이면 `GOOGLE_CLOUD_PROJECT`를 사용하여 `CheckGroundingClient()`를 생성합니다. |
| `facts` | `Sequence[Fact]` | `()` | 모든 세션과 사용자의 모든 응답에 대해 검증할 공유 사실. 모든 사용자가 공유하는 지식만 전달하고, 사용자 또는 세션별 데이터에는 `register_fact`를 사용하세요. 총 청크 수가 `limits.max_facts`를 초과하면 `ValueError`가 발생합니다. |
| `on_result` | `OnResult \| None` | `None` | 모든 그라운딩 검증 이후 `callback_context`, `llm_response`, `grounding_result`와 함께 호출되는 선택적 동기 또는 비동기 훅. |
| `agent_names` | `Set[str] \| None` | `None` | 응답을 검증할 에이전트 이름 집합(선택 사항). `None`으로 설정하면 서브 에이전트와 `AgentTool` 에이전트를 포함한 모든 에이전트를 검증합니다. |
| `name` | `str` | `"grounding_plugin"` | 플러그인 인스턴스의 이름. |

### `CheckGroundingClient` 옵션

`CheckGroundingClient`의 모든 생성자 인수는 키워드 전용입니다.

| 옵션 | 타입 | 기본값 | 설명 |
| :--- | :--- | :--- | :--- |
| `project_id` | `str \| None` | `None` | Google Cloud 프로젝트 ID. `None`이면 기본값으로 `GOOGLE_CLOUD_PROJECT` 환경 변수를 사용하며, 둘 다 설정되지 않으면 `ValueError`가 발생합니다. |
| `location` | `str` | `"global"` | 그라운딩 구성의 Discovery Engine 위치(`"global"`, `"us"`, `"eu"`). 전역이 아닌 멀티 리전은 `{location}-discoveryengine.googleapis.com`을 대상으로 하며, 구성된 경우 mTLS를 지원합니다. |
| `grounding_config` | `str` | `"default_grounding_config"` | `projects/{project_id}/locations/{location}/groundingConfigs/` 아래의 그라운딩 구성 리소스 이름. |
| `citation_threshold` | `float` | `0.6` | 사실을 인용하는 데 필요한 최소 신뢰도 점수(`0.0`~`1.0`). `[0.0, 1.0]` 범위를 벗어나면 `ValueError`가 발생합니다. |
| `enable_claim_level_score` | `bool` | `True` | 주장별 지원 점수를 요청합니다. 주장 점수는 `GroundingSupport.confidence_scores`에 채워지며, 생략된 경우 `support_score`로 대체됩니다. |
| `limits` | `GroundingLimits \| None` | `None` | 용량 제한. `None`이면 기본값 `GroundingLimits()`(`max_facts=200`, `max_fact_chars=10000`)가 적용됩니다. `CheckGroundingClient` 클래스는 검증당 처음 `limits.max_facts`개의 청크만 전송합니다. |
| `client` | `GroundedGenerationServiceAsyncClient \| None` | `None` | 커스텀 자격 증명 등을 적용해 미리 생성한 선택적 비동기 클라이언트. 생략하면 ADK가 첫 사용 시 Application Default Credentials를 사용하여 이벤트 루프마다 하나씩 생성합니다. |

### 메타데이터 매핑 및 오류 처리

- **사실 메타데이터**: `FactChunk`를 전송할 때 `CheckGroundingClient`는 `attributes`에 이미 있는 키를 덮어쓰지 않으면서 `title`과 `link`로부터 기본 `"title"` 및 `"source"` 속성을 설정합니다. 인용된 청크는 `GroundingChunk.retrieved_context`로 다시 매핑됩니다. `CheckGroundingClient` 클래스는 하나 이상의 청크를 인용하고 검증이 필요한 주장을 `GroundingSupport` 항목으로 변환하며, 근거 없는 주장은 `grounding_supports`에서 제외하되 `GroundingResult.num_claims` 개수에는 계속 포함합니다. `GroundingPlugin`을 거쳐 처리되면 플러그인은 각 지원 세그먼트를 파트별 바이트 오프셋 기준으로 추가 재조정합니다.
- **오류 처리**: `GroundingPlugin` 클래스는 클라이언트에서 발생한 예외를 잡아 `on_result`에 `GroundingStatus.API_ERROR`를 보고하고 `CheckGroundingClient`가 반환한 `GroundingStatus.REJECTED_TOO_LONG`을 그대로 유지하므로, 검증 실패 때문에 에이전트 턴이 실패하지 않습니다. 검증 실패 시 차단(fail-closed) 처리가 필요하면 `on_result`에서 대체 `LlmResponse`를 반환하세요. 단독 `CheckGroundingClient`는 API 오류를 `GroundingResult`(`API_ERROR` 또는 `REJECTED_TOO_LONG`)로 반환하며, `GoogleAuthError`와 비 API 예외는 그대로 전파합니다.

## 제한 사항

- **실험적 경고 및 기능 플래그**: 처음 사용할 때 일회성 `UserWarning`이 발생하며(Python의 `warnings` 모듈로 필터링 가능), `CHECK_GROUNDING` 실험적 기능 플래그가 비활성화된 경우 생성 시 `RuntimeError`가 발생합니다.
- **API 입력 제한**: Discovery Engine CheckGrounding API는 요청당 최대 200개의 사실 청크, 청크당 최대 10,000자, 응답 후보당 최대 4,096토큰을 지원합니다. 토큰 제한을 초과하는 응답은 `GroundingStatus.REJECTED_TOO_LONG`을 반환합니다.
- **구조화된 출력**: `output_schema`로 제약된 응답은 산문이 아닌 구조화된 데이터이므로 주장 단위 그라운딩에 적합하지 않습니다. 다른 도구와 함께 ADK의 `set_model_response` 도구 폴백을 사용하는 모델에서는 `GroundingPlugin`이 `set_model_response` 함수 호출을 건너뜁니다. Google Cloud의 Gemini 모델처럼 네이티브 구조화된 출력과 도구 호출을 함께 지원하는 모델에서는 ADK가 JSON 텍스트를 직접 출력하므로, `agent_names`로 에이전트를 제외하지 않으면 `GroundingPlugin`이 해당 JSON 텍스트를 검증합니다.
- **서브 에이전트 및 `AgentTool`**: 기본적으로 `AgentTool`은 부모 플러그인을 래핑된 에이전트에 전파하므로, 각 서브 에이전트 응답마다 자체 그라운딩 검증이 실행됩니다. 특정 에이전트로 검증을 제한하려면 `agent_names={"your_agent"}`를 전달하세요. `AgentTool` 내부에서 등록된 턴 사실(`FactScope.TURN`)은 `temp:` 상태가 호출자에게 전파되지 않으므로 해당 래핑된 에이전트에만 적용됩니다. 부모 에이전트에도 해당 사실이 필요하면 `FactScope.SESSION`을 사용하세요.
- **`propagate_grounding_metadata=True`를 사용하는 도구**: `GoogleSearchAgentTool`처럼 `propagate_grounding_metadata=True`를 설정하는 도구를 에이전트가 사용하면, `GroundingPlugin` 실행 이후 ADK가 `llm_response.grounding_metadata`를 해당 도구의 메타데이터로 교체합니다. 이러한 구성에서는 `on_result` 내부에서 그라운딩 검증 인용을 읽으세요.
- **UTF-8 바이트 오프셋**: `GroundingSupport.segment`의 `start_index`와 `end_index` 값은 Python 문자 인덱스가 아니라 Discovery Engine API에서 반환하는 UTF-8 바이트 오프셋입니다. 멀티바이트 문자가 포함된 문자열을 슬라이싱할 때는 오프셋을 변환하세요.

## 추가 리소스

- [Check grounding API 문서](https://docs.cloud.google.com/generative-ai-app-builder/docs/check-grounding)
- [CheckGrounding REST API 참조](https://docs.cloud.google.com/generative-ai-app-builder/docs/reference/rest/v1/projects.locations.groundingConfigs/check)
- [Discovery Engine IAM 역할 및 권한](https://docs.cloud.google.com/iam/docs/roles-permissions/discoveryengine)
- [GroundingPlugin 단위 가이드(ADK Python)](https://github.com/google/adk-python/blob/v2.16.0/docs/guides/integrations/discovery_engine/grounding_plugin/index.md)
- [ADK의 플러그인](/ko/plugins/)
- [ADK의 콜백](/ko/callbacks/)
- [ADK의 그라운딩](/ko/grounding/)
- [Google Cloud 및 Agent Platform에 연결](/ko/get-started/google-cloud/)
