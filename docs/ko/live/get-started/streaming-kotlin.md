# Kotlin으로 라이브 스트리밍 에이전트 구축하기

<div class="language-support-tag">
    <span class="lst-supported">ADK에서 지원</span><span class="lst-kotlin">Kotlin v1.6.0</span><span class="lst-preview">실험적 기능</span>
</div>

이 빠른 시작에서는 ADK Kotlin으로 라이브 스트리밍 에이전트를 구축하고 실시간 양방향 음성 대화를 진행합니다. Gradle 프로젝트를 설정하고, `GoogleSearchTool`로 Google 검색 에이전트를 정의한 뒤, `AdkDevServer`를 통해 ADK 웹 인터페이스에서 에이전트를 실행합니다.

!!! example "Kotlin 실험적 기능"

    ADK Kotlin의 라이브 스트리밍 API는 실험적 릴리스입니다.
    향후 릴리스에서 변경될 수 있으며 프로덕션 환경에서의 사용은 권장되지 않습니다.

## 음성 스트리밍 지원 모델 {#supported-models}

음성 스트리밍에는 Live API를 지원하는 Gemini 모델이 필요합니다.
문서에서 지원되는 **모델 ID**를 확인하세요.

- [라이브 에이전트 지원 모델](../models.md)
- [Google AI Studio: Gemini Live API](https://ai.google.dev/gemini-api/docs/models#audio-models)
- [Google Cloud Agent Platform: Gemini Live API](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/live-api)

## 환경 설정 및 ADK 설치 {#setup-environment-install-adk}

시작하기 전에 다음 도구가 설치되어 있는지 확인하세요.

- JDK 17
- Gradle 8.0 이상

다음 섹션에서 `build.gradle.kts`를 구성하면 Gradle이 필수 ADK Kotlin 종속성인 `com.google.adk:google-adk-kotlin-core`와 `com.google.adk:google-adk-kotlin-webserver`를 다운로드합니다.

## 프로젝트 구조 {#project-structure}

다음 파일들로 프로젝트 디렉터리를 생성합니다.

```console
adk-streaming/
├── build.gradle.kts
├── .env
└── src/
    └── main/
        └── kotlin/
            └── com/
                └── example/
                    └── streaming/
                        ├── SearchAgent.kt
                        └── Main.kt
```

### build.gradle.kts

프로젝트의 빌드 구성을 정의합니다. 다음 코드 예제는 `build.gradle.kts` 빌드 파일에 필요한 구성을 보여 줍니다.

```kotlin title="adk-streaming/build.gradle.kts"
plugins {
    kotlin("jvm") version "2.1.20"
    application
}

repositories {
    mavenCentral()
}

dependencies {
    implementation("com.google.adk:google-adk-kotlin-core:1.6.0")
    implementation("com.google.adk:google-adk-kotlin-webserver:1.6.0")
}

kotlin {
    jvmToolchain(17)
}

application {
    mainClass.set("com.example.streaming.MainKt")
}
```

### SearchAgent.kt

다음 코드 예제를 사용하여 라이브 에이전트의 정의를 생성합니다. `modelName`의 경우 [음성 스트리밍 지원 모델](#supported-models)에서 Live API를 지원하는 최신 모델 ID를 확인하세요.

```kotlin title="adk-streaming/src/main/kotlin/com/example/streaming/SearchAgent.kt"
package com.example.streaming

import com.google.adk.kt.agents.Instruction
import com.google.adk.kt.agents.LlmAgent
import com.google.adk.kt.models.Gemini
import com.google.adk.kt.models.VertexCredentials
import com.google.adk.kt.tools.GoogleSearchTool

object SearchAgent {
    private val modelName =
        System.getenv("DEMO_AGENT_MODEL")
            ?.takeUnless { it.isBlank() }
            ?: "gemini-3.8-live"

    private val model =
        if (System.getenv("GOOGLE_GENAI_USE_ENTERPRISE").equals("TRUE", ignoreCase = true)) {
            val location =
                System.getenv("GOOGLE_CLOUD_LOCATION")
                    ?.takeUnless { it.isBlank() }
                    ?: "us-central1"
            Gemini(
                name = modelName,
                vertexCredentials = VertexCredentials(location = location),
            )
        } else {
            Gemini(name = modelName)
        }

    val rootAgent = LlmAgent(
        // A unique name for the agent.
        name = "basic_search_agent",
        // The Large Language Model (LLM) that the agent uses.
        model = model,
        // A short description of the agent's purpose.
        description = "Agent to answer questions using Google Search.",
        // Instructions to set the agent's behavior.
        instruction = Instruction(
            "You are an expert researcher. You always stick to the facts."
        ),
        // Add GoogleSearchTool to perform grounding with Google Search.
        tools = listOf(GoogleSearchTool()),
    )
}
```

`LlmAgent` 클래스와 `GoogleSearchTool`이 모델 연결과 [Google 검색 기반 그라운딩](https://ai.google.dev/gemini-api/docs/grounding)을 처리하므로, 여러분은 에이전트의 목적과 지침에만 집중할 수 있습니다.

!["사용자 입력이 기본 검색 에이전트를 거쳐 Google 검색 도구 및 Google 검색 API로 전달되고, 결과와 응답이 반환되는 흐름을 보여 주는 다이어그램"](../../assets/quickstart-streaming-tool.png)

### Main.kt

localhost에서 에이전트와 번들된 ADK 웹 인터페이스를 제공하려면 다음 코드를 `Main.kt`에 복사하세요.

```kotlin title="adk-streaming/src/main/kotlin/com/example/streaming/Main.kt"
package com.example.streaming

import com.google.adk.kt.webserver.AdkServerConfig
import com.google.adk.kt.webserver.dev.AdkDevServer

fun main() {
    val server = AdkDevServer(AdkServerConfig.inMemory(SearchAgent.rootAgent))
    println("Serving basic_search_agent at http://localhost:8080/dev-ui")
    server.start(wait = true)
}
```

## 플랫폼 설정 {#set-up-the-platform}

에이전트를 실행할 플랫폼으로 Google AI Studio 또는 Google Cloud Agent Platform 중 하나를 선택하세요.

=== "Gemini - Google AI Studio"
    1. [Google AI Studio](https://aistudio.google.com/apikey)에서 API 키를 발급받습니다.
    2. `adk-streaming/` 디렉터리에서 **`.env`** 파일을 열거나(Windows PowerShell의 경우 **`.env.ps1`** 파일 생성) 다음 환경 변수를 추가합니다. 이 파일은 소스 제어에 커밋하지 마세요.

        === "macOS / Linux"

            ```bash title=".env"
            export GOOGLE_GENAI_USE_ENTERPRISE=FALSE
            export GOOGLE_API_KEY="PASTE_YOUR_ACTUAL_API_KEY_HERE"
            export DEMO_AGENT_MODEL="gemini-3.8-live"
            ```

        === "Windows PowerShell"

            ```powershell title=".env.ps1"
            $env:GOOGLE_GENAI_USE_ENTERPRISE = "FALSE"
            $env:GOOGLE_API_KEY = "PASTE_YOUR_ACTUAL_API_KEY_HERE"
            $env:DEMO_AGENT_MODEL = "gemini-3.8-live"
            ```

    3. `PASTE_YOUR_ACTUAL_API_KEY_HERE`를 실제 API 키로 바꿉니다.

=== "Gemini - Google Cloud Agent Platform"
    1. Google Cloud 계정과 프로젝트를 준비합니다. ADK 에이전트를 Google Cloud에 연결하는 자세한 방법은 [Google Cloud에 연결하기](/ko/get-started/google-cloud/)를 참고하세요.
    2. `adk-streaming/` 디렉터리에서 **`.env`** 파일을 열거나(Windows PowerShell의 경우 **`.env.ps1`** 파일 생성) 다음 환경 변수를 추가하고, 프로젝트 ID와 리전 위치를 업데이트합니다. 이 파일은 소스 제어에 커밋하지 마세요.

        === "macOS / Linux"

            ```bash title=".env"
            export GOOGLE_GENAI_USE_ENTERPRISE=TRUE
            export GOOGLE_CLOUD_PROJECT="PASTE_YOUR_ACTUAL_PROJECT_ID"
            export GOOGLE_CLOUD_LOCATION="us-central1"
            export DEMO_AGENT_MODEL="gemini-3.8-live"
            ```

        === "Windows PowerShell"

            ```powershell title=".env.ps1"
            $env:GOOGLE_GENAI_USE_ENTERPRISE = "TRUE"
            $env:GOOGLE_CLOUD_PROJECT = "PASTE_YOUR_ACTUAL_PROJECT_ID"
            $env:GOOGLE_CLOUD_LOCATION = "us-central1"
            $env:DEMO_AGENT_MODEL = "gemini-3.8-live"
            ```

        Live API 모델에는 `global` 엔드포인트가 아닌 `us-central1`과 같은 리전 엔드포인트가 필요합니다.

ADK 에이전트에서 Google Cloud에 연결하는 방법에 대한 자세한 내용은 [Google Cloud 및 Agent Platform에 연결하기](/ko/get-started/google-cloud/)를 참고하세요.

## ADK Web으로 에이전트 실행하기 {#test-with-adk-web}

`adk-streaming/` 프로젝트 디렉터리에서 환경 변수를 불러오고 `AdkDevServer`를 시작합니다.

=== "macOS / Linux"

    ```bash
    source .env
    gradle run
    ```

=== "Windows PowerShell"

    ```powershell
    . .\.env.ps1
    gradle run
    ```

브라우저에서 직접 `http://localhost:8080/dev-ui` 또는 `http://127.0.0.1:8080/dev-ui`를 엽니다. `AdkDevServer`에 대한 브라우저 연결은 로컬 머신 내부에만 유지됩니다. 에이전트 메뉴에서 `basic_search_agent`를 선택하세요.

!!! warning "주의: ADK Web은 개발 전용입니다"

    프로덕션 배포 환경에서는 ADK Web을 사용하지 마세요. `AdkDevServer`와 ADK Web은 개발 및 디버깅 목적으로만 사용해야 합니다.

### 음성 입력 테스트하기

에이전트를 빌드하고 실행했다면 음성 입력으로 테스트해 볼 수 있습니다. 에이전트는 `GoogleSearchTool`을 사용해 최신 정보를 조회하고 실시간 오디오로 응답합니다.

음성 입력을 테스트하려면 다음을 수행하세요.

1.  ADK Web 브라우저 페이지를 새로고침합니다.
2.  마이크 버튼을 선택하여 음성 입력을 활성화합니다.
3.  다음과 같은 질문을 말로 해 보세요.
    *   *What is the weather in New York?*
    *   *What is the weather in Paris?*
    *   *What is the time in Paris?*

!!! caution "Live 모델에서는 텍스트 입력이 지원되지 않습니다"
    Gemini Live 모델을 포함한 네이티브 오디오 전용 Live 모델에는 텍스트 입력을 사용하지 마세요. ADK Web에서 메시지를 입력하면 `/run_sse`로 비라이브 요청이 전송되며, Live 전용 모델은 이를 거부합니다.

### 서버 중지하기

터미널에서 `Ctrl-C`를 눌러 서버를 중지합니다.

## 다음 단계: 커스텀 스트리밍 애플리케이션 구축하기

ADK Kotlin에서 커스텀 라이브 스트리밍 애플리케이션을 구축하려면 `@OptIn(ExperimentalLiveApi::class)`로 옵트인하고, `LiveRequestQueue`와 `RunConfig(live = LiveRunConfig(...))`처럼 `LiveRunConfig` 설정을 담은 `RunConfig`를 전달해 `runner.runLive()`를 호출하세요. 전체 Kotlin 마이크 및 스피커 예제는 `google/adk-kotlin` 저장소의 [`LiveAgentDemo.kt`](https://github.com/google/adk-kotlin/blob/v1.6.0/examples/src/main/kotlin/com/google/adk/kt/examples/live/LiveAgentDemo.kt)를 참고하세요.

라이브 에이전트 개념과 서버 설계에 대해 더 알아보려면, 동일한 러너 및 수명 주기 패턴을 Python 예제로 설명하는 다음 가이드를 참고하세요.

- [세션](/ko/live/sessions/)은 라이브 애플리케이션 수명 주기와 세션 재개를 다룹니다.
- [이벤트](/ko/live/events/)는 라이브 실행에서 반환되는 이벤트를 설명합니다.
- [커스텀 서버 구축](/ko/live/custom-server/)은 WebSocket 클라이언트를 라이브 에이전트 러너에 연결하는 방법을 안내합니다.
