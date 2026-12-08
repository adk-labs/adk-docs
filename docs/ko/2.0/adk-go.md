# ADK Go 2.0 릴리스

ADK Go 2.0은 정교한 AI 에이전트를 구축하기 위한 강력한 도구를 도입하여 에이전트를 더 뛰어난 제어력, 예측 가능성 및 신뢰성으로 까다로운 작업을 수행하도록 구조화할 수 있게 해줍니다. ADK Go 2.0에는 다음 핵심 기능이 포함되어 있습니다.

-   [**그래프 기반 워크플로**](/ko/graphs/#go): 작업이 라우팅되고 실행되는 방식을 더 세밀하게 제어할 수 있는 결정론적 에이전트 워크플로를 구축합니다.

-   [**동적 워크플로**](/ko/graphs/dynamic/#go):
    반복 루프 및 복잡한 의사결정 기반 분기를 포함한 더 복잡한 워크플로를
    코드 기반 로직으로 구축합니다.

-   [**협업 워크플로**](/ko/workflows/collaboration/#go):
    코디네이터 에이전트와 여러 서브에이전트가 함께 작동하는
    복잡한 에이전트 아키텍처를 구축합니다.

!!! tip "ADK Go v2.0.0 정식 릴리스 (GA)"

    ADK Go 2.0은 2026년 6월 30일 자로 정식 버전(GA)이 릴리스되었습니다.

지원되는 모든 언어에 걸친 ADK 2.0 개요는 [ADK 2.0 릴리스 페이지](/ko/2.0/)를 참조하세요.

## ADK Go 1.x와 2.x 호환성

ADK Go 2.0은 ADK Go 1.x 릴리스로 개발된 에이전트와 호환되도록 설계되었습니다. 그러나 ADK Go 1.x 프로젝트를 ADK Go 2.0으로 업그레이드하기 전에 알아두어야 할 호환성 파괴 변경 사항(breaking changes)이 몇 가지 있습니다.

!!! warning "주요 변경 사항: ADK Go 1.x에서 2.0으로의 비호환성"

    ADK Go v2.0.0에서 도입된 알려진 비호환성 및 주요 변경 사항이 몇 가지 있습니다. 업그레이드하기 전에 이러한 변경 사항을 검토하고 필요한 경우 완화 조치를 취하세요.

ADK Go 2.0 릴리스는 워크플로 런타임(Workflow Runtime)을 도입하여 ADK Go를 계층적 에이전트 실행기에서 그래프 기반 실행 엔진으로 전환합니다. 이 새 아키텍처에서 에이전트, 도구 및 함수는 워크플로 그래프 내의 개별 *노드(nodes)*로 평가됩니다. ADK Go 1.x에서 업그레이드하는 경우 다음 주요 변경 사항 및 마이그레이션 단계를 검토하세요.

### 모듈 임포트 경로

ADK Go 2.0은 새로운 메이저 버전 모듈 경로를 사용합니다. Go 소스 파일 및 `go.mod` 파일의 모든 임포트 경로를 업데이트해야 합니다.

*   **1.x 임포트 경로:** `google.golang.org/adk`
*   **2.0 임포트 경로:** `google.golang.org/adk/v2`

**마이그레이션 조치:** `go get google.golang.org/adk/v2`를 실행하고 소스 파일의 모든 임포트 문을 `google.golang.org/adk/...`에서 `google.golang.org/adk/v2/...`로 업데이트하세요.

### 에이전트 실행: 커스텀 에이전트

ADK Go 2.0에서 에이전트는 새로운 워크플로 그래프 엔진 내의 개별 *노드*로도 실행될 수 있습니다. 커스텀 에이전트는 1.x에서와 동일하게 작동합니다. `agent.New`에 `Run` 함수를 전달하면 ADK가 `agent.InvocationContext`와 함께 이를 호출하고 그 전후에 에이전트의 before 및 after 콜백을 실행합니다. `agent.Agent` 인터페이스는 동일한 `Run` 시그니처를 유지합니다.

**마이그레이션 조치:** 커스텀 에이전트를 생성하거나 등록하는 방식에는 변경 사항이 없습니다. `Run` 내부의 코드에는 여전히 위의 임포트 경로 변경 사항과 새로운 `session.NewEvent` 시그니처 등 이 페이지의 다른 변경 사항이 적용되어야 합니다. [커스텀 에이전트](/ko/agents/custom-agents/)를 참고하세요.

### 이벤트 생성: `session.NewEvent` 시그니처 변경

`session.NewEvent`는 이제 첫 번째 인자로 `context.Context`를 필요로 합니다.

```go
// Before (ADK Go 1.x)
ev := session.NewEvent(ctx.InvocationID())
// or
ev := session.NewEventWithContext(ctx, ctx.InvocationID())

// After (ADK Go 2.0)
ev := session.NewEvent(ctx, ctx.InvocationID())
```

이제 이벤트 ID와 타임스탬프는 `platform` 패키지를 통해 가져오므로, `ctx`에 설치된 시간 또는 UUID 공급자가 이를 제어합니다. 이를 통해 워크플로 엔진이 결정론적이고 재생 안전(replay-safe)한 이벤트를 생성할 수 있습니다. 기존의 컨텍스트 매개변수가 없는 형태와 임시 `NewEventWithContext` 헬퍼는 제거되었습니다.

**마이그레이션 조치:** 이미 범위 내에 있는 컨텍스트를 `session.NewEvent`의 첫 번째 인자로 전달하세요. 에이전트, 도구 또는 콜백의 `ctx`(`context.Context`를 임베드함), 요청 컨텍스트, 테스트의 `t.Context()` 등 어떤 `context.Context`든 사용할 수 있습니다. `NewEvent`를 호출하는 헬퍼가 아직 컨텍스트를 받지 않는다면 `ctx context.Context` 매개변수를 추가하고 호출자로부터 전달받도록 수정하세요. 호출 체인 중간에 새로운 `context.Background()`를 생성하는 것은 피하고, `main`, `init` 및 최상위 테스트 설정에서만 사용하세요.

### 이벤트 스키마 및 사용자 지정 세션 스토리지

ADK Go 2.0은 그래프 라우팅, 워크플로 상태 및 HITL 일시 중지를 지원하기 위해 핵심 ***Event*** 구조체에 5개의 새 필드를 추가합니다.

| Go 필드 | 직렬화된 이름 | 목적(용도) |
|---|---|---|
| `IsolationScope string` | `isolationScope` (`json:"isolationScope,omitempty"`) | LLM 프롬프트 히스토리에서 이 이벤트를 볼 수 있는 에이전트 컨텍스트를 제한합니다. |
| `Routes []string` | `routes` (`json:"routes,omitempty"`) | 조건부 엣지 디스패치를 구동하기 위해 노드에서 방출하는 라우팅 키입니다. |
| `RequestedInput *RequestInput` | `requestedInput` (`json:"requestedInput,omitempty"`) | 워크플로 노드가 사람의 입력을 위해 일시 중지됨을 나타냅니다. |
| `Output any` | `output` (`json:"output,omitempty"`) | 워크플로 노드의 일반 데이터 출력입니다. |
| `NodeInfo *NodeInfo` | `nodeInfo` (`json:"nodeInfo,omitempty"`) | 이벤트를 방출한 노드를 식별하는 워크플로 노드 메타데이터입니다. |

*   **사용자 지정 세션 스토리지:** 고정 스키마를 사용하는 자체 SQL 또는 NoSQL 데이터베이스에 세션을 저장하는 등 사용자 지정 `session.Service`를 구현한 경우, 5개의 새 필드를 모두 수용하도록 기본 데이터베이스 스키마를 업데이트해야 합니다. 고정 스키마의 1.x 데이터베이스 테이블에 2.0 ***Event***를 삽입하면 삽입 또는 역직렬화 오류가 발생합니다. *단, 사용자 지정 세션 서비스가 이벤트를 직렬화된 JSON 블롭(blob)으로 저장하는 경우에는 스키마를 업데이트할 필요가 없습니다.*

**마이그레이션 조치:** 위에 표시된 직렬화된 이름을 사용하여 모든 Event 페이로드에서 5개의 새 필드를 예상하고 저장하도록 데이터베이스 스키마 및 다운스트림 클라이언트 검증기를 업데이트하세요. v2.2.0 이전의 ADK Go 버전은 `Routes`, `RequestedInput`, `Output`을 Go 필드 이름으로 직렬화하므로, 해당 버전에서 저장한 이벤트는 해당 키를 사용합니다. ADK Go v2.2.0 이상에서도 이러한 이벤트를 계속 디코딩할 수 있습니다. Go 이외의 검증기 및 고정 스키마는 두 가지 형식을 모두 허용해야 합니다.

추가적인 ADK Go 1.0에서 ADK 2.0으로의 비호환성을 발견하면 [이슈 트래커](https://github.com/google/adk-go/issues/new?template=bug_report.md&labels=v2)를 통해 제보해 주세요.

### ADK Go 1.x 설치 {#install-go}

ADK Go 1.x를 계속 사용하고 싶고 아직 ADK Go 2.0으로 업그레이드할 준비가 되지 않은 경우 1.x 릴리스 라인으로 종속성을 고정하세요.

```shell
go get google.golang.org/adk@v1
```

## 다음 단계

ADK 2.0 기능으로 에이전트를 구축하기 위한 개발자 가이드를 읽어보세요.

-   [**그래프 기반 워크플로**](/ko/graphs/#go)
-   [**협업 에이전트**](/ko/workflows/collaboration/#go)
-   [**동적 워크플로**](/ko/graphs/dynamic/#go)

테스트 및 참고를 위해 다음 ADK Go 2.0 코드 샘플을 확인하세요.

-   [**모든 워크플로 에이전트 샘플**](https://github.com/google/adk-go/tree/main/examples/workflow)
-   [**협업 태스크 샘플**](https://github.com/google/adk-go/tree/main/examples/multiagent/collaboration)

ADK Go 2.0을 사용해 주셔서 감사합니다! [피드백](https://github.com/google/adk-go/issues/new)을 기다리겠습니다.
