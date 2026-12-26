---
catalog_title: OpenSandbox
catalog_description: 영구 원격 샌드박스 작업 공간에서 명령을 실행하고 파일을 편집합니다
catalog_icon: /integrations/assets/adk.png
catalog_tags: ["code"]
---

# ADK용 OpenSandbox 환경

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v2.13.0</span><span class="lst-preview">실험적 기능</span>
</div>

***OpenSandboxEnvironment*** 클래스는 Agent Development Kit(ADK) 에이전트를
[OpenSandbox](https://open-sandbox.ai) 샌드박스에 연결해, 에이전트가 로컬
환경에서 직접 작업하는 대신 별도의 샌드박스 작업 공간에서 셸 명령을 실행하고
파일을 읽고 쓸 수 있도록 합니다. 작업 공간은 여러 에이전트 요청에 걸쳐
유지되므로, 환경이 샌드박스를 닫을 때까지 에이전트가 작성한 파일과 설치한
패키지를 계속 사용할 수 있습니다.
OpenSandbox는 Docker 기반 로컬 환경이나 Kubernetes 클러스터 같은 원격 배포
환경에 직접 호스팅하는 샌드박스 런타임입니다. 격리 수준은 OpenSandbox
서버를 배포하고 구성하는 방식에 따라 달라집니다.

파일 작업과 명령 실행 도구를 에이전트에 제공하는
[Environment Toolset](/ko/integrations/environment-toolset/)과 함께
***OpenSandboxEnvironment***를 사용합니다.

!!! example "실험적 기능"
    OpenSandbox 환경 기능은 실험적 릴리스입니다.
    제한 사항이 있을 수 있으며 프로덕션 환경에서의 사용을 권장하지 않습니다.
    피드백을 공유하려면
    [이슈를 등록하세요](https://github.com/google/adk-python/issues/new?template=feature_request.md).

## 사용 사례

-   **샌드박스에서 생성된 코드 실행:** AI가 생성한 코드를 로컬 환경에서 직접
    실행하지 않고, 스크립트를 작성·실행한 뒤 실제 출력 결과를 보고합니다.
-   **데이터 파일 작업:** 데이터 파일을 생성하고 샌드박스 내부의 스크립트로
    처리합니다.
-   **런타임 제어:** 작업 공간의 컨테이너 이미지, 환경 변수, 네트워크 정책을
    직접 지정합니다.

## 사전 요구 사항

-   OpenSandbox 서버. Docker에서 로컬로 서버를 실행하려면
    [OpenSandbox 시작 가이드](https://github.com/opensandbox-group/OpenSandbox#getting-started)를
    참고하세요. 로컬 서버는 기본적으로 `localhost:8080`에서 수신 대기합니다.
-   원격 OpenSandbox 배포를 사용하는 경우 서버 도메인과 API 키가 필요합니다.

## 설치

`opensandbox` 추가 종속성과 함께 ADK를 설치합니다.

```bash
pip install "google-adk[opensandbox]"
```

원격 OpenSandbox 배포를 사용하는 경우 도메인과 API 키를 환경 변수로
설정합니다. `localhost:8080`에서 실행되는 로컬 서버에는 이 설정이 필요하지
않습니다.

```bash
export OPEN_SANDBOX_DOMAIN="https://sandbox.example.com"
export OPEN_SANDBOX_API_KEY="your-api-key"
```

또한 에이전트는 각 샌드박스의 실행 엔드포인트에 접근할 수 있어야 합니다.
다른 머신에서 실행되는 Docker 기반 서버처럼 서버가 에이전트 호스트에서
접근할 수 없는 엔드포인트를 반환한다면, 서버의 인그레스(ingress)를 구성하거나
서버를 통해 라우팅하는 연결 구성을 전달하세요.

```python
from google.adk.integrations.opensandbox import OpenSandboxEnvironment
from opensandbox.config import ConnectionConfig

environment = OpenSandboxEnvironment(
    connection_config=ConnectionConfig(
        domain="sandbox.example.com",
        api_key="your-api-key",
        protocol="https",
        use_server_proxy=True,
    ),
)
```

`protocol="https"`를 명시적으로 설정하세요. 도메인에 포함된 스킴(scheme)은
라이프사이클 API에만 적용되며 샌드박스 엔드포인트에는 적용되지 않습니다.

## 에이전트와 함께 사용하기

에이전트의 도구 목록에 ***OpenSandboxEnvironment*** 인스턴스를 담은
***EnvironmentToolset***을 추가합니다. 기본적으로 이 환경은 에이전트가
도구 세트를 처음 사용할 때 `python:3.11` 이미지로 샌드박스를 생성하고, 도구
세트가 닫힐 때 샌드박스를 삭제합니다.

```python
from google.adk.agents import Agent
from google.adk.integrations.opensandbox import OpenSandboxEnvironment
from google.adk.tools.environment import EnvironmentToolset

root_agent = Agent(
    model="gemini-flash-latest",
    name="opensandbox_coding_agent",
    instruction="""
    You are a coding assistant. Work only through the environment tools,
    which run inside an OpenSandbox workspace. Write the smallest
    script needed to solve the request, run it, and use its actual output
    in your answer. If a command fails, read stderr, fix the problem, and
    retry.
    """,
    tools=[
        EnvironmentToolset(
            environment=OpenSandboxEnvironment(
                image="python:3.11",
                timeout=300,
            ),
        ),
    ],
)
```

전체 구현 예제는
[OpenSandbox 환경 샘플](https://github.com/google/adk-python/tree/main/contributing/samples/environment_and_skills/opensandbox_environment)을
참고하세요.

### 에이전트로 테스트하기

에이전트와의 대화형 세션에서 다음 프롬프트를 입력해 보세요.

```none
Write a Python script that prints the first 20 Fibonacci numbers,
run it, and report the output.
```

에이전트는 샌드박스 작업 공간에 스크립트를 작성하고 ***Execute*** 도구로
실행한 뒤 샌드박스에서 반환된 출력 결과를 보고합니다.

## 사용 가능한 도구

***EnvironmentToolset***은 샌드박스 작업 공간에서 동작하는 다음 도구를
에이전트에 제공합니다.

도구 | 설명
---- | -----------
`Execute` | 샌드박스에서 셸 명령을 실행합니다
`ReadFile` | 샌드박스에서 파일을 읽습니다
`WriteFile` | 샌드박스에 파일을 생성하거나 덮어씁니다
`EditFile` | 샌드박스의 기존 파일을 편집합니다

## 샌드박스 라이프사이클 관리

샌드박스 수명과 소유권을 구성하는 방식에 따라, 명령 간 및 에이전트 중지
이후에도 에이전트의 작업 공간 상태가 유지되는지 여부가 결정됩니다.

### 샌드박스 수명

`timeout` 매개변수는 환경이 생성한 샌드박스의 수명을 초 단위로 설정합니다.
기본값은 300초이고 최솟값은 60초입니다. 환경은 에이전트가 각 명령을 실행하기
전에 샌드박스 수명을 갱신하므로, 활발하게 사용 중인 샌드박스는 만료되지
않습니다. 파일 읽기 및 쓰기 작업은 수명을 갱신하거나 만료된 샌드박스를 다시
생성하지 않으며, 다음 명령이 실행될 때까지 파일 호출이 실패합니다.

명령이 실행되지 않은 기간이 지나 샌드박스가 만료되면 다음 명령 실행 시 새
샌드박스가 생성됩니다. 새 샌드박스에는 만료된 샌드박스의 파일이나 설치된
패키지가 포함되어 있지 않습니다. 에이전트가 작업 공간 상태를 유지해야 한다면,
사용자가 요청 사이에 결과를 확인하는 시간처럼 예상되는 유휴 시간보다
`timeout`을 길게 설정하세요.

### 기존 샌드박스에 연결하기

ADK 외부에서 생성하고 관리하는 샌드박스를 재사용하려면 `sandbox_id` 매개변수로
해당 ID를 전달합니다. 환경은 새 샌드박스를 생성하는 대신 해당 샌드박스에
연결합니다. 도구 세트가 닫히면 환경은 연결만 해제하고 샌드박스는 계속 실행
상태로 둡니다.

```python
environment = OpenSandboxEnvironment(sandbox_id="existing-sandbox-id")
```

기존 샌드박스에 연결하는 경우 환경은 샌드박스 수명을 갱신하거나 만료 후 다시
생성하지 않습니다. `image`, `snapshot_id`, `network_policy`, `secure_access`
설정은 환경이 새 샌드박스를 생성할 때만 적용되므로 `sandbox_id`와 함께 사용할
수 없습니다.

### 파일 경로

샌드박스 내 에이전트의 작업 디렉터리는 `/workspace`입니다. 상대 파일 경로는
`/workspace`를 기준으로 해석되며 명령도 해당 디렉터리에서 실행됩니다.
에이전트가 파일을 쓸 때 없는 상위 디렉터리는 환경이 자동으로 생성합니다.

## 구성

***OpenSandboxEnvironment*** 클래스는 다음 매개변수를 지원합니다.

| 옵션 | 타입 | 기본값 | 설명 |
| :--- | :--- | :--- | :--- |
| `image` | `str` 또는 `SandboxImageSpec` | `"python:3.11"` | `snapshot_id`가 `None`일 때 새 샌드박스에 사용할 컨테이너 이미지입니다. `snapshot_id`와 함께 사용할 수 없습니다. |
| `snapshot_id` | `str` | `None` | 이미지 대신 새 샌드박스를 생성할 때 사용할 스냅샷입니다. |
| `sandbox_id` | `str` | `None` | 새 샌드박스를 생성하는 대신 연결할 기존 샌드박스의 ID입니다. |
| `timeout` | `int` | `300` | 환경이 생성하는 샌드박스의 수명(초)입니다. 60 이상이어야 합니다. |
| `ready_timeout` | `float` | `30` | 샌드박스를 생성하거나 연결할 때 준비 상태가 될 때까지 기다리는 최대 시간(초)입니다. |
| `env_vars` | `dict[str, str]` | `None` | 새 샌드박스와 각 명령에 적용할 환경 변수입니다. |
| `metadata` | `dict[str, str]` | `None` | 새 샌드박스에 추가할 메타데이터입니다. |
| `connection_config` | `ConnectionConfig` | `None` | OpenSandbox SDK 연결 구성입니다. 생략하면 `OPEN_SANDBOX_DOMAIN`과 `OPEN_SANDBOX_API_KEY`를 읽으며, 도메인에 스킴이 포함된 경우를 제외하고 도메인이 설정되지 않았거나 `localhost`, `127.0.0.1`, `::1`이면 HTTP를, 그 외의 호스트는 HTTPS를 사용합니다. |
| `network_policy` | `NetworkPolicy` | `None` | 새 샌드박스의 네트워크 정책입니다. |
| `secure_access` | `bool` | `False` | 새 샌드박스에 OpenSandbox 보안 액세스 모드를 활성화할지 여부입니다. 자세한 내용은 [OpenSandbox 문서](https://open-sandbox.ai)를 참고하세요. |

다음 예제는 사용자 지정 환경 변수와 더 긴 수명으로 샌드박스를 생성합니다.

```python
environment = OpenSandboxEnvironment(
    image="python:3.11",
    timeout=900,
    env_vars={"LOG_LEVEL": "DEBUG"},
)
```

## 제한 사항

-   환경이 생성한 샌드박스가 만료되면 대체 샌드박스는 빈 상태로 시작합니다.
    만료된 샌드박스의 파일과 설치된 패키지는 손실됩니다.
-   ***Execute*** 도구는 30초를 초과해 실행되는 명령을 중지합니다. 대규모
    패키지 설치와 같이 오래 걸리는 명령은 시간 초과될 수 있습니다.
-   작업 디렉터리는 `/workspace`로 고정됩니다.

## 추가 자료

-   [Environment Toolset](/ko/integrations/environment-toolset/): 환경 내에서
    에이전트가 사용할 수 있는 도구와 커스텀 환경을 구축하는 방법을 알아보세요.
-   [OpenSandbox 문서](https://open-sandbox.ai): OpenSandbox 서버를 설정하고
    배포하는 방법을 확인하세요.
