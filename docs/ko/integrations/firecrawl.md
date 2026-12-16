---
catalog_title: Firecrawl
catalog_description: 웹을 검색, 스크래핑 및 상호작용하여 에이전트에 실시간 컨텍스트를 제공합니다
catalog_icon: /integrations/assets/firecrawl.png
catalog_tags: ["mcp"]
---

# ADK용 Firecrawl MCP 도구

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python</span><span class="lst-typescript">TypeScript</span>
</div>

[Firecrawl MCP Server](https://github.com/firecrawl/firecrawl-mcp-server)는
ADK 에이전트를 대규모로 웹을 검색, 스크래핑 및 상호작용할 수 있는 컨텍스트 API인
[Firecrawl](https://www.firecrawl.dev/)과 연결합니다. Search는 소스를 찾고,
Scrape는 페이지를 깔끔한 마크다운이나 JSON으로 변환하며, Interact는
동적 페이지 작업 뒤에 숨겨진 정보에 접근합니다. 에이전트는 예를 들어 "에이전트 메모리에 관한
최신 게시물 3개를 찾아서 각각 요약해 줘"와 같은 자연어를 사용하여 이러한 도구를 호출할 수 있습니다.

호스팅 서버는 streamable HTTP를 통해 `https://mcp.firecrawl.dev/v2/mcp`에서 실행됩니다.
`npx`를 사용하여 로컬에서 서버를 실행할 수도 있습니다.

## 사용 사례

- **실시간 소스를 활용한 리서치**: 주제에 대해 웹을 검색한 다음, 중요한 페이지를
  에이전트가 읽고 인용할 수 있는 마크다운으로 스크래핑합니다.

- **페이지에서 정형 데이터 추출**: 페이지를 스크래핑하여 가격 등급, 제품 사양,
  연락처 정보 등 사용자가 정의한 스키마와 일치하는 JSON을 반환합니다.

- **페이지 상호작용 뒤의 콘텐츠 접근**: 라이브 브라우저 세션을 열어 메뉴를 클릭하거나,
  섹션을 확장하거나, 양식을 작성한 후 해당 작업 이후에만 나타나는 콘텐츠를 읽습니다.

- **전체 사이트 수집**: 사이트의 URL을 매핑하고 필요한 페이지를 크롤링하여
  지식 베이스나 검색 인덱스로 구축합니다.

## 사전 준비 사항

- Python의 경우 MCP 엑스트라(extra)를 포함하여 ADK를 설치합니다.
  `pip install "google-adk[mcp]"`
- TypeScript의 경우 ADK 및 MCP SDK 피어 종속성을 설치합니다.
  `npm install @google/adk @modelcontextprotocol/sdk`
- 전체 도구 세트를 사용하려면 [Firecrawl 계정](https://www.firecrawl.dev/signin)을 생성하고
  [Firecrawl 대시보드](https://www.firecrawl.dev/app/api-keys)에서 API 키를 발급받으세요.
- 로컬 서버의 경우 Node.js 22 이상을 설치하세요.

호스팅 서버는 API 키가 없는 연결도 허용합니다. 이 모드에서는 사용량 제한과 함께
`firecrawl_search`, `firecrawl_scrape`, `firecrawl_parse`를 제공합니다.
키 없이 사용해 보려면 Remote MCP Server 샘플에서 `headers`(Python) 또는
`transportOptions`(TypeScript)를 제거하세요. 전체 도구 세트를 잠금 해제하려면
API 키를 Bearer 토큰으로 전송해야 합니다.

## 에이전트와 함께 사용하기

=== "Python"

    === "Local MCP Server"

        ```python
        from google.adk.agents import Agent
        from google.adk.tools.mcp_tool import McpToolset
        from google.adk.tools.mcp_tool.mcp_session_manager import StdioConnectionParams
        from mcp import StdioServerParameters

        FIRECRAWL_API_KEY = "YOUR_FIRECRAWL_API_KEY"

        root_agent = Agent(
            model="gemini-flash-latest",
            name="firecrawl_agent",
            instruction="Help users research topics and read web pages",
            tools=[
                McpToolset(
                    connection_params=StdioConnectionParams(
                        server_params=StdioServerParameters(
                            command="npx",
                            args=[
                                "-y",
                                "firecrawl-mcp",
                            ],
                            env={
                                "FIRECRAWL_API_KEY": FIRECRAWL_API_KEY,
                            }
                        ),
                        timeout=30,
                    ),
                )
            ],
        )
        ```

    === "Remote MCP Server"

        ```python
        from google.adk.agents import Agent
        from google.adk.tools.mcp_tool import McpToolset
        from google.adk.tools.mcp_tool.mcp_session_manager import StreamableHTTPConnectionParams

        FIRECRAWL_API_KEY = "YOUR_FIRECRAWL_API_KEY"

        root_agent = Agent(
            model="gemini-flash-latest",
            name="firecrawl_agent",
            instruction="Help users research topics and read web pages",
            tools=[
                McpToolset(
                    connection_params=StreamableHTTPConnectionParams(
                        url="https://mcp.firecrawl.dev/v2/mcp",
                        headers={
                            "Authorization": f"Bearer {FIRECRAWL_API_KEY}",
                        },
                    ),
                )
            ],
        )
        ```

=== "TypeScript"

    === "Local MCP Server"

        ```typescript
        import { LlmAgent, MCPToolset } from "@google/adk";

        const FIRECRAWL_API_KEY = "YOUR_FIRECRAWL_API_KEY";

        const rootAgent = new LlmAgent({
            model: "gemini-flash-latest",
            name: "firecrawl_agent",
            instruction: "Help users research topics and read web pages",
            tools: [
                new MCPToolset({
                    type: "StdioConnectionParams",
                    serverParams: {
                        command: "npx",
                        args: ["-y", "firecrawl-mcp"],
                        env: {
                            FIRECRAWL_API_KEY: FIRECRAWL_API_KEY,
                        },
                    },
                }),
            ],
        });

        export { rootAgent };
        ```

    === "Remote MCP Server"

        ```typescript
        import { LlmAgent, MCPToolset } from "@google/adk";

        const FIRECRAWL_API_KEY = "YOUR_FIRECRAWL_API_KEY";

        const rootAgent = new LlmAgent({
            model: "gemini-flash-latest",
            name: "firecrawl_agent",
            instruction: "Help users research topics and read web pages",
            tools: [
                new MCPToolset({
                    type: "StreamableHTTPConnectionParams",
                    url: "https://mcp.firecrawl.dev/v2/mcp",
                    transportOptions: {
                        requestInit: {
                            headers: {
                                Authorization: `Bearer ${FIRECRAWL_API_KEY}`,
                            },
                        },
                    },
                }),
            ],
        });

        export { rootAgent };
        ```

## 사용 가능한 도구

### 검색 및 읽기

도구 | 설명
---- | -----------
`firecrawl_search` | 웹, 뉴스 또는 이미지 소스를 검색하고 하이라이트가 포함된 순위 지정 결과를 반환합니다
`firecrawl_scrape` | 하나의 URL을 스크래핑하여 마크다운, HTML, 링크, 스크린샷 또는 스키마에 맞는 JSON을 반환합니다
`firecrawl_map` | 각 페이지를 가져오지 않고 웹사이트 하위의 URL 목록을 나열합니다

### 크롤링

도구 | 설명
---- | -----------
`firecrawl_crawl` | 시작 URL부터 경로, 깊이 및 페이지 수 제한에 따라 웹사이트를 크롤링하고 수집된 페이지를 반환합니다
`firecrawl_check_crawl_status` | 기존 크롤링 작업의 상태, 진행률 및 결과를 확인합니다

### 상호작용 및 리서치

도구 | 설명
---- | -----------
`firecrawl_interact` | 라이브 사이트에서 브라우저 세션을 열어 탐색, 클릭, 필드 입력 또는 브라우저 코드 실행을 수행합니다
`firecrawl_interact_stop` | 라이브 상호작용 세션을 중지하고 리소스를 해제합니다
`firecrawl_agent` | URL을 알 수 없을 때 여러 소스를 검색하고 읽는 리서치 작업을 시작하고 작업 ID를 반환합니다
`firecrawl_agent_status` | 리서치 작업의 진행 상황을 확인하거나 최종 JSON 결과를 가져옵니다

### 문서 및 개발자 소스

도구 | 설명
---- | -----------
`firecrawl_parse` | PDF, Word, 스프레드시트 또는 기타 문서 파일을 마크다운이나 JSON으로 파싱합니다
`firecrawl_developer_search` | 프로그래밍 질문에 답하기 위해 공개 리포지토리, GitHub 이슈, 병합된 풀 리퀘스트 및 코드 문서를 검색합니다

호스팅 서버는 로컬 파일을 읽을 수 없습니다. `firecrawl_parse`의 경우 대신
파일에 대한 업로드 명령어를 반환하며, 에이전트는 이 도구 세트만으로 해당 명령어를
실행할 수 없습니다. 직접적인 로컬 파일 파싱을 위해서는 자체 호스팅(self-hosted) Firecrawl
인스턴스(`FIRECRAWL_API_URL`)를 가리키는 Local MCP Server가 필요합니다. 공개 문서
URL의 경우 대신 `firecrawl_scrape`를 사용하세요.

또한 이 서버는 페이지 변경 사항 모니터링, 연구 논문 검색, 데이터 제공자 탐색,
크레딧 사용량 확인 및 결과에 대한 피드백 전송을 위한 도구도 제공합니다. 모든 도구에 대한
자세한 내용은 [Firecrawl MCP 도구 레퍼런스](https://docs.firecrawl.dev/mcp-server/tools)를
참고하세요.

## 구성

로컬 서버는 다음 환경 변수를 읽습니다.

- `FIRECRAWL_API_KEY`: Firecrawl API 키입니다. Firecrawl 클라우드 API에 필요합니다.
- `FIRECRAWL_API_URL` (선택 사항):
  [자체 호스팅 Firecrawl 인스턴스](https://docs.firecrawl.dev/contributing/self-host)의 기본 URL입니다.
  Firecrawl 클라우드 API를 사용하려면 설정하지 않고 비워 두세요.

## 추가 리소스

- [Firecrawl MCP Server 문서](https://docs.firecrawl.dev/mcp-server)
- [Firecrawl MCP Server 리포지토리](https://github.com/firecrawl/firecrawl-mcp-server)
- [Firecrawl 문서](https://docs.firecrawl.dev/)
