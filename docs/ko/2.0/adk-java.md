# ADK Java 2.0 릴리스

ADK Java 2.0은 정교한 AI 에이전트를 구축하기 위한 강력한 도구를 도입하여 에이전트가 더 높은 제어력, 예측 가능성 및 신뢰성으로 까다로운 작업을 실행하도록 구조화할 수 있게 해줍니다. ADK Java 2.0은 ADK Java 1.x와 동일한 RxJava 기반 스택을 기반으로 구축되었으며 다음과 같은 주요 기능을 포함합니다.

-   [**그래프 기반 워크플로**](/ko/graphs/#java): 라우팅, 병렬 분기, 루프, 재시도 및 사용자 입력을 포함하여 에이전트, 도구 및 자체 Java 함수를 연결하는 워크플로를 구축합니다.

-   [**동적 워크플로**](/ko/graphs/dynamic/#java):
    노드에서 `Context.runNode`를 호출하여 반복 루프와 복잡한 의사결정 기반 분기를 포함하는 더 복잡한 워크플로를 코드 기반 로직으로 구축합니다.

-   [**협업 워크플로**](/ko/workflows/collaboration/#java):
    `LlmAgent.Builder.mode(...)`를 사용하여 서브에이전트의 모드를 `AgentMode.TASK` 또는 `AgentMode.SINGLE_TURN`으로 설정함으로써, 코디네이터 에이전트와 여러 서브에이전트가 함께 작동하는 복잡한 에이전트 아키텍처를 구축합니다.

!!! tip "ADK Java v2.0.0 정식(GA) 릴리스"

    ADK Java 2.0은 2026년 12월 14일 정식 버전(GA)으로 릴리스되었습니다.

지원되는 모든 언어에 걸친 ADK 2.0 개요는 [ADK 2.0 릴리스 페이지](/ko/2.0/)를 참조하세요.

## 워크플로 도입하기

워크플로는 에이전트와 동일한 `App`, 러너(runner) 및 웹 서버에서 실행됩니다. 워크플로는 동일한 `Runner`를 통해 실행되며, `runAsync`는 계속해서 `Flowable<Event>`를 반환합니다. 워크플로를 앱의 진입점으로 사용하려면 `rootAgent` 대신 `rootNode`로 `App`에 전달하세요.

```java
// Agent-rooted app, unchanged from 1.x.
App agentApp = App.builder().name("assistant").rootAgent(assistant).build();

// Workflow-rooted app: pass the workflow as rootNode.
Workflow pipeline =
    Workflow.builder()
        .name("pipeline")
        // Nodes can be LlmAgents, FunctionNodes, tools via ToolNodes.asNode(), or nested workflows.
        .edges(g -> g.fromStart().chain(triageAgent, lookupOrder, replyAgent))
        .build();
App workflowApp = App.builder().name("pipeline").rootNode(pipeline).build();

// Both run the same way: via runAsync or the web server.
Runner runner = Runner.builder().app(workflowApp).build();
```

`LlmAgent` 역시 루트 노드로 사용할 수 있으며(`App.builder().name("assistant").rootNode(assistant).build()`), 모드가 설정된 에이전트를 포함하는 모든 에이전트 트리는 이 방식으로 루트를 지정하거나 워크플로 내부에 배치해야 합니다.

## ADK Java 1.x와 2.x의 호환성

ADK Java 2.0은 ADK Java 1.x 릴리스로 개발된 에이전트와 호환되도록 설계되었습니다. `App.builder().name(...).rootAgent(agent)` 또는 `new InMemoryRunner(agent)`로 빌드된 것과 같은 에이전트 루트 앱은 2.0에서도 변경 없이 실행됩니다. 하위 호환성을 깨뜨리는 변경 사항은 이 릴리스에서 보안을 위해 강화된 기본값(파일 URI, 코드 실행, 에이전트 구성 및 개발 서버)으로 제한됩니다.

!!! warning "하위 호환성을 깨뜨리는 변경 사항: ADK Java 1.x에서 2.0으로의 비호환성"

    ADK Java v2.0.0에는 몇 가지 알려진 비호환성 및 하위 호환성을 깨뜨리는 변경 사항이 도입되었습니다. 업그레이드하기 전에 이러한 변경 사항을 검토하고 필요한 경우 완화 조치를 취하세요.

### 파일 URI: 기본적으로 차단됨

호출자 및 원격 에이전트에서 전달된 파일 URI는 기본적으로 더 이상 모델에 전달되지 않습니다. 호출자의 새 메시지, 라이브 콘텐츠 또는 A2A 피어에서 전달된 URI가 포함된 파일 파트는 이제 텍스트 플레이스홀더로 변환됩니다. 세션 자체의 아티팩트에 대한 참조는 계속 허용됩니다.

**마이그레이션 조치:** 신뢰할 수 있는 위치를 허용하려면 `App.Builder`, `Runner.Builder`, `AgentExecutorConfig.Builder` 또는 `RemoteA2AAgent.Builder`에서 `fileUriPolicy(FileUriPolicy.allowPrefixes("gs://my-bucket/"))`를 호출하세요. `gs`, `http` 및 `https` URI와 Gemini Files API 이름에 대한 이전 동작을 복원하려면, 모든 호출자와 원격 에이전트가 해당 에이전트 자체의 자격 증명을 사용할 수 있을 만큼 신뢰할 수 있는 경우에만 `FileUriPolicy.allowStandardUris()`를 사용하세요.

```java
App app =
    App.builder()
        .name("assistant")
        .rootAgent(assistant)
        .fileUriPolicy(FileUriPolicy.allowPrefixes("gs://my-bucket/"))
        .build();
```

### 코드 실행: `ContainerCodeExecutor` 엄격한 샌드박스

`ContainerCodeExecutor`는 이제 기본적으로 각 실행을 보안이 강화된 새로운 컨테이너에서 실행합니다. 컨테이너에는 네트워크 액세스가 없으며, 64 MiB `/tmp`를 갖춘 읽기 전용 루트 파일 시스템, 512 MiB 메모리, 128개 프로세스 제한, 60초 타임아웃이 적용되고 모든 Linux 기능(capabilities)이 제거됩니다. ADK Java 1.x에서는 여러 실행이 하나의 제한 없는 컨테이너를 공유했습니다.

**마이그레이션 조치:** 코드에 네트워크 액세스가 필요한 경우 `setNetworkEnabled(true)`를 호출하세요. 신뢰할 수 있는 코드에 한해 이전의 공유되고 제한 없는 컨테이너를 복원하려면 `setStrictSandbox(false)`를 호출하세요. 이렇게 하면 샌드박스 격리와 리소스 제한이 비활성화됩니다. `setNetworkEnabled(true)`를 사용하면 실행된 코드가 클라우드 메타데이터 서비스를 포함한 네트워크 엔드포인트에 접근할 수 있게 되므로 주의하세요.

### 에이전트 구성: `config_path`를 에이전트 디렉터리로 제한

YAML 에이전트 구성에서 `AgentTool` 및 `sub_agents`의 `config_path` 값은 이제 다음을 거부합니다.

*   에이전트 디렉터리 내부 경로를 포함한 절대 경로.
*   상위 디렉터리를 벗어나는 상대 경로.
*   Bazel runfiles 트리와 같이 대상이 상위 디렉터리 외부로 확인되는 심볼릭 링크.

ADK Java 1.x에서는 범위 내 절대 경로와 외부를 가리키는 심볼릭 링크가 경고 없이 로드되었습니다. 이제 범위 내의 심볼릭 링크된 구성 파일은 중첩된 상대 `config_path` 값도 심볼릭 링크 대상의 정규(canonical) 디렉터리를 기준으로 확인합니다.

**마이그레이션 조치:** 절대 `config_path` 값을 상위 구성 파일 기준의 상대 경로로 바꾸세요. 참조되는 YAML 파일과 모든 심볼릭 링크 대상은 에이전트 디렉터리 내부에 유지하세요.

### 개발 서버: 소스 디렉터리 및 상태 기본값

개발 서버는 두 가지 더 엄격한 기본값을 적용합니다.

*   **컴파일된 에이전트 로딩:** `adk.agents.confine-to-source-dir`가 이제 기본적으로 `true`로 설정되므로, `CompiledAgentLoader`는 심볼릭 링크 및 트리 외부 빌드 출력 디렉터리를 포함하여 실제 경로가 `source-dir` 외부에 있는 컴파일된 클래스 디렉터리를 건너뜁니다.
*   **범위 지정 상태(Scoped state):** HTTP 클라이언트는 더 이상 `app:` 또는 `user:` 상태를 설정할 수 없습니다.

**마이그레이션 조치:** 신뢰할 수 있는 개발 환경에서 `source-dir` 외부의 컴파일된 에이전트를 로드하려면 `adk.agents.confine-to-source-dir=false`를 설정하세요. `app:` 및 `user:` 상태는 HTTP 요청이 아닌 에이전트, 도구 또는 콜백 코드에서 설정하세요.

### 이벤트 스키마 및 커스텀 세션 스토리지

ADK Java 2.0은 워크플로와 재개 가능성(resumability)을 지원하기 위해 핵심 `Event` 및 `EventActions` 클래스에 필드를 추가합니다. 이벤트를 저장하는 권장 방법은 JSON 형식으로 저장하는 것입니다. `Event.toJson()`을 저장하고 `Event.fromJson(...)`으로 복원하세요. 기본 제공되는 `VertexAiSessionService`, `FirestoreSessionService` 및 `InMemorySessionService`는 업그레이드가 필요하지 않으며, 이벤트를 JSON으로 저장하는 커스텀 세션 서비스도 마찬가지입니다.

*   **커스텀 세션 스토리지:** 커스텀 `BaseSessionService`가 이벤트 필드를 컬럼이나 고정 레코드에 하나씩 복사하는 경우, 앱이 워크플로(`App.Builder.rootNode(...)`) 또는 재개 가능한 호출(`ResumabilityConfig`)을 실행할 때만 아래 필드가 필요합니다. 이러한 필드가 없으면 워크플로는 턴 간에 노드 출력과 라우팅 결정을 잃어버리고, 일시 중지된 워크플로는 재개되지 않고 처음부터 다시 시작됩니다.

워크플로 실행에 필요한 워크플로 및 노드 필드:

| 필드 | JSON (`Event.toJson()` 출력 기준) | 권장 컬럼 타입 | 목적 |
|---|---|---|---|
| `Event.output()` | `output`: 모든 JSON 값 | JSON, nullable | 노드가 후속 노드에 전달하는 값으로, `content`와 분리됩니다. |
| `Event.nodeInfo()` | `nodeInfo`: `path` (string), `outputFor` (string 목록, 비어 있으면 생략), `messageAsOutput` (boolean, `false`이면 생략)을 포함하는 객체 | JSON, nullable | 어떤 노드 실행이 이벤트를 발생시켰는지(`wf@1/a@1` 등)와 어떤 상위 노드가 해당 출력을 자신의 출력으로 사용하는지 나타냅니다. |
| `Event.isolationScope()` | `isolationScope`: string | Text, nullable | 이벤트가 속한 격리된 대화(예: 위임된 작업)입니다. 불투명(opaque) 값으로 취급하세요. |
| `EventActions.route()` | `actions.route`: string, integer 또는 boolean 목록 | JSON, nullable | 노드가 선택한 경로입니다. 빈 목록은 어떤 경로도 따르지 않겠다는 결정이며, 값이 없는 상태(absent)와 구분됩니다. |

`ResumabilityConfig`가 호출을 재개 가능으로 표시할 때만 필요한 재개 가능성 필드:

| 필드 | JSON (`Event.toJson()` 출력 기준) | 권장 컬럼 타입 | 목적 |
|---|---|---|---|
| `EventActions.agentState()` | `actions.agentState`: JSON 객체 | JSON, nullable | 에이전트 또는 워크플로의 체크포인트된 진행 상태입니다. 빈 객체는 체크포인트이며, 값이 없는 상태와 구분됩니다. |
| `EventActions.endOfAgent()` | `actions.endOfAgent`: boolean, `false`이면 생략 | Boolean, 기본값 `false` | 에이전트 또는 워크플로가 완료되었음을 표시합니다. |

**마이그레이션 조치:** 커스텀 스키마로 워크플로나 재개 가능성을 지원하려면 전체 이벤트를 JSON으로 저장하도록 전환하거나, `Event.toJson()`이 작성하는 것과 동일한 JSON 이름과 형태로 위 필드를 영구 저장하세요. 스키마가 이미 `event.actions().toJson()`과 같이 `actions`를 하나의 JSON 컬럼으로 저장하고 있다면, 해당 컬럼에 이미 `route`, `agentState` 및 `endOfAgent`가 포함됩니다. JSON 컬럼의 경우 PostgreSQL에서는 키 순서를 바꾸고 일부 부동소수점 숫자를 다시 쓰는 `JSONB` 대신 `JSON`을 사용하세요. MySQL 및 MariaDB에서는 `LONGTEXT`를 사용하고, 그 외 환경에서는 JSON을 담는 `TEXT`를 사용하세요. JSON 값은 작성된 그대로 저장하세요. 정수 경로를 `3.0`으로 다시 읽으면 파싱에 실패하므로 정수는 정수로 유지하고, 빈 목록과 빈 객체는 값이 없는 상태와 구분하여 유지하세요.

ADK Java 1.x에서 ADK 2.0으로의 추가 비호환성 문제를 발견한 경우 [이슈 트래커](https://github.com/google/adk-java/issues/new)를 통해 제보해 주세요.

### ADK Java 1.x 설치하기 {#install-java}

ADK Java 1.x를 계속 사용하고 싶고 아직 ADK Java 2.0으로 업그레이드할 준비가 되지 않았다면, 종속성을 1.x 릴리스 라인으로 고정하세요.

=== "Maven"

    ```xml
    <dependency>
        <groupId>com.google.adk</groupId>
        <artifactId>google-adk</artifactId>
        <version>1.16.0</version>
    </dependency>
    ```

=== "Gradle"

    ```groovy
    dependencies {
        implementation 'com.google.adk:google-adk:1.16.0'
    }
    ```

1.x 사용자는 2.x로 업그레이드하는 것을 권장합니다. 1.x 브랜치로의 버그 수정 백포트는 특정 버그에 대한 요청이 있을 때만 검토됩니다. 수정을 요청하려면 버그 내용과 영향을 받는 1.x 버전을 설명하여 [이슈를 등록](https://github.com/google/adk-java/issues)하세요.

## 다음 단계

ADK 2.0 기능으로 에이전트를 구축하기 위한 개발자 가이드를 읽어보세요.

-   [**그래프 기반 워크플로**](/ko/graphs/#java)
-   [**협업 에이전트**](/ko/workflows/collaboration/#java)
-   [**동적 워크플로**](/ko/graphs/dynamic/#java)

테스트와 아이디어를 위한 ADK Java 2.0 코드 샘플도 확인해 보세요.

-   [**워크플로 샘플**](https://github.com/google/adk-java/tree/main/examples/workflows)

ADK Java 2.0을 확인해 주셔서 감사합니다! 여러분의 [피드백](https://github.com/google/adk-java/issues/new)을 기다립니다.
