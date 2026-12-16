# 에이전트의 모델 폴백 옵션 설정

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v2.9.0</span><span class="lst-go">Go v2.9.0</span><span class="lst-preview">실험적</span>
</div>

모델 제공자는 간혹 요청에 속도 제한(rate limit)을 적용하거나 일시적인 장애를 겪을
수 있습니다. 복구 경로가 없으면 단 한 번의 HTTP `429` 또는 `503` 응답으로도
에이전트 실행이 중단될 수 있습니다. 모델 폴백(Model fallbacks)을 사용하면 순서대로
지정된 모델 목록을 구성하여, 현재 모델이 재시도 가능한 오류를 반환할 때 Agent
Development Kit (ADK)가 자동으로 다음 모델로 전환하도록 설정할 수 있습니다.

다음과 같은 일반적인 안정성 시나리오에서 에이전트가 계속 응답하도록 모델 폴백을
활용하세요:

*   **속도 제한 및 장애 흡수:** 기본 모델이 HTTP `429`(Too Many Requests) 또는
    `503`(Service Unavailable) 오류를 반환할 때 백업 모델로 전환합니다.
*   **등급별 단계적 성능 저하(graceful degradation):** 트래픽이 몰리는 시간대에
    플래그십 추론 모델을 별도 할당량 풀이나 등급의 백업 모델과 함께 구성합니다.
*   **제공자 간 페일오버:** Gemini 모델에서 Claude 모델로 폴백하는 것처럼 서로 다른
    제공자의 백업 모델을 구성합니다.

폴백 모델은 표준 ADK 모델 인터페이스를 구현하므로 도구, 세션, 콜백 또는 워크플로를
변경하지 않고도 에이전트의 모델로 직접 전달할 수 있습니다.

!!! example "실험적"

    모델 폴백 지원은 실험적 릴리스입니다. [제한 사항](#limitations)이 있을 수
    있으며 프로덕션 환경에서의 사용은 권장되지 않습니다.

## 시작하기

기본 모델을 먼저 배치하고 그 뒤에 하나 이상의 백업 모델을 추가하여 폴백 모델을
구성한 다음, 해당 폴백 모델을 에이전트에 전달합니다:

=== "Python"

    ```python
    from google.adk.agents import LlmAgent
    from google.adk.models import FallbackModel

    root_agent = LlmAgent(
        name="reliable_agent",
        model=FallbackModel(
            models=["gemini-pro-latest", "gemini-flash-latest"],
        ),
        instruction="You are a helpful assistant.",
    )
    ```

=== "Go"

    ```go
    package main

    import (
    	"context"
    	"log"
    	"os"

    	"google.golang.org/adk/v2/agent/llmagent"
    	"google.golang.org/adk/v2/exp/fallbackmodel"
    	"google.golang.org/adk/v2/model"
    	"google.golang.org/adk/v2/model/gemini"
    	"google.golang.org/genai"
    )

    func main() {
    	ctx := context.Background()
    	cfg := &genai.ClientConfig{APIKey: os.Getenv("GOOGLE_API_KEY")}

    	primary, err := gemini.NewModel(ctx, "gemini-pro-latest", cfg)
    	if err != nil {
    		log.Fatalf("Failed to create primary model: %v", err)
    	}
    	backup, err := gemini.NewModel(ctx, "gemini-flash-latest", cfg)
    	if err != nil {
    		log.Fatalf("Failed to create backup model: %v", err)
    	}

    	llm, err := fallbackmodel.New(fallbackmodel.Config{
    		Models: []model.LLM{primary, backup},
    	})
    	if err != nil {
    		log.Fatalf("Failed to create fallback model: %v", err)
    	}

    	reliableAgent, err := llmagent.New(llmagent.Config{
    		Name:        "reliable_agent",
    		Model:       llm,
    		Instruction: "You are a helpful assistant.",
    	})
    	if err != nil {
    		log.Fatalf("Failed to create agent: %v", err)
    	}
    	_ = reliableAgent
    }
    ```

기본 모델이 재시도 가능한 HTTP 상태 코드를 반환하면, ADK는 실패한 시도에서 발생한
수정 사항을 이어받지 않고 목록의 다음 모델로 깨끗한 요청을 전송합니다.

## 모델 폴백 구성하기

ADK는 구성된 각 모델을 순서대로 시도하며, 턴(turn)당 각 모델을 한 번씩 호출합니다.
각 백업 모델은 원래 요청 상태를 그대로 전달받으므로, 실패한 시도의 제공자별 헤더나
설정이 이후 호출로 유출되지 않습니다. 안정적인 결과를 얻으려면 폴백 체인을 설계할 때
다음 구현 결정을 고려하세요.

### 재시도 가능한 HTTP 상태 코드 사용자 지정 {#customize-retriable-http-status-codes}

기본적으로 ADK는 제공자 오류에 `429`(Too Many Requests), `500`(Internal Server
Error), `502`(Bad Gateway), `503`(Service Unavailable), `504`(Gateway Timeout)
중 하나의 HTTP 상태 코드가 포함된 경우에만 페일오버합니다. ADK는 HTTP `408`(Request
Timeout)과 연결 재설정, DNS 오류, 취소된 컨텍스트처럼 HTTP 상태 코드가 없는 오류는
기본 페일오버 대상에서 의도적으로 제외합니다. 타임아웃이나 연결 끊김으로는 첫 번째
제공자가 요청을 이미 처리했는지 ADK가 알 수 없으므로, 자동으로 페일오버하면 동일한
프롬프트가 두 번 실행될 수 있기 때문입니다.

예를 들어 `429`에서만 페일오버하도록 상태 코드 집합을 좁히거나, HTTP `529` 같은
제공자별 과부하 코드를 추가해 기본값을 확장할 수 있습니다:

=== "Python"

    `FallbackModel.DEFAULT_STATUS_CODES`를 확장하거나 `retriable_status_codes`에
    사용자 지정 `frozenset`을 전달하세요:

    ```python
    from google.adk.models import FallbackModel

    model = FallbackModel(
        models=["gemini-pro-latest", "gemini-flash-latest"],
        retriable_status_codes=FallbackModel.DEFAULT_STATUS_CODES | {529},
    )
    ```

=== "Go"

    호출할 때마다 새 슬라이스를 반환하는 `fallbackmodel.DefaultStatusCodes()`에
    코드를 추가하고 `RetriableStatusCodes`로 전달하세요. 선택적으로 `Logger`를 전달해
    각 페일오버를 `DEBUG` 수준으로 기록할 수도 있습니다:

    ```go
    import (
    	"log/slog"

    	"google.golang.org/adk/v2/exp/fallbackmodel"
    	"google.golang.org/adk/v2/model"
    	"google.golang.org/adk/v2/model/anthropicmodel"
    )

    func newFallbackModel(primary, backup model.LLM) (model.LLM, error) {
    func newFallbackModel(primary, backup model.LLM) (model.LLM, error) {
    	codes := append(fallbackmodel.DefaultStatusCodes(), anthropicmodel.StatusOverloaded)

    	return fallbackmodel.New(fallbackmodel.Config{
    		Models:               []model.LLM{primary, backup},
    		RetriableStatusCodes: codes,
    		Logger:               slog.Default(), // Ensure the handler level allows DEBUG logs.
    	})
    }
    	})
    }
    ```

### 모델별 설정과 교차 제공자 백업 결합하기

모델 폴백은 각 항목을 한 번씩만 시도하고, 단일 모델 재시도는 개별 모델의 구성에
위임합니다. 재시도를 모델 계층에서 처리하면 서로 독립된 두 계층에 걸쳐 재시도 횟수가
곱해지는 문제를 방지할 수 있습니다. 기본 모델이나 백업 모델에 자체 재시도 정책,
클라이언트 설정 또는 제공자 클래스가 필요한 경우, 일반 모델 이름 대신 구성된 모델
인스턴스를 전달하세요:

=== "Python"

    ```python
    from google.adk.agents import LlmAgent
    from google.adk.models import FallbackModel
    from google.adk.models.google_llm import Gemini
    from google.genai import types

    root_agent = LlmAgent(
        name="reliable_agent",
        model=FallbackModel(
            models=[
                Gemini(
                    model="gemini-pro-latest",
                    retry_options=types.HttpRetryOptions(attempts=3),
                ),
                "gemini-flash-latest",
            ],
        ),
        instruction="You are a helpful assistant.",
    )
    ```

    LiteLLM을 통해 접근하는 제공자를 래핑하려면 `FallbackModel` 내부 항목으로
    [`LiteLlm`](litellm.md) 인스턴스를 포함할 수도 있습니다.

=== "Go"

    ```go
    import (
    	"context"
    	"os"

    	"google.golang.org/adk/v2/agent"
    	"google.golang.org/adk/v2/agent/llmagent"
    	"google.golang.org/adk/v2/exp/fallbackmodel"
    	"google.golang.org/adk/v2/model"
    	"google.golang.org/adk/v2/model/anthropicmodel"
    	"google.golang.org/adk/v2/model/gemini"
    	"google.golang.org/genai"
    )

    func newCrossProviderAgent(ctx context.Context) (agent.Agent, error) {
    	primary, err := gemini.NewModel(ctx, "gemini-pro-latest", &genai.ClientConfig{
    		APIKey: os.Getenv("GOOGLE_API_KEY"),
    	})
    	if err != nil {
    		return nil, err
    	}

    	maxRetries := 2
    	backup, err := anthropicmodel.NewModel(ctx, "claude-sonnet-4-6", anthropicmodel.ClientConfig{
    		APIKey:     os.Getenv("ANTHROPIC_API_KEY"),
    		MaxRetries: &maxRetries,
    	})
    	if err != nil {
    		return nil, err
    	}

    	llm, err := fallbackmodel.New(fallbackmodel.Config{
    		Models: []model.LLM{primary, backup},
    	})
    	if err != nil {
    		return nil, err
    	}

    	return llmagent.New(llmagent.Config{
    		Name:        "reliable_agent",
    		Model:       llm,
    		Instruction: "You are a helpful assistant.",
    	})
    }
    ```

    Go에서는 각 모델을 명시적으로 생성하거나, 이름 패턴을 등록해 둔 경우
    `model.NewLLM`을 사용해 생성한 뒤 결과 `model.LLM` 값을 `Config.Models`에
    전달합니다.

고정된 순서로 페일오버하는 대신 입력 내용이나 복잡도에 따라 요청마다 동적으로 모델을
선택해야 한다면, 지원되는 언어에서 [모델 라우팅](routing.md)을 사용하세요.

### 모든 모델이 실패했을 때의 오류 처리

폴백 시퀀스의 모든 모델이 실패하면 ADK는 마지막 모델의 오류를 에이전트 흐름으로
전파합니다. ADK는 재시도 불가능한 오류도 그대로 전파하며, 모델이 이미 첫 번째 응답
청크(chunk)를 반환한 뒤에 발생하는 스트리밍 오류 역시 전파합니다. 서로 다른 두 모델의
출력을 하나의 턴으로 이어 붙이면 응답이 손상되기 때문입니다.

오류로 실행을 종료하는 대신 사용자 친화적인 메시지를 반환하려면,
[모델 오류 콜백](/ko/callbacks/types-of-callbacks/) 또는 이에 상응하는
[플러그인](/ko/plugins/) 훅(hook)에서 오류를 가로채세요.

## 구성 옵션

다음 옵션은 지원되는 각 언어에서 순서가 지정된 모델 목록, 페일오버 상태 코드 및
선택적 진단을 제어합니다.

=== "Python"

    다음 필드로 `google.adk.models.FallbackModel`을 구성합니다:

    | 옵션 | 타입 | 기본값 | 설명 |
    | :--- | :--- | :--- | :--- |
    | `models` | `list[str \| BaseLlm]` | 필수 | 시도할 모델 이름 또는 `BaseLlm` 인스턴스의 순서 있는 목록입니다. 최소 1개 이상의 항목을 포함해야 하며, 첫 번째 항목이 기본 모델입니다. |
    | `retriable_status_codes` | `frozenset[int]` | `FallbackModel.DEFAULT_STATUS_CODES` (`{429, 500, 502, 503, 504}`) | 다음 모델로 페일오버를 트리거하는 HTTP 상태 코드입니다. 페일오버를 비활성화하려면 빈 `frozenset()`을 전달하세요. |

    ADK는 `models`의 첫 번째 항목에서 상속된 `model` 속성을 자동으로 도출하므로,
    `FallbackModel` 생성자에 `model`을 전달하지 마세요. ADK는 각 페일오버를
    `google_adk` 로거에 `WARNING` 수준으로 기록합니다.

=== "Go"

    `google.golang.org/adk/v2/exp/fallbackmodel.Config`를 구성하고
    `fallbackmodel.New`에 전달합니다:

    | 옵션 | 타입 | 기본값 | 설명 |
    | :--- | :--- | :--- | :--- |
    | `Models` | `[]model.LLM` | 필수 | 시도할 `model.LLM` 인스턴스의 순서 있는 슬라이스입니다. 최소 1개 이상의 항목을 포함해야 하며 `nil` 항목은 허용되지 않습니다. 첫 번째 항목이 기본 모델입니다. |
    | `RetriableStatusCodes` | `[]int` | `fallbackmodel.DefaultStatusCodes()` (`429`, `500`, `502`, `503`, `504`) | 다음 모델로 페일오버를 트리거하는 HTTP 상태 코드입니다. 비어 있으면 ADK는 `DefaultStatusCodes()`를 사용합니다. |
    | `Logger` | `*slog.Logger` | `nil` | 각 페일오버 시 `DEBUG` 레코드(`model`, `status_code`, `next_model`)를 수신하는 선택적 구조화 로거입니다. `nil`이면 ADK는 폴백 레코드를 기록하지 않습니다. |

    반환된 `model.LLM`은 호출별 상태를 유지하지 않으므로, 래핑된 모델들이 동시
    사용에 안전하다면 동시성 환경에서도 안전하게 사용할 수 있습니다.

## 제한 사항 {#limitations}

모델 폴백을 사용할 때 다음 제한 사항을 고려하세요:

*   **실험적 상태 및 기능 플래그:** API는 향후 릴리스에서 변경될 수 있습니다.
    Python에서는 `FallbackModel`이 기본적으로 활성화되어 있으며, 처음 생성할 때
    실험적 경고를 출력하고 `ADK_DISABLE_FALLBACK_MODEL` 환경 변수를 설정하면
    오류를 발생시킵니다.
*   **상태 코드 기반 페일오버만 지원:** 연결할 수 없는 호스트, 끊어진 소켓, DNS
    오류, 취소된 컨텍스트처럼 인식 가능한 HTTP 상태 코드가 없는 오류는 폴백 없이
    전파됩니다. [재시도 가능한 HTTP 상태 코드 사용자 지정](#customize-retriable-http-status-codes)을
    참조하세요.
*   **스트림 중간 페일오버 불가:** 한 턴에서 모델이 첫 번째 응답을 반환하고 나면,
    해당 턴은 그 모델에 유지되며 이후 발생하는 오류는 그대로 전파됩니다.
*   **기능(capabilities)은 기본 모델 기준:** ADK는 모델을 호출하기 전에 기본 모델이
    보고한 기능과(Go의 경우 Google 백엔드 변형 포함)을 기준으로 각 요청을
    구성합니다. 도구와 출력 스키마를 함께 사용하는 등 기본 모델이 요구하는 기능과
    호환되도록 백업 모델을 구성하세요.
*   **라이브 세션 제약 사항:** Python에서 `FallbackModel.connect()`는 새 라이브
    연결을 수립하는 동안에만 페일오버하며, 연결이 열린 뒤의 오류는 전파되고 세션
    재개(resumption) 재연결은 원래 모델에 고정됩니다. Go의 `fallbackmodel` 패키지는
    라이브 세션(`RunLive`)을 지원하지 않습니다.
*   **Python에서의 지연된 모델 해석:** ADK는 `models`의 문자열 항목을 처음
    사용할 때 해석하므로, 백업 모델 이름에 오타가 있더라도 페일오버가 해당 항목에
    도달해야만 오류가 발생합니다. Go에서는 `fallbackmodel.New`를 호출하기 전에
    모든 항목을 미리 생성합니다.

## 다음 단계

*   라우팅 함수를 사용해 요청마다 동적으로 모델을 선택하려면
    [모델 간 라우팅](routing.md)을 참조하세요.
*   Gemini 모델, 인증 및 클라이언트 옵션을 구성하려면
    [Google Gemini 모델](google-gemini/index.md)을 참조하세요.
*   모델 오류 콜백으로 모델 오류를 가로채려면
    [콜백 유형](/ko/callbacks/types-of-callbacks/)을 참조하세요.
