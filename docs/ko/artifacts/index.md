# 아티팩트(Artifacts)

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v0.1.0</span><span class="lst-typescript">TypeScript v0.6.1</span><span class="lst-go">Go v0.1.0</span><span class="lst-java">Java v0.1.0</span><span class="lst-kotlin">Kotlin v0.1.0</span>
</div>

ADK에서 **아티팩트(Artifacts)**는 특정 사용자 상호작용 세션에 연결되거나 여러 세션에 걸쳐 사용자에게 영구적으로 연결되는, 이름과 버전이 지정된 바이너리 데이터를 관리하는 핵심 메커니즘입니다. 아티팩트를 사용하면 에이전트와 도구가 단순한 텍스트 문자열을 넘어 파일, 이미지, 오디오 및 기타 바이너리 형식을 활용한 풍부한 상호작용을 처리할 수 있습니다.

!!! Note
    기본 기능(primitive)에 대한 구체적인 매개변수나 메서드 이름은 SDK 언어에 따라 약간 다를 수 있습니다(예: Python의 `save_artifact`, Java의 `saveArtifact`). 자세한 내용은 각 언어별 API 문서를 참고하세요.

## 아티팩트란 무엇인가요?

*   **정의:** 아티팩트는 특정 범위(세션 또는 사용자) 내에서 고유한 `filename` 문자열로 식별되는 바이너리 데이터(예: 파일의 내용)입니다. 동일한 파일 이름으로 아티팩트를 저장할 때마다 새로운 버전이 생성됩니다.

*   **표현:** 아티팩트는 표준 `google.genai.types.Part` 객체를 사용하여 일관되게 표현됩니다. 핵심 데이터는 일반적으로 `Part`의 인라인 데이터 구조 내에 저장되며(`inline_data`를 통해 접근), 이 구조 자체에는 다음이 포함됩니다:
    *   `data`: 바이트(bytes) 형태의 원시 바이너리 콘텐츠.
    *   `mime_type`: 데이터의 유형을 나타내는 문자열 (예: `"image/png"`, `"application/pdf"`). 이는 나중에 데이터를 올바르게 해석하는 데 필수적입니다.

=== "Python"

    ```py
    # 아티팩트가 types.Part로 표현되는 방식의 예시
    import google.genai.types as types

    # 'image_bytes'에 PNG 이미지의 바이너리 데이터가 포함되어 있다고 가정
    image_bytes = b'\x89PNG\r\n\x1a\n...' # 실제 이미지 바이트를 위한 플레이스홀더

    image_artifact = types.Part(
        inline_data=types.Blob(
            mime_type="image/png",
            data=image_bytes
        )
    )

    # 편의 생성자를 사용할 수도 있습니다:
    # image_artifact_alt = types.Part.from_bytes(data=image_bytes, mime_type="image/png")

    print(f"아티팩트 MIME 타입: {image_artifact.inline_data.mime_type}")
    print(f"아티팩트 데이터 (첫 10 바이트): {image_artifact.inline_data.data[:10]}...")
    ```

=== "TypeScript"

    ```typescript
    import {createPartFromBase64, type Part} from '@google/genai';

    // 'imageBytes'에 PNG 이미지의 바이너리 데이터가 들어 있다고 가정합니다.
    const imageBytes = new Uint8Array([0x89, 0x50, 0x4e, 0x47, 0x0d, 0x0a, 0x1a, 0x0a]);

    // Node.js 환경에서는 Buffer.from(bytes).toString('base64')를 사용합니다.
    const imageArtifact: Part = createPartFromBase64(
      Buffer.from(imageBytes).toString('base64'),
      'image/png',
    );

    console.log(`아티팩트 MIME 타입: ${imageArtifact.inlineData?.mimeType}`);
    // 원시 바이트에 접근하려면 base64를 다시 디코딩해야 합니다.
    ```

=== "Go"

    ```go
	import (
		"log"

		"google.golang.org/genai"
	)

	--8<-- "examples/go/snippets/artifacts/main.go:representation"
    ```

=== "Java"

    ```java
    import com.google.genai.types.Part;
    import java.nio.charset.StandardCharsets;

    public class ArtifactExample {
        public static void main(String[] args) {
            // 'imageBytes'에 PNG 이미지의 바이너리 데이터가 포함되어 있다고 가정
            byte[] imageBytes = {(byte) 0x89, (byte) 0x50, (byte) 0x4E, (byte) 0x47, (byte) 0x0D, (byte) 0x0A, (byte) 0x1A, (byte) 0x0A, (byte) 0x01, (byte) 0x02}; // 실제 이미지 바이트를 위한 플레이스홀더

            // Part.fromBytes를 사용하여 이미지 아티팩트 생성
            Part imageArtifact = Part.fromBytes(imageBytes, "image/png");

            System.out.println("아티팩트 MIME 타입: " + imageArtifact.inlineData().get().mimeType().get());
            System.out.println(
                "아티팩트 데이터 (첫 10 바이트): "
                    + new String(imageArtifact.inlineData().get().data().get(), 0, 10, StandardCharsets.UTF_8)
                    + "...");
        }
    }
    ```

=== "Kotlin"

    ```kotlin
    --8<-- "examples/kotlin/snippets/artifacts/ArtifactExamples.kt:representation"
    ```

*   **영구 저장 및 관리:** 아티팩트는 에이전트나 세션 상태 내에 직접 저장되지 않습니다. 저장 및 조회는 전용 **아티팩트 서비스(Artifact Service)**(`google.adk.artifacts`에 정의된 `BaseArtifactService`의 구현체)에서 관리합니다. ADK는 다음과 같은 다양한 구현체를 제공합니다:
    *   테스트 또는 임시 저장을 위한 인메모리(in-memory) 서비스 (예: Python의 `InMemoryArtifactService`, `google.adk.artifacts.in_memory_artifact_service.py`에 정의됨).
    *   Google Cloud Storage (GCS)를 사용한 영구 저장 서비스 (예: Python의 `GcsArtifactService`, `google.adk.artifacts.gcs_artifact_service.py`에 정의됨).
    *   기본 디렉터리를 유일한 인수로 받는 Kotlin의 `FileArtifactService`와 같이 로컬 파일 시스템의 디렉터리에 아티팩트를 영구 저장하는 서비스.
    선택한 서비스 구현체는 데이터를 저장할 때 버전 관리를 자동으로 처리합니다.

## 왜 아티팩트를 사용해야 하나요?

세션 `state`는 작은 설정 정보나 대화 컨텍스트(문자열, 숫자, 불리언 또는 작은 딕셔너리/리스트 등)를 저장하는 데 적합하지만, 아티팩트는 바이너리 또는 대용량 데이터를 다루는 시나리오를 위해 설계되었습니다:

1.  **비텍스트 데이터 처리:** 에이전트 기능과 관련된 이미지, 오디오 클립, 비디오 스니펫, PDF, 스프레드시트 등 다양한 파일 형식을 손쉽게 저장하고 불러올 수 있습니다.
2.  **대용량 데이터 영구 저장:** 세션 상태는 일반적으로 대량의 데이터를 저장하는 데 최적화되어 있지 않습니다. 아티팩트는 세션 상태를 비대하게 만들지 않으면서 대용량 블롭(blob)을 영구 저장할 수 있는 전용 메커니즘을 제공합니다.
3.  **사용자 파일 관리:** 사용자가 파일을 업로드(아티팩트로 저장 가능)하고 에이전트가 생성한 파일을 조회하거나 다운로드(아티팩트에서 로드)할 수 있는 기능을 제공합니다.
4.  **출력 공유:** 도구나 에이전트가 바이너리 출력(예: PDF 보고서 또는 생성된 이미지)을 생성하여 `save_artifact`로 저장하고, 나중에 애플리케이션의 다른 부분이나 후속 세션에서도(사용자 네임스페이스를 사용하는 경우) 접근할 수 있도록 합니다.
5.  **바이너리 데이터 캐싱:** 계산 비용이 큰 바이너리 데이터 생성 작업(예: 복잡한 차트 이미지 렌더링)의 결과를 아티팩트로 저장하여 후속 요청에서 다시 생성하지 않도록 합니다.

요약하자면, 에이전트가 영구 저장, 버전 관리 또는 공유가 필요한 파일 형태의 바이너리 데이터를 다뤄야 할 때는 `ArtifactService`가 관리하는 아티팩트를 사용하는 것이 적합합니다.

## 일반적인 사용 사례

아티팩트는 ADK 애플리케이션 내에서 바이너리 데이터를 처리하는 유연한 방법을 제공합니다.

다음은 아티팩트가 유용하게 사용되는 일반적인 시나리오입니다:

* **생성된 보고서/파일:**
    * 도구나 에이전트가 보고서(예: PDF 분석, CSV 데이터 내보내기, 이미지 차트)를 생성합니다.

* **사용자 업로드 처리:**

    * 사용자가 프론트엔드 인터페이스를 통해 파일(예: 분석용 이미지, 요약용 문서)을 업로드합니다.

* **중간 바이너리 결과 저장:**

    * 에이전트가 복잡한 다단계 프로세스를 수행하며, 한 단계에서 중간 바이너리 데이터(예: 오디오 합성, 시뮬레이션 결과)를 생성합니다.

* **영구적인 사용자 데이터:**

    * 단순한 키-값 상태가 아닌 사용자별 설정이나 데이터를 저장합니다.

* **생성된 바이너리 콘텐츠 캐싱:**

    * 에이전트가 특정 입력을 기반으로 동일한 바이너리 출력(예: 회사 로고 이미지, 표준 오디오 인사말)을 자주 생성합니다.

## 핵심 개념

아티팩트를 이해하려면 몇 가지 핵심 구성 요소를 파악해야 합니다: 아티팩트를 관리하는 서비스, 데이터를 담는 데 사용되는 자료 구조, 그리고 아티팩트가 어떻게 식별되고 버전 관리되는지입니다.

### 아티팩트 서비스 (`BaseArtifactService`)

* **역할:** 아티팩트의 실제 저장 및 조회 로직을 담당하는 핵심 구성 요소입니다. 아티팩트를 *어떻게*, *어디에* 영구 저장할지 정의합니다.

* **인터페이스:** 추상 기본 클래스 `BaseArtifactService`에 의해 정의됩니다. 모든 구체적인 구현체는 다음을 위한 메서드를 제공해야 합니다:

    * `Save Artifact`: 아티팩트 데이터를 저장하고 할당된 버전 번호를 반환합니다.
    * `Load Artifact`: 아티팩트의 특정 버전(또는 최신 버전)을 불러옵니다.
    * `List Artifact keys`: 주어진 범위 내 아티팩트의 고유 파일 이름을 나열합니다.
    * `Delete Artifact`: 아티팩트를 삭제합니다(구현에 따라 모든 버전을 함께 삭제할 수도 있음).
    * `List versions`: 특정 아티팩트 파일 이름에 대해 사용 가능한 모든 버전 번호를 나열합니다.
    * `List artifact versions` 및 `Get artifact version`: Python에서는 아티팩트 페이로드가 아니라 버전 번호, 정규 URI(canonical URI), MIME 타입, 생성 시간 및 커스텀 메타데이터를 포함하는 `ArtifactVersion` 메타데이터를 반환합니다.

* **설정:** `Runner`를 초기화할 때 `InMemoryArtifactService`, `GcsArtifactService` 또는 Kotlin의 `FileArtifactService`와 같은 아티팩트 서비스의 인스턴스를 제공합니다. 그러면 `Runner`는 `InvocationContext`를 통해 이 서비스를 에이전트와 도구에서 사용할 수 있도록 합니다.

=== "Python"

    ```py
    from google.adk.runners import Runner
    from google.adk.artifacts import InMemoryArtifactService # 또는 GcsArtifactService
    from google.adk.agents import LlmAgent # 모든 에이전트
    from google.adk.sessions import InMemorySessionService

    # 예시: Runner에 아티팩트 서비스 설정하기
    my_agent = LlmAgent(name="artifact_user_agent", model="gemini-flash-latest")
    artifact_service = InMemoryArtifactService() # 구현체 선택
    session_service = InMemorySessionService()

    runner = Runner(
        agent=my_agent,
        app_name="my_artifact_app",
        session_service=session_service,
        artifact_service=artifact_service # 여기에 서비스 인스턴스 제공
    )
    # 이제 이 runner가 관리하는 실행 컨텍스트 내에서 아티팩트 메서드를 사용할 수 있습니다.
    ```

=== "TypeScript"

    ```typescript
    import {
      InMemoryArtifactService,
      InMemorySessionService,
      LlmAgent,
      Runner,
    } from '@google/adk';

    // 예시: Runner에 아티팩트 서비스 설정하기
    const myAgent = new LlmAgent({
      name: 'artifact_user_agent',
      model: 'gemini-flash-latest',
    });
    const artifactService = new InMemoryArtifactService();
    const sessionService = new InMemorySessionService();

    const runner = new Runner({
      agent: myAgent,
      appName: 'my_artifact_app',
      sessionService: sessionService,
      artifactService: artifactService,
    });
    // 이제 이 runner가 관리하는 실행 컨텍스트 내에서 아티팩트 메서드를 사용할 수 있습니다.
    ```

=== "Go"

    ```go
    import (
      "context"
      "log"

      "google.golang.org/adk/v2/agent/llmagent"
      "google.golang.org/adk/v2/artifact"
      "google.golang.org/adk/v2/model/gemini"
      "google.golang.org/adk/v2/runner"
      "google.golang.org/adk/v2/session"
      "google.golang.org/genai"
    )

    --8<-- "examples/go/snippets/artifacts/main.go:configure-runner"
    ```

=== "Java"

    ```java
    import com.google.adk.agents.LlmAgent;
    import com.google.adk.runner.Runner;
    import com.google.adk.sessions.InMemorySessionService;
    import com.google.adk.artifacts.InMemoryArtifactService;

    // 예시: Runner에 아티팩트 서비스 설정하기
    LlmAgent myAgent =  LlmAgent.builder()
      .name("artifact_user_agent")
      .model("gemini-flash-latest")
      .build();
    InMemoryArtifactService artifactService = new InMemoryArtifactService(); // 구현체 선택
    InMemorySessionService sessionService = new InMemorySessionService();

    Runner runner = new Runner(myAgent, "my_artifact_app", artifactService, sessionService); // 여기에 서비스 인스턴스 제공
    // 이제 이 runner가 관리하는 실행 컨텍스트 내에서 아티팩트 메서드를 사용할 수 있습니다.
    ```

=== "Kotlin"

    ```kotlin
    --8<-- "examples/kotlin/snippets/artifacts/ArtifactExamples.kt:configure_runner"
    ```

### 아티팩트 데이터

* **표준 표현:** 아티팩트 콘텐츠는 LLM 메시지의 파트를 표현할 때와 동일한 구조인 `google.genai.types.Part` 객체로 일관되게 표현됩니다.

* **핵심 속성 (`inline_data`):** 아티팩트에서 가장 중요한 속성은 `inline_data`이며, 다음 필드를 포함하는 `google.genai.types.Blob` 객체입니다:

    * `data` (`bytes`): 아티팩트의 원시 바이너리 콘텐츠.
    * `mime_type` (`str`): 바이너리 데이터의 특성을 설명하는 표준 MIME 타입 문자열(예: `'application/pdf'`, `'image/png'`, `'audio/mpeg'`). **이는 아티팩트를 로드할 때 올바르게 해석하는 데 매우 중요합니다.**

=== "Python"

    ```python
    import google.genai.types as types

    # 예시: 원시 바이트에서 아티팩트 Part 생성하기
    pdf_bytes = b'%PDF-1.4...' # 원시 PDF 데이터
    pdf_mime_type = "application/pdf"

    # 생성자 사용
    pdf_artifact_py = types.Part(
        inline_data=types.Blob(data=pdf_bytes, mime_type=pdf_mime_type)
    )

    # 편의 클래스 메서드 사용 (동일한 기능)
    pdf_artifact_alt_py = types.Part.from_bytes(data=pdf_bytes, mime_type=pdf_mime_type)

    print(f"생성된 파이썬 아티팩트의 MIME 타입: {pdf_artifact_py.inline_data.mime_type}")
    ```

=== "TypeScript"

    ```typescript
    import {createPartFromBase64, type Part} from '@google/genai';

    // 예시: 원시 바이트로부터 아티팩트 Part 생성하기
    const pdfBytes = new Uint8Array([0x25, 0x50, 0x44, 0x46, 0x2d, 0x31, 0x2e, 0x34]);
    const pdfMimeType = 'application/pdf';

    // Node.js 환경에서는 Buffer.from(bytes).toString('base64')를 사용합니다.
    const pdfArtifact: Part = createPartFromBase64(
      Buffer.from(pdfBytes).toString('base64'),
      pdfMimeType,
    );
    console.log(`생성된 TypeScript 아티팩트의 MIME 타입: ${pdfArtifact.inlineData?.mimeType}`);
    ```

=== "Go"

    ```go
	import (
		"log"
		"os"

		"google.golang.org/genai"
	)

	--8<-- "examples/go/snippets/artifacts/main.go:artifact-data"
    ```

=== "Java"

    ```java
    --8<-- "examples/java/snippets/src/main/java/artifacts/ArtifactDataExample.java:full_code"
    ```

=== "Kotlin"

    ```kotlin
    --8<-- "examples/kotlin/snippets/artifacts/ArtifactExamples.kt:artifact_data"
    ```

### 파일 이름(Filename)

* **식별자:** 특정 네임스페이스 내에서 아티팩트에 이름을 지정하고 조회하는 데 사용되는 문자열입니다.
* **고유성:** 파일 이름은 해당 범위(세션 또는 사용자 네임스페이스) 내에서 고유해야 합니다.
* **권장 사항:** 파일 확장자를 포함한 설명적인 이름을 사용하는 것이 좋습니다(예: `"monthly_report.pdf"`, `"user_avatar.jpg"`). 단, 실제 처리 동작은 확장자가 아니라 `mime_type`에 의해 결정됩니다.

### 버전 관리(Versioning)

* **자동 버전 관리:** 아티팩트 서비스는 버전 관리를 자동으로 처리합니다. `save_artifact`를 호출하면 서비스가 해당 파일 이름과 범위에 대해 사용 가능한 다음 버전 번호(일반적으로 0부터 시작하여 1씩 증가)를 결정합니다.
* **`save_artifact`의 반환값:** `save_artifact` 메서드는 새로 저장된 아티팩트에 할당된 정수 버전 번호를 반환합니다.
* **조회:**
  * `load_artifact(..., version=None)` (기본값): 아티팩트의 *최신* 버전을 불러옵니다.
  * `load_artifact(..., version=N)`: 특정 버전 `N`을 불러옵니다.
* **버전 목록 조회:** (컨텍스트가 아닌) 서비스의 `list_versions` 메서드를 사용하여 아티팩트의 모든 기존 버전 번호를 조회할 수 있습니다. ADK Go의 경우 `artifact.Service`에서 `Versions`를 호출하세요.

### 네임스페이스 (세션 vs. 사용자)

* **개념:** 아티팩트의 범위(scope)는 특정 세션으로 한정하거나, 애플리케이션 내 사용자의 모든 세션에 걸쳐 넓게 지정할 수 있습니다. 이 범위는 `filename` 형식에 따라 결정되며 `ArtifactService` 내부에서 처리됩니다.

* **기본값 (세션 범위):** `"report.pdf"`와 같은 일반 파일 이름을 사용하면 아티팩트는 특정 `app_name`, `user_id` *및* `session_id`와 연결되며, 해당 세션 컨텍스트 내에서만 접근할 수 있습니다.

* **사용자 범위 (`"user:"` 접두사):** `"user:profile.png"`처럼 파일 이름 앞에 `"user:"` 접두사를 붙이면 아티팩트는 `app_name`과 `user_id`에만 연결됩니다. 앱 내에서 해당 사용자에게 속한 *모든* 세션에서 접근하거나 업데이트할 수 있습니다.

* **목록 조회 동작:** Python에서는 세션 내에서 아티팩트를 나열할 때 세션 범위 파일 이름*과* 해당 사용자의 사용자 범위 파일 이름을 `"user:"` 접두사가 유지된 상태로 함께 반환합니다(예: `["summary.txt", "user:settings.json"]`).

=== "Python"

    ```python
    # 네임스페이스 차이를 설명하는 예시 (개념적)

    # 세션 특정 아티팩트 파일 이름
    session_report_filename = "summary.txt"

    # 사용자 특정 아티팩트 파일 이름
    user_config_filename = "user:settings.json"

    # context.save_artifact를 통해 'summary.txt'를 저장하면
    # 현재 app_name, user_id, session_id에 연결됩니다.

    # context.save_artifact를 통해 'user:settings.json'을 저장하면
    # ArtifactService 구현체는 "user:" 접두사를 인식하고
    # app_name과 user_id에 범위를 지정하여 해당 사용자의 모든 세션에서 접근할 수 있도록 해야 합니다.
    ```

=== "TypeScript"

    ```typescript
    // 네임스페이스 차이를 설명하는 예시 (개념적)

    // 세션 특정 아티팩트 파일 이름
    const sessionReportFilename = "summary.txt";

    // 사용자 특정 아티팩트 파일 이름
    const userConfigFilename = "user:settings.json";

    // context.saveArtifact를 통해 'summary.txt'를 저장하면 현재 appName, userId, sessionId에 연결됩니다.
    // context.saveArtifact를 통해 'user:settings.json'을 저장하면 ArtifactService 구현체는 "user:" 접두사를 인식하고
    // appName과 userId에 범위를 지정하여 해당 사용자의 모든 세션에서 접근할 수 있도록 합니다.
    ```

=== "Go"

    ```go
	import (
		"log"
	)

	--8<-- "examples/go/snippets/artifacts/main.go:namespacing"
    ```

=== "Java"

    ```java
    // 네임스페이스 차이를 설명하는 예시 (개념적)

    // 세션 특정 아티팩트 파일 이름
    String sessionReportFilename = "summary.txt";

    // 사용자 특정 아티팩트 파일 이름
    String userConfigFilename = "user:settings.json"; // "user:" 접두사가 핵심입니다

    // context.save_artifact를 통해 'summary.txt'를 저장하면
    // 현재 app_name, user_id, session_id에 연결됩니다.
    // artifactService.saveArtifact(appName, userId, sessionId1, sessionReportFilename, someData);

    // context.save_artifact를 통해 'user:settings.json'을 저장하면
    // ArtifactService 구현체는 "user:" 접두사를 인식하고
    // app_name과 user_id에 범위를 지정하여 해당 사용자의 모든 세션에서 접근할 수 있도록 해야 합니다.
    // artifactService.saveArtifact(appName, userId, sessionId1, userConfigFilename, someData);
    ```

=== "Kotlin"

    ```kotlin
    --8<-- "examples/kotlin/snippets/artifacts/ArtifactExamples.kt:namespacing"
    ```

이러한 핵심 개념들은 함께 작동하여 ADK 프레임워크 내에서 바이너리 데이터를 관리하기 위한 유연한 시스템을 제공합니다.

## 아티팩트와 상호작용하기 (컨텍스트 객체를 통해)

에이전트 로직(특히 콜백 또는 도구 내)에서 아티팩트와 상호작용하는 주요 방법은 `CallbackContext` 및 `ToolContext` 객체에서 제공하는 메서드를 통하는 것입니다. 이 메서드들은 `ArtifactService`가 관리하는 기본 스토리지 세부 정보를 추상화합니다.

*(참고: Python과 TypeScript에서는 `CallbackContext`와 `ToolContext`가 단일 `Context` 타입으로 통합되며, Python에서는 두 이름 모두 해당 타입의 별칭(alias)으로 계속 사용할 수 있습니다.)*

### 전제 조건: `ArtifactService` 설정

컨텍스트 객체를 통해 아티팩트 메서드를 사용하기 전에, `Runner`를 초기화할 때 **반드시** [`BaseArtifactService` 구현체](#available-implementations)의 인스턴스(예: [`InMemoryArtifactService`](#inmemoryartifactservice) 또는 [`GcsArtifactService`](#gcsartifactservice))를 제공해야 합니다.

=== "Python"

    Python에서는 `Runner`를 초기화할 때 이 인스턴스를 제공합니다.

    ```python
    from google.adk.runners import Runner
    from google.adk.artifacts import InMemoryArtifactService # 또는 GcsArtifactService
    from google.adk.agents import LlmAgent
    from google.adk.sessions import InMemorySessionService

    # 에이전트 정의
    agent = LlmAgent(name="my_agent", model="gemini-flash-latest")

    # 원하는 아티팩트 서비스 인스턴스화
    artifact_service = InMemoryArtifactService()

    # Runner에 제공
    runner = Runner(
        agent=agent,
        app_name="artifact_app",
        session_service=InMemorySessionService(),
        artifact_service=artifact_service # 서비스는 여기에 제공되어야 합니다
    )
    ```
    만약 `InvocationContext`에 `artifact_service`가 설정되어 있지 않으면(`Runner`에 전달되지 않은 경우), 컨텍스트 객체에서 `save_artifact`, `load_artifact` 또는 `list_artifacts`를 호출하면 `ValueError`가 발생합니다.

=== "TypeScript"

    ```typescript
    import {
      InMemoryArtifactService,
      InMemorySessionService,
      LlmAgent,
      Runner,
    } from '@google/adk';

    // 에이전트 정의
    const agent = new LlmAgent({
      name: 'my_agent',
      model: 'gemini-flash-latest',
    });

    // 원하는 아티팩트 서비스 인스턴스화
    const artifactService = new InMemoryArtifactService();

    // Runner에 제공
    const runner = new Runner({
      agent,
      appName: 'artifact_app',
      sessionService: new InMemorySessionService(),
      artifactService, // 서비스는 여기에 제공되어야 합니다
    });
    // artifactService가 구성되지 않으면 context 객체에서 artifact 메서드를 호출할 때 오류가 발생합니다.
    ```
    Java에서는 아티팩트 작업을 시도할 때 `ArtifactService` 인스턴스를 사용할 수 없는 경우(예: `null`), 애플리케이션 구조에 따라 일반적으로 `NullPointerException`이나 커스텀 오류가 발생합니다. 견고한 애플리케이션에서는 흔히 의존성 주입 프레임워크를 사용하여 서비스 라이프사이클을 관리하고 가용성을 보장합니다.

=== "Go"

    ```go
    import (
      "context"
      "log"

      "google.golang.org/adk/v2/agent/llmagent"
      "google.golang.org/adk/v2/artifact"
      "google.golang.org/adk/v2/model/gemini"
      "google.golang.org/adk/v2/runner"
      "google.golang.org/adk/v2/session"
      "google.golang.org/genai"
    )

    --8<-- "examples/go/snippets/artifacts/main.go:prerequisite"
    ```

=== "Java"

    Java에서는 `BaseArtifactService` 구현체를 인스턴스화한 다음, 아티팩트를 관리하는 애플리케이션 부분에서 접근할 수 있도록 해야 합니다. 이는 종종 의존성 주입을 통하거나 서비스 인스턴스를 명시적으로 전달하여 수행됩니다.

    ```java
    import com.google.adk.agents.LlmAgent;
    import com.google.adk.artifacts.InMemoryArtifactService; // 또는 GcsArtifactService
    import com.google.adk.runner.Runner;
    import com.google.adk.sessions.InMemorySessionService;

    public class SampleArtifactAgent {

      public static void main(String[] args) {

        // 에이전트 정의
        LlmAgent agent = LlmAgent.builder()
            .name("my_agent")
            .model("gemini-flash-latest")
            .build();

        // 원하는 아티팩트 서비스 인스턴스화
        InMemoryArtifactService artifactService = new InMemoryArtifactService();

        // Runner에 제공
        Runner runner = new Runner(agent,
            "APP_NAME",
            artifactService, // 서비스는 여기에 제공되어야 합니다
            new InMemorySessionService());

      }
    }
    ```

=== "Kotlin"

    Kotlin에서는 `Runner`를 초기화할 때 이 인스턴스를 제공합니다.

    ```kotlin
    --8<-- "examples/kotlin/snippets/artifacts/ArtifactExamples.kt:configure_runner"
    ```
    `artifactService`가 설정되지 않은 경우, 컨텍스트 객체에서 `saveArtifact`, `loadArtifact` 또는 `listArtifacts`를 호출하면 예외가 발생합니다.

### 메서드 접근

아티팩트 상호작용 메서드는 Go와 Java에서는 `CallbackContext`(에이전트 및 모델 콜백에 전달) 및 `ToolContext`(도구 콜백에 전달)의 인스턴스에서 직접 사용할 수 있으며, Python과 TypeScript에서는 통합된 `Context`에서 사용할 수 있습니다.

#### 아티팩트 저장하기

*   **코드 예시:**

    === "Python"

        ```python
        import google.genai.types as types
        from google.adk.agents.callback_context import CallbackContext # 또는 ToolContext

        async def save_generated_report_py(context: CallbackContext, report_bytes: bytes):
            """생성된 PDF 보고서 바이트를 아티팩트로 저장합니다."""
            report_artifact = types.Part.from_bytes(
                data=report_bytes,
                mime_type="application/pdf"
            )
            filename = "generated_report.pdf"

            try:
                version = await context.save_artifact(filename=filename, artifact=report_artifact)
                print(f"파이썬 아티팩트 '{filename}'을(를) 버전 {version}(으)로 성공적으로 저장했습니다.")
                # 이 콜백 이후에 생성된 이벤트에는 다음이 포함됩니다:
                # event.actions.artifact_delta == {"generated_report.pdf": version}
            except ValueError as e:
                print(f"파이썬 아티팩트 저장 오류: {e}. Runner에 ArtifactService가 설정되었나요?")
            except Exception as e:
                # 잠재적인 스토리지 오류 처리 (예: GCS 권한)
                print(f"파이썬 아티팩트 저장 중 예기치 않은 오류가 발생했습니다: {e}")

        # --- 사용 예시 개념 (Python) ---
        # async def main_py():
        #   callback_context: CallbackContext = ... # 컨텍스트 획득
        #   report_data = b'...' # PDF 바이트를 담고 있다고 가정
        #   await save_generated_report_py(callback_context, report_data)
        ```

    === "TypeScript"

        ```typescript
        import {Context} from '@google/adk';
        import {createPartFromBase64, type Part} from '@google/genai';

        async function saveGeneratedReport(context: Context, reportBytes: Uint8Array): Promise<void> {
          /** 생성된 PDF 보고서 바이트를 아티팩트로 저장합니다. */
          const reportArtifact: Part = createPartFromBase64(
            Buffer.from(reportBytes).toString('base64'),
            'application/pdf',
          );

          const filename = 'generated_report.pdf';

          try {
            const version = await context.saveArtifact(filename, reportArtifact);
            console.log(`TypeScript 아티팩트 '${filename}'을(를) 버전 ${version}(으)로 성공적으로 저장했습니다.`);
          } catch (e: any) {
            console.error(
              `TypeScript 아티팩트 저장 오류: ${e.message}. Runner에 ArtifactService가 설정되었나요?`,
            );
          }
        }
        ```

    === "Go"

        ```go
        import (
          "log"

          "google.golang.org/adk/v2/agent"
          "google.golang.org/adk/v2/model"
          "google.golang.org/genai"
        )

        --8<-- "examples/go/snippets/artifacts/main.go:saving-artifacts"
        ```

    === "Java"

        ```java
        import com.google.adk.agents.CallbackContext;
        import com.google.adk.artifacts.BaseArtifactService;
        import com.google.adk.artifacts.InMemoryArtifactService;
        import com.google.genai.types.Part;
        import java.nio.charset.StandardCharsets;

        public class SaveArtifactExample {

        public void saveGeneratedReport(CallbackContext callbackContext, byte[] reportBytes) {
        // 생성된 PDF 보고서 바이트를 아티팩트로 저장합니다.
        Part reportArtifact = Part.fromBytes(reportBytes, "application/pdf");
        String filename = "generatedReport.pdf";

            callbackContext.saveArtifact(filename, reportArtifact);
            System.out.println("자바 아티팩트 '" + filename + "'을(를) 성공적으로 저장했습니다.");
            // 이 콜백 이후에 생성된 이벤트에는 다음이 포함됩니다:
            // event().actions().artifactDelta == {"generated_report.pdf": version}
        }

        // --- 사용 예시 개념 (Java) ---
        public static void main(String[] args) {
            BaseArtifactService service = new InMemoryArtifactService(); // 또는 GcsArtifactService
            SaveArtifactExample myTool = new SaveArtifactExample();
            byte[] reportData = "...".getBytes(StandardCharsets.UTF_8); // PDF 바이트
            CallbackContext callbackContext; // ... 앱에서 콜백 컨텍스트 획득
            myTool.saveGeneratedReport(callbackContext, reportData);
            // 비동기 특성으로 인해 실제 앱에서는 프로그램이 완료를 기다리거나 처리하도록 해야 합니다.
          }
        }
        ```

    === "Kotlin"

        Kotlin에서는 `ToolContext`(또는 `invocationContext`를 통해 `CallbackContext`)에서 `ArtifactService`에 접근하여 아티팩트를 저장합니다.

        ```kotlin
        --8<-- "examples/kotlin/snippets/artifacts/ArtifactExamples.kt:interaction_save"
        ```

#### 아티팩트 로드하기

*   **코드 예시:**

    === "Python"

        ```python
        import google.genai.types as types
        from google.adk.agents.callback_context import CallbackContext # 또는 ToolContext

        async def process_latest_report_py(context: CallbackContext):
            """최신 보고서 아티팩트를 로드하고 데이터를 처리합니다."""
            filename = "generated_report.pdf"
            try:
                # 최신 버전 로드
                report_artifact = await context.load_artifact(filename=filename)

                if report_artifact and report_artifact.inline_data:
                    print(f"최신 파이썬 아티팩트 '{filename}'을(를) 성공적으로 로드했습니다.")
                    print(f"MIME 타입: {report_artifact.inline_data.mime_type}")
                    # report_artifact.inline_data.data (바이트) 처리
                    pdf_bytes = report_artifact.inline_data.data
                    print(f"보고서 크기: {len(pdf_bytes)} 바이트.")
                    # ... 추가 처리 ...
                else:
                    print(f"파이썬 아티팩트 '{filename}'을(를) 찾을 수 없습니다.")

                # 예시: 특정 버전 로드 (버전 0이 존재하는 경우)
                # specific_version_artifact = await context.load_artifact(filename=filename, version=0)
                # if specific_version_artifact:
                #     print(f"'{filename}'의 버전 0을 로드했습니다.")

            except ValueError as e:
                print(f"파이썬 아티팩트 로드 오류: {e}. ArtifactService가 설정되었나요?")
            except Exception as e:
                # 잠재적인 스토리지 오류 처리
                print(f"파이썬 아티팩트 로드 중 예기치 않은 오류가 발생했습니다: {e}")

        # --- 사용 예시 개념 (Python) ---
        # async def main_py():
        #   callback_context: CallbackContext = ... # 컨텍스트 획득
        #   await process_latest_report_py(callback_context)
        ```

    === "TypeScript"

        ```typescript
        import {Context} from '@google/adk';

        async function processLatestReport(context: Context): Promise<void> {
          /** 최신 보고서 아티팩트를 로드하고 데이터를 처리합니다. */
          const filename = 'generated_report.pdf';
          try {
            // 최신 버전 로드
            const reportArtifact = await context.loadArtifact(filename);

            if (reportArtifact?.inlineData) {
              console.log(`최신 TypeScript 아티팩트 '${filename}'을(를) 성공적으로 로드했습니다.`);
              console.log(`MIME 타입: ${reportArtifact.inlineData.mimeType}`);
              // reportArtifact.inlineData.data(base64 문자열) 처리
              const pdfData = Buffer.from(reportArtifact.inlineData.data || '', 'base64');
              console.log(`보고서 크기: ${pdfData.length} 바이트.`);
              // ... 추가 처리 ...
            } else {
              console.log(`TypeScript 아티팩트 '${filename}'을(를) 찾을 수 없습니다.`);
            }
          } catch (e: any) {
            console.error(
              `TypeScript 아티팩트 로드 오류: ${e.message}. ArtifactService가 설정되었나요?`,
            );
          }
        }
        ```

    === "Go"

        ```go
        import (
          "log"

          "google.golang.org/adk/v2/agent"
          "google.golang.org/adk/v2/model"
        )

        --8<-- "examples/go/snippets/artifacts/main.go:loading-artifacts"
        ```

    === "Java"

        ```java
        import com.google.adk.artifacts.BaseArtifactService;
        import com.google.genai.types.Part;
        import io.reactivex.rxjava3.core.MaybeObserver;
        import io.reactivex.rxjava3.disposables.Disposable;
        import java.util.Optional;

        public class MyArtifactLoaderService {

            private final BaseArtifactService artifactService;
            private final String appName;

            public MyArtifactLoaderService(BaseArtifactService artifactService, String appName) {
                this.artifactService = artifactService;
                this.appName = appName;
            }

            public void processLatestReportJava(String userId, String sessionId, String filename) {
                // 버전에 Optional.empty()를 전달하여 최신 버전 로드
                artifactService
                        .loadArtifact(appName, userId, sessionId, filename)
                        .subscribe(
                                new MaybeObserver<Part>() {
                                    @Override
                                    public void onSubscribe(Disposable d) {
                                        // 선택 사항: 구독 처리
                                    }

                                    @Override
                                    public void onSuccess(Part reportArtifact) {
                                        System.out.println(
                                                "최신 자바 아티팩트 '" + filename + "'을(를) 성공적으로 로드했습니다.");
                                        reportArtifact
                                                .inlineData()
                                                .ifPresent(
                                                        blob -> {
                                                            System.out.println(
                                                                    "MIME 타입: " + blob.mimeType().orElse("N/A"));
                                                            byte[] pdfBytes = blob.data().orElse(new byte[0]);
                                                            System.out.println("보고서 크기: " + pdfBytes.length + " 바이트.");
                                                            // ... pdfBytes 추가 처리 ...
                                                        });
                                    }

                                    @Override
                                    public void onError(Throwable e) {
                                        // 잠재적인 스토리지 오류 또는 기타 예외 처리
                                        System.err.println(
                                                "자바 아티팩트 '"
                                                        + filename
                                                        + "' 로드 중 오류 발생: "
                                                        + e.getMessage());
                                    }

                                    @Override
                                    public void onComplete() {
                                        // 아티팩트(최신 버전)를 찾을 수 없을 때 호출됨
                                        System.out.println("자바 아티팩트 '" + filename + "'을(를) 찾을 수 없습니다.");
                                    }
                                });

                // 예시: 특정 버전 로드 (예: 버전 0)
                /*
                artifactService.loadArtifact(appName, userId, sessionId, filename, 0)
                    .subscribe(part -> {
                        System.out.println("자바 아티팩트 '" + filename + "'의 버전 0을 로드했습니다.");
                    }, throwable -> {
                        System.err.println("'" + filename + "'의 버전 0 로드 중 오류: " + throwable.getMessage());
                    }, () -> {
                        System.out.println("자바 아티팩트 '" + filename + "'의 버전 0을 찾을 수 없습니다.");
                    });
                */
            }

            // --- 사용 예시 개념 (Java) ---
            public static void main(String[] args) {
                // BaseArtifactService service = new InMemoryArtifactService(); // 또는 GcsArtifactService
                // MyArtifactLoaderService loader = new MyArtifactLoaderService(service, "myJavaApp");
                // loader.processLatestReportJava("user123", "sessionABC", "java_report.pdf");
                // 비동기 특성으로 인해 실제 앱에서는 프로그램이 완료를 기다리거나 처리하도록 해야 합니다.
            }
        }
        ```

    === "Kotlin"

        Kotlin에서는 `context.loadArtifact(name)`을 사용하여 `ToolContext`(또는 `CallbackContext`)에서 직접 아티팩트를 로드할 수 있습니다.

        ```kotlin
        --8<-- "examples/kotlin/snippets/artifacts/ArtifactExamples.kt:interaction_load"
        ```

#### `LoadArtifactsTool` 사용하기

모델이 답변하기 전에 어떤 사용 가능한 아티팩트를 로드할지 직접 결정해야 할 때
`LoadArtifactsTool`을 추가할 수 있습니다. 사용자가 업로드한 파일이나, 대화
컨텍스트에 보관하지 않고 아티팩트로 저장한 큰 생성 출력에 대해 후속 질문을
할 때 유용합니다.

`LoadArtifactsTool`은 모델 지침에 사용 가능한 아티팩트를 나열합니다. 모델이
`load_artifacts` 도구를 호출하면 ADK는 선택한 아티팩트 내용을 해당 요청에
임시로 추가하여, 모델이 파일 내용을 컨텍스트로 삼아 답변할 수 있게 합니다.
로드된 아티팩트 내용은 세션 기록에 영구 저장되지 않으므로, 이후 턴에서 같은
아티팩트가 다시 필요하면 모델이 도구를 다시 호출해야 합니다.

=== "Python"

    ```python
    from google.adk.agents import LlmAgent
    from google.adk.tools.load_artifacts_tool import LoadArtifactsTool

    root_agent = LlmAgent(
        name="artifact_reader",
        model="gemini-flash-latest",
        instruction=(
            "Answer questions about available user files. "
            "Call load_artifacts before answering when you need file contents."
        ),
        tools=[
            LoadArtifactsTool(),
        ],
    )
    ```

    이 에이전트의 `Runner`에 `artifact_service`가 구성되어 있는지 확인하세요.
    그렇지 않으면 아티팩트 목록 조회와 로드가 실패합니다. 아티팩트에 사람이
    읽기 쉬운 요약이 필요하다면 `LoadArtifactsTool`을 서브클래싱하고, 선택한
    아티팩트 내용을 로드하기 전에 요청 지침을 맞춤설정하세요.

    **스프레드시트 아티팩트 파싱 (Python 전용):**

    기본적으로 스프레드시트 파일(`.xlsx`, `.xls`)은 모델이 인라인으로 직접 읽을 수 없습니다. Python에서는 `enable_spreadsheet_parsing=True`를 설정하여 Markdown 테이블로 파싱할 수 있습니다:

    ```python
    tools=[
        LoadArtifactsTool(enable_spreadsheet_parsing=True),
    ]
    ```

    - 각 시트는 시트 제목 아래에 별도의 Markdown 테이블로 렌더링됩니다.
    - 컨텍스트 윈도우 한도를 초과하지 않도록 테이블 출력은 시트당 처음 100행으로 제한됩니다.

=== "Go"

    ```go
    import (
      "google.golang.org/adk/v2/agent/llmagent"
      "google.golang.org/adk/v2/tool"
      "google.golang.org/adk/v2/tool/loadartifactstool"
    )

    agent, err := llmagent.New(llmagent.Config{
        Name:        "artifact_reader",
        Model:       model,
        Instruction: "Answer questions about available user files. " +
            "When user asks about artifacts, load them and describe them.",
        Tools: []tool.Tool{
            loadartifactstool.New(),
        },
    })
    ```

    이 에이전트의 `runner.Config`에 `ArtifactService`가 포함되어 있는지
    확인하세요. 그렇지 않으면 아티팩트 목록 조회와 로드가 실패합니다.

=== "Java"

    ```java
    import com.google.adk.agents.LlmAgent;
    import com.google.adk.tools.LoadArtifactsTool;

    LlmAgent rootAgent =
        LlmAgent.builder()
            .name("artifact_reader")
            .model("gemini-flash-latest")
            .instruction(
                "Answer questions about available user files. "
                    + "Call load_artifacts before answering when you need file contents.")
            .tools(LoadArtifactsTool.INSTANCE)
            .build();
    ```

    이 에이전트의 `Runner`에 `artifactService`가 설정되어 있는지 확인하세요.
    그렇지 않으면 아티팩트 목록 조회와 로드가 실패합니다.

=== "Kotlin"

    ```kotlin
    --8<-- "examples/kotlin/snippets/artifacts/ArtifactExamples.kt:load_artifacts_tool"
    ```

    이 에이전트의 `Runner`에 `artifactService`가 설정되어 있는지 확인하세요. 그렇지 않으면 아티팩트 목록 조회와 로드가 실패합니다.

#### 아티팩트 파일 이름 목록 조회하기

*   **코드 예시:**

    === "Python"

        ```python
        from google.adk.tools.tool_context import ToolContext

        async def list_user_files_py(tool_context: ToolContext) -> str:
            """사용 가능한 아티팩트 목록을 조회하는 도구입니다."""
            try:
                available_files = await tool_context.list_artifacts()
                if not available_files:
                    return "저장된 아티팩트가 없습니다."
                else:
                    # 사용자/LLM을 위해 목록 형식 지정
                    file_list_str = "\n".join([f"- {fname}" for fname in available_files])
                    return f"사용 가능한 파이썬 아티팩트는 다음과 같습니다:\n{file_list_str}"
            except ValueError as e:
                print(f"파이썬 아티팩트 목록 조회 오류: {e}. ArtifactService가 설정되었나요?")
                return "오류: 파이썬 아티팩트 목록을 조회할 수 없습니다."
            except Exception as e:
                print(f"파이썬 아티팩트 목록 조회 중 예기치 않은 오류가 발생했습니다: {e}")
                return "오류: 파이썬 아티팩트 목록 조회 중 예기치 않은 오류가 발생했습니다."

        # 이 함수는 일반적으로 FunctionTool로 래핑됩니다.
        # from google.adk.tools import FunctionTool
        # list_files_tool = FunctionTool(func=list_user_files_py)
        ```

    === "TypeScript"

        ```typescript
        import {Context} from '@google/adk';

        async function listUserFiles(context: Context): Promise<string> {
          /** 사용 가능한 아티팩트 목록을 조회하는 도구입니다. */
          try {
            const availableFiles = await context.listArtifacts();
            if (!availableFiles || availableFiles.length === 0) {
              return '저장된 아티팩트가 없습니다.';
            } else {
              const fileListStr = availableFiles.map((fname) => `- ${fname}`).join('\n');
              return `사용 가능한 TypeScript 아티팩트는 다음과 같습니다:\n${fileListStr}`;
            }
          } catch (e: any) {
            console.error(
              `TypeScript 아티팩트 목록 조회 오류: ${e.message}. ArtifactService가 설정되었나요?`,
            );
            return '오류: TypeScript 아티팩트 목록을 조회할 수 없습니다.';
          }
        }
        ```

    === "Go"

        ```go
        import (
          "fmt"
          "log"
          "strings"

          "google.golang.org/adk/v2/agent"
          "google.golang.org/adk/v2/model"
          "google.golang.org/genai"
        )

        --8<-- "examples/go/snippets/artifacts/main.go:listing-artifacts"
        ```

    === "Java"

        ```java
        import com.google.adk.artifacts.BaseArtifactService;
        import com.google.adk.artifacts.ListArtifactsResponse;
        import com.google.common.collect.ImmutableList;
        import io.reactivex.rxjava3.core.SingleObserver;
        import io.reactivex.rxjava3.disposables.Disposable;

        public class MyArtifactListerService {

            private final BaseArtifactService artifactService;
            private final String appName;

            public MyArtifactListerService(BaseArtifactService artifactService, String appName) {
                this.artifactService = artifactService;
                this.appName = appName;
            }

            // 도구나 에이전트 로직에 의해 호출될 수 있는 예시 메서드
            public void listUserFilesJava(String userId, String sessionId) {
                artifactService
                        .listArtifactKeys(appName, userId, sessionId)
                        .subscribe(
                                new SingleObserver<ListArtifactsResponse>() {
                                    @Override
                                    public void onSubscribe(Disposable d) {
                                        // 선택 사항: 구독 처리
                                    }

                                    @Override
                                    public void onSuccess(ListArtifactsResponse response) {
                                        ImmutableList<String> availableFiles = response.filenames();
                                        if (availableFiles.isEmpty()) {
                                            System.out.println(
                                                    "사용자 "
                                                            + userId
                                                            + " (세션 "
                                                            + sessionId
                                                            + ") 에는 저장된 자바 아티팩트가 없습니다.");
                                        } else {
                                            StringBuilder fileListStr =
                                                    new StringBuilder(
                                                            "사용자 "
                                                                    + userId
                                                                    + " (세션 "
                                                                    + sessionId
                                                                    + ") 의 사용 가능한 자바 아티팩트는 다음과 같습니다:\n");
                                            for (String fname : availableFiles) {
                                                fileListStr.append("- ").append(fname).append("\n");
                                            }
                                            System.out.println(fileListStr.toString());
                                        }
                                    }

                                    @Override
                                    public void onError(Throwable e) {
                                        System.err.println(
                                                "사용자 "
                                                        + userId
                                                        + " (세션 "
                                                        + sessionId
                                                        + ") 의 자바 아티팩트 목록 조회 오류: "
                                                        + e.getMessage());
                                        // 실제 애플리케이션에서는 사용자/LLM에게 오류 메시지를 반환할 수 있습니다.
                                    }
                                });
            }

            // --- 사용 예시 개념 (Java) ---
            public static void main(String[] args) {
                // BaseArtifactService service = new InMemoryArtifactService(); // 또는 GcsArtifactService
                // MyArtifactListerService lister = new MyArtifactListerService(service, "myJavaApp");
                // lister.listUserFilesJava("user123", "sessionABC");
                // 비동기 특성으로 인해 실제 앱에서는 프로그램이 완료를 기다리거나 처리하도록 해야 합니다.
            }
        }
        ```

=== "Kotlin"

    ```kotlin
    --8<-- "examples/kotlin/snippets/artifacts/ArtifactExamples.kt:listing_artifacts"
    ```

이러한 저장, 로드, 목록 조회 메서드는 선택한 백엔드 스토리지 구현체와 관계없이, 컨텍스트 객체를 통하든 `BaseArtifactService`와 직접 상호작용하든 ADK 내에서 바이너리 데이터를 영구 저장하고 관리하는 일관되고 편리한 방법을 제공합니다.

## 사용 가능한 구현체

ADK는 다양한 개발 단계와 배포 요구 사항에 맞는 스토리지 백엔드를 사용할 수 있도록 `BaseArtifactService` 인터페이스의 구체적인 구현체를 제공합니다. 이러한 구현체는 `app_name`, `user_id`, `session_id`, `filename`(`user:` 네임스페이스 접두사 포함)을 기반으로 아티팩트 데이터의 저장, 버전 관리 및 조회에 필요한 세부 작업을 처리합니다.

### InMemoryArtifactService

*   **스토리지 메커니즘:**
    *   Python: 애플리케이션 메모리에 유지되는 Python 딕셔너리(`self.artifacts`)를 사용합니다. 딕셔너리 키는 아티팩트 경로를 나타내고 값은 엔트리 리스트이며, 각 리스트 요소는 `types.Part` 페이로드와 `ArtifactVersion` 메타데이터를 담고 있는 하나의 버전입니다.
    *   Java: 메모리에 유지되는 중첩된 `HashMap` 인스턴스(`private final Map<String, Map<String, Map<String, Map<String, List<Part>>>>> artifacts;`)를 사용합니다. 각 레벨의 키는 각각 `appName`, `userId`, `sessionId`, `filename`입니다. 가장 안쪽의 `List<Part>`는 아티팩트의 버전을 저장하며, 리스트 인덱스는 버전 번호에 해당합니다.
*   **주요 특징:**
    *   **단순성:** 핵심 ADK 라이브러리 외에 외부 설정이나 종속성이 필요 없습니다.
    *   **속도:** 인메모리 맵/딕셔너리 조회 및 리스트 조작을 포함하므로 작업이 일반적으로 매우 빠릅니다.
    *   **일시성:** 저장된 모든 아티팩트는 애플리케이션 프로세스가 종료될 때 **사라집니다**. 데이터는 애플리케이션 재시작 사이에 유지되지 않습니다.
*   **사용 사례:**
    *   영속성이 필요하지 않은 로컬 개발 및 테스트에 이상적입니다.
    *   단기적인 데모나 아티팩트 데이터가 애플리케이션의 단일 실행 내에서 순수하게 임시적인 시나리오에 적합합니다.
*   **인스턴스화:**

    === "Python"

        ```python
        from google.adk.artifacts import InMemoryArtifactService

        # 클래스를 간단히 인스턴스화합니다.
        in_memory_service_py = InMemoryArtifactService()

        # 그런 다음 Runner에 전달합니다.
        # runner = Runner(..., artifact_service=in_memory_service_py)
        ```

    === "TypeScript"

        ```typescript
        import {InMemoryArtifactService} from '@google/adk';

        // 클래스를 간단히 인스턴스화합니다.
        const inMemoryService = new InMemoryArtifactService();

        // 이 인스턴스는 Runner에 제공됩니다.
        // const runner = new Runner({
        //   /* 다른 서비스들 */,
        //   artifactService: inMemoryService
        // });
        ```

    === "Go"

        ```go
        import (
          "google.golang.org/adk/v2/artifact"
        )

        --8<-- "examples/go/snippets/artifacts/main.go:in-memory-service"
        ```

    === "Java"

        ```java
        import com.google.adk.artifacts.BaseArtifactService;
        import com.google.adk.artifacts.InMemoryArtifactService;

        public class InMemoryServiceSetup {
            public static void main(String[] args) {
                // 클래스를 간단히 인스턴스화합니다.
                BaseArtifactService inMemoryServiceJava = new InMemoryArtifactService();

                System.out.println("InMemoryArtifactService (Java)가 인스턴스화되었습니다: " + inMemoryServiceJava.getClass().getName());

                // 이 인스턴스는 Runner에 제공됩니다.
                // Runner runner = new Runner(
                //     /* 다른 서비스들 */,
                //     inMemoryServiceJava
                // );
            }
        }
        ```

    === "Kotlin"

        ```kotlin
        --8<-- "examples/kotlin/snippets/artifacts/ArtifactExamples.kt:in_memory_service"
        ```

### GcsArtifactService


*   **스토리지 메커니즘:** 영구적인 아티팩트 저장을 위해 Google Cloud Storage (GCS)를 활용합니다. 아티팩트의 각 버전은 지정된 GCS 버킷 내에 별도의 객체(blob)로 저장됩니다.
*   **객체 이름 지정 규칙:** 계층적 경로 구조를 사용하여 GCS 객체 이름(blob 이름)을 구성합니다.
*   **주요 특징:**
    *   **영구 저장:** GCS에 저장된 아티팩트는 애플리케이션 재시작 및 재배포 이후에도 그대로 유지됩니다.
    *   **확장성:** Google Cloud Storage의 확장성과 내구성을 활용합니다.
    *   **버전 관리:** 각 버전을 별개의 GCS 객체로 명시적으로 저장합니다. Python에서 `save_artifact`는 기존 객체를 덮어쓰지 않고 `0`부터 시작하는 다음 버전 번호를 할당합니다.
    *   **필요한 권한:** 애플리케이션 환경에는 지정된 GCS 버킷을 읽고 쓰기 위한 적절한 자격 증명(예: 애플리케이션 기본 자격 증명) 및 IAM 권한이 필요합니다.
*   **사용 사례:**
    *   영구적인 아티팩트 저장이 필요한 프로덕션 환경.
    *   동일한 GCS 버킷에 접근하여 여러 애플리케이션 인스턴스나 서비스 간에 아티팩트를 공유해야 하는 시나리오.
    *   사용자 또는 세션 데이터의 장기 저장 및 조회가 필요한 애플리케이션.
*   **인스턴스화:**

    === "Python"

        ```python
        from google.adk.artifacts import GcsArtifactService

        # GCS 버킷 이름을 지정합니다.
        gcs_bucket_name_py = "your-gcs-bucket-for-adk-artifacts" # 버킷 이름으로 교체하세요

        try:
            gcs_service_py = GcsArtifactService(bucket_name=gcs_bucket_name_py)
            print(f"파이썬 GcsArtifactService가 버킷에 대해 초기화되었습니다: {gcs_bucket_name_py}")
            # 환경에 이 버킷에 액세스할 수 있는 자격 증명이 있는지 확인하세요.
            # 예: 애플리케이션 기본 자격 증명(ADC) 사용

            # 그런 다음 Runner에 전달합니다.
            # runner = Runner(..., artifact_service=gcs_service_py)

        except Exception as e:
            # GCS 클라이언트 초기화 중 잠재적인 오류 포착 (예: 인증 문제)
            print(f"파이썬 GcsArtifactService 초기화 오류: {e}")
            # 오류를 적절하게 처리합니다 - InMemory로 대체하거나 예외를 발생시킬 수 있습니다.
        ```

    === "TypeScript"

        ```typescript
        import {GcsArtifactService} from '@google/adk';

        // GCS 버킷 이름을 지정합니다.
        const gcsBucketName = 'your-gcs-bucket-for-adk-artifacts';

        try {
          const gcsService = new GcsArtifactService(gcsBucketName);
          console.log(`TypeScript GcsArtifactService가 버킷에 대해 초기화되었습니다: ${gcsBucketName}`);
          // 환경에 이 버킷에 액세스할 수 있는 자격 증명이 있는지 확인하세요.
          // 예: 애플리케이션 기본 자격 증명(ADC)

          // 그런 다음 Runner에 전달합니다.
          // const runner = new Runner({..., artifactService: gcsService});
        } catch (e: any) {
          // GCS 클라이언트 초기화 중 발생할 수 있는 오류를 처리합니다(예: 인증 문제).
          console.error(`TypeScript GcsArtifactService 초기화 오류: ${e.message}`);
        }
        ```

    === "Java"

        ```java
        --8<-- "examples/java/snippets/src/main/java/artifacts/GcsServiceSetup.java:full_code"
        ```

    === "Kotlin"

        ```kotlin
        --8<-- "examples/kotlin/snippets/artifacts/ArtifactExamples.kt:gcs_service"
        ```

적절한 `ArtifactService` 구현체를 선택하는 것은 애플리케이션의 데이터 영속성, 확장성 및 운영 환경 요구 사항에 따라 달라집니다.

## 권장 사항

아티팩트를 효과적이고 유지보수 가능하게 사용하려면:

* **올바른 서비스 선택:** 빠른 프로토타이핑, 테스트 및 영속성이 필요 없는 시나리오에는 `InMemoryArtifactService`를 사용하세요. 데이터 영속성과 확장성이 필요한 프로덕션 환경에는 `GcsArtifactService`를 사용하거나 다른 백엔드를 위해 자신만의 `BaseArtifactService`를 구현하세요.
* **의미 있는 파일 이름 사용:** 명확하고 설명적인 파일 이름을 사용하세요. 관련 확장자(`.pdf`, `.png`, `.wav`)를 포함하면 `mime_type`이 프로그래밍 방식의 처리를 결정하더라도 사람이 내용을 이해하는 데 도움이 됩니다. 임시 아티팩트 이름과 영구 아티팩트 이름에 대한 규칙을 설정하세요.
* **정확한 MIME 타입 지정:** `save_artifact`를 위해 `types.Part`를 생성할 때 항상 정확한 `mime_type`을 제공하세요. 이는 나중에 `load_artifact`를 통해 `bytes` 데이터를 올바르게 해석해야 하는 애플리케이션이나 도구에 매우 중요합니다. 가능하면 표준 IANA MIME 타입을 사용하세요.
* **버전 관리 이해:** 특정 `version` 인수 없이 `load_artifact()`를 호출하면 *최신* 버전을 불러온다는 점을 기억하세요. 로직이 아티팩트의 특정 과거 버전에 의존하는 경우, 로드할 때 정수 버전 번호를 반드시 지정하세요.
* **네임스페이스(`user:`) 신중하게 사용:** 데이터가 실제로 사용자에게 속하며 모든 세션에서 접근할 수 있어야 할 때만 파일 이름에 `"user:"` 접두사를 사용하세요. 단일 대화나 세션에 한정된 데이터의 경우 접두사 없는 일반 파일 이름을 사용하세요.
* **오류 처리:**
    * 컨텍스트 메서드(`save_artifact`, `load_artifact`, `list_artifacts`)를 호출하기 전에 `artifact_service`가 실제로 설정되었는지 항상 확인하세요. 서비스가 `None`이면 `ValueError`가 발생합니다.
    * `load_artifact`의 반환값을 확인하세요. 아티팩트나 해당 버전이 존재하지 않으면 `None`이 반환될 수 있으므로 항상 `Part`가 반환된다고 가정하지 마세요.
    * 특히 `GcsArtifactService` 사용 시 기본 스토리지 서비스에서 발생하는 예외를 처리할 준비를 하세요(예: 권한 문제에 대한 `google.api_core.exceptions.Forbidden`, 버킷이 존재하지 않을 경우의 `NotFound`, 네트워크 오류).
* **크기 고려 사항:** 아티팩트는 일반적인 파일 크기에 적합하지만, 특히 클라우드 스토리지 사용 시 대용량 파일로 인한 비용 및 성능 영향을 유의하세요. `InMemoryArtifactService`는 대용량 아티팩트를 많이 저장할 경우 상당한 메모리를 소비할 수 있습니다. 매우 큰 데이터는 전체 바이트 배열을 메모리로 전달하는 대신 직접 GCS 링크나 다른 전용 스토리지 솔루션을 통해 처리하는 것이 더 적합한지 검토하세요.
* **정리 전략:** `GcsArtifactService`와 같은 영구 스토리지에서는 아티팩트가 명시적으로 삭제될 때까지 남아 있습니다. 아티팩트가 임시 데이터를 나타내거나 보관 기한이 제한된 경우, 다음과 같은 정리 전략을 구현하세요:
    * 버킷에 GCS 수명 주기 정책 사용.
    * `artifact_service.delete_artifact` 메서드를 활용하는 별도의 도구나 관리 기능 구축(참고: 안전을 위해 delete는 컨텍스트 객체에서 제공되지 않음).
    * 필요한 경우 패턴 기반 삭제가 가능하도록 파일 이름을 체계적으로 관리.
