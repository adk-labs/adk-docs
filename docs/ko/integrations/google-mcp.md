---
catalog_title: Google MCP servers
catalog_description: BigQuery, Cloud Logging, Maps 및 기타 Google 서비스를 호출합니다
catalog_icon: /integrations/assets/developer-tools-color.svg
catalog_tags: ["google", "mcp", "connectors"]
---

# ADK용 Google MCP 도구

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python</span>
</div>

Google은 BigQuery, Cloud Logging, Cloud Storage와 같은 Google Cloud 서비스 및
Maps Grounding Lite, Developer Knowledge와 같은 기타 Google 제품용
[원격 MCP 서버](https://docs.cloud.google.com/mcp/supported-products)를 호스팅합니다.
에이전트는 Streamable HTTP를 통해 서버의 엔드포인트 URL에 연결하고
Google 사용자 인증 정보로 인증합니다. 사용자 측에서 별도로 설치하거나 실행할 항목이 없습니다.

고정 엔드포인트 URL을 사용하는 대신 런타임에 MCP 서버를 검색하려면
[Google Cloud Agent Registry](/ko/integrations/agent-registry/)를 참고하세요.

## 사용 사례

- **데이터 분석**: 에이전트가 BigQuery에서 데이터 세트를 나열하고 SQL 쿼리를 실행하도록 합니다.
- **운영 및 문제 해결**: Cloud Logging의 로그 항목과 Cloud Monitoring의 측정항목을 읽어 인시던트를 조사합니다.
- **리소스 관리**: Cloud Run 서비스, Compute Engine 인스턴스, GKE 클러스터와 같은 리소스를 검사하고 관리합니다.
- **제품 API**: Google Maps 장소 및 경로를 기반으로 답변을 그라운딩(Grounding)하거나 Google 개발자 문서를 검색합니다.

## 사전 요구 사항

- 사용하려는 서비스가 활성화된 [Google Cloud 프로젝트](https://docs.cloud.google.com/resource-manager/docs/creating-managing-projects).
  서비스를 활성화하면 해당 서비스의 MCP 서버도 함께 활성화됩니다.

    ```bash
  gcloud services enable bigquery.googleapis.com logging.googleapis.com
    ```

- Google Cloud 서버의 경우, 에이전트가 실행되는 계정에 MCP Tool User 역할(`roles/mcp.toolUser`)과 함께
  BigQuery Data Viewer, BigQuery Job User, Logs Viewer 등 도구가 서비스 자체에서 필요로 하는 역할을 부여합니다.

    ```bash
    gcloud projects add-iam-policy-binding PROJECT_ID \
        --member=user:EMAIL --role=roles/mcp.toolUser
    ```

- [애플리케이션 기본 사용자 인증 정보(ADC)](https://docs.cloud.google.com/docs/authentication/provide-credentials-adc).
  로컬 개발 환경에서는 `gcloud auth application-default login`을 실행하세요.
  이러한 서버에서 허용하는 기타 인증 방법은
  [MCP 서버용 인증 설정](https://docs.cloud.google.com/mcp/set-up-authentication-mcp-servers)을 참고하세요.
- MCP extra와 함께 설치된 ADK:

    ```bash
    pip install "google-adk[mcp]"
    ```

## 에이전트와 함께 사용하기

아래 예제는 에이전트를 BigQuery 및 Cloud Logging MCP 서버에 연결하며,
동일한 헬퍼 함수는 아래 표의 모든 엔드포인트에서 작동합니다.
헤더 공급자(header provider)는 각 요청 전에 실행되므로 액세스 토큰이 만료(약 1시간 후)되면
헬퍼가 토큰을 갱신(refresh)하여 장기 실행 에이전트도 계속 작동합니다.

=== "Python"

    === "Remote MCP Server"

        ```python
        import asyncio
        import google.auth
        from google.auth.transport.requests import Request

        from google.adk.agents import Agent
        from google.adk.tools.mcp_tool import McpToolset, StreamableHTTPConnectionParams

        PROJECT_ID = "YOUR_PROJECT_ID"
        _credentials = None


        async def google_auth_headers(context):
            global _credentials
            if _credentials is None:
                _credentials, _ = await asyncio.to_thread(
                    google.auth.default,
                    scopes=["https://www.googleapis.com/auth/cloud-platform"],
                )
            if not _credentials.valid:
                await asyncio.to_thread(_credentials.refresh, Request())
            return {
                "Authorization": f"Bearer {_credentials.token}",
                "x-goog-user-project": PROJECT_ID,
            }


        def google_mcp_toolset(url):
            return McpToolset(
                connection_params=StreamableHTTPConnectionParams(url=url),
                header_provider=google_auth_headers,
            )


        root_agent = Agent(
            model="gemini-flash-latest",
            name="cloud_ops_agent",
            instruction=(
                "Help users investigate their Google Cloud project. Use the"
                " BigQuery tools for data questions and the Cloud Logging tools"
                " for log questions."
            ),
            tools=[
                google_mcp_toolset("https://bigquery.googleapis.com/mcp"),
                google_mcp_toolset("https://logging.googleapis.com/mcp"),
            ],
        )
        ```

## 사용 가능한 도구

각 서버는 고유한 도구 세트를 제공합니다. 주요 Google Cloud 예시는 다음과 같습니다.

서비스 | 엔드포인트
------- | --------
BigQuery | `https://bigquery.googleapis.com/mcp`
Cloud Logging | `https://logging.googleapis.com/mcp`
Cloud Monitoring | `https://monitoring.googleapis.com/mcp`
Cloud Storage | `https://storage.googleapis.com/storage/mcp`
Cloud Run | `https://run.googleapis.com/mcp`
Compute Engine | `https://compute.googleapis.com/mcp`
Google Kubernetes Engine | `https://container.googleapis.com/mcp`

기타 Google 제품도 동일한 연결 및 헤더 패턴을 사용합니다(일부 비-Cloud API는 `cloud-platform` 대신 제품별 OAuth 범위가 필요함. [구성](#configuration) 참고).

제품 | 엔드포인트
------- | --------
Android Management | `https://androidmanagement.googleapis.com/mcp`
Design | `https://design.googleapis.com/mcp`
Developer Knowledge | `https://developerknowledge.googleapis.com/mcp`
Google Home Developer | `https://homedevelopers.googleapis.com/mcp`
Google Pay and Wallet | `https://paydeveloper.googleapis.com/mcp`
Maps Code Assist | `https://mapscodeassist.googleapis.com/mcp`
Maps Grounding Lite | `https://mapstools.googleapis.com/mcp`
Stitch | `https://stitch.googleapis.com/mcp`

Developer Knowledge 및 Maps Grounding Lite 서버는 토큰 대신 API 키도 허용합니다.
해당 내용은 [Google Developer Knowledge](/ko/integrations/google-developer-knowledge/) 및
[MCP 도구](/ko/tools-custom/mcp-tools/)를 참고하세요.

Gmail, Google Drive와 같은 Google Workspace 서버는 개인의 데이터를 대상으로 작동하므로
여기에 표시된 자격 증명 대신 최종 사용자 OAuth가 필요합니다.

전체 목록은 [지원되는 제품](https://docs.cloud.google.com/mcp/supported-products)을 참고하세요.
특정 서버가 제공하는 도구를 확인하려면 해당 페이지에 링크된 도구 레퍼런스를 사용하세요.

## 구성 {#configuration}

- **도구 제한**: 일부 서버는 리소스를 변경하는 도구를 포함하여 많은 도구를 제공합니다.
  `McpToolset`에 `tool_filter`를 전달하여 에이전트에 필요한 도구만 제공하세요
  (예: `tool_filter=["list_dataset_ids", "execute_sql_readonly"]`).
  일부 서버는 자체 엔드포인트 URL을 가진 더 작은 도구 세트인
  [도구 세트(toolsets)](https://docs.cloud.google.com/mcp/configure-mcp-ai-application#toolsets)도 제공합니다.
- **할당량 프로젝트**: `x-goog-user-project` 헤더는 할당량 및 결제에 사용되는 프로젝트를 설정합니다
  (`gcloud auth application-default login`의 사용자 자격 증명으로 인증할 때 필수).
- **범위(Scopes)**: `cloud-platform` 범위는 Google Cloud MCP 서버를 포괄합니다.
  Android Management와 같은 일부 비-Cloud 제품 API에는 자체 제품별 OAuth 범위가 필요합니다.
- **프로덕션 ID**: 프로덕션 환경에서는 사용자 계정 대신 전용 서비스 계정이나 에이전트 ID로 에이전트를 실행하고,
  도구에 필요한 역할만 부여하세요.
  자세한 내용은 [인증 ID](https://docs.cloud.google.com/mcp/configure-mcp-ai-application#authentication-identities)를 참고하세요.

## 추가 리소스

- [Google Cloud MCP 서버 개요](https://docs.cloud.google.com/mcp/overview)
- [지원되는 제품](https://docs.cloud.google.com/mcp/supported-products)
- [AI 애플리케이션에서 MCP 구성](https://docs.cloud.google.com/mcp/configure-mcp-ai-application)
- [MCP 서버용 인증 설정](https://docs.cloud.google.com/mcp/set-up-authentication-mcp-servers)
- [ADK의 MCP 도구](/ko/tools-custom/mcp-tools/)
