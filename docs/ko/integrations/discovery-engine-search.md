---
catalog_title: Discovery Engine Search
catalog_description: 엔터프라이즈 데이터 스토어와 검색 엔진을 조회해 청크 또는 문서 결과를 가져옵니다
catalog_icon: /integrations/assets/agent-platform.svg
catalog_tags: ["search", "google"]
---

# ADK용 Discovery Engine Search 도구

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v1.16.0</span><span class="lst-preview">미리보기</span>
</div>

`DiscoveryEngineSearchTool` 클래스는 Agent Development Kit(ADK) 에이전트를
Google Cloud Discovery Engine Search API(v1beta)에 연결해 에이전트가
엔터프라이즈 데이터 스토어와 검색 엔진을 조회할 수 있도록 합니다.
[`VertexAiSearchTool`](/ko/integrations/agent-search/)을 사용하는 서버 측
그라운딩(Grounding)과 달리, `DiscoveryEngineSearchTool`은 표준 ADK
`FunctionTool`로 실행됩니다. 따라서 같은 에이전트에서 다른 도구와 함께 사용할
수 있고, 함수 호출(function calling)을 지원하는 모든 모델에서 동작하며, 비정형
청크 검색과 정형 문서 검색을 모두 지원합니다.

!!! example "미리보기"

    Discovery Engine Search 도구는 미리보기 릴리스입니다. 제한 사항이 있을 수
    있으며 프로덕션 환경에서의 사용을 권장하지 않습니다.

## 사용 사례

- **다중 도구 엔터프라이즈 검색**: 3.0 이전 Gemini 모델의 에이전트당 단일 도구
  그라운딩 제한을 발생시키지 않고, 단일 에이전트에서 엔터프라이즈 검색을 함수
  도구, Model Context Protocol(MCP) 도구 또는 다른 다중 도구 호환 도구와 함께
  사용합니다.
- **정형 및 비정형 데이터 스토어**: 자동 모드 감지 또는 명시적인
  `SearchResultMode` 지정을 통해, 비정형 문서 컬렉션에서 청크 발췌 내용을
  검색하고 정형 데이터 스토어에서 문서 필드를 검색합니다.
- **단일 에이전트의 다중 데이터 스토어**: 사용자 지정 `name`과 `description`을
  지정한 여러 `DiscoveryEngineSearchTool` 인스턴스를 등록해 모델이 검색할 지식
  베이스를 직접 선택하게 합니다.

## 사전 요구 사항

- Python 3.11 이상 및 ADK Python 설치(기본 사용은 `v1.16.0` 이상, 문서화된
  모든 옵션을 사용하려면 `v2.14.0` 이상 필요: `v1.28.0`의 `SearchResultMode`와
  `location`, `v2.13.0`의 `name`과 `description`, 딕셔너리 형태의
  `data_store_specs`, ADK 2.x의 `google-adk[gcp]` 추가 종속성 포함).
- Discovery Engine API가 활성화되어 있고 기존 데이터 스토어 또는 검색 엔진이
  생성된 Google Cloud 프로젝트. 데이터 스토어를 생성하고 리소스 ID를 확인하는
  방법은 [맞춤 검색 시작하기](https://cloud.google.com/generative-ai-app-builder/docs/try-enterprise-search)를
  참고하세요.
- Discovery Engine Search API를 호출할 수 있는 권한으로 환경에 구성된
  [애플리케이션 기본 사용자 인증 정보(ADC)](https://cloud.google.com/docs/authentication/application-default-credentials)(예:
  로컬에서 `gcloud auth application-default login` 실행 또는 Google Cloud에서
  서비스 계정 연결).
- Gemini API 키 또는 Google Cloud 사용자 인증 정보 등 에이전트용 모델 사용자
  인증 정보 구성.

## 설치

`DiscoveryEngineSearchTool`에 필요한 `google-cloud-discoveryengine` 클라이언트
라이브러리를 포함하는 `gcp` 추가 종속성과 함께 ADK를 설치합니다.

```bash
pip install "google-adk[gcp]"
```

## 에이전트와 함께 사용하기

`data_store_id` 또는 `search_engine_id` 중 하나를 지정해
`DiscoveryEngineSearchTool` 인스턴스를 생성하고 에이전트의 `tools` 목록에
전달합니다.

```python
from google.adk.agents import Agent
from google.adk.tools import DiscoveryEngineSearchTool

DATA_STORE_ID = (
    "projects/YOUR_PROJECT_ID/locations/global/"
    "collections/default_collection/dataStores/YOUR_DATA_STORE_ID"
)

search_tool = DiscoveryEngineSearchTool(
    data_store_id=DATA_STORE_ID,
    max_results=5,
)

root_agent = Agent(
    model="gemini-flash-latest",
    name="discovery_engine_search_agent",
    instruction=(
        "Answer user questions using the discovery_engine_search tool to "
        "retrieve information from the internal knowledge base. Cite the "
        "title and URL of the returned results when available."
    ),
    tools=[search_tool],
)
```

### 검색 결과 모드 선택

`search_result_mode`와 `SearchResultMode`를 사용해 Discovery Engine이 결과를
반환하는 방식을 제어합니다.

- **자동 감지(`search_result_mode=None`, 기본값)**: 첫 번째 검색 호출 시 도구는
  `SearchResultMode.CHUNKS`를 먼저 시도합니다. 데이터 스토어나 엔진에 정형
  데이터가 포함되어 있어 API가 청크 모드를 거부하면, 도구는 자동으로
  `SearchResultMode.DOCUMENTS`로 재시도하고 감지된 모드를 해당 도구 인스턴스의
  이후 쿼리에 캐시합니다.
- **`SearchResultMode.CHUNKS`**: 청크 텍스트가 담긴 `content`와 `title`, `url`이
  포함된 문서 청크를 반환합니다. 청킹이 활성화된 비정형 데이터 스토어에서
  동작합니다.
- **`SearchResultMode.DOCUMENTS`**: `title`, `url`, `content`가 포함된 문서
  결과를 반환합니다. 정형 데이터 스토어의 경우 `content`에는 나머지 `struct_data`
  필드가 JSON으로 직렬화되어 담깁니다. 비정형 데이터 스토어의 경우 `content`에는
  추출된 스니펫이 담기며, API가 스니펫을 반환하지 않으면 추출형 답변(extractive
  answer)이 담깁니다. 정형 데이터 스토어에서는 이 모드가 필수입니다.

`search_result_mode`를 명시적으로 지정하면 정형 데이터 스토어에서 초기 탐색
왕복(round-trip)을 피할 수 있습니다.

```python
from google.adk.agents import Agent
from google.adk.tools import DiscoveryEngineSearchTool, SearchResultMode

DATA_STORE_ID = (
    "projects/YOUR_PROJECT_ID/locations/global/"
    "collections/default_collection/dataStores/YOUR_STRUCTURED_DATA_STORE_ID"
)

structured_search_tool = DiscoveryEngineSearchTool(
    data_store_id=DATA_STORE_ID,
    search_result_mode=SearchResultMode.DOCUMENTS,
    filter='category: ANY("engineering")',
    max_results=10,
)

root_agent = Agent(
    model="gemini-flash-latest",
    name="structured_search_agent",
    instruction=(
        "Search the engineering catalog with discovery_engine_search and "
        "answer user questions using the returned documents."
    ),
    tools=[structured_search_tool],
)
```

### 데이터 스토어 스펙과 사용자 지정 도구 이름으로 엔진 검색

Discovery Engine 검색 엔진(`search_engine_id`)을 검색할 때는
`data_store_specs`를 사용해 쿼리 대상을 특정 데이터 스토어와 스토어별 필터로
범위를 지정할 수 있습니다. 또한 사용자 지정 `name`과 `description` 값을 설정해
하나의 에이전트에서 여러 `DiscoveryEngineSearchTool` 인스턴스를 나란히 사용할
수 있습니다.

```python
from google.adk.agents import Agent
from google.adk.tools import DiscoveryEngineSearchTool
from google.genai import types

SEARCH_ENGINE_ID = (
    "projects/YOUR_PROJECT_ID/locations/eu/"
    "collections/default_collection/engines/YOUR_ENGINE_ID"
)
POLICY_DATA_STORE_ID = (
    "projects/YOUR_PROJECT_ID/locations/eu/"
    "collections/default_collection/dataStores/YOUR_POLICY_DATA_STORE_ID"
)

policy_search = DiscoveryEngineSearchTool(
    search_engine_id=SEARCH_ENGINE_ID,
    data_store_specs=[
        types.VertexAISearchDataStoreSpec(
            data_store=POLICY_DATA_STORE_ID,
            filter='status: ANY("active")',
        )
    ],
    name="search_company_policies",
    description="Search active company policy documents in the EU data store.",
)

root_agent = Agent(
    model="gemini-flash-latest",
    name="policy_assistant",
    instruction=(
        "Use search_company_policies to answer questions about active company "
        "policies."
    ),
    tools=[policy_search],
)
```

`SEARCH_ENGINE_ID`에 `/locations/eu/`가 포함되어 있으므로, 도구는 자동으로
EU Discovery Engine API 엔드포인트(`eu-discoveryengine.googleapis.com`)로 요청을
라우팅합니다.

## 선택 가이드

검색을 실행하려는 방식에 따라 `DiscoveryEngineSearchTool`과
[`VertexAiSearchTool`](/ko/integrations/agent-search/) 중 적합한 도구를
선택하세요.

- **`DiscoveryEngineSearchTool`을 사용하는 경우:** 같은 에이전트에서 검색을
  다른 도구와 함께 사용해야 하거나, Gemini 외의 모델을 사용하거나,
  `SearchResultMode.CHUNKS` 또는 `SearchResultMode.DOCUMENTS`를 명시적으로
  선택하거나, 여러 데이터 스토어에 걸쳐 도구의 이름과 설명을 사용자 지정해야 할
  때 사용합니다.
- **`VertexAiSearchTool`을 사용하는 경우:** 내장 `grounding_metadata` 인용 및
  출처 표시가 포함된 Gemini 서버 측 그라운딩을 원할 때 사용합니다. 에이전트에
  여러 도구가 있거나 에이전트 전환(transfer)이 포함된 경우 `VertexAiSearchTool`에서
  `bypass_multi_tools_limit=True`를 설정하면 `DiscoveryEngineSearchTool`로 자동
  대체됩니다. 이 경우 `google-adk[gcp]`가 필요하며 `grounding_metadata` 없이
  실행됩니다.

## 사용 가능한 도구

| 도구 이름 | 클래스 | 설명 |
| :--- | :--- | :--- |
| `discovery_engine_search` (`name`으로 재정의 가능) | `DiscoveryEngineSearchTool` | 구성된 Discovery Engine 데이터 스토어 또는 검색 엔진을 대상으로 `query: str` 검색을 실행하고 `{"status": "success", "results": [{"title": "...", "url": "...", "content": "..."}, ...]}` 또는 `{"status": "error", "error_message": "..."}`를 반환합니다. |

이 모듈은 `google.adk.tools`와
`google.adk.tools.discovery_engine_search_tool` 모두에서 사용할 수 있는
`SearchResultMode`(`CHUNKS`, `DOCUMENTS`)도 내보냅니다.

## 구성

`DiscoveryEngineSearchTool` 생성자는 다음 매개변수를 허용합니다.

| 매개변수 | 타입 | 기본값 | 설명 |
| :--- | :--- | :--- | :--- |
| `data_store_id` | `str \| None` | `None` | 전체 Discovery Engine 데이터 스토어 리소스 ID(`projects/{project}/locations/{location}/collections/{collection}/dataStores/{dataStore}`). `data_store_id`와 `search_engine_id` 중 하나만 지정하세요. |
| `data_store_specs` | `list[types.VertexAISearchDataStoreSpec] \| None` | `None` | 엔진 내에서 검색할 특정 데이터 스토어와 선택적 스토어별 필터 목록입니다. `search_engine_id`가 필요합니다. Discovery Engine `DataStoreSpec` 형식과 일치하는 딕셔너리도 전달할 수 있습니다. |
| `search_engine_id` | `str \| None` | `None` | 전체 Discovery Engine 검색 엔진 리소스 ID(`projects/{project}/locations/{location}/collections/{collection}/engines/{engine}`). `search_engine_id`와 `data_store_id` 중 하나만 지정하세요. |
| `filter` | `str \| None` | `None` | 검색 요청에 적용할 필터 표현식입니다. [정형 데이터 검색 필터링](https://cloud.google.com/generative-ai-app-builder/docs/filter-search-metadata)을 참고하세요. |
| `max_results` | `int \| None` | `None` | 검색 호출당 반환할 최대 결과 수로, `page_size`에 매핑됩니다. |
| `search_result_mode` | `SearchResultMode \| None` | `None` | 키워드 전용. 결과 형식(`SearchResultMode.CHUNKS` 또는 `SearchResultMode.DOCUMENTS`)입니다. `None`이면 `CHUNKS`를 먼저 시도하고 정형 데이터 스토어의 경우 `DOCUMENTS`로 폴백하여 자동 감지합니다. |
| `location` | `str \| None` | `None` | 키워드 전용. `"global"`, `"us"`, `"eu"`와 같은 선택적 API 엔드포인트 위치 재정의 값입니다. 생략하면 `data_store_id` 또는 `search_engine_id`에서 위치를 추론하며 기본값은 `"global"`입니다. 리소스 ID의 위치와 충돌하면 `ValueError`가 발생합니다. |
| `name` | `str \| None` | `None` | 키워드 전용. 모델에 제공되는 사용자 지정 도구 이름입니다. 기본값은 `"discovery_engine_search"`입니다. |
| `description` | `str \| None` | `None` | 키워드 전용. 모델에 제공되는 사용자 지정 도구 설명입니다. 기본값은 `discovery_engine_search` 독스트링입니다. |

## 제한 사항

- **모델 `grounding_metadata` 미제공**: 이 도구는 Gemini 서버 측 그라운딩이 아닌
  클라이언트 측 `FunctionTool`로 실행되므로, 응답은 `event.grounding_metadata`를
  채우는 대신 도구 출력 딕셔너리에 검색 결과를 반환합니다.
- **기본 서빙 구성 및 사용자 인증 정보**: 이 도구는 항상 `default_config` 서빙
  구성을 조회하며, 사용자별 OAuth 토큰 대신 애플리케이션 기본 사용자 인증
  정보(도구 인스턴스화 시점에 즉시 확인되므로 인증 정보가 없으면 시작 시 실패함)로
  인증합니다.

## 추가 자료

- [ADK용 Agent Search 도구](/ko/integrations/agent-search/)
- [에이전트용 검색 그라운딩(Grounding)](/ko/grounding/grounding_with_search/)
- [ADK 도구의 제한 사항](/ko/tools/limitations/#one-tool-one-agent)
- [Discovery Engine 문서](https://cloud.google.com/generative-ai-app-builder/docs/introduction)
- [검색 필터 메타데이터 구문](https://cloud.google.com/generative-ai-app-builder/docs/filter-search-metadata)
- [Discovery Engine 위치](https://cloud.google.com/generative-ai-app-builder/docs/locations)
