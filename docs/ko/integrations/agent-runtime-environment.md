---
catalog_title: Agent Runtime Environment
catalog_description: 격리된 클라우드 샌드박스에서 셸 명령과 원격 브라우저를 실행합니다
catalog_icon: /integrations/assets/agent-platform.svg
catalog_tags: ["code", "google"]
---

# ADK용 Agent Runtime Environment

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v2.13.0</span><span class="lst-preview">실험적 기능</span>
</div>

Agent Runtime Environment 통합(`google.adk.integrations.vmaas`)은
Agent Development Kit(ADK) 에이전트를 Google Cloud Agent Platform의
[Agent Runtime](https://cloud.google.com/vertex-ai/generative-ai/docs/agent-engine/overview)에서
호스팅되는 관리형 샌드박스에 연결합니다.
이 통합을 사용하면 신뢰할 수 없는 코드나 브라우저 자동화를 로컬 머신에서 실행하지 않고도
에이전트에 영구적인 원격 Linux 셸 작업 공간이나 원격 Chromium 브라우저를 제공할 수 있습니다.
사용자별 격리 가이드는 [제한 사항](#limitations)을 참고하세요.

이 모듈은 두 가지 샌드박스 백엔드와 저수준 클라이언트를 제공합니다.
에이전트 작업에 맞는 옵션을 선택하세요.

| 작업 | 클래스 | 함께 사용할 도구 |
| :--- | :--- | :--- |
| 영구 Linux 컨테이너에서 셸 명령 실행 및 파일 관리 | `AgentEngineEnvironment` | [Environment Toolset](/ko/integrations/environment-toolset/) (`EnvironmentToolset`) |
| 클릭, 입력, 스크린샷으로 호스팅된 Chromium 브라우저 자동화 | `AgentEngineSandboxComputer` | [Computer Use](/ko/integrations/computer-use/) (`ComputerUseToolset`) |
| 브라우저 샌드박스에 원시 Chrome DevTools Protocol(CDP) 명령 전송 | `SandboxClient` | Agent Platform SDK를 사용하는 커스텀 클라이언트 코드 |

셸 도구나 원격 브라우저 자동화 대신 모델이 생성한 코드 블록의 인라인 실행만 필요한 경우에는
[Agent Runtime Code Execution 도구](/ko/integrations/code-exec-agent-runtime/)
(`AgentEngineSandboxCodeExecutor`)를 사용하세요.

!!! example "실험적 기능 및 프리뷰"

    `AgentEngineEnvironment` 클래스는 기본적으로 활성화된
    `AGENT_ENGINE_SANDBOX_ENVIRONMENT` 기능 플래그로 제어되는 실험적 릴리스입니다.
    `ComputerUseToolset` 및 Gemini Computer Use 모델도 프리뷰 단계입니다.
    이러한 기능에는 제한 사항이 있으므로 프로덕션 환경에서 사용하지 마세요.
    자세한 내용은 Google Cloud [출시 단계 설명](https://cloud.google.com/products#product-launch-stages)을 참고하세요.

## 사용 사례

- **격리된 셸 및 스크립트 실행**: 로컬 호스트 대신 Google Cloud 프로젝트 내의
  관리형 Linux 샌드박스 컨테이너에서 에이전트가 생성한 스크립트, 빌드 및 파일 작업을 실행합니다.
- **일시 중지 간 작업 공간 유지**: 턴(turn) 간에 파일을 유지하고, 유휴 상태일 때
  샌드박스를 일시 중지하여 활성 컴퓨팅 사용량을 중단하면서도 다음 실행을 위해 파일 시스템을 보존합니다.
- **호스팅된 브라우저 자동화**: 세션별로 자동 생성되는 샌드박스와 자동 액세스 토큰 갱신 기능을 통해
  관리형 원격 브라우저에서 다단계 웹 워크플로를 자동화합니다.

## 사전 요구 사항

- `AgentEngineEnvironment`의 경우 ADK Python `v2.13.0` 이상이 설치된 Python 3.11 이상,
  사용 후 환경을 피클링(pickle)해야 하는 경우 `v2.15.0` 이상.
- Agent Platform API(`aiplatform.googleapis.com`)가 활성화된 Google Cloud 프로젝트.
- [애플리케이션 기본 사용자 인증 정보(ADC)](https://cloud.google.com/docs/authentication/provide-credentials-adc)
  (`gcloud auth application-default login`)로 인증이 구성되어 있거나,
  `roles/aiplatform.user`와 같이 Agent Runtime 리소스 및 샌드박스를 생성·관리할 권한이 있는 서비스 계정.
  자세한 내용은 [Google Cloud 및 Agent Platform에 연결](/ko/get-started/google-cloud/)을 참고하세요.
- `AgentEngineSandboxComputer`의 경우: 샌드박스 액세스 토큰을 생성할 수 있도록
  (전체 프로젝트가 아닌 해당 서비스 계정에 범위가 지정된) `roles/iam.serviceAccountTokenCreator` 역할이 부여된 서비스 계정과
  [Computer Use](/ko/integrations/computer-use/)를 지원하는 Gemini 모델.

## 설치

Agent Platform SDK(`google-cloud-agentplatform[agent_engines]`)가 포함된 `gcp` extra와 함께 ADK를 설치합니다.

```bash
pip install "google-adk[gcp]"
```

## 에이전트와 함께 사용하기

셸 및 파일 워크플로에는 `AgentEngineEnvironment`와 `EnvironmentToolset`을,
원격 브라우저 자동화에는 `AgentEngineSandboxComputer`와 `ComputerUseToolset`을 선택하세요.

### `AgentEngineEnvironment`를 사용한 셸 작업 공간

`AgentEngineEnvironment`를 생성하여 `EnvironmentToolset`에 전달합니다.
도구 세트는 첫 번째 도구 호출(invocation) 시 지연 초기화로 샌드박스를 생성합니다.

```python
from google.adk.agents import Agent
from google.adk.integrations.vmaas import AgentEngineEnvironment
from google.adk.tools.environment import EnvironmentToolset

environment = AgentEngineEnvironment(
    project_id="my-project",
    location="us-central1",
    agent_engine_name=(
        "projects/my-project/locations/us-central1/reasoningEngines/1234"
    ),
)

root_agent = Agent(
    model="gemini-flash-latest",
    name="sandbox_worker",
    description="An agent that runs code in a remote sandbox.",
    instruction=(
        "You have a Linux sandbox with a persistent filesystem. Use it to "
        "write files, run scripts, and verify outputs."
    ),
    tools=[EnvironmentToolset(environment=environment)],
)
```

`agent_engine_name` 전달은 선택 사항이지만, 두 번 이상 시작하는 에이전트에는 반드시 전달하세요.
샌드박스 템플릿은 Agent Runtime 리소스에 속하므로, 하나의 `agent_engine_name`을 재사용하면
후속 실행에서 새 템플릿이 생성될 때까지 기다리지 않고 기존 셸 템플릿을 재사용할 수 있습니다.

실행 가능한 전체 에이전트 예제는
[AgentEngineEnvironment 샘플](https://github.com/google/adk-python/tree/main/contributing/samples/environment_and_skills/agent_engine_environment)을
참고하세요.

### `AgentEngineSandboxComputer`를 사용한 원격 브라우저

`AgentEngineSandboxComputer`를 생성하여 `ComputerUseToolset`에 전달합니다.
각 에이전트 세션은 자체 원격 브라우저 샌드박스를 할당받으며, `sandbox_name`을 지정해 기존 샌드박스에 연결할 수도 있습니다.

```python
from google.adk.agents import Agent
from google.adk.integrations.vmaas import AgentEngineSandboxComputer
from google.adk.tools.computer_use.computer_use_toolset import ComputerUseToolset

computer = AgentEngineSandboxComputer(
    project_id="my-project",
    location="us-central1",
    service_account_email="sa@my-project.iam.gserviceaccount.com",
)

root_agent = Agent(
    model="gemini-2.5-computer-use-preview-10-2025",
    name="sandbox_browser_agent",
    description="An agent that operates a remote browser in an Agent Runtime sandbox.",
    instruction="Use the browser tools to navigate web pages and complete user tasks.",
    tools=[ComputerUseToolset(computer=computer)],
)
```

지원되는 Computer Use 모델과 브라우저 도구 세부 정보는
[Computer Use](/ko/integrations/computer-use/) 및
[AgentEngineSandboxComputer 샘플](https://github.com/google/adk-python/tree/main/contributing/samples/integrations/sandbox_computer_use)을
참고하세요.

## 사용 가능한 도구

이 통합은 독립 실행형 도구 대신 샌드박스 백엔드를 제공합니다.

- `AgentEngineEnvironment`를
  [Environment Toolset](/ko/integrations/environment-toolset/#file-operations)과 함께 사용하여
  원격 샌드박스에서 `Execute`, `ReadFile`, `WriteFile`, `EditFile`을 제공합니다.
- `AgentEngineSandboxComputer`를 [Computer Use](/ko/integrations/computer-use/)
  (`ComputerUseToolset`)와 함께 사용하여 탐색, 클릭, 입력, 스크롤, 대기, 검색, 스크린샷을 포함한
  호스팅된 Chromium 브라우저 자동화 도구를 제공합니다.

## 작동 방식

ADK가 템플릿을 프로비저닝하고, 샌드박스를 일시 중지하며, 세션 범위를 지정하는 방식을 이해하면
콜드 스타트 지연 시간(latency)과 예기치 않은 상태 손실을 방지할 수 있습니다.

### 셸 샌드박스 라이프사이클 (`AgentEngineEnvironment`)

1. **템플릿 재사용**: Agent Runtime은 Agent Runtime 리소스 하위의 셸 샌드박스 템플릿으로부터
   각 셸 샌드박스를 생성합니다. 첫 사용 시 ADK는 구성된 Agent Runtime에서 활성 상태인 ADK 셸 템플릿을 검색하고,
   존재하지 않을 때만 새로 생성합니다. 새 템플릿 생성은 기존 템플릿에서 샌드박스를 생성하는 것보다
   훨씬 오래 걸리며, 수 분이 소요되는 경우가 많습니다.
2. **지연 생성**: `initialize()`를 호출하면 환경 인스턴스당 하나의 샌드박스가 생성됩니다.
   `EnvironmentToolset`은 첫 번째 도구 호출 시 `initialize()`를 호출하므로,
   환경 도구를 한 번도 호출하지 않는 에이전트는 샌드박스를 생성하지 않습니다.
3. **일시 중지 및 자동 재개**: `close()`를 호출하면 샌드박스를 삭제하는 대신 일시 중지하여
   파일을 유지하면서 활성 컴퓨팅 사용량을 중단합니다. `Runner.close()`가 도구 세트를 종료할 때도
   환경을 닫고 샌드박스를 일시 중지합니다. 다음 `initialize()` 호출 시 일시 중지된 샌드박스를 재개합니다.
   다른 프로세스나 서비스가 샌드박스를 일시 중지한 상태에서 명령이 도착하면,
   ADK는 샌드박스가 재개될 때까지 대기한 후 명령을 자동으로 재시도합니다.
4. **제한 시간 및 작업 디렉터리**: `EnvironmentToolset`은 `Execute` 명령에 30초의 제한 시간을 설정합니다.
   `AgentEngineEnvironment.execute()`를 직접 호출하는 경우, ADK는 샌드박스 서비스의 상한선 미만으로 유지하기 위해
   명시적 제한 시간을 최대 570초로 제한하며, 제한 시간을 지정하지 않으면 서비스 기본값을 따릅니다.
   상대 파일 경로는 `working_dir`이 반환하는 `/workspace`를 기준으로 해석됩니다. ADK Python `v2.16.0` 이상에서는
   `..`을 사용해 `/workspace`를 벗어나는 상대 경로 또는 `/workspace` 접두사 경로를 지정하면 `ValueError`가 발생합니다
   (`/workspace` 외부의 명시적 절대 경로와 `Execute`를 통해 실행되는 셸 명령은 샌드박스 컨테이너 내부의 다른 경로에 계속 접근할 수 있습니다).

### 브라우저 샌드박스 라이프사이클 (`AgentEngineSandboxComputer`)

`ComputerUseToolset`은 각 브라우저 작업 전에 `prepare(tool_context)`를 호출하고
컴퓨터 인스턴스에 대한 동시 호출을 직렬화(serialize)합니다.
각 세션은 앱 이름, 사용자 ID, 세션 ID를 키로 하여 자체 브라우저 샌드박스를 할당받으며,
명시적으로 `sandbox_name`을 전달하면 기존 샌드박스에 연결됩니다.
`close()` 호출은 아무 작업도 수행하지 않으며(no-op) 샌드박스 정리는 서비스의 TTL(time to live)에 맡기므로,
샌드박스를 일시 중지하지 않고도 TTL 기간 내에 재시작 후 브라우저 상태를 유지할 수 있습니다.

## 고급 사용법

### 이후 프로세스에서 셸 작업 이어가기

`initialize()`가 실행된 후 `environment.sandbox_name`에 샌드박스의 리소스 이름이 저장됩니다.
이 이름을 저장해 두었다가 이후 프로세스에서 `sandbox_name`으로 전달하면 동일한 샌드박스를 재개하고 파일을 유지할 수 있습니다.

```python
from google.adk.integrations.vmaas import AgentEngineEnvironment


async def run_and_remember(store: dict[str, str]) -> None:
    environment = AgentEngineEnvironment(
        project_id="my-project",
        sandbox_name=store.get("sandbox_name"),
    )
    await environment.initialize()
    await environment.write_file("notes.txt", "step one done")
    if environment.sandbox_name is not None:
        store["sandbox_name"] = environment.sandbox_name
    await environment.close()
```

환경은 `sandbox_name`으로 명시적으로 지정한 샌드박스를 별도 경고 없이 새 샌드박스로 대체하지 않습니다.
해당 샌드박스가 만료되었거나 삭제된 경우 `initialize()`는 `RuntimeError`를 발생시키므로,
애플리케이션이 상태 손실을 감지하고 필요시 새 샌드박스를 생성할 수 있습니다.

### `SandboxClient`를 사용한 직접 CDP 접근

`ComputerUseToolset` 외부에서 커스텀 브라우저 자동화를 수행하려면 `google.adk.integrations.vmaas`에서
`SandboxClient`를 임포트하고 `SandboxClient(vertexai_client, sandbox, access_token)`을 직접 인스턴스화하여
브라우저 헬퍼 호출이나 원시 Chrome DevTools Protocol(CDP) 요청을 전송하세요.
`sandbox`에는 문자열 리소스 이름 대신 Agent Platform SDK의 `SandboxEnvironment` 객체를 전달해야 합니다.
사용 가능한 메서드는
[`google.adk.integrations.vmaas` API 레퍼런스](/ko/api-reference/python/google-adk.html#module-google.adk.integrations.vmaas)를
참고하세요.

## 구성

### `AgentEngineEnvironment` 옵션

다음 키워드 전용(keyword-only) 매개변수로 `AgentEngineEnvironment`를 구성합니다.

| 옵션 | 타입 | 기본값 | 설명 |
| :--- | :--- | :--- | :--- |
| `project_id` | `str \| None` | `None` | Agent Runtime 및 샌드박스의 Google Cloud 프로젝트 ID입니다. 기본값은 애플리케이션 기본 사용자 인증 정보(ADC) 프로젝트입니다. |
| `location` | `str` | `"us-central1"` | Agent Runtime 샌드박스를 사용할 수 있는 Google Cloud 리전입니다. |
| `agent_engine_name` | `str \| None` | `None` | 템플릿과 샌드박스를 소유할 전체 Agent Runtime 리소스 이름(`projects/{project}/locations/{location}/reasoningEngines/{id}`)입니다. `None`이면 첫 사용 시 ADK가 새 Agent Runtime을 생성합니다. |
| `sandbox_name` | `str \| None` | `None` | 새로 생성하는 대신 연결할 기존 셸 샌드박스 리소스 이름(`projects/{project}/locations/{location}/reasoningEngines/{id}/sandboxEnvironments/{id}`)입니다. |
| `sandbox_template_name` | `str \| None` | `None` | 샌드박스를 생성할 때 사용할 셸 샌드박스 템플릿 리소스 이름(`projects/{project}/locations/{location}/reasoningEngines/{id}/sandboxEnvironmentTemplates/{id}`)입니다. 템플릿의 상위 Agent Runtime이 `agent_engine_name`보다 우선 적용됩니다. |
| `sandbox_ttl_seconds` | `int \| None` | `None` | 생성된 샌드박스의 TTL(초 단위, 일시 중지 시간 포함)입니다. `None`이면 서비스 기본값을 사용합니다. |
| `vertexai_client` | `agentplatform.Client \| None` | `None` | 여러 환경에서 재사용할 사전 구성된 Agent Platform 클라이언트입니다. `None`이면 ADK가 `project_id`와 `location`으로부터 지연 생성합니다. |

커스텀 `vertexai_client`를 전달하면 에이전트 배포 시 등에 `AgentEngineEnvironment`를 피클링(pickle)할 수 없게 됩니다.
직렬화(serialize) 가능한 환경이 필요한 경우 대신 `project_id`와 `location`을 전달하세요.

### `AgentEngineSandboxComputer` 옵션

다음 키워드 전용 매개변수로 `AgentEngineSandboxComputer`를 구성합니다.

| 옵션 | 타입 | 기본값 | 설명 |
| :--- | :--- | :--- | :--- |
| `project_id` | `str \| None` | `None` | Google Cloud 프로젝트 ID입니다. 기본값은 애플리케이션 기본 사용자 인증 정보(ADC) 프로젝트입니다. |
| `location` | `str` | `"us-central1"` | Agent Runtime 및 샌드박스의 Google Cloud 리전입니다. |
| `service_account_email` | `str \| None` | `None` | 샌드박스 액세스 토큰을 생성하는 데 사용되는 서비스 계정 이메일입니다(전체 프로젝트가 아닌 해당 서비스 계정에 범위가 지정된 `roles/iam.serviceAccountTokenCreator` 필요). `None`이면 애플리케이션 기본 사용자 인증 정보(ADC) 서비스 계정으로 대체됩니다. |
| `sandbox_name` | `str \| None` | `None` | BYOS(Bring-Your-Own-Sandbox) 모드용 기존 Computer Use 샌드박스 리소스 이름입니다. 설정하면 직접 연결되며 `sandbox_template_name`과 `sandbox_snapshot_name`은 무시됩니다. |
| `sandbox_template_name` | `str \| None` | `None` | 새 브라우저 샌드박스를 생성하기 위한 샌드박스 템플릿 리소스 이름(`projects/{project}/locations/{location}/reasoningEngines/{id}/sandboxEnvironmentTemplates/{id}`)입니다. 상위 Agent Runtime을 자동으로 추출하며 `sandbox_snapshot_name`보다 우선 적용됩니다. |
| `sandbox_snapshot_name` | `str \| None` | `None` | 저장된 브라우저 샌드박스 상태를 복원하기 위한 샌드박스 스냅샷 리소스 이름(`projects/{project}/locations/{location}/reasoningEngines/{id}/sandboxEnvironmentSnapshots/{id}`)입니다. 상위 Agent Runtime을 자동으로 추출합니다. |
| `sandbox_ttl_seconds` | `int` | `3600` | 인스턴스에 저장되는 구성된 TTL 값(초 단위)입니다. ADK Python `v2.16.0` 기준으로 `AgentEngineSandboxComputer`는 샌드박스 생성 시 이 매개변수를 전달하지 않으므로 서비스 기본 TTL이 적용됩니다. |
| `search_engine_url` | `str` | `"https://www.google.com"` | 에이전트가 `search` 도구를 호출할 때 열리는 URL입니다. |
| `vertexai_client` | `agentplatform.Client \| None` | `None` | 사전 구성된 Agent Platform 클라이언트입니다. `None`이면 ADK가 `project_id`와 `location`으로부터 지연 생성합니다. |

## 제한 사항 {#limitations}

- **환경 인스턴스당 공유 셸 샌드박스**: 각 `AgentEngineEnvironment` 인스턴스는
  단일 샌드박스를 소유하므로, 해당 인스턴스를 사용하는 모든 세션이 동일한 파일 시스템을 공유합니다.
  파일을 격리해야 하는 경우 사용자 또는 세션별로 별도의 환경 인스턴스를 생성하세요.
- **파일 크기 및 출력 제한**: `write_file()` 메서드는 64 MiB보다 큰 파일에 대해
  `ValueError`를 발생시킵니다. 샌드박스 서비스는 약 2 MB를 초과하는 명령 응답을 거부하므로,
  대용량 명령 출력은 파일로 리디렉션하세요.
- **콜드 스타트 지연 시간**: 새로 생성되거나 재개된 셸 샌드박스로 전송되는 첫 번째 명령에는
  라우팅이 초기화되는 동안 추가 지연이 발생하며, 이후 명령에서는 이러한 초기화 오버헤드가 발생하지 않습니다.
- **일시 중지 중에도 TTL 적용**: 일시 중지된 셸 샌드박스에도 TTL이 계속 적용됩니다.
  환경이 소유한 샌드박스가 일시 중지 상태에서 만료되면, 다음 `initialize()` 호출 시
  경고를 로깅하고 비어 있는 새 샌드박스를 생성합니다.
- **기본 셸 샌드박스의 아웃바운드 인터넷 차단**: 기본 셸 샌드박스에는 인터넷 액세스가 없으므로,
  런타임에 스크립트가 외부 데이터를 다운로드하거나 공개 레지스트리에서 패키지를 설치할 수 없습니다.
- **Computer Use 샌드박스 제약 사항**: `AgentEngineSandboxComputer`의 화면 크기는
  `1280x720`으로 고정되어 있으며, 인메모리(in-memory) 세션-샌드박스 매핑은
  서버 프로세스당 최대 1,024개의 세션을 기억합니다. 다중 인스턴스 배포 환경에서는
  다른 서버 인스턴스가 동일한 세션에 대해 별도의 샌드박스를 생성합니다.
  각 도구 호출 전에 `prepare()`가 세션을 바인딩할 수 있도록 항상 `ComputerUseToolset`을 통해
  `AgentEngineSandboxComputer`를 구동하세요.
  `sandbox_name`을 설정(BYOS 모드)하면 해당 인스턴스를 사용하는 모든 세션이 동일한 브라우저 상태
  (예: 쿠키 및 로그인된 세션)를 공유하므로, 신뢰할 수 없거나 서로 다른 사용자 간에
  고정된 `sandbox_name`을 공유하지 마세요.

## 추가 리소스

- [ADK용 Environment Toolsets](/ko/integrations/environment-toolset/)
- [ADK용 Gemini API Computer Use 도구](/ko/integrations/computer-use/)
- [ADK용 Agent Runtime Code Execution 도구](/ko/integrations/code-exec-agent-runtime/)
- [Agent Runtime 개요](https://cloud.google.com/vertex-ai/generative-ai/docs/agent-engine/overview)
- [Agent Runtime Code Execution 개요](https://cloud.google.com/vertex-ai/generative-ai/docs/agent-engine/code-execution/overview)
- [ADK Python `google.adk.integrations.vmaas` API 레퍼런스](/ko/api-reference/python/google-adk.html#module-google.adk.integrations.vmaas)
- [AgentEngineEnvironment 샘플 에이전트(Python)](https://github.com/google/adk-python/tree/main/contributing/samples/environment_and_skills/agent_engine_environment)
- [AgentEngineSandboxComputer 샘플 에이전트(Python)](https://github.com/google/adk-python/tree/main/contributing/samples/integrations/sandbox_computer_use)
