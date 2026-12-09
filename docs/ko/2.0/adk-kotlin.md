# ADK Kotlin 2.0 릴리스

ADK Kotlin 2.0은 정교한 AI 에이전트를 구축하기 위한 강력한 도구를 도입하며, 더 뛰어난 제어력, 예측 가능성 및 신뢰성으로 까다로운 작업을 수행하도록 에이전트를 구조화할 수 있게 해줍니다. ADK Kotlin 2.0에는 다음과 같은 주요 기능이 포함되어 있습니다.

-   [**그래프 기반 워크플로**](/ko/graphs/#kotlin): 라우팅, 병렬 분기, 루프, 재시도 및 사용자 입력을 통해 에이전트, 도구 및 직접 작성한 Kotlin 함수를 연결하는 워크플로를 구축합니다.

-   [**동적 워크플로**](/ko/graphs/dynamic/#kotlin):
    노드에서 `Context.runNode`를 호출하여 반복 루프 및 복잡한 의사결정 기반 분기를 포함한 더 복잡한 워크플로를
    코드 기반 로직으로 구축합니다.

-   [**협업 워크플로**](/ko/workflows/collaboration/#kotlin):
    서브 에이전트의 `mode`를 `AgentMode.TASK` 또는 `AgentMode.SINGLE_TURN`으로 설정하여,
    코디네이터 에이전트와 여러 서브 에이전트가 함께 작동하는 복잡한 에이전트 아키텍처를 구축합니다.

-   [**라이브 워크플로**](/ko/live/get-started/streaming-kotlin/):
    단일 연결 및 이벤트 스트림을 통해 에이전트와 코드 노드를 단계별로 실행하면서
    하나의 실시간 대화 내에서 전체 워크플로를 실행합니다.

!!! tip "ADK Kotlin v2.0.0 GA 릴리스"

    ADK Kotlin 2.0은 2026년 12월 7일부로 정식 출시(GA)되었습니다.

지원되는 모든 언어의 ADK 2.0 개요는 [ADK 2.0 릴리스 페이지](/ko/2.0/)를 참고하세요.

## 워크플로 도입하기

워크플로는 에이전트와 동일한 `App`, 러너 및 웹 서버에서 실행됩니다. 앱의 진입점으로 워크플로를 사용하려면 `rootAgent` 대신 `rootNode`로 `App`에 전달하세요.

```kotlin
// Agent-rooted app, unchanged from 1.x.
val agentApp = App(appName = "assistant", rootAgent = assistant)

// Workflow-rooted app: pass the workflow as rootNode.
val pipeline = workflow("pipeline") {
  // Nodes can be LlmAgents, node<In, Out> functions, tools via asNode(), or nested workflows.
  chain(Start, triageAgent, lookupOrder, replyAgent)
}
val workflowApp = App(appName = "pipeline", rootNode = pipeline)

// Both run the same way: via runAsync, runLive, or the web server.
val runner = InMemoryRunner(app = workflowApp)
AdkDevServer(AdkServerConfig.inMemory(workflowApp)).start(wait = true)
```

Java에서는 `App.builder().appName("pipeline").rootNode(pipeline).build()`로 앱을 구성합니다. `LlmAgent` 역시 루트 노드로 사용할 수 있으며(`App(appName = "assistant", rootNode = assistant)`), 에이전트 중 `mode`를 설정한 에이전트 트리는 반드시 이 방식으로 루트를 지정해야 합니다.

## ADK Kotlin 1.x와 2.x의 호환성

ADK Kotlin 2.0은 ADK Kotlin 1.x 릴리스로 개발된 에이전트와 호환되도록 설계되었습니다. `App(appName = ..., rootAgent = agent)` 또는 `InMemoryRunner(agent)`로 구축된 에이전트 루트 앱은 2.0에서도 변경 없이 실행됩니다. 하위 호환성을 깨뜨리는 변경 사항(breaking changes)은 이전에 지원 중단(deprecated)되었거나 실험적(experimental)이었던 API와 `AdkServerConfig.inMemory(agent)`의 엄격해진 앱 이름 검증으로 제한됩니다.

!!! warning "주요 변경 사항: ADK Kotlin 1.x에서 2.0으로의 비호환성"

    ADK Kotlin v2.0.0에는 몇 가지 알려진 비호환성 및 주요 변경 사항이 도입되었습니다.
    업그레이드하기 전에 이러한 변경 사항을 검토하고 필요한 경우 완화 조치를 취하세요.

### 앱 로딩: `AgentLoader` 제거

ADK Kotlin 1.4.0부터 지원이 중단된 `AgentLoader`가 `SingleAgentLoader`, `MultiAgentLoader`, `AdkServerConfig.agentLoader`, `AdkServerConfig.Builder.agentLoader()`와 함께 제거되었습니다. 이제 `AdkServerConfig`는 첫 번째 생성자 매개변수로 null이 아닌 `appLoader`를 요구하며, 이를 생략하면 `Builder.build()`에서 `IllegalStateException`이 발생합니다.

```kotlin
// Before (ADK Kotlin 1.x)
val config = AdkServerConfig(
  agentLoader = SingleAgentLoader(agent),
  sessionService = sessionService,
  artifactService = artifactService,
)

// After (ADK Kotlin 2.0)
val config = AdkServerConfig(
  appLoader = InMemoryAppLoader(App(appName = agent.name, rootAgent = agent)),
  sessionService = sessionService,
  artifactService = artifactService,
)
```

**마이그레이션 조치:** `AppLoader`를 통해 앱을 제공하세요. `SingleAgentLoader(agent)` 또는 `MultiAgentLoader(...)`를 `InMemoryAppLoader(App(appName = agent.name, rootAgent = agent), ...)`로 교체합니다. ADK Kotlin 1.x에서는 각 에이전트를 해당 이름으로 제공했으므로, 유효하지 않은 앱 이름이 아닌 한(다음 섹션 참고) 앱의 URL과 저장된 세션을 유지하려면 그 이름을 `appName`으로 사용하세요. 커스텀 `AgentLoader` 구현체는 `listApps()`와 `App`을 반환하는 `loadApp(appName)`을 구현하는 `AppLoader`로 마이그레이션하세요.

### `AdkServerConfig.inMemory(agent)`의 앱 이름 검증

이제 `AdkServerConfig.inMemory(agent)` 메서드는 에이전트의 이름이 유효한 형식이 아닐 경우 `IllegalArgumentException`을 발생시킵니다. 앱 이름은 문자로 시작해야 하며 문자, 숫자, 밑줄(`_`) 또는 하이픈(`-`)만 포함할 수 있습니다.

**마이그레이션 조치:** 대신 유효한 이름을 가진 `App`을 전달하세요.

```kotlin
AdkServerConfig.inMemory(App(appName = "support_bot", rootAgent = agent))
```

### 세션 상태: `State.getREMOVED()` 제거

ADK Kotlin 1.6.0부터 지원이 중단되었던 `State.getREMOVED()` 메서드가 제거되었습니다.

**마이그레이션 조치:** Java에서는 `State.getREMOVED()`를 호출하는 대신 `State.REMOVED` 필드를 읽으세요.

### 옵트인(Opt-in) 어노테이션: `@ExperimentalWorkflowApi` 및 `@ExperimentalLiveApi` 제거

워크플로 및 라이브 API에는 더 이상 옵트인이 필요하지 않으며, `ExperimentalWorkflowApi` 및 `ExperimentalLiveApi` 어노테이션이 제거되었습니다. 남아 있는 참조는 컴파일 오류를 일으키거나 `-opt-in` 컴파일러 옵션에서 "unresolved marker" 경고를 발생시킵니다.

**마이그레이션 조치:** `@OptIn` 인자, 임포트, `-opt-in` 컴파일러 옵션을 포함하여 이 어노테이션에 대한 모든 참조를 제거하세요. `@ExperimentalClassifierApi`와 같은 다른 옵트인 마커는 그대로 유지됩니다.

### 워크플로 엣지: 엄격한 숫자 타입 일치

ADK Kotlin 1.x에서는 워크플로 API가 실험적 기능이었습니다. 2.0에서는 그래프 검증 시 `Int` 또는 `Long`과 같은 `INTEGER` 출력에서 `Double`과 같은 `NUMBER` 입력으로 연결되는 엣지를 거부합니다.

**마이그레이션 조치:** 생성 노드에서 값을 `Double`로 변환하거나, 수신 노드의 입력 타입을 `Any?`로 지정하세요.

ADK Kotlin 1.x에서 ADK 2.0으로 전환하는 과정에서 추가적인 비호환성을 발견하면 [이슈 트래커](https://github.com/google/adk-kotlin/issues/new)를 통해 제보해 주세요.

### ADK Kotlin 1.x 설치하기 {#install-kotlin}

ADK Kotlin 1.x를 계속 사용하고 싶거나 아직 ADK Kotlin 2.0으로 업그레이드할 준비가 되지 않았다면, `build.gradle.kts` 파일에서 종속성을 1.x 릴리스 라인으로 고정하세요.

```kotlin
dependencies {
    implementation("com.google.adk:google-adk-kotlin-core:1.7.0")
    ksp("com.google.adk:google-adk-kotlin-processor:1.7.0")
}
```

1.x 사용자는 2.x로 업그레이드하는 것을 권장합니다. 버그 수정의 1.x 브랜치 백포트는 요청이 있는 경우에만 검토됩니다. 수정을 요청하려면 버그를 설명하고 1.x로 포팅해 달라고 명시적으로 요청하는 [이슈를 등록](https://github.com/google/adk-kotlin/issues)해 주세요.

## 다음 단계

ADK 2.0 기능으로 에이전트를 구축하기 위한 개발자 가이드를 읽어보세요.

-   [**그래프 기반 워크플로**](/ko/graphs/#kotlin)

테스트 및 참고를 위해 다음 ADK Kotlin 2.0 코드 샘플을 확인해 보세요.

-   [**Kotlin 워크플로 샘플**](https://github.com/google/adk-kotlin/tree/main/examples/src/main/kotlin/com/google/adk/kt/examples/workflow)
-   [**Java 워크플로 샘플**](https://github.com/google/adk-kotlin/tree/main/examples/java/src/main/java/com/google/adk/kt/examples/workflow)
-   [**Spring Boot 샘플**](https://github.com/google/adk-kotlin/tree/main/examples/spring-boot)
-   [**라이브 워크플로 샘플**](https://github.com/google/adk-kotlin/blob/main/examples/src/main/kotlin/com/google/adk/kt/examples/live/LiveWorkflow.kt)

ADK Kotlin 2.0을 살펴봐 주셔서 감사합니다! 여러분의 [피드백](https://github.com/google/adk-kotlin/issues/new)을 기다립니다.
