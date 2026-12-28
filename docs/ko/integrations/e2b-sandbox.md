---
catalog_title: E2B Sandbox
catalog_description: 원격 환경에서 명령 실행, 파일 관리, 패키지 설치를 수행합니다
catalog_icon: /integrations/assets/toolbox.svg
catalog_tags: ["code"]
---

# ADK용 E2B 샌드박스

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v2.16.0</span>
</div>

`E2BEnvironment` 클래스는 유휴 시간 만료 또는 `close()` 호출 전까지 여러 턴에 걸쳐 상태가 유지되는 [E2B](https://e2b.dev/) 샌드박스 기반의 원격 작업 공간을 제공합니다. 이 클래스는 Agent Development Kit(ADK)의 `BaseEnvironment` 인터페이스를 구현하므로, 에이전트가 로컬 호스트 파일 시스템과 분리된 원격 Linux 샌드박스 안에서 셸 명령을 실행하고, 파일을 읽고 쓰며, 필요한 소프트웨어를 실행 중에 설치할 수 있습니다. 샌드박스 격리는 ADK가 아닌 E2B에서 제공합니다.

일반적인 파일 및 셸 워크플로에서는 `E2BEnvironment`를 [EnvironmentToolset](/ko/integrations/environment-toolset/)에 전달하고, 스킬 스크립트를 원격으로 실행할 때는 [SkillToolset](/ko/skills/)에 전달해 사용합니다.

## 사용 사례

- **원격 코드 실행**: 신뢰할 수 없거나 모델이 생성한 스크립트와 셸 명령을 로컬 머신 대신 원격 E2B 샌드박스에서 실행합니다. 샌드박스 격리는 ADK가 아닌 E2B에서 제공합니다. `Execute`는 확인 프롬프트 없이 명령을 실행하므로, E2B 문서를 검토해 격리 모델과 네트워크 액세스가 보안 요구사항을 충족하는지 확인하고 필요에 따라 승인 제어 절차를 추가하세요.
- **필요한 패키지를 동적으로 설치하는 데이터 분석**: 실행 중에 데이터셋을 다운로드하고 `pip install`이나 `apt install` 등으로 Python 또는 시스템 패키지를 설치한 뒤, 활성 상태 동안 여러 턴에 걸쳐 유지되는 작업 공간에서 분석 스크립트를 실행합니다.
- **원격 스킬 스크립트 실행**: `E2BEnvironment`와 `SkillToolset`을 함께 사용해 스킬 리소스를 원격 샌드박스에 배치하고 포함된 스크립트를 실행합니다.

## 사전 요구사항

- Python 3.11 이상.
- [E2B](https://e2b.dev/) 계정 및 [E2B Console](https://console.e2b.dev/?tab=keys)에서 발급한 API 키.
- `GOOGLE_API_KEY`에 설정된 Gemini API 키와 같은 모델 사용자 인증 정보가 구성된 ADK 프로젝트.

!!! note "서드파티 서비스"
    `E2BEnvironment` 클래스는 명령, 파일 내용, 배치된 스킬 리소스, 구성된 `env_vars`를 E2B의 외부 서비스로 전송하며, E2B는 자사 약관 및 개인정보처리방침에 따라 이를 처리합니다.

## 설치

`e2b` 엑스트라(extra)와 함께 ADK를 설치합니다.

```bash
pip install "google-adk[e2b]"
```

소스 코드에 `api_key`를 하드코딩하지 말고 E2B API 키를 `E2B_API_KEY` 환경 변수로 내보내어 `E2BEnvironment`가 자동으로 인증하도록 설정하세요.

```bash
export E2B_API_KEY="e2b_your_api_key"
```

## 에이전트와 함께 사용하기

에이전트 워크플로에서는 `E2BEnvironment`를 도구 세트(toolset)에 연결해 사용하고, 비동기 코드에서 직접 관리할 수도 있습니다.

### EnvironmentToolset과 함께 사용하기

`EnvironmentToolset`에 `E2BEnvironment` 인스턴스를 전달하면 에이전트가 원격 샌드박스 내부에서 명령을 실행하고 파일을 관리할 수 있습니다.

```python
from google.adk.agents import Agent
from google.adk.integrations.e2b import E2BEnvironment
from google.adk.tools.environment import EnvironmentToolset

# 유휴 시간 제한을 10분으로 설정해 환경 구성
environment = E2BEnvironment(timeout=600)

root_agent = Agent(
    model="gemini-flash-latest",
    name="e2b_sandbox_agent",
    instruction=(
        "You have access to a remote Linux sandbox. Use it to download "
        "datasets, install needed Python packages, and run analysis scripts."
    ),
    tools=[EnvironmentToolset(environment=environment)],
)
```

### SkillToolset과 함께 사용하기

번들된 [스킬](/ko/skills/) 스크립트를 E2B 샌드박스 내부에서 실행하려면 `SkillToolset`에 `E2BEnvironment`를 전달하세요.

```python
import pathlib

from google.adk.agents import Agent
from google.adk.integrations.e2b import E2BEnvironment
from google.adk.skills import load_skills_from_dir
from google.adk.tools.skill_toolset import SkillToolset

skills = load_skills_from_dir(pathlib.Path(__file__).parent / "skills")

skill_toolset = SkillToolset(
    skills=skills,
    environment=E2BEnvironment(),
)

root_agent = Agent(
    model="gemini-flash-latest",
    name="e2b_skill_agent",
    instruction=(
        "Use your available skills to complete tasks and execute skill "
        "scripts in the remote sandbox."
    ),
    tools=[skill_toolset],
)
```

### 환경 직접 사용하기

비동기 Python 코드에서 `BaseEnvironment` 메서드(`initialize()`, `execute()`, `read_file()`, `read_file_stream()`, `write_file()`, `close()`)와 `working_dir` 속성을 사용해 사용자 지정 설정, 패키지 설치 또는 파일 I/O를 수행할 수 있습니다. 작업을 실행하기 전에 항상 `initialize()`를 호출하고, 작업이 끝나면 `close()`를 호출해 샌드박스를 종료하세요.

```python
import asyncio

from google.adk.integrations.e2b import E2BEnvironment


async def run_in_sandbox() -> None:
    env = E2BEnvironment(image="base", timeout=300)
    await env.initialize()
    try:
        await env.execute("pip install pandas")
        result = await env.execute(
            "python -c 'import pandas; print(pandas.__version__)'"
        )
        print(result.stdout)
    finally:
        await env.close()


asyncio.run(run_in_sandbox())
```

## 사용 가능한 도구

`E2BEnvironment`를 `EnvironmentToolset`에 연결하면 ADK는 에이전트에 다음 도구를 제공합니다.

| 도구 | 설명 |
| :--- | :--- |
| `Execute` | E2B 샌드박스 내부에서 셸 명령, 설치 프로그램, 스크립트를 실행합니다. |
| `ReadFile` | 샌드박스 파일 시스템에서 파일 내용을 읽습니다. |
| `EditFile` | 기존 샌드박스 파일에서 지정한 텍스트를 바꿉니다. |
| `WriteFile` | 샌드박스 파일 시스템에 파일을 생성하거나 덮어씁니다. |

## 구성

다음 키워드 전용 매개변수를 사용해 `E2BEnvironment`를 구성합니다.

| 옵션 | 타입 | 기본값 | 설명 |
| :--- | :--- | :--- | :--- |
| `image` | `str` | `"base"` | 샌드박스를 생성할 때 사용하는 E2B 템플릿 이름 또는 ID입니다. |
| `timeout` | `int` | `300` | 샌드박스의 TTL(Time-to-Live, 초 단위)입니다. 작업이 실행될 때마다 초기화됩니다. |
| `api_key` | `str \| None` | `None` | E2B API 키입니다. 생략하면 `E2B_API_KEY` 환경 변수를 사용합니다. |
| `env_vars` | `dict[str, str] \| None` | `None` | 샌드박스 내부에 설정할 환경 변수입니다. |

### 샌드박스 라이프사이클 및 경로 처리

- **자동 연결 유지(keepalive)**: `initialize()`를 호출하면 하나의 샌드박스가 시작되며(`EnvironmentToolset`과 `SkillToolset`은 환경을 사용하는 첫 번째 도구 호출에서 자동으로 호출), `close()`를 호출하면 중지됩니다. `execute()`, `read_file()`, `read_file_stream()`, `write_file()`을 호출할 때마다 샌드박스 TTL이 `timeout` 초로 재설정되므로 작업 도중 활성 작업 공간이 만료되지 않습니다.
- **작업 디렉터리 및 경로 검증**: `working_dir` 속성은 항상 `/home/user`입니다. `read_file()`, `read_file_stream()`, `write_file()` 메서드는 상대 경로와 `/home/user` 하위 경로에 대해 디렉터리 탐색(directory traversal) 공격 여부를 검증하고 위반 시 `ValueError`를 발생시키며, `EnvironmentToolset`은 이를 도구 오류 응답으로 반환합니다. `/tmp/data.csv`처럼 `/home/user` 외부의 명시적 절대 경로는 변경 없이 그대로 전달됩니다. 경로 검증은 샌드박스 내부의 심볼릭 링크를 해석하거나 `Execute`로 실행하는 셸 명령을 제한하지 않습니다.
- **명령 실행 결과 및 시간 제한**: 0이 아닌 종료 코드나 시간 초과가 발생한 명령은 예외를 발생시키는 대신 `ExecutionResult`를 반환합니다. `E2BEnvironment`의 `timeout` 매개변수는 명령별 시간 제한이 아니라 샌드박스 유휴 TTL을 설정합니다. 직접 호출하는 `E2BEnvironment.execute()`는 기본적으로 `timeout=None`을 사용하며, `EnvironmentToolset`의 `Execute` 도구는 명령 시간 제한을 30초로 적용하고 `max_output_chars`를 통해 `stdout`과 `stderr`를 각각 최대 30,000자로 자릅니다. `SkillToolset`은 기본값이 300초인 `script_timeout`을 사용합니다. 반환 필드에 대한 자세한 내용은 [E2BEnvironment.execute() Python API 레퍼런스](/api-reference/python/google-adk.html#google.adk.integrations.e2b.E2BEnvironment.execute)를 참고하세요.

## 제한 사항

- **유휴 시간 만료 후 휘발성 상태**: 샌드박스가 `timeout` 초보다 오래 유휴 상태로 유지되면 E2B가 샌드박스를 회수합니다. 다음 작업 시 `E2BEnvironment`는 경고를 로깅하고 구성된 `image`에서 새 샌드박스를 투명하게 생성하므로, 이전에 설치한 패키지와 파일은 유실됩니다.
- **공유 환경 범위**: `E2BEnvironment` 클래스는 `BaseEnvironment`에서 `EnvironmentScope.SHARED`를 상속합니다. 동일한 `E2BEnvironment` 인스턴스를 공유하는 에이전트 실행들은 파일 시스템, 실행 중인 프로세스, `env_vars`를 포함한 하나의 원격 샌드박스를 공유합니다. 다중 사용자 또는 다중 세션 배포에서는 사용자나 세션별로 별도의 `E2BEnvironment` 인스턴스를 생성하고, 신뢰할 수 없거나 모델이 생성한 코드를 실행할 때는 `env_vars`에 민감한 사용자 인증 정보를 전달하지 마세요.

## 추가 리소스

- [ADK용 Environment Toolset](/ko/integrations/environment-toolset/)
- [ADK 에이전트용 스킬](/ko/skills/)
- [E2BEnvironment Python API 레퍼런스](/api-reference/python/google-adk.html#google.adk.integrations.e2b.E2BEnvironment)
- [E2B 환경 샘플 에이전트](https://github.com/google/adk-python/tree/main/contributing/samples/environment_and_skills/e2b_environment)
- [E2B SkillToolset 샘플 에이전트](https://github.com/google/adk-python/tree/main/contributing/samples/environment_and_skills/e2b_env_skill_toolset)
- [E2B 문서](https://docs.e2b.dev)
- [GitHub의 E2B](https://github.com/e2b-dev/E2B)
- [PyPI의 google-adk](https://pypi.org/project/google-adk/)
