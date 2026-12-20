---
catalog_title: Load Web Page
catalog_description: 공개 URL을 가져와 읽기 가능한 텍스트 콘텐츠를 추출합니다
catalog_icon: /integrations/assets/adk.png
catalog_tags: ["google", "connectors", "data"]
---

# ADK용 Load Web Page 도구

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v0.1.0</span><span class="lst-typescript">TypeScript v1.5.0</span>
</div>

Load Web Page는 단일 공개 HTTP 또는 HTTPS 웹 페이지를 가져와 읽기 가능한 일반 텍스트(plain text)를 반환하는 Agent Development Kit(ADK) 내장 도구입니다. HTML 마크업과 짧은 노이즈 줄을 제거하므로, 사용자가 제공하거나 워크플로 실행 중 찾은 기사, 문서 페이지, 참고 URL을 에이전트가 읽을 수 있습니다. 이 도구는 애플리케이션 내에서 표준 함수 도구로 동작하므로, 도구 호출(tool calling)을 지원하는 모든 ADK 지원 모델에서 사용할 수 있으며, 서버 측 요청 위조(SSRF)를 완화하기 위해 내장 URL 검증 검사를 적용합니다.

## 사용 사례

- **페이지 요약**: 기사, 블로그 게시물 또는 문서 URL을 가져와 핵심 내용을 사용자에게 요약해 줍니다.
- **참고 문서 조회**: 특정 릴리스 노트, 사양 문서 또는 FAQ 페이지를 읽어 최신 페이지 텍스트를 바탕으로 질문에 답변합니다.
- **다단계 웹 리서치**: URL 가져오기 기능을 검색 도구와 함께 사용해, 에이전트가 관련 링크를 찾은 뒤 각 페이지를 자세히 읽을 수 있도록 구성합니다.

## 사전 요구 사항

- 지원되는 런타임: Python 3.11 이상 또는 Node.js 20.19 이상. ADK TypeScript 도구는 Node.js 네트워킹 모듈이 필요하므로 Node.js 환경에서만 실행됩니다.
- ADK용으로 구성된 모델 자격 증명(예: `GOOGLE_API_KEY`에 설정된 Gemini API 키, 또는 Gemini platform API(`aiplatform.googleapis.com`)가 활성화된 Google Cloud 프로젝트).

## 설치

사용하는 런타임에 맞춰 ADK와 필요한 HTML 파서 종속성을 설치하세요.

=== "Python"

    `load_web_page` 함수에는 기본 `google-adk` 패키지에 포함되지 않는 `beautifulsoup4`와 `lxml`이 필요합니다. `extensions` extra를 포함하여 ADK를 설치하세요.

    ```bash
    pip install "google-adk[extensions]"
    ```

    전체 `extensions` extra를 설치하지 않으려면 `google-adk`와 함께 파서 패키지만 직접 설치하세요.

    ```bash
    pip install google-adk beautifulsoup4 lxml
    ```

=== "TypeScript"

    코어 `@google/adk` 패키지에는 추가 종속성 없이 Load Web Page 도구가 포함되어 있습니다.

    ```bash
    npm install @google/adk
    ```

## 에이전트와 함께 사용하기

모델이 필요할 때 공개 URL을 가져올 수 있도록 에이전트의 `tools` 목록에 도구를 추가하세요.

=== "Python"

    최상위 `google.adk.tools` 패키지는 `load_web_page`를 다시 내보내지(re-export) 않습니다. `tools`에 함수를 직접 전달하면 자동으로 `FunctionTool`로 래핑됩니다.

    ```python
    from google.adk.agents import Agent
    from google.adk.tools.load_web_page import load_web_page

    root_agent = Agent(
        model="gemini-flash-latest",
        name="web_reader_agent",
        instruction=(
            "You are a helpful assistant that reads public web pages. "
            "Use the load_web_page tool to fetch a URL and answer questions "
            "based on its text."
        ),
        tools=[load_web_page],
    )
    ```

=== "TypeScript"

    ```typescript
    import { LlmAgent, LOAD_WEB_PAGE } from "@google/adk";

    const rootAgent = new LlmAgent({
      model: "gemini-flash-latest",
      name: "web_reader_agent",
      instruction:
        "You are a helpful assistant that reads public web pages. " +
        "Use the load_web_page tool to fetch a URL and answer questions " +
        "based on its text.",
      tools: [LOAD_WEB_PAGE],
    });

    export { rootAgent };
    ```

### 직접 호출 또는 커스텀 타임아웃 설정 {#call-directly-or-set-a-custom-timeout}

애플리케이션 코드에서 fetch 함수를 직접 호출하거나, 런타임이 지원하는 경우 요청 타임아웃을 커스터마이징할 수 있습니다.

=== "Python"

    ```python
    from google.adk.tools.load_web_page import load_web_page

    page_text = load_web_page("https://example.com")
    print(page_text)
    ```

=== "TypeScript"

    `loadWebPage`에 `LoadWebPageOptions`를 전달하여 커스텀 요청 타임아웃을 설정하세요.

    ```typescript
    import { loadWebPage } from "@google/adk";

    async function fetchSummarySource() {
      const pageText = await loadWebPage("https://example.com", {
        timeoutMs: 10_000,
      });
      console.log(pageText);
    }

    fetchSummarySource();
    ```

    에이전트에서 커스텀 타임아웃을 사용하려면 `loadWebPage`를 `FunctionTool`로 래핑하세요. 패키지 매니저가 전이적 종속성(transitive dependencies)을 호이스팅하지 않는 경우 프로젝트에 `zod`를 설치해야 합니다.

    ```typescript
    import { FunctionTool, LlmAgent, loadWebPage } from "@google/adk";
    import { z } from "zod";

    const customLoadWebPage = new FunctionTool({
      name: "load_web_page",
      description:
        "Fetches the content at the given URL and returns the readable text extracted from the page.",
      parameters: z.object({
        url: z.string().describe("The URL to fetch and extract text from."),
      }),
      execute: ({ url }) => loadWebPage(url, { timeoutMs: 10_000 }),
    });

    const rootAgent = new LlmAgent({
      model: "gemini-flash-latest",
      name: "web_reader_agent",
      instruction: "Fetch public web pages and summarize them for the user.",
      tools: [customLoadWebPage],
    });

    export { rootAgent };
    ```

## 사용 가능한 도구

이 통합을 추가하면 에이전트에 단일 도구가 제공됩니다.

| 도구 | 매개변수 | 설명 |
| :--- | :--- | :--- |
| `load_web_page`{ style="white-space: nowrap" } | `url` (`string`) | 공개 HTTP 또는 HTTPS URL을 가져와 페이지에서 추출한 일반 텍스트를 반환합니다. |

## 구성

요청 제한 및 타임아웃 옵션은 런타임에 따라 다릅니다.

=== "Python"

    `load_web_page(url: str) -> str` 함수는 타임아웃 설정이 모델의 함수 호출 스키마에 포함되지 않도록 `url` 인수만 제공합니다. 이 도구는 30초의 연결 및 청크 간 소켓 타임아웃, 60초의 전체 본문 읽기 제한 시간, 그리고 10 MiB의 스트리밍 응답 크기 제한을 적용합니다.

=== "TypeScript"

    `loadWebPage` 함수는 선택적 `LoadWebPageOptions` 객체를 받습니다.

    | 옵션 | 타입 | 기본값 | 설명 |
    | :--- | :--- | :--- | :--- |
    | `timeoutMs`{ style="white-space: nowrap" } | `number` | `30000` | 밀리초 단위의 요청 타임아웃입니다. 기본값은 30초입니다. |

    사전 구성된 `LOAD_WEB_PAGE` 도구는 기본값인 30초 타임아웃을 사용합니다. 에이전트에 다른 타임아웃을 설정하려면 [직접 호출 또는 커스텀 타임아웃 설정](#call-directly-or-set-a-custom-timeout)에 나온 것처럼 `loadWebPage`를 커스텀 `FunctionTool`로 래핑하세요.

## 요청 검증 및 추출 동작

모델이 신뢰할 수 없는 URL을 전달할 수 있으므로, Load Web Page 도구는 서버 측 요청 위조(SSRF)를 완화하기 위해 URL 검증 검사를 적용하고, 에이전트에 반환하기 전에 출력을 정규화합니다.

!!! note "심층 방어(Defense in depth)"

    내장 URL 및 IP 검사는 애플리케이션 수준의 제어 수단이며, 완전한 네트워크 샌드박스가 아닙니다. 프로덕션 환경이나 제한된 환경에서는 이 도구를 네트워크 수준의 이그레스(egress) 정책과 함께 사용하고, 가져온 웹 페이지 텍스트는 에이전트에 대한 신뢰할 수 없는 입력으로 취급하세요. ADK Python `v1.31.0` 이하 버전과 `v2.11.0` 이전 릴리스에서는 이러한 SSRF 검사, 타임아웃 또는 응답 크기 제한이 적용되지 않습니다.

- **공개 HTTP 및 HTTPS URL만 허용**: 전역으로 라우팅 가능한 공개 IP 주소로 확인되는 `http` 및 `https` URL만 허용합니다. 연결하기 전에 `file://` 같은 비 HTTP 스킴, 루프백 및 사설 네트워크, 클라우드 메타데이터 엔드포인트, `localhost` 같은 내부 호스트 이름을 거부합니다.
- **텍스트 추출**: HTML 마크업을 제거하고, 탐색 링크, 짧은 제목, 보일러플레이트 레이블을 걸러내기 위해 세 단어 이하의 줄을 삭제합니다.
- **일관된 실패 응답**: 차단된 대상, 지원되지 않는 스킴, 200이 아닌 HTTP 상태 코드, 타임아웃, 크기 제한 초과 응답 또는 네트워크 오류 발생 시 예외를 발생시키는 대신 `"Failed to fetch url: <url>"` 문자열을 반환합니다.

## 제한 사항

Load Web Page 도구는 모든 런타임에서 다음과 같은 일반적인 제약을 가집니다.

- **정적 HTML만 지원**: JavaScript를 실행하지 않고 원시 HTTP 응답만 가져오므로, 클라이언트 측 렌더링(CSR) 페이지는 불완전하거나 빈 텍스트를 반환할 수 있습니다.
- **리디렉션 및 인증 미지원**: `http://`에서 `https://`로의 리디렉션이나 단축 URL 같은 HTTP `3xx` 리디렉션을 따르지 않으며, 커스텀 헤더나 쿠키를 전송하지 않습니다. 200이 아닌 모든 응답은 실패 문자열을 반환합니다.

### 런타임별 동작 및 제한 사항

런타임별 검증, 추출 및 네트워킹 세부 사항을 확인하세요.

=== "Python"

    - **추가 차단 호스트 이름**: 연결하기 전에 `metadata`, `metadata.goog`, `*.local`, `*.internal`, `*.metadata.goog` 호스트 이름을 거부합니다.
    - **띄어쓰기가 없는 문자 체계 지원**: 중국어, 일본어, 태국어처럼 띄어쓰기가 없는 문자 체계에서는 문자를 개별적으로 계산하여 해당 언어로 작성된 페이지가 텍스트 추출 과정에서 보존되도록 합니다.
    - **파서 종속성 누락**: `beautifulsoup4` 또는 `lxml`이 설치되어 있지 않으면 `ImportError`를 발생시킵니다.
    - **아웃바운드 프록시 동작**: 직접 연결 시 검증된 IP 주소에 고정(pinning)합니다. `HTTP_PROXY` 또는 `HTTPS_PROXY` 등을 통해 아웃바운드 프록시를 구성하면 프록시가 원격으로 호스트 이름을 확인하므로 연결 IP 고정이 적용되지 않습니다. 프록시 전용 호스트 이름에 대해서는 프록시 정책에서 이그레스 규칙을 적용하세요.

=== "TypeScript"

    - **Node.js 전용**: 브라우저 빌드에서는 동작하지 않으며 Node.js에서만 실행됩니다.
    - **DNS 리바인딩 및 응답 크기**: 전역 `fetch`가 연결 시점에 자체적으로 DNS 조회를 수행하므로 잔여 DNS 리바인딩(DNS-rebinding) 구간이 존재하며, 응답 본문 바이트 상한을 적용하지 않습니다.
    - **공백 기준 단어 수 계산**: 공백을 기준으로 단어 수를 계산하므로 중국어, 일본어, 태국어처럼 띄어쓰기가 없는 문자 체계의 줄이 필터링되어 제거될 수 있습니다.

## 추가 리소스

- [ADK용 Google Search 도구](/ko/integrations/google-search/)
- [ADK용 Enterprise Web Search 도구](/ko/integrations/enterprise-web-search/)
- [ADK 에이전트를 MCP 서버로 구성하기][mcp-server]: Model Context Protocol(MCP)을 통해 `load_web_page`를 제공하는 예제를 포함합니다.
- [Python API 레퍼런스: `google.adk.tools.load_web_page`][python-api]
- [TypeScript API 레퍼런스: `LOAD_WEB_PAGE`][typescript-api]

[mcp-server]: /ko/tools-custom/mcp-tools/agent-as-server/
[python-api]: /ko/api-reference/python/google-adk.html#google-adk-tools-load-web-page-module
[typescript-api]: /ko/api-reference/typescript/variables/LOAD_WEB_PAGE.html
