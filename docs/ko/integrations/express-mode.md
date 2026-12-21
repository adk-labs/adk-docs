---
catalog_title: Google Cloud Express Mode
catalog_description: 비용 없이 Google Cloud 서비스를 사용해 개발을 시작해 볼 수 있습니다
catalog_icon: /integrations/assets/agent-platform.svg
catalog_tags: ["google"]
---

# ADK용 Google Cloud 익스프레스 모드

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v0.1.0</span><span class="lst-java">Java v0.1.0</span><span class="lst-preview">미리보기</span>
</div>

Google Cloud 익스프레스 모드는 프로토타이핑과 개발을 위한 무료 액세스 등급을 제공하므로,
전체 Google Cloud 프로젝트를 생성하지 않고도 Google Cloud 서비스를 사용할 수 있습니다.
이 서비스는 다음과 같은 다양한 강력한 Gemini 플랫폼 서비스에 대한 액세스를 포함합니다.

- [Agent Runtime SessionService](#agent-runtime-session-service)
- [Agent Runtime MemoryBankService](#memory-bank)

Google 계정으로 익스프레스 모드 계정에 가입하고 ADK에서 사용할 API 키를 발급받을 수 있습니다.
[Google Cloud 콘솔](https://console.cloud.google.com/expressmode)에서 API 키를 발급받으세요.
자세한 내용은 [Google Cloud 익스프레스 모드](https://cloud.google.com/vertex-ai/generative-ai/docs/start/express-mode/overview) 문서를 참고하세요.

!!! example "미리보기 릴리스"
    Google Cloud 익스프레스 모드 기능은 미리보기(Preview) 릴리스입니다. 자세한 내용은
    [출시 단계 설명](https://cloud.google.com/products#product-launch-stages)을 참고하세요.

??? info "Google Cloud 익스프레스 모드 제한 사항"

    Google Cloud 익스프레스 모드 프로젝트는 90일 동안만 유효하며, 제한된 할당량으로 일부 서비스만 사용할 수 있습니다.
    예를 들어, Agent Runtime 인스턴스 수는 10개로 제한되며 Agent Runtime 배포는 유료 액세스가 필요합니다.
    할당량 제한을 해제하고 Google Cloud의 모든 서비스를 사용하려면 익스프레스 모드 프로젝트에 결제 계정을 추가하세요.

## Agent Runtime 컨테이너 구성하기

Google Cloud 익스프레스 모드를 사용할 때는 `AgentEngine` 객체를 생성하여 `Session` 및 `Memory` 객체와 같은
에이전트 컴포넌트를 Google Cloud에서 관리할 수 있도록 합니다.
이 방식에서는 `Session` 객체가 `AgentEngine` 객체의 하위 요소로 처리됩니다.
에이전트를 실행하기 전에 아래와 같이 환경 변수가 올바르게 설정되었는지 확인하세요.

```env title="agent/.env"
GOOGLE_GENAI_USE_ENTERPRISE=TRUE
GOOGLE_API_KEY=PASTE_YOUR_ACTUAL_EXPRESS_MODE_API_KEY_HERE
```

다음으로 Gemini 플랫폼 SDK를 사용해 Agent Runtime 인스턴스를 생성합니다.

1. Gemini 플랫폼 SDK를 가져옵니다(import).

    ```py
    import vertexai
    from vertexai import agent_engines
    ```

2. API 키로 Gemini 플랫폼 SDK 클라이언트를 초기화하고 에이전트 엔진 인스턴스를 생성합니다.

    ```py
    # Create Agent Runtime with Gen AI SDK
    client = vertexai.Client(
      api_key="YOUR_API_KEY",
    )

    agent_engine = client.agent_engines.create(
      config={
        "display_name": "Demo Agent Runtime",
        "description": "Agent Runtime for Session and Memory",
      })
    ```

3. 메모리 및 세션과 함께 사용할 수 있도록 응답에서 Agent Runtime 이름과 ID를 가져옵니다.

    ```py
    APP_ID = agent_engine.api_resource.name.split('/')[-1]
    ```

## `VertexAiSessionService`로 세션 관리하기 {#agent-runtime-session-service}

[`VertexAiSessionService`](/ko/sessions/session#sessionservice-implementations)는
Google Cloud 익스프레스 모드 API 키와 호환됩니다. 프로젝트나 위치 정보 없이 세션 객체를 초기화할 수 있습니다.

```py
# Requires: pip install google-adk[gcp]
# Plus environment variable setup:
# GOOGLE_GENAI_USE_ENTERPRISE=TRUE
# GOOGLE_API_KEY=PASTE_YOUR_ACTUAL_EXPRESS_MODE_API_KEY_HERE
from google.adk.sessions import VertexAiSessionService

# The app_name used with this service should be the Reasoning Engine ID or name
APP_ID = "your-reasoning-engine-id"

# Project and location are not required when initializing with Agent Platform express mode
session_service = VertexAiSessionService(agent_engine_id=APP_ID)
# Use REASONING_ENGINE_APP_ID when calling service methods, e.g.:
# session = await session_service.create_session(app_name=APP_ID, user_id= ...)
```

!!! info "세션 서비스 할당량"

    무료 익스프레스 모드 프로젝트의 경우 `VertexAiSessionService`에는 다음과 같은 할당량이 적용됩니다.

    - 분당 10회: Agent Runtime 세션 생성, 삭제 또는 업데이트
    - 분당 30회: Agent Runtime 세션에 이벤트 추가

## `VertexAiMemoryBankService`로 메모리 관리하기 {#memory-bank}

[`VertexAiMemoryBankService`](/ko/sessions/memory/#memory-bank) 클래스는
Google Cloud 익스프레스 모드 API 키와 호환됩니다. 프로젝트나 위치 정보 없이 메모리 객체를 초기화할 수 있습니다.

```py
# Requires: pip install google-adk[gcp]
# Plus environment variable setup:
# GOOGLE_GENAI_USE_ENTERPRISE=TRUE
# GOOGLE_API_KEY=PASTE_YOUR_ACTUAL_EXPRESS_MODE_API_KEY_HERE
from google.adk.memory import VertexAiMemoryBankService

# The app_name used with this service should be the Reasoning Engine ID or name
APP_ID = "your-reasoning-engine-id"

# Project and location are not required when initializing with express mode
memory_service = VertexAiMemoryBankService(agent_engine_id=APP_ID)
# Generate a memory from that session so the Agent can remember relevant details about the user
# memory = await memory_service.add_session_to_memory(session)
```

!!! info "메모리 서비스 할당량"

    무료 익스프레스 모드 프로젝트의 경우 `VertexAiMemoryBankService`에는 다음과 같은 할당량이 적용됩니다.

    - 분당 10회: Agent Runtime 메모리 리소스 생성, 삭제 또는 업데이트
    - 분당 10회: Agent Runtime Memory Bank에서 가져오기, 목록 조회 또는 조회(retrieve)

### 코드 샘플: 세션 및 메모리 기능이 있는 날씨 에이전트

이 코드 샘플은 컨텍스트 관리를 위해 `VertexAiSessionService`와 `VertexAiMemoryBankService`를
모두 활용하여, 에이전트가 사용자의 선호도와 대화 내용을 기억할 수 있도록 하는 날씨 에이전트를 보여줍니다.

*   Google Cloud 익스프레스 모드를 사용한 [세션 및 메모리 기능이 있는 날씨 에이전트](https://github.com/google/adk-docs/blob/main/examples/python/notebooks/express-mode-weather-agent.ipynb)
