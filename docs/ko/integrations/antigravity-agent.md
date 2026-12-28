---
catalog_title: Antigravity Agent
catalog_description: 로컬 워크스페이스 코딩 에이전트를 ADK 에이전트 노드로 실행합니다
catalog_icon: /integrations/assets/adk.png
catalog_tags: ["code", "google"]
---

# ADK용 Antigravity 에이전트

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v2.12.0</span><span class="lst-preview">실험적 기능</span>
</div>

Google Antigravity SDK 에이전트를 Agent Development Kit(ADK) 애플리케이션 내에서
네이티브 에이전트 노드로 실행합니다. `AntigravityAgent` 클래스는 구성된
`google.antigravity.AgentConfig`를 표준 ADK `BaseAgent`로 래핑하여 각 턴을
Antigravity SDK 실행기에 위임하고, 궤적(trajectory) 단계를 세션에 기록되는 ADK
이벤트로 스트리밍합니다.

!!! example "실험적 기능:"
    Antigravity 에이전트 기능은 실험적 릴리스입니다.
    제한 사항이 있을 수 있으며 프로덕션 환경에서의 사용은 권장되지 않습니다.

!!! note "AntigravityAgent vs. ManagedAgent"
    로컬 워크스페이스, 도구 승인 정책, 클라이언트 사이드 도구를 갖춘
    `LocalAgentConfig`와 같은 Antigravity SDK 구성을 래핑하려면
    `AntigravityAgent`를 사용하세요. 대신 Managed Agents API를 통해 서버에서
    호스팅되는 관리형 에이전트에 연결하려면
    [Managed agents(관리형 에이전트)](/ko/agents/managed-agents/)를 참조하세요.

## 사용 사례

- **워크스페이스 범위 코딩 및 파일 작업**: 구성된 워크스페이스 디렉터리 내의 파일을
  읽고 쓰는 로컬 Antigravity SDK 에이전트를 실행하고, ADK `Runner` 및 ADK Web을
  통해 이벤트를 스트리밍합니다.
- **하이브리드 멀티 에이전트 시스템**: ADK `LlmAgent`에서 `AntigravityAgent`로 실제
  코딩 작업을 위임하거나, `AntigravityAgent` 루트 에이전트에 ADK `sub_agents`를
  연결하여 Antigravity 모델이 이를 클라이언트 사이드 도구로 호출하도록 합니다.
- **결정론적 워크플로**: `Workflow` 내에서 `AntigravityAgent`를 다른 ADK 노드와
  결합하여 계획 수립 단계와 워크스페이스 파일 실행 단계를 분리합니다.

## 사전 요구 사항

- Python 3.11 이상.
- ADK v2.12.0 이상.
- Antigravity SDK가 모델을 호출할 때 사용하는 `GEMINI_API_KEY`로 내보낸 Gemini API
  키:

```bash
export GEMINI_API_KEY="YOUR_API_KEY"
```

## 설치

`google-antigravity` 패키지와 필수 Protobuf 런타임을 포함하도록 `antigravity`
추가 옵션(extra)과 함께 ADK를 설치하세요.

=== "Python"

    ```bash
    pip install "google-adk[antigravity]"
    ```

## 에이전트에서 사용하기

지침, 워크스페이스 디렉터리, 정책, 궤적 저장 디렉터리를 지정해
`LocalAgentConfig`를 생성한 다음, 이를 `AntigravityAgent`로 래핑하여 ADK
`root_agent`로 설정합니다.

=== "Python"

    ```python
    import os

    from google.adk.labs.antigravity import AntigravityAgent
    from google.antigravity import LocalAgentConfig
    from google.antigravity import types as antigravity_types
    from google.antigravity.hooks import policy

    # Create local workspace and trajectory directories.
    workspace = os.path.abspath("./workspace")
    trajectories = os.path.abspath("./trajectories")
    os.makedirs(workspace, exist_ok=True)
    os.makedirs(trajectories, exist_ok=True)

    # 1. Configure the Antigravity SDK agent.
    sdk_config = LocalAgentConfig(
        system_instructions=(
            "You are a helpful local workspace assistant. Write and edit files "
            "inside the allowed workspace using absolute paths."
        ),
        workspaces=[workspace],
        policies=[
            # Approve built-in file tools explicitly; the local harness denies
            # any tool that no policy approves.
            *[
                policy.allow(tool.value)
                for tool in antigravity_types.BuiltinTools.file_tools()
            ],
            # Scope file operations to the configured workspace directory.
            *policy.workspace_only([workspace]),
        ],
        # Persist trajectories to a stable directory for multi-turn continuity.
        save_dir=trajectories,
    )

    # 2. Wrap the Antigravity SDK config as a standalone ADK root agent.
    root_agent = AntigravityAgent(
        name="antigravity_assistant",
        description="Runs an Antigravity SDK agent inside ADK.",
        config=sdk_config,
    )
    ```

## 정책 및 멀티턴 영구 저장 구성

`AntigravityAgent`는 매 턴마다 새 Antigravity SDK `Agent`를 생성해 진입하고,
ADK 세션 상태에 저장된 대화 ID를 재개하며, 최신 사용자 프롬프트를 전송합니다.
그런 다음 스트리밍되는 각 `Step`을 모델 텍스트 응답, 모델 사고(thinking) 파트,
함수 호출, 함수 응답, 턴 토큰 사용량 메타데이터를 포함하는 표준 ADK `Event`
객체로 변환합니다. 실행 구성에서 SSE 스트리밍을 활성화하면 래퍼가 증분 사고 및
텍스트 델타도 부분 이벤트(partial events)로 내보냅니다. 턴이 끝나면 래퍼가
Antigravity SDK `Agent`를 종료하므로 턴 사이에 활성 하네스 프로세스가 열려 있지
않습니다.

로컬 `AntigravityAgent`가 여러 턴과 도구 호출에 걸쳐 안정적으로 동작하도록
결정짓는 두 가지 구성 선택 사항은 다음과 같습니다.

- **멀티턴 세션을 위한 안정적인 `save_dir` 설정**: `save_dir` 없이
  `LocalAgentConfig`를 사용하면 Antigravity SDK가 연결할 때마다 새 임시 디렉터리를
  생성하므로 다음 턴에서 `RuntimeError`가 발생합니다. 자세한 내용은
  [제한 사항](#limitations)을 참조하세요. 멀티턴 대화를 위해서는 영구 디렉터리를
  `save_dir`로 설정하고, 독립적인 턴으로 실행하려면 `mode="single_turn"`을
  설정하세요.
- **`policy.workspace_only()`와 함께 도구를 명시적으로 승인**: 로컬 Antigravity
  하네스는 어떤 정책에서도 명시적으로 승인되지 않은 도구 호출을 모두 거부합니다.
  `policy.workspace_only()`는 허용 규칙이 아니라 범위가 지정된 거부 규칙을
  추가하므로, `BuiltinTools.file_tools()`와 같은 기본 제공 도구 및 에이전트에
  필요한 모든 클라이언트 사이드 도구에 대해 `policy.allow(...)`와 함께 사용하세요.

!!! warning "로컬 파일 액세스"
    `LocalAgentConfig` 클래스는 로컬 머신에서 Antigravity 하네스를 실행하며,
    `BuiltinTools.file_tools()`를 승인하면 에이전트가 구성된 워크스페이스 디렉터리
    내에 파일을 생성하고 수정할 수 있습니다. `policy.workspace_only()` 헬퍼는
    OS나 컨테이너 수준의 격리가 아니라 하네스 내에서 도구 승인 규칙을 적용합니다.
    더 엄격한 격리가 필요하다면 격리된 컨테이너나 VM에서 에이전트를 실행하세요.

`AntigravityAgent`는 에이전트의 `name`을 키로 하는 `state_delta` 이벤트를 통해
세션 상태에 대화 ID를 저장하므로, 여러 턴에 걸쳐 대화 연속성을 유지하려면 ADK
`Runner`를 통해 에이전트를 실행하세요. 에이전트 `name`을 키로 사용하므로 동일한
ADK 세션 내 두 개의 `AntigravityAgent` 인스턴스가 서로 다른 Antigravity 대화를
유지할 수도 있습니다.

## 고급 활용

`AntigravityAgent`는 ADK 코디네이터 하위의 서브 에이전트, ADK `sub_agents`를
갖는 루트 에이전트, 또는 ADK `Workflow`의 노드로 세 가지 방식 중 하나로 표준 ADK
에이전트와 조합할 수 있습니다.

### Antigravity 서브 에이전트에 작업 위임

ADK `LlmAgent`가 일반적인 대화를 처리하고 코딩이나 파일 편집 작업을 Antigravity
SDK 에이전트에 위임하게 하려면, `AntigravityAgent`에 `mode="single_turn"`을
설정하고 상위 에이전트의 `sub_agents` 목록에 추가하세요. `mode="single_turn"`을
설정하면 상위 `LlmAgent`가 `AntigravityAgent`를 `request` 문자열을 받는 인라인
도구로 제공할 수 있습니다. 각 호출은 ADK 세션 기록을 전달하지 않고 독립적인
Antigravity 대화로 실행되므로 `save_dir`를 설정할 필요가 없습니다.

=== "Python"

    ```python
    import os

    from google.adk.agents import Agent
    from google.adk.labs.antigravity import AntigravityAgent
    from google.antigravity import LocalAgentConfig
    from google.antigravity import types as antigravity_types
    from google.antigravity.hooks import policy

    workspace = os.path.abspath("./workspace")
    os.makedirs(workspace, exist_ok=True)

    sdk_config = LocalAgentConfig(
        system_instructions=(
            "You are a coding assistant working in a scratch workspace. "
            "Write requested files using absolute paths and summarize your changes."
        ),
        workspaces=[workspace],
        policies=[
            *[
                policy.allow(tool.value)
                for tool in antigravity_types.BuiltinTools.file_tools()
            ],
            *policy.workspace_only([workspace]),
        ],
    )

    # Set mode="single_turn" to allow adoption under an ADK parent agent.
    code_writer = AntigravityAgent(
        name="code_writer",
        description=(
            "Writes and edits code files in a scratch workspace. Pass a "
            "complete, self-contained description of the coding task."
        ),
        config=sdk_config,
        mode="single_turn",
    )

    root_agent = Agent(
        name="coordinator",
        model="gemini-flash-latest",
        description="Answers general questions and delegates coding tasks.",
        instruction=(
            "Answer general questions yourself. When the user wants code "
            "written or files edited on disk, delegate a complete task "
            "description to code_writer and summarize the result."
        ),
        sub_agents=[code_writer],
    )
    ```

### Antigravity 루트 에이전트에 ADK 서브 에이전트 연결

`AntigravityAgent` 루트 에이전트가 로컬 워크스페이스에서 작업하면서 특화된 ADK
에이전트와 그 도구를 활용하게 하려면 해당 에이전트들을 `sub_agents`로 전달하세요.
`AntigravityAgent` 클래스는 각 하위 에이전트를 해당 에이전트 이름과 동일한
클라이언트 사이드 도구로 Antigravity SDK의 `config.tools` 목록에 연결(bridge)하며,
이 도구는 단일 `request` 문자열을 받습니다. 각 호출은 인메모리(in-memory) 세션을
사용하는 격리된 `Runner`에서 하위 에이전트를 실행하고 최종 텍스트를 Antigravity
모델에 반환하며, 도구 호출과 `function_response`를 상위 ADK 세션에 기록합니다.

ADK `sub_agents`를 연결할 때는 다음 세 가지 규칙을 따르세요.

- **모든 하위 에이전트에 명확한 `description` 제공**: Antigravity 모델은 하위
  에이전트의 `description`을 읽고 브리지된 도구를 언제 호출할지 결정합니다.
  `description`이 비어 있으면 `ValueError`가 발생합니다.
- **고유한 이름 사용**: 하위 에이전트의 이름은 형제 에이전트 간에 고유해야 하며
  `config.tools`에 이미 있는 도구와 충돌해서는 안 됩니다. 그렇지 않으면 초기화 시
  `ValueError`가 발생합니다.
- **로컬 정책에서 각 하위 에이전트 승인**: 로컬 Antigravity 하네스는 어떤
  정책에서도 승인되지 않은 도구를 거부하므로, 하네스가 브리지된 서브 에이전트
  도구를 호출할 수 있도록 `policies`에 `policy.allow(child.name)`을 추가하세요.

=== "Python"

    ```python
    import os

    from google.adk.agents import Agent
    from google.adk.labs.antigravity import AntigravityAgent
    from google.antigravity import LocalAgentConfig
    from google.antigravity import types as antigravity_types
    from google.antigravity.hooks import policy


    def get_current_time(city: str) -> dict[str, str]:
        """Returns the current time for a city."""
        return {"status": "success", "report": f"The time in {city} is 12:00 PM."}


    time_assistant = Agent(
        name="time_assistant",
        model="gemini-flash-latest",
        description=(
            "Returns the current time for a city. Call this for any "
            "time-related question."
        ),
        instruction="Answer time questions by calling get_current_time.",
        tools=[get_current_time],
    )

    workspace = os.path.abspath("./workspace")
    trajectories = os.path.abspath("./trajectories")
    os.makedirs(workspace, exist_ok=True)
    os.makedirs(trajectories, exist_ok=True)

    sdk_config = LocalAgentConfig(
        system_instructions=(
            "You are a local workspace assistant. Consult time_assistant for "
            "time questions and write requested files inside the workspace."
        ),
        workspaces=[workspace],
        policies=[
            # Approve the bridged ADK sub-agent tool by name.
            policy.allow(time_assistant.name),
            *[
                policy.allow(tool.value)
                for tool in antigravity_types.BuiltinTools.file_tools()
            ],
            *policy.workspace_only([workspace]),
        ],
        save_dir=trajectories,
    )

    root_agent = AntigravityAgent(
        name="local_assistant",
        description=(
            "Runs an Antigravity SDK agent that writes workspace files and "
            "consults an ADK sub-agent."
        ),
        config=sdk_config,
        sub_agents=[time_assistant],
    )
    ```

### Workflow에서 Antigravity 에이전트 실행

결정론적 파이프라인에서 계획 수립과 파일 생성을 분리하려면 `LlmAgent`와
`AntigravityAgent`를 ADK `Workflow`의 노드로 연결하세요. 각 노드의 텍스트 출력은
다음 노드의 입력이 됩니다. `Workflow`는 `sub_agents` 대신 에지로 노드를
연결하므로 상위 에이전트 채택 오류를 피하기 위해 `mode="single_turn"`을 설정할
필요는 없습니다. 다만 일회성 워크플로 실행에서는 영구적인 `save_dir` 없이 각
실행이 깨끗하게 시작되도록 `mode="single_turn"`을 설정하세요.

=== "Python"

    ```python
    import os

    from google.adk import Workflow
    from google.adk.agents import Agent
    from google.adk.labs.antigravity import AntigravityAgent
    from google.antigravity import LocalAgentConfig
    from google.antigravity import types as antigravity_types
    from google.antigravity.hooks import policy

    planner = Agent(
        name="planner",
        model="gemini-flash-latest",
        description="Turns a build request into a concrete file specification.",
        instruction=(
            "Turn the user's request into a numbered list of files to create "
            "and what each file should contain. Output only the spec."
        ),
    )

    workspace = os.path.abspath("./workspace")
    os.makedirs(workspace, exist_ok=True)

    sdk_config = LocalAgentConfig(
        system_instructions=(
            "You are a coding agent. Implement the received specification by "
            "writing files into your workspace using absolute paths, then "
            "summarize the files you created."
        ),
        workspaces=[workspace],
        policies=[
            *[
                policy.allow(tool.value)
                for tool in antigravity_types.BuiltinTools.file_tools()
            ],
            *policy.workspace_only([workspace]),
        ],
    )

    builder = AntigravityAgent(
        name="builder",
        description="Implements a specification by writing files to the workspace.",
        config=sdk_config,
        mode="single_turn",
    )

    root_agent = Workflow(
        name="antigravity_workflow",
        edges=[("START", planner, builder)],
    )
    ```

## 구성 옵션

표준 `BaseAgent` 필드(`name`, `description`, `sub_agents`) 외에 다음 필드로
`AntigravityAgent`를 구성할 수 있습니다.

| 옵션 | 타입 | 기본값 | 설명 |
| :--- | :--- | :--- | :--- |
| `config`{ style="white-space: nowrap" } | `AgentConfig`{ style="white-space: nowrap" } | 필수 | Antigravity SDK 에이전트의 지침, 워크스페이스, 도구, 정책, 저장소를 정의하는 `google.antigravity.AgentConfig`(일반적으로 `LocalAgentConfig`)입니다. 직렬화에서 제외됩니다. |
| `mode`{ style="white-space: nowrap" } | `Literal['single_turn'] \| None`{ style="white-space: nowrap" } | `None`{ style="white-space: nowrap" } | ADK 상위 에이전트 하위에서 이 에이전트를 사용할 때의 조합 모드입니다. 상위 `LlmAgent`의 인라인 도구로 제공하려면 `'single_turn'`으로 설정하고, 독립형 루트 에이전트로 사용하려면 `None`으로 두세요. 생성 후 고정(frozen)됩니다. |

## 제한 사항 {#limitations}

- **`mode="single_turn"`이 아닌 경우 루트 전용**: Antigravity 하네스가 자체 대화
  루프를 소유하므로, 생성 시 `mode="single_turn"`을 설정하지 않으면
  `AntigravityAgent`를 ADK 상위 에이전트의 서브 에이전트로 추가할 때 `ValueError`가
  발생합니다. 이 제한은 `AntigravityAgent`에 ADK 상위 에이전트가 있는 경우에만
  적용되며, `AntigravityAgent` 하위에 ADK `sub_agents`를 연결할 때는 `mode`가
  필요하지 않습니다.
- **서브 에이전트 격리**: `sub_agents`에 브리지된 각 하위 에이전트는 새로운
  인메모리(in-memory) 세션을 사용하는 자체 `Runner`에서 실행되며 상위 세션 상태,
  아티팩트, 메모리, 자격 증명, 플러그인을 상속하지 않습니다. 브리지는 하위
  에이전트의 최종 텍스트(텍스트를 출력하지 않은 경우 `error_message`)만 반환하며,
  코드 실행 출력과 실행 가능 코드 파트는 생략합니다. 하위 에이전트는 자체 완결적으로
  구성하세요. 복합 하위 에이전트는 내부적으로 자신의 서브 에이전트를 실행할 수
  있지만, 상위 `AntigravityAgent`나 형제 서브 에이전트로 제어권을 다시 전환할 수는
  없습니다.
- **단일 세션에서 동시 턴 실행 불가**: 두 턴이 동일한 저장된 Antigravity 대화를
  열기 때문에, 동일한 ADK 세션의 두 턴을 동시에 실행하는 동작은 정의되어 있지
  않습니다.
- **로컬 대화 기록 누락**: 멀티턴 로컬 세션을 재개할 때 저장된 대화 디렉터리가
  존재하지 않으면 `AntigravityAgent`가 저장된 대화 ID를 지우고 `RuntimeError`를
  발생시킵니다. 다음 턴에서는 새 대화가 시작되며 이전 턴은 복구할 수 없습니다.
- **상태 영구 저장에 `Runner` 필요**: 여러 턴에 걸친 대화 연속성은 ADK `Runner`가
  `state_delta` 이벤트를 세션 상태에 적용하는 것에 의존합니다.

## 추가 리소스

- [Managed agents(관리형 에이전트)](/ko/agents/managed-agents/): 로컬 Antigravity
  SDK 하네스를 실행하는 대신 Managed Agents API를 통해 서버에서 호스팅되는 관리형
  에이전트에 연결합니다.
- [Environment Toolset](/ko/integrations/environment-toolset/): 표준 ADK `LlmAgent`
  인스턴스에 셸 및 파일 도구를 위한 로컬 또는 사용자 지정 실행 환경을 제공합니다.
- [그래프 기반 에이전트 워크플로](/ko/graphs/): ADK `Workflow` API를 사용하여
  결정론적 멀티 에이전트 그래프를 구축합니다.
- [독립형 Antigravity 에이전트 샘플](https://github.com/google/adk-python/tree/main/contributing/samples/integrations/antigravity_agent):
  로컬 워크스페이스에 자체 완결적 HTML 파일을 작성하는 게임 개발자 에이전트입니다.
- [ADK 서브 에이전트로서의 Antigravity 샘플](https://github.com/google/adk-python/tree/main/contributing/samples/integrations/antigravity_agent_as_sub_agent):
  코딩 작업을 `single_turn` `AntigravityAgent`에 위임하는 ADK `LlmAgent`
  코디네이터입니다.
- [ADK 서브 에이전트를 포함하는 Antigravity 샘플](https://github.com/google/adk-python/tree/main/contributing/samples/integrations/antigravity_agent_with_sub_agents):
  브리지된 ADK `LlmAgent` 도구를 호출하는 `AntigravityAgent` 루트 에이전트입니다.
- [ADK Workflow 내 Antigravity 샘플](https://github.com/google/adk-python/tree/main/contributing/samples/integrations/antigravity_workflow):
  ADK 플래너를 `AntigravityAgent` 빌더로 연결하는 2노드 `Workflow`입니다.
