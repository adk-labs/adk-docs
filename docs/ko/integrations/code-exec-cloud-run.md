---
catalog_title: Cloud Run Sandbox
catalog_description: 격리된 컨테이너 샌드박스에서 생성된 Python 코드를 실행합니다
catalog_icon: /integrations/assets/gemini-spark.svg
catalog_tags: ["code", "google"]
---

# ADK용 Cloud Run Sandbox 도구

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v2.7.0</span><span class="lst-preview">Preview</span>
</div>

Agent Development Kit(ADK) Python의 `CloudRunSandboxCodeExecutor` 클래스는 배포된 Cloud Run 컨테이너 내부의 [Cloud Run 샌드박스](https://docs.cloud.google.com/run/docs/code-execution)에서 모델이 생성한 Python 코드를 실행합니다. 각 샌드박스가 에이전트 컨테이너와 동일한 2세대 Cloud Run 인스턴스 내부에서 실행되므로, 매 실행마다 별도의 가상 머신이나 클러스터를 프로비저닝할 필요가 없습니다.

!!! example "프리뷰"

    Cloud Run 샌드박스 통합은 프리뷰 릴리스이며, Cloud Run 샌드박스 역시 프리뷰 단계입니다. 이 기능에는 제한 사항이 있을 수 있으므로 프로덕션 환경에서의 사용은 권장하지 않습니다. 자세한 내용은 Google Cloud [출시 단계](https://cloud.google.com/products#product-launch-stages)를 참고하세요.

## 사용 사례

- **격리된 연산 및 데이터 처리**: 기본적으로 호스트 컨테이너의 쓰기 가능한 파일 시스템, 환경 변수 및 Google Cloud 메타데이터 서버와 실행 환경이 분리된 샌드박스 내부에서 생성된 Python 계산, 변환 및 스크립트를 실행합니다.
- **Cloud Run 내 인인스턴스(in-instance) 에이전트 코드 실행**: 별도의 Google Kubernetes Engine(GKE) 클러스터나 원격 샌드박스 인프라를 관리하지 않고도 Cloud Run에 배포된 에이전트와 함께 생성된 코드를 직접 실행합니다.
- **구성 가능한 네트워크 이그레스(egress)**: 코드 실행 중 기본적으로 아웃바운드 네트워크 트래픽을 차단하거나, 워크플로가 외부 엔드포인트에 접근해야 할 때 선택적으로 이그레스를 허용합니다.

## 사전 요구 사항

- `google-adk`를 통해 설치된 ADK Python v2.7.0 이상 및 Python 3.11 이상.
- Cloud Run이 활성화되어 있고 [gcloud CLI](https://docs.cloud.google.com/sdk/docs)가 설치 및 구성된 Google Cloud 프로젝트. `--with_cloud_run_sandbox`를 사용할 때는 `gcloud components install beta` 명령으로 `beta` 구성 요소를 설치하세요.
- ADK 명령줄 인터페이스(CLI)의 `--with_cloud_run_sandbox` 플래그 또는 `gcloud beta run deploy`의 `--sandbox-launcher` 플래그를 사용하여 샌드박스 런처가 활성화된 상태로 Cloud Run 서비스에 배포.

## 설치

코어 ADK 패키지를 설치하세요. `CloudRunSandboxCodeExecutor` 클래스에는 추가 패키지가 필요하지 않습니다.

```bash
pip install google-adk
```

## 에이전트와 함께 사용하기

에이전트의 `code_executor` 필드에 `CloudRunSandboxCodeExecutor`를 연결한 다음, 샌드박스 런처가 활성화된 상태로 Cloud Run에 에이전트를 배포하세요.

### 에이전트 구성

`CloudRunSandboxCodeExecutor`를 구성하는 에이전트 모듈(예: `my_agent/agent.py`)을 작성합니다.

```python
from google.adk.agents import Agent
from google.adk.integrations.cloud_run import CloudRunSandboxCodeExecutor

root_agent = Agent(
    model="gemini-flash-latest",
    name="cloud_run_sandbox_agent",
    instruction=(
        "You are a helpful assistant that writes and executes Python code to "
        "solve problems and answer questions. Print the output of your code so "
        "you can verify the result before replying."
    ),
    code_executor=CloudRunSandboxCodeExecutor(
        timeout_seconds=120,
        allow_egress=False,
    ),
)
```

### Cloud Run에 배포

`--with_cloud_run_sandbox` 플래그와 함께 ADK CLI를 사용하여 에이전트를 배포하세요. 이 플래그를 설정하면 ADK Python이 `--sandbox-launcher` 옵션으로 `gcloud beta run deploy`를 실행하며, 이를 통해 Cloud Run 2세대 실행 환경에 배포되고 컨테이너 내부의 `/usr/local/gcp/bin/sandbox` 경로에 `sandbox` 바이너리가 마운트됩니다.

```bash
adk deploy cloud_run \
  --project=$GOOGLE_CLOUD_PROJECT \
  --region=$GOOGLE_CLOUD_LOCATION \
  --service_name=my-sandbox-agent \
  --with_cloud_run_sandbox \
  ./my_agent
```

ADK CLI 대신 `gcloud`로 직접 자체 컨테이너 이미지를 배포하는 경우, `gcloud beta run deploy` 명령에 `--sandbox-launcher`를 포함하세요. 전체 배포 옵션은 [Cloud Run에 배포하기](/ko/deploy/cloud-run/) 및 [Cloud Run 서비스용 샌드박스 구성하기](https://docs.cloud.google.com/run/docs/configuring/services/sandboxes)를 참고하세요.

## 동작 방식

모델이 Python 코드 블록을 출력하면 ADK Python은 해당 코드를 추출하고 `CloudRunSandboxCodeExecutor.execute_code`를 호출합니다.

1. **원샷(one-shot) 샌드박스 실행**: ADK Python은 `sys.executable`에서 가져온 현재 프로세스의 Python 실행 파일 경로와 함께 `<sandbox_bin> do`를 호출하고(`allow_egress=True`인 경우 `--allow-egress` 추가), 생성된 Python 코드를 표준 입력(stdin)으로 파이프합니다.
2. **격리된 실행**: Cloud Run은 호스트 컨테이너의 루트 파일 시스템을 읽기 전용(read-only)으로 마운트한 임시 샌드박스에서 Python 인터프리터를 실행합니다. 따라서 컨테이너 이미지에 설치된 것과 동일한 Python 런타임과 패키지를 실행되는 코드에서 사용할 수 있습니다.
3. **출력 캡처 및 정리**: ADK Python은 `stdout`, 필터링된 `stderr`, 그리고 프로세스 `exit_code`를 `CodeExecutionResult`로 캡처하며, 실행이 완료되면 Cloud Run이 샌드박스를 정리합니다. 실행 시간이 `timeout_seconds`를 초과하면 ADK Python은 샌드박스 프로세스를 종료하고 타임아웃 오류 또는 캡처된 `stderr`과 함께 부분 출력을 반환합니다.

## 구성

다음 매개변수를 사용하여 `CloudRunSandboxCodeExecutor`를 구성하세요. `error_retry_attempts` 및 코드 블록 구분 기호와 같은 상속된 기본 옵션은 [`CloudRunSandboxCodeExecutor` API 레퍼런스](/ko/api-reference/python/google-adk.html#google.adk.integrations.cloud_run.CloudRunSandboxCodeExecutor)를 참고하세요.

| 옵션 | 타입 | 기본값 | 설명 |
| :--- | :--- | :--- | :--- |
| `sandbox_bin` | `str` | `"/usr/local/gcp/bin/sandbox"` | 컨테이너 내부에 있는 Cloud Run `sandbox` CLI 바이너리의 절대 경로입니다. |
| `allow_egress` | `bool` | `False` | `True`로 설정하면 `sandbox do`에 `--allow-egress`를 전달하여 실행된 코드가 아웃바운드 네트워크 요청을 보낼 수 있도록 합니다. 워크플로에 네트워크 액세스가 반드시 필요한 경우가 아니라면 `False`로 유지하세요. |
| `timeout_seconds` | `int \| None` | `300` | 단일 코드 실행에 대한 실제 경과 시간(wall-clock) 기준 타임아웃(초)입니다. 이 옵션을 `None`으로 설정하면 무한정 대기하므로, 신뢰할 수 없거나 생성된 코드에는 권장하지 않습니다. |

!!! warning "신뢰할 수 없는 코드에 대한 보안 고려 사항"

    `allow_egress=True`를 활성화하면 생성된 코드가 외부 호스트는 물론 Cloud Run 서비스에서 접근 가능한 내부 VPC 엔드포인트에도 도달할 수 있습니다. 또한 샌드박스는 호스트 컨테이너의 루트 파일 시스템을 읽기 전용으로 마운트하므로, 컨테이너 파일 시스템의 파일에 보안 비밀이나 자격 증명을 저장하지 마세요. 자세한 내용은 Cloud Run의 [신뢰할 수 없는 코드에 대한 보안 경계](https://docs.cloud.google.com/run/docs/code-execution#security-boundaries-for-untrusted-code)를 참고하세요.

## 제한 사항

- **Cloud Run 런타임 필수**: `CloudRunSandboxCodeExecutor` 클래스는 Cloud Run에서 제공하는 로컬 게스트 `sandbox` 바이너리를 호출하므로 로컬 워크스테이션에서 원격으로 코드를 실행할 수 없습니다.
- **상태 비저장(stateless) 실행만 지원**: 각 코드 블록은 새로운 임시 샌드박스에서 실행됩니다. 변수, 임포트, 임시 파일은 실행 간에 유지되지 않습니다. `stateful=True`를 설정하면 `ValueError`가 발생합니다.
- **자동 데이터 파일 최적화 미지원**: `optimize_data_file=True`를 설정하면 `ValueError`가 발생합니다.
- **캡처된 출력 파일 없음**: `CloudRunSandboxCodeExecutor` 클래스는 항상 빈 `output_files` 목록을 반환합니다. 에이전트가 결과를 읽을 수 있도록 `stdout`으로 결과를 출력하세요.
- **공유 컨테이너 리소스**: 샌드박스는 Cloud Run 컨테이너 인스턴스에 할당된 CPU와 메모리를 공유합니다. 에이전트와 동시 실행되는 샌드박스 모두를 수용할 수 있도록 서비스의 CPU 및 메모리 제한을 충분히 설정하세요.

## 추가 리소스

- [Cloud Run에 배포하기](/ko/deploy/cloud-run/)
- [Cloud Run에서의 코드 실행](https://docs.cloud.google.com/run/docs/code-execution)
- [Cloud Run 서비스용 샌드박스 구성하기](https://docs.cloud.google.com/run/docs/configuring/services/sandboxes)
- [ADK용 Agent Runtime Code Execution 도구](/ko/integrations/code-exec-agent-runtime/)
- [ADK용 GKE Code Executor 도구](/ko/integrations/gke-code-executor/)
- [ADK Python `CloudRunSandboxCodeExecutor` API 레퍼런스](/ko/api-reference/python/google-adk.html#google.adk.integrations.cloud_run.CloudRunSandboxCodeExecutor)
