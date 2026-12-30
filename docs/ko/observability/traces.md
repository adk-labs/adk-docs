# 에이전트 활동 추적

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v1.17.0</span><span class="lst-go">Go v1.0.0</span><span class="lst-java">Java v0.6.0</span><span class="lst-kotlin">Kotlin v0.1.0</span>
</div>

ADK(Agent Development Kit)는 에이전트 아키텍처를 통과하는 요청의 엔드투엔드 흐름을 시각화할 수 있도록 분산 트레이싱(추적) 기능을 제공합니다. 메트릭은 작업에 걸린 *시간*을 알려주고 로그는 *무슨 일이 일어났는지* 알려준다면, 트레이스는 이러한 이벤트를 하나로 연결하여 시간이 정확히 *어디에서* 소요되었는지와 LLM 추론, 도구 호출, 외부 API 간의 계층적 관계를 보여줍니다.

## 트레이스 철학

트레이싱에 대한 ADK의 접근 방식은 기존 관측 가능성 스택과 원활하게 통합할 수 있도록 표준 프로토콜을 기반으로 설계되었습니다.

* **OpenTelemetry 시맨틱 규칙:** ADK는 OpenTelemetry(OTel) [GenAI 시맨틱 규칙(Semantic Conventions for GenAI)](https://github.com/open-telemetry/semantic-conventions/blob/main/docs/gen-ai/gen-ai-agent-spans.md)을 구현합니다. 이를 통해 트레이스 스팬(Span)과 속성이 예측 가능한 표준 이름으로 기록됩니다.
* **OTLP 전송 형식:** ADK는 표준 OTLP 형식을 사용하여 데이터를 내보내므로 모든 OTel 호환 백엔드(예: Google Cloud Trace, Jaeger, Grafana Tempo, Datadog)에 트레이스가 원활하게 통합됩니다.
* **계층적 시각화:** 트레이스는 여러 '스팬(Span)'으로 구성됩니다. 에이전트 실행은 루트 스팬이 되며, 그 아래에 LLM 작업을 위한 하위 스팬과 도구 실행을 위한 하위 스팬이 포함될 수 있습니다. 이를 통해 에이전트의 추론 루프를 한눈에 파악할 수 있는 워터폴(waterfall) 뷰가 생성됩니다.
* **컨텍스트 전파:** ADK는 프로세스 경계를 넘어 트레이스 컨텍스트를 자동으로 전파하므로, 에이전트가 도구를 통해 외부 마이크로서비스를 호출하면 해당 서비스의 스팬이 에이전트의 루트 트레이스에 연결됩니다.

## 트레이스 스키마

트레이싱이 활성화되면 ADK는 에이전트용 OpenTelemetry GenAI 시맨틱 규칙에 따라 주요 작업을 자동으로 계측합니다. 일반적인 트레이스 워터폴에는 다음과 같은 스팬이 포함됩니다.

| 스팬 이름 | 유형 | 설명 | 주요 속성 |
| :--- | :--- | :--- | :--- |
| **[`invoke_agent {agent.name}`](https://github.com/open-telemetry/semantic-conventions/blob/main/docs/gen-ai/gen-ai-agent-spans.md#invoke-agent-client-span)** | 클라이언트/내부 스팬 | 원격 서비스 또는 로컬을 통한 GenAI 에이전트 호출을 설명합니다. 에이전트 상호작용의 라이프사이클을 나타냅니다. | `gen_ai.operation.name`, `gen_ai.agent.name`, `gen_ai.agent.description`, `gen_ai.conversation.id` |
| **[`invoke_workflow {workflow.name}`](https://github.com/open-telemetry/semantic-conventions/blob/main/docs/gen-ai/gen-ai-agent-spans.md#invoke-workflow-span)** | 하위 스팬 | 다단계 에이전트 워크플로 호출에 대해 설명합니다. | `gen_ai.operation.name`, `gen_ai.workflow.name`, `gen_ai.conversation.id`, `gen_ai.workflow.nested` (중첩 워크플로만 해당) |
| **[`execute_tool {tool.name}`](https://github.com/open-telemetry/semantic-conventions/blob/main/docs/gen-ai/gen-ai-agent-spans.md#execute-tool-span)** | 하위 스팬 | GenAI 시스템에서 요청한 특정 도구 또는 함수 호출의 실행을 나타냅니다. | `gen_ai.operation.name`, `gen_ai.tool.name`, `gen_ai.tool.description`, `gen_ai.tool.type`, `gen_ai.tool.call.id`, `error.type` |
| **[`generate_content {model.name}`](https://github.com/open-telemetry/semantic-conventions/blob/main/docs/gen-ai/gen-ai-spans.md)** | 내부 스팬 | 콘텐츠를 생성하기 위해 GenAI SDK를 통해 기본 언어 모델을 호출하는 작업을 나타냅니다. 요청 매개변수, 응답 세부정보 및 사용량 메트릭을 추적합니다. | `gen_ai.operation.name`, `gen_ai.system`, `gen_ai.request.model`, `gen_ai.agent.name`, `gen_ai.conversation.id`, `gen_ai.response.finish_reasons`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens` |

## ADK Web으로 트레이스 내보내기

`adk web` 또는 `adk api_server` CLI 명령을 사용하여 에이전트를 실행하는 경우 트레이스 내보내기를 구성할 수 있습니다.

### OTLP 내보내기

트레이스를 OTLP 호환 백엔드로 내보내려면 표준 OTel 환경 변수를 설정합니다.

```bash
export OTEL_EXPORTER_OTLP_TRACES_ENDPOINT="http://your-collector:4318/v1/traces"
adk web path/to/your/agents_dir
```

> **참고:** 트레이스 외에 메트릭과 로그도 동일한 엔드포인트로 보내려는 경우 일반 `OTEL_EXPORTER_OTLP_ENDPOINT` 환경 변수를 설정할 수도 있습니다.


### Google Cloud 내보내기

Google Cloud Trace로 트레이스 내보내기를 활성화하려면 `--otel_to_cloud` 플래그를 사용하세요.

```bash
adk web --otel_to_cloud path/to/your/agents_dir
```

## 프로그래밍 방식 설정

애플리케이션 코드에서 프로그래밍 방식으로 트레이스 내보내기를 구성할 수도 있습니다.

### OTLP 내보내기 설정

트레이싱을 활성화하고 프로그래밍 방식으로 스팬을 OpenTelemetry Collector로 내보내려면 다음 안내를 따르세요.

=== "Python"

    ```python
    from google.adk.telemetry.setup import maybe_set_otel_providers
    import os

    os.environ["OTEL_EXPORTER_OTLP_TRACES_ENDPOINT"] = "http://your-collector:4318/v1/traces"
    os.environ["OTEL_SERVICE_NAME"] = "your-adk-agent"
    os.environ["OTEL_RESOURCE_ATTRIBUTES"] = "key1=value1,key2=value2"
    maybe_set_otel_providers()
    ```

    > **참고:** ADK Python v1.27.0 이상에서 `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT`를 `SPAN_ONLY` 또는 `SPAN_AND_EVENT`로 설정하면 OTLP 및 Google Cloud Trace로 내보내는 스팬에 프롬프트와 응답 내용이 포함될 수 있으며, 이 내용에는 민감한 데이터나 개인 식별 정보가 포함될 수 있습니다. `true`, `1`, `EVENT_ONLY` 값은 로그 이벤트에만 내용을 기록합니다. 라이브 `send_data` 스팬, OpenTelemetry 시맨틱 규칙용 레거시 스키마 v1 스팬 및 v2.13.0 이전 릴리스에서 기본으로 활성화된 콘텐츠 캡처를 비활성화하려면 `ADK_CAPTURE_MESSAGE_CONTENT_IN_SPANS=false`를 설정하세요. 자세한 내용은 [프롬프트 콘텐츠 캡처](/ko/observability/logging/#capture-prompt-content-in-adk-web)를 참고하세요.

=== "Go"

    ADK Go 런처로 에이전트를 실행하는 경우 이 설정을 건너뛰세요. 런처는 동일한 환경 변수에서 프로바이더를 등록하며, `-otel_to_cloud` 플래그로 Google Cloud 내보내기를 활성화합니다.

    그렇지 않은 경우 ADK Go v2에서 `telemetry.New`를 호출하기 전에 표준 OpenTelemetry 환경 변수를 설정하세요.

    ```go
    package main

    import (
    	"context"
    	"log"
    	"os"
    	"time"

    	"google.golang.org/adk/v2/telemetry"
    )

    func main() {
    	ctx := context.Background()

    	os.Setenv("OTEL_EXPORTER_OTLP_TRACES_ENDPOINT", "http://your-collector:4318/v1/traces")
    	os.Setenv("OTEL_SERVICE_NAME", "your-adk-agent")
    	os.Setenv("OTEL_RESOURCE_ATTRIBUTES", "key1=value1,key2=value2")

    	providers, err := telemetry.New(ctx)
    	if err != nil {
    		log.Fatal(err)
    	}
    	defer func() {
    		shutdownCtx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    		defer cancel()
    		if err := providers.Shutdown(shutdownCtx); err != nil {
    			log.Printf("failed to shut down telemetry: %v", err)
    		}
    	}()
    	providers.SetGlobalOtelProviders()

    	// Create and run your agent here.
    }
    ```

    > **참고:** ADK Go v2.3.0 이상에서 `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT`를 `SPAN_ONLY` 또는 `SPAN_AND_EVENT`로 설정하면 OTLP 및 Google Cloud Trace로 내보내는 스팬에 프롬프트와 응답 내용이 포함될 수 있으며, 이 내용에는 민감한 데이터나 개인 식별 정보가 포함될 수 있습니다. `true`, `1`, `EVENT_ONLY` 값은 로그 이벤트에만 내용을 기록합니다. 자세한 내용은 [프롬프트 콘텐츠 캡처](/ko/observability/logging/#capture-prompt-content-in-adk-web)를 참고하세요.

=== "Java"

    ADK는 `GlobalOpenTelemetry` 인스턴스를 사용하여 트레이스를 내보냅니다. 에이전트를 시작하기 전에 OpenTelemetry SDK를 구성하고 전역으로 등록하세요.

    ```java
    --8<-- "examples/java/snippets/src/main/java/observability/SetupExample.java:full_example"
    ```

    > **참고:** ADK Java v1.14.0부터 트레이스에 전체 메시지 본문을 캡처하는 기능은 기본적으로 비활성화되어 있습니다. 활성화하려면 애플리케이션을 시작하기 전에 `ADK_CAPTURE_MESSAGE_CONTENT_IN_SPANS=true`를 설정하세요(프로덕션 환경에서는 주의해서 사용하세요). ADK Java v0.6.0–v1.13.0에서는 메시지 본문 캡처가 기본적으로 활성화되어 있으므로, 민감한 데이터가 내보내지지 않도록 프로덕션 환경에서는 `ADK_CAPTURE_MESSAGE_CONTENT_IN_SPANS=false`를 명시적으로 설정하세요.

=== "Kotlin"

    ADK는 `GlobalOpenTelemetry` 인스턴스를 사용하여 트레이스를 내보냅니다. 에이전트를 시작하기 전에 OpenTelemetry SDK를 구성하고 전역으로 등록하세요.

    ```kotlin
    --8<-- "examples/kotlin/snippets/observability/SetupExample.kt:full_example"
    ```

### Google Cloud 내보내기 설정

프로그래밍 방식으로 트레이스를 Google Cloud Trace로 내보내려면:

=== "Python"

    ```python
    from google.adk.telemetry.google_cloud import get_gcp_exporters
    from google.adk.telemetry.setup import maybe_set_otel_providers
    import os

    gcp_exporters = get_gcp_exporters(
      enable_cloud_tracing = True,
    )
    os.environ["OTEL_SERVICE_NAME"] = "your-adk-agent"
    os.environ["OTEL_RESOURCE_ATTRIBUTES"] = "key1=value1,key2=value2"
    maybe_set_otel_providers([gcp_exporters])
    ```

=== "Go"

    `telemetry.New`에 `telemetry.WithOtelToCloud(true)`를 전달하세요. 이 옵션은 Google Cloud로의 메트릭 내보내기도 활성화하며, Google Cloud 자격 증명과 프로젝트 ID가 필요합니다. 전체 예시는 [Cloud Trace](/ko/integrations/cloud-trace/#use-telemetry-modules)를 참고하세요.
