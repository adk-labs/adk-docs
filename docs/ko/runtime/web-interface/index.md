# 웹 인터페이스 사용

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v0.1.0</span><span class="lst-typescript">TypeScript v0.2.0</span><span class="lst-go">Go v0.1.0</span><span class="lst-java">Java v0.1.0</span><span class="lst-kotlin">Kotlin v0.1.0</span>
</div>

ADK 웹 인터페이스를 사용하면 브라우저에서 에이전트를 직접 테스트할 수 있습니다. 이 도구는 에이전트를 대화형으로 개발하고 디버깅하는 간단한 방법을 제공합니다.

![ADK Web Interface](../../assets/adk-web-dev-ui-chat.png)

!!! warning "주의: ADK Web은 개발 전용"

    ADK Web은 ***프로덕션 배포에서 사용하도록 설계되지 않았습니다***.
    ADK Web은 개발 및 디버깅 용도로만 사용해야 합니다.

ADK 웹 인터페이스의 주요 기능은 다음과 같습니다.

- **채팅 인터페이스**: 에이전트에 메시지를 보내고 실시간으로 응답 확인
- **세션 관리**: 세션 생성 및 전환
- **상태 점검**: 개발 중 세션 상태를 조회하고 수정
- **이벤트 기록**: 에이전트 실행 중 생성된 모든 이벤트 점검
- **Visual Builder**: 드래그 앤 드롭 워크플로 편집기와 AI 기반 어시스턴트로 에이전트를 시각적으로 설계(Python 전용, [자세히 알아보기](/ko/visual-builder/))

## 웹 인터페이스 시작

다음 명령을 사용하여 ADK 웹 인터페이스를 시작하세요.

=== "Python"

    ```shell
    adk web
    ```

=== "TypeScript"

    ```shell
    npx adk web
    ```

=== "Go"

    ADK Go에서는 웹 인터페이스가 독립 실행형 CLI 도구가 아닙니다. 대신 에이전트의 `main.go`에 런처를 직접 임베드하고 런타임에 인수를 전달합니다. `full.NewLauncher()` 헬퍼는 웹 서버, REST API, Web UI를 단일 바이너리로 묶어 제공합니다.

    ```go title="main.go"
    import (
        "google.golang.org/adk/v2/cmd/launcher"
        "google.golang.org/adk/v2/cmd/launcher/full"
    )

    func main() {
        // ... build your agent and config ...
        l := full.NewLauncher()
        if err := l.Execute(ctx, config, os.Args[1:]); err != nil {
            log.Fatalf("Run failed: %v\n\n%s", err, l.CommandLineSyntax())
        }
    }
    ```

    그런 다음 명령줄에서 `web`, `api`, `webui` 하위 명령을 전달하여 웹 인터페이스를 시작하세요.

    ```shell
    go run agent.go web api webui
    ```

=== "Java"

      ADK Java에서는 웹 인터페이스와 API 서버가 함께 번들됩니다.

    === "Maven"
        Maven을 사용해 ADK 웹 서버를 컴파일하고 실행합니다.
        ```console
        mvn compile exec:java \
         -Dexec.args="--adk.agents.source-dir=src/main/java/agents --server.port=8000"
        ```

    === "Gradle"
        Gradle을 사용할 경우 `build.gradle` 또는 `build.gradle.kts` 빌드 파일의 plugins 섹션에 다음 Java 플러그인이 있어야 합니다.

        ```groovy
        plugins {
            id('java')
            // other plugins
        }
        ```
        이후 빌드 파일의 최상위 레벨에 새 태스크를 생성합니다.

        ```groovy
        tasks.register('runADKWebServer', JavaExec) {
            dependsOn classes
            classpath = sourceSets.main.runtimeClasspath
            mainClass = 'com.google.adk.web.AdkWebServer'
            args '--adk.agents.source-dir=src/main/java/agents', '--server.port=8000'
        }
        ```

        마지막으로 명령줄에서 다음 명령을 실행합니다.
        ```console
        gradle runADKWebServer
        ```

=== "Kotlin"

    ADK Kotlin에서는 웹 인터페이스가 독립 실행형 CLI 도구가 아닙니다. [Kotlin 빠른 시작](/ko/get-started/kotlin/#run-with-web-interface)에 표시된 대로 `build.gradle.kts`에 `google-adk-kotlin-webserver` 의존성을 추가하고 `application` 플러그인을 구성하여 웹 진입점을 실행할 수 있습니다.

    ```kotlin title="WebMain.kt"
    package com.example.agent

    import com.google.adk.kt.webserver.AdkServerConfig
    import com.google.adk.kt.webserver.dev.AdkDevServer

    fun main() {
        // inMemory()는 에이전트 로더와 세션 및 아티팩트 서비스를 제공하며
        // 상태를 프로세스 내에 유지합니다.
        val server = AdkDevServer(AdkServerConfig.inMemory(HelloTimeAgent.rootAgent))

        println("Starting ADK dev server on http://localhost:8080")
        server.start(wait = true)
    }
    ```

    Gradle의 `-PmainClass` 속성으로 웹 진입점을 선택하여 명령줄에서 웹 서버를 실행합니다.

    ```console
    gradle run -PmainClass=com.example.agent.WebMainKt
    ```

## 일반 옵션

다음 표는 웹 인터페이스를 구성할 때 자주 사용하는 옵션을 보여줍니다.

=== "Python"

    | 옵션 | 설명 | 기본값 |
    |--------|-------------|---------|
    | `--port` | 서버 실행 포트 | `8000` |
    | `--host` | 호스트 바인딩 주소 | `127.0.0.1` |
    | `--session_service_uri` | 사용자 지정 세션 저장소 URI | `<agents_dir>/<agent>/.adk/session.db`에 위치한 에이전트별 SQLite |
    | `--artifact_service_uri` | 사용자 지정 아티팩트 저장소 URI | `<agents_dir>/<agent>/.adk/artifacts`에 위치한 에이전트별 디렉터리 |
    | `--reload/--no-reload` | 코드 변경 시 자동 리로드 활성화 | `true` |

=== "TypeScript"

    | 옵션 | 설명 | 기본값 |
    |--------|-------------|---------|
    | `--port` | 서버 실행 포트 | `8000` |
    | `--host` | 호스트 바인딩 주소 | `127.0.0.1` |
    | `--session_service_uri` | 사용자 지정 세션 저장소 URI | 인메모리 |
    | `--artifact_service_uri` | 사용자 지정 아티팩트 저장소 URI | 로컬 `.adk/artifacts` |
    | `--reload/--no-reload` | 코드 변경 시 자동 리로드 활성화 | `true` |

=== "Go"

    옵션은 `web`, `api`, `webui` 하위 명령으로 나뉩니다. 관련 하위 명령 키워드 뒤에 설정을 전달하세요.

    **`web` 하위 명령 플래그** (`web` 바로 뒤에 전달):

    | 옵션 | 설명 | 기본값 |
    |--------|-------------|---------|
    | `-host` | 호스트 바인딩 주소. 컨테이너 내부 등 모든 네트워크 인터페이스에서 수신 대기하려면 `0.0.0.0`을 사용하세요(ADK Go v2.5.0 이상. 이전 릴리스는 기본적으로 모든 인터페이스에서 수신 대기). | `127.0.0.1` |
    | `-port` | HTTP 서버 포트 | `8080` |
    | `-write-timeout` | HTTP 응답 쓰기 타임아웃 | `15s` |
    | `-read-timeout` | HTTP 요청 읽기 타임아웃 | `15s` |
    | `-idle-timeout` | Keep-alive 유휴 연결 타임아웃 | `60s` |
    | `-shutdown-timeout` | 정상 종료 대기 시간 | `15s` |
    | `-otel_to_cloud` | OpenTelemetry 데이터를 GCP로 내보내기 | `false` |
    | `-h2c` | 사전 지식(prior knowledge) 기반 평문 HTTP/2(h2c) 제공. 신뢰할 수 없는 네트워크에는 노출하지 마세요(ADK Go v2.2.0 이상). | `false` |
    | `-max_request_body_size` | 최대 요청 본문 크기(바이트 단위, ADK Go v2.5.0 이상). | 10 MiB |

    **`api` 하위 명령 플래그** (`api` 뒤에 전달):

    | 옵션 | 설명 | 기본값 |
    |--------|-------------|---------|
    | `-webui_address` | 브라우저에서 접근하는 ADK 웹 인터페이스의 CORS 허용 출처(origin). ADK Go v2.5.0 이상에서는 REST API가 그 외의 교차 출처(cross-origin) 브라우저 요청을 HTTP 403으로 거부합니다. `*` 값을 지정하면 모든 출처를 허용하고 이 검사 및 DNS 리바인딩 검사를 비활성화하므로, 외부에 공개된 서비스에서는 사용하지 마세요. | `localhost:8080` |
    | `-path_prefix` | REST API용 URL 경로 접두사 | `/api` |
    | `-sse-write-timeout` | SSE(스트리밍) 응답 타임아웃 | `120s` |
    | `-trace_capacity` | 유지할 최대 인메모리 트레이스 수 | `10000` |
    | `-include_debug_api` | 웹 인터페이스의 Traces 및 에이전트 구조 패널에 필요한 디버그 트레이스·에이전트 그래프 엔드포인트 제공. 프로덕션 환경에서는 활성화하지 마세요(ADK Go v2.3.0 이상). | `false` |

    ADK Go v2.5.0 이상에서는 `-host`와 `-webui_address` 설정이 REST API의 DNS 리바인딩 공격을 완화하는 데에도 사용됩니다. `-host`가 루프백(loopback) 주소인 경우, REST API는 `Host` 헤더가 루프백 주소도 아니고 `-webui_address`의 호스트도 아닌 요청을 HTTP 403으로 거부합니다.

    **`webui` 하위 명령 플래그** (`webui` 뒤에 전달):

    | 옵션 | 설명 | 기본값 |
    |--------|-------------|---------|
    | `-api_server_address` | 브라우저에서 본 REST API URL | `http://localhost:8080/api` |

=== "Kotlin"

    Kotlin 옵션은 `AdkServerConfig` 설정으로 구성합니다.

    **`AdkServerConfig` 속성:**

    | 속성 | 설명 | 기본값 |
    |----------|-------------|---------|
    | `port` | 서버 실행 포트 (`AdkServerConfig.DEFAULT_PORT`) | `8080` |
    | `host` | 호스트 바인딩 주소 (`AdkServerConfig.DEFAULT_HOST`) | `127.0.0.1` |
    | `sessionService` | 세션 저장소 구현체 (예: `InMemorySessionService`) | 필수 (`inMemory()`를 통한 `InMemorySessionService`) |
    | `artifactService` | 아티팩트 저장소 구현체 (예: `InMemoryArtifactService`) | 필수 (`inMemory()`를 통한 `InMemoryArtifactService`) |
    | `appLoader` | 제공할 `App` 인스턴스를 공급하는 로더 (예: `InMemoryAppLoader`) | 필수 (`inMemory()`를 통한 `InMemoryAppLoader`) |
    | `captureMessageContent` | Dev UI 트레이스 뷰에 표시할 수 있도록 텔레메트리 스팬에 프롬프트 및 응답 내용을 기록 (로컬 개발 전용) | `false` |
    | `webUiEnabled` | 개발 UI 마운트 여부. `adk.web.ui.enabled` JVM 시스템 속성(`true`/`false`)으로 재정의됨 | `AdkDevServer`에서는 `true` |
    | `allowOrigins` | 동일 출처 요청 외에 허용할 교차 출처(cross-origin) 브라우저 출처 (리터럴 출처, `"*"` 또는 `"regex:<pattern>"`). 신뢰할 수 있는 로컬 개발 환경 외에서는 `"*"` 사용을 지양하세요 | `emptyList()` |
    | `allowRemoteRequests` | 비루프백(non-loopback) 피어 및 프록시·터널링 요청 허용 여부. `AdkDevServer`는 `host`를 넓게 설정해도 기본적으로 원격 호출자를 거부합니다 | `AdkDevServer`에서는 `false` |

## 사용량 텔레메트리

ADK Web UI는 기능 채택을 이해하고 사용성 문제를 발견하며 전체적인 개발자 경험을 개선하기 위해 익명의 사용량 텔레메트리 데이터를 수집합니다. 데이터 수집은 명시적으로 활성화하도록 선택할 때까지 기본적으로 비활성화(OFF)되어 있습니다.

Web UI의 오른쪽 상단에 있는 사용자 아이콘인 사용자 설정(User Settings)으로 이동하여 언제든지 사용량 텔레메트리를 활성화하거나 비활성화할 수 있습니다. 이 설정은 시스템의 `~/.adk/config.json`에 로컬로 저장된 단일 기본 설정을 업데이트합니다. 필요한 경우 이 파일을 직접 편집하고 `telemetry` 속성을 `false`로 설정하여 데이터 수집을 수동으로 비활성화할 수 있습니다.

```json
{
  "telemetry": false
}
```

**수집되는 데이터**

활성화되면 Web UI 텔레메트리는 다음과 같은 표준 페이지 이벤트 및 기능 상호작용을 수집합니다.

- **표준 탐색**: 페이지 조회수, 세션 시작 및 활성 세션 지속 시간.
- **환경**: ADK 버전 및 런타임 언어.
- **기능 사용**: 빌더 모드 기능 사용, 에이전트 채팅 사용, 실행 추적(trace) 또는 이벤트 로그 뷰어 토글, 평가 세트(evaluation set) 생성, 에이전트 구조 그래프 뷰 클릭.

**수집되지 않는 데이터**

Web UI는 민감하거나 비공개 또는 개인 데이터를 일체 수집하지 않습니다.

- 에이전트 프롬프트, 시스템 지침 또는 LLM 응답 내용.
- 사용자 자격증명, 사용자 이름, API 키, OAuth 토큰 또는 비밀 정보.
- Google Cloud 프로젝트 ID 또는 Cloud 계정 세부정보.
- 개인 식별 정보(PII).
