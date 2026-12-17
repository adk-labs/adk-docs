# Go로 라이브 스트리밍 에이전트 구축하기

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-go">Go v2.0.0</span><span class="lst-preview">실험적</span>
</div>

이 퀵스타트에서는 Agent Development Kit(ADK)를 사용하여 Gemini Live API를 통한 실시간 양방향 음성 통신용 Go 에이전트를 구축하는 방법을 배웁니다. ADK Go를 설치하고, Google 검색 에이전트를 생성한 다음, ADK 웹 인터페이스에서 라이브 스트리밍을 테스트합니다.

!!! note "사전 준비 사항"
    Go 1.26.10 이상이 설치되어 있는지 확인하세요.

## 음성 스트리밍을 위한 지원 모델 {#supported-models}

음성 스트리밍에는 Gemini Live API를 지원하는 Gemini 모델이 필요합니다. 라이브 스트리밍을 지원하는 모델 ID는 다음 문서에서 확인할 수 있습니다.

- [라이브 에이전트 지원 모델](../models.md)
- [Google AI Studio: Gemini Live API](https://ai.google.dev/gemini-api/docs/models#audio-models)
- [Agent Platform: Gemini Live API](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/live-api)

!!! note "모델 지원 버전"
    Agent Platform에서 Gemini 3.8 Live를 사용하려면 `google.golang.org/adk/v2` v2.8.0 이상이 필요합니다. `go get google.golang.org/adk/v2`를 실행하면 최신 릴리스가 설치됩니다.

## 환경 설정 및 ADK Go 설치 {#setup-environment-install-adk}

프로젝트 디렉터리를 생성하고 Go 모듈을 초기화합니다.

=== "macOS & Linux"
    ```bash
    mkdir -p adk-streaming/app
    cd adk-streaming/app
    go mod init adk-streaming
    ```
=== "Windows PowerShell"
    ```powershell
    New-Item -ItemType Directory -Force -Path adk-streaming/app
    cd adk-streaming/app
    go mod init adk-streaming
    ```

ADK Go 2.0을 의존성으로 추가합니다.

```bash
go get google.golang.org/adk/v2
```

## 프로젝트 구조 {#project-structure}

`adk-streaming/` 프로젝트 디렉터리에 다음 파일을 생성합니다.

```console
adk-streaming/          # Project folder
└── app/                # Application folder
    ├── .env            # Environment variables (API key or Google Cloud project)
    ├── go.mod          # Go module definition
    └── agent.go        # Agent definition and web launcher
```

### `agent.go` 파일 생성

`adk-streaming/app/agent.go`에 다음 코드를 추가합니다.

`gemini.NewModel`에 전달하는 모델 이름에는 [음성 스트리밍을 위한 지원 모델](#supported-models)에서 Gemini Live API를 지원하는 모델 ID를 입력하세요.

```go title="app/agent.go"
package main

import (
	"context"
	"log"
	"os"

	"google.golang.org/adk/v2/agent"
	"google.golang.org/adk/v2/agent/llmagent"
	"google.golang.org/adk/v2/cmd/launcher"
	"google.golang.org/adk/v2/cmd/launcher/full"
	"google.golang.org/adk/v2/model/gemini"
	"google.golang.org/adk/v2/tool"
	"google.golang.org/adk/v2/tool/geminitool"
	"google.golang.org/genai"
)

func main() {
	ctx := context.Background()

	// Fill in the latest model ID that supports the Gemini Live API from:
	// https://adk.dev/live/get-started/streaming-go/#supported-models
	model, err := gemini.NewModel(ctx, "...", &genai.ClientConfig{})
	if err != nil {
		log.Fatalf("Failed to create model: %v", err)
	}

	rootAgent, err := llmagent.New(llmagent.Config{
		// A unique name for the agent.
		Name: "basic_search_agent",
		// The LLM that the agent uses.
		Model: model,
		// A short description of the agent's purpose.
		Description: "Agent to answer questions using Google Search.",
		// Instructions to set the agent's behavior.
		Instruction: "You are an expert researcher. You always stick to the facts.",
		// Add the GoogleSearch tool to ground responses with Google Search.
		Tools: []tool.Tool{
			geminitool.GoogleSearch{},
		},
	})
	if err != nil {
		log.Fatalf("Failed to create agent: %v", err)
	}

	config := &launcher.Config{
		AgentLoader: agent.NewSingleLoader(rootAgent),
	}

	l := full.NewLauncher()
	if err := l.Execute(ctx, config, os.Args[1:]); err != nil {
		log.Fatalf("Run failed: %v\n\n%s", err, l.CommandLineSyntax())
	}
}
```

`agent.go` 파일은 에이전트를 정의하고 ADK 런처에 연결하여 명령줄에서 직접 ADK 웹 인터페이스를 실행할 수 있도록 합니다. `&genai.ClientConfig{}`를 비워 두면 `google.golang.org/genai`가 환경 변수에서 백엔드와 자격 증명을 읽어오므로, 동일한 코드가 Google AI Studio와 Google Cloud Agent Platform 모두에서 동작합니다.

`llmagent.New` 생성자와 `geminitool.GoogleSearch{}` 도구는 LLM과의 상호작용 및 [Google 검색을 통한 그라운딩(Grounding)](https://ai.google.dev/gemini-api/docs/grounding?lang=go)을 처리하므로, 개발자는 에이전트의 목적과 동작 정의에 집중할 수 있습니다.

![사용자 입력이 basic_search 에이전트로 전달되고, 에이전트가 google_search 도구와 Google Search API를 호출하여 결과를 반환하는 과정을 나타낸 다이어그램.](../../assets/quickstart-streaming-tool.png)

`adk-streaming/app/` 디렉터리에서 모듈 의존성을 정리합니다.

```bash
go mod tidy
```

## 플랫폼 설정 {#set-up-the-platform}

에이전트를 실행하려면 Google AI Studio 또는 Google Cloud Agent Platform 중 하나의 플랫폼을 선택하세요.

=== "Gemini - Google AI Studio"
    1. [Google AI Studio](https://aistudio.google.com/apikey)에서 API 키를 발급받습니다.
    2. macOS 또는 Linux에서는 `adk-streaming/app/`에 `.env` 파일을 생성하고 다음 변수를 추가합니다. `.env` 파일은 소스 제어(Git 등)에 커밋하지 마세요. Windows에서는 대신 다음 섹션에서 PowerShell에 이 변수를 설정합니다.

        ```bash title="app/.env"
        export GOOGLE_GENAI_USE_ENTERPRISE=FALSE
        export GOOGLE_API_KEY="PASTE_YOUR_ACTUAL_API_KEY_HERE"
        ```

    3. `PASTE_YOUR_ACTUAL_API_KEY_HERE`를 실제 API 키로 바꿉니다.

=== "Gemini - Google Cloud Agent Platform"
    1. 기존 [Google Cloud](https://cloud.google.com/) 계정 및 프로젝트를 사용하거나 새로 생성합니다.
        * [Google Cloud 프로젝트](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/start)를 설정합니다.
        * [gcloud CLI](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/start)를 설치합니다.
        * `gcloud auth application-default login`을 실행하여 애플리케이션 기본 사용자 인증 정보(ADC)로 인증합니다.
        * [Agent Platform API를 사용 설정](https://console.cloud.google.com/flows/enableapi?apiid=aiplatform.googleapis.com)합니다.
    2. macOS 또는 Linux에서는 `adk-streaming/app/`에 `.env` 파일을 생성하고 다음 변수를 추가한 후 프로젝트 ID와 리전 위치를 업데이트합니다. `.env` 파일은 소스 제어에 커밋하지 마세요. Windows에서는 대신 다음 섹션에서 PowerShell에 이 변수를 설정합니다.

        ```bash title="app/.env"
        export GOOGLE_GENAI_USE_ENTERPRISE=TRUE
        export GOOGLE_CLOUD_PROJECT="PASTE_YOUR_ACTUAL_PROJECT_ID"
        export GOOGLE_CLOUD_LOCATION="us-central1"
        ```

ADK 에이전트에서 Google Cloud에 연결하는 방법에 대한 자세한 내용은 [Google Cloud 및 Agent Platform에 연결](../../get-started/google-cloud.md)을 참고하세요.

## ADK Web으로 에이전트 테스트하기 {#try-the-agent-with-adk-web}

`adk-streaming/app/` 디렉터리에서 환경 변수를 로드하고 ADK Web을 실행합니다.

=== "macOS & Linux"
    ```bash
    source .env
    go run agent.go web api webui
    ```

=== "Windows PowerShell"
    ```powershell
    # Google AI Studio:
    $env:GOOGLE_GENAI_USE_ENTERPRISE = "FALSE"
    $env:GOOGLE_API_KEY = "PASTE_YOUR_ACTUAL_API_KEY_HERE"

    # Or Google Cloud Agent Platform:
    # $env:GOOGLE_GENAI_USE_ENTERPRISE = "TRUE"
    # $env:GOOGLE_CLOUD_PROJECT = "PASTE_YOUR_ACTUAL_PROJECT_ID"
    # $env:GOOGLE_CLOUD_LOCATION = "us-central1"

    go run agent.go web api webui
    ```

!!! warning "주의: ADK Web은 개발 전용입니다"

    프로덕션 배포에서는 ADK Web을 사용하지 마세요. ADK Web은 개발 및 디버깅 용도로만 사용해야 합니다.

터미널에 출력된 URL인 `http://localhost:8080`을 브라우저에서 직접 엽니다. 이 주소는 `http://localhost:8080/ui/`로 리디렉션됩니다. ADK Web 서버는 `localhost`에서 로컬로 실행됩니다. `basic_search_agent`를 선택하세요.

### 음성으로 테스트하기

음성으로 테스트하려면 브라우저 탭을 새로고침하고, 마이크 버튼을 클릭하여 음성 입력을 활성화한 다음, 아래 질문들을 소리 내어 물어보세요. 에이전트가 `geminitool.GoogleSearch` 도구를 호출하여 최신 정보를 조회하고 스트리밍 음성 오디오로 응답합니다.

* What is the weather in New York?
* What is the time in New York?
* What is the weather in Paris?
* What is the time in Paris?

!!! caution "Live 모델에서는 텍스트 입력이 지원되지 않습니다"
    Gemini Live 모델을 포함한 네이티브 오디오(native-audio), 라이브 전용(live-only) 모델에서는 텍스트 입력을 사용하지 마세요. ADK Web에서 메시지를 입력하면 `/run_sse`로 비라이브 요청이 전송되며, 라이브 전용 모델은 이를 거부합니다.

### 서버 중지

터미널에서 `Ctrl-C`를 눌러 ADK Web을 중지합니다.

이제 ADK Go로 첫 번째 라이브 스트리밍 에이전트를 구축하고 실행해 보았습니다.

## 다음 단계: 커스텀 스트리밍 앱 구축

`controllers.RuntimeAPIController` 및 `RunLiveHandler` 또는 `Runner.RunLive`를 사용하여 WebSocket 클라이언트를 라이브 에이전트에 연결하는 커스텀 Go 웹 서버를 구축하려면 [ADK Go 양방향 스트리밍 예제](https://github.com/google/adk-go/tree/main/examples/bidi)를 참고하세요. 라이브 에이전트 개념에 대해 자세히 알아보려면 [세션](../sessions.md), [이벤트](../events.md), [커스텀 서버 구축](../custom-server.md)을 참고하세요.
