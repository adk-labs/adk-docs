# 에이전트 구성을 사용하여 에이전트 빌드

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v1.11.0</span><span class="lst-java">Java v0.3.0</span>
</div>

ADK 에이전트 구성 기능을 사용하면 코드를 작성하지 않고도 ADK 워크플로를 빌드할 수 있습니다. 에이전트 구성은 에이전트에 대한 간략한 설명이 포함된 YAML 형식 텍스트 파일을 사용하므로 누구나 ADK 에이전트를 조립하고 실행할 수 있습니다. 다음은 기본 에이전트 구성 정의의 간단한 예입니다.

```yaml
name: assistant_agent
model: gemini-flash-latest
description: 사용자의 질문에 답변할 수 있는 도우미 에이전트입니다.
instruction: 사용자의 다양한 질문에 답변하는 에이전트입니다.
```

에이전트 구성 파일을 사용하여 함수, 도구, 하위 에이전트 등을 통합할 수 있는 더 복잡한 에이전트를 빌드할 수 있습니다. 이 페이지에서는 에이전트 구성 기능을 사용하여 ADK 워크플로를 빌드하고 실행하는 방법을 설명합니다. 에이전트 구성 형식에서 지원하는 구문 및 설정에 대한 자세한 내용은 [에이전트 구성 구문 참조](/ko/api-reference/agentconfig/)를 참고하세요.

!!! example "Java에서 실험적 기능"
    에이전트 구성 기능은 ADK Java에서 실험적 기능입니다. 모든 언어에 대한 내용은 [알려진 제한 사항](#known-limitations)을 참고하세요. [피드백](https://github.com/google/adk-java/issues/new?template=feature_request.md&labels=agent%20config)을 환영합니다!

## 시작하기

이 섹션에서는 설치 및 환경 설정부터 에이전트 빌드, 실행까지 ADK 에이전트 구성 기능을 시작하는 방법을 설명합니다.

### 설정

Google Agent Development Kit 라이브러리를 설치하고 Gemini API와 같은 생성형 AI 모델에 대한 액세스 키를 제공해야 합니다. 이 섹션에서는 에이전트 구성 파일로 에이전트를 실행하기 전에 설치하고 구성해야 하는 사항에 대한 세부 정보를 제공합니다.

!!! note
    에이전트 구성의 `model:` 키는 Gemini 모델 이름과 같은 모델 이름 문자열을 받습니다. `LiteLlm`과 같이 생성자 인수가 필요한 모델을 사용하려면 Python에서 `BaseLlm` 인스턴스를 생성하고 `model_code:` 키에서 이를 참조하세요. 추가 기능 제한에 대한 자세한 내용은 [알려진 제한 사항](#known-limitations)을 참고하세요.

에이전트 구성과 함께 사용하도록 ADK를 설정하려면:

1.  [설치](/ko/get-started/installation/) 지침에 따라 ADK Python 라이브러리를 설치합니다. *현재 Python이 필요합니다.* 자세한 내용은 [알려진 제한 사항](#known-limitations)을 참고하세요.
1.  터미널에서 다음 명령어를 실행하여 ADK가 설치되었는지 확인합니다.

        adk --version

    이 명령어는 설치된 ADK 버전을 보여줍니다.

!!! Tip
    `adk` 명령어가 실행되지 않고 2단계에서 버전이 나열되지 않으면 Python 환경이 활성화되어 있는지 확인하세요. Mac 및 Linux 터미널에서 `source .venv/bin/activate`를 실행합니다. 다른 플랫폼 명령어는 [설치](/ko/get-started/installation/) 페이지를 참고하세요.

### 에이전트 빌드

`adk create` 명령어로 에이전트 프로젝트 파일을 생성한 뒤, 생성된 `root_agent.yaml` 파일을 편집하여 에이전트를 빌드합니다.

에이전트 구성과 함께 사용할 ADK 프로젝트를 만들려면:

1.  터미널 창에서 다음 명령어를 실행하여 구성 기반 에이전트를 만듭니다.

        adk create --type=config my_agent

    이 명령어는 `root_agent.yaml` 파일과 `.env` 파일이 포함된 `my_agent/` 폴더를 생성합니다.

1.  `my_agent/.env` 파일에서 에이전트가 생성형 AI 모델 및 기타 서비스에 액세스할 수 있도록 환경 변수를 설정합니다.

    1.  Google API를 통해 Gemini 모델에 액세스하려면 파일에 API 키가 포함된 줄을 추가합니다.

            GOOGLE_GENAI_USE_ENTERPRISE=0
            GOOGLE_API_KEY=<your-Google-Gemini-API-key>

        Google AI Studio [API 키](https://aistudio.google.com/app/apikey) 페이지에서 API 키를 얻을 수 있습니다.

    1.  Google Cloud를 통해 Gemini 모델에 액세스하려면 다음 줄을 파일에 추가합니다.

            GOOGLE_GENAI_USE_ENTERPRISE=1
            GOOGLE_CLOUD_PROJECT=<your_gcp_project>
            GOOGLE_CLOUD_LOCATION=us-central1

        Cloud 프로젝트 생성에 대한 자세한 내용은 Google Cloud 문서의 [프로젝트 생성 및 관리](https://cloud.google.com/resource-manager/docs/creating-managing-projects)를 참고하세요.
        ADK 에이전트에서 Google Cloud에 연결하는 방법에 대한 자세한 내용은 [Google Cloud에 연결](/ko/get-started/google-cloud/)을 참고하세요.

1.  텍스트 편집기를 사용하여 아래와 같이 에이전트 구성 파일 `my_agent/root_agent.yaml`을 편집합니다.

```yaml
# yaml-language-server: $schema=https://raw.githubusercontent.com/google/adk-python/refs/heads/main/src/google/adk/agents/config_schemas/AgentConfig.json
name: assistant_agent
model: gemini-flash-latest
description: 사용자의 질문에 답변할 수 있는 도우미 에이전트입니다.
instruction: 사용자의 다양한 질문에 답변하는 에이전트입니다.
```

ADK [샘플 저장소](https://github.com/search?q=repo%3Agoogle%2Fadk-python+path%3A%2F%5Econtributing%5C%2Fsamples%5C%2F%2F+.yaml&type=code) 또는 [에이전트 구성 구문](/ko/api-reference/agentconfig/) 참조를 통해 `root_agent.yaml` 에이전트 구성 파일에 대한 더 많은 구성 옵션을 찾을 수 있습니다.

### 에이전트 실행

에이전트 구성 편집을 완료하면 웹 인터페이스, 명령줄 터미널 실행 또는 API 서버 모드를 사용하여 에이전트를 실행할 수 있습니다.

에이전트 구성으로 정의된 에이전트를 실행하려면:

1.  터미널에서 `root_agent.yaml` 파일이 포함된 `my_agent/` 디렉토리로 이동합니다.
1.  다음 명령어 중 하나를 입력하여 에이전트를 실행합니다.
    -   `adk web` - 에이전트용 웹 UI 인터페이스를 실행합니다.
    -   `adk run` - 사용자 인터페이스 없이 터미널에서 에이전트를 실행합니다.
    -   `adk api_server` - 다른 애플리케이션에서 사용할 수 있는 서비스로 에이전트를 실행합니다.

에이전트 실행 방법에 대한 자세한 내용은 [에이전트 런타임](/ko/runtime/#ways-to-run-agents)을 참고하세요. ADK 명령줄 옵션에 대한 자세한 내용은 [ADK CLI 참조](/ko/api-reference/cli/)를 참고하세요.

### 프로그래밍 방식으로 실행하기

CLI를 거치지 않고 코드에서 구성 기반 에이전트를 직접 동적으로 로드하고 실행할 수도 있습니다. 이 유틸리티는 구성을 로드하고 적절한 에이전트 클래스(예: `LlmAgent`)를 `BaseAgent` 하위 클래스로 투명하게 인스턴스화합니다.

=== "Python"

    ```python
    import asyncio
    from google.adk.agents import config_agent_utils
    from google.adk.agents import Runner

    async def main():
        # YAML 구성 파일에서 에이전트를 직접 로드
        agent = config_agent_utils.from_config("my_agent/root_agent.yaml")
        # ...

    if __name__ == "__main__":
        asyncio.run(main())
    ```

=== "Java"

    ```java
    import com.google.adk.agents.BaseAgent;
    import com.google.adk.agents.ConfigAgentUtils;

    public class AgentApp {
        public static void main(String[] args) throws Exception {
            // YAML 구성 파일에서 에이전트를 직접 로드
            BaseAgent agent = ConfigAgentUtils.fromConfig("my_agent/root_agent.yaml");
            // ...
        }
    }
    ```

## 예시 구성

이 섹션에서는 에이전트 빌드를 시작하는 데 도움이 되는 에이전트 구성 파일의 예시를 보여줍니다. 추가적이고 더 완전한 예시는 ADK [샘플 저장소](https://github.com/search?q=repo%3Agoogle%2Fadk-python+path%3A%2F%5Econtributing%5C%2Fsamples%5C%2F%2F+root_agent.yaml&type=code)를 참고하세요.

### 내장 도구 예시

다음 예시는 Google 검색을 사용하여 에이전트에 기능을 제공하는 내장 ADK 도구 함수를 사용합니다. 이 에이전트는 검색 도구를 자동으로 사용하여 사용자 요청에 응답합니다.

```
# yaml-language-server: $schema=https://raw.githubusercontent.com/google/adk-python/refs/heads/main/src/google/adk/agents/config_schemas/AgentConfig.json
name: search_agent
model: gemini-flash-latest
description: 'Google 검색 쿼리를 수행하고 결과에 대한 질문에 답변하는 에이전트.'
instruction: Google 검색 쿼리를 수행하고 결과에 대한 질문에 답변하는 에이전트입니다.
tools:
  - name: google_search
```

자세한 내용은 [ADK 샘플 저장소](https://github.com/google/adk-python/blob/main/contributing/samples/tool_builtin_config/root_agent.yaml)에서 이 샘플의 전체 코드를 참고하세요.

### 커스텀 도구 예시

다음 예시는 Python 코드로 빌드되고 구성 파일의 `tools:` 섹션에 나열된 커스텀 도구를 사용합니다. 에이전트는 이 도구를 사용하여 사용자가 제공한 숫자 목록이 소수인지 확인합니다.

```
# yaml-language-server: $schema=https://raw.githubusercontent.com/google/adk-python/refs/heads/main/src/google/adk/agents/config_schemas/AgentConfig.json
agent_class: LlmAgent
model: gemini-flash-latest
name: prime_agent
description: 숫자가 소수인지 확인하는 것을 처리합니다.
instruction: |
  숫자가 소수인지 확인하는 일을 담당합니다.
  소수인지 확인하라는 요청을 받으면 정수 목록으로 check_prime 도구를 호출해야 합니다.
  절대로 수동으로 소수를 확인하려고 시도하지 마세요.
  소수 결과를 루트 에이전트에 반환합니다.
tools:
  - name: ma_llm.check_prime
```

자세한 내용은 [ADK 샘플 저장소](https://github.com/google/adk-python/blob/main/contributing/samples/multi_agent_llm_config/prime_agent.yaml)에서 이 샘플의 전체 코드를 참고하세요.

### 하위 에이전트 예시

다음 예시는 구성 파일의 `sub_agents:` 섹션에 두 개의 하위 에이전트와 `tools:` 섹션에 예시 도구가 정의된 에이전트를 보여줍니다. 이 에이전트는 사용자의 요청 의도를 파악하고 요청을 처리할 하위 에이전트 중 하나에 작업을 위임합니다. 각 하위 에이전트는 에이전트 구성 YAML 파일로 정의됩니다.

```
# yaml-language-server: $schema=https://raw.githubusercontent.com/google/adk-python/refs/heads/main/src/google/adk/agents/config_schemas/AgentConfig.json
agent_class: LlmAgent
model: gemini-flash-latest
name: root_agent
description: 코드 및 수학 튜터링을 제공하는 학습 도우미.
instruction: |
  코드 및 수학 질문에 대해 학생들을 돕는 학습 도우미입니다.

  코딩 질문은 code_tutor_agent에, 수학 질문은 math_tutor_agent에 위임합니다.

  다음 단계를 따르세요.
  1. 사용자가 프로그래밍 또는 코딩에 대해 질문하면 code_tutor_agent에 위임합니다.
  2. 사용자가 수학 개념 또는 문제에 대해 질문하면 math_tutor_agent에 위임합니다.
  3. 항상 명확한 설명을 제공하고 학습을 장려하세요.
sub_agents:
  - config_path: code_tutor_agent.yaml
  - config_path: math_tutor_agent.yaml
```

자세한 내용은 [ADK 샘플 저장소](https://github.com/google/adk-python/blob/main/contributing/samples/multi_agent_basic_config/root_agent.yaml)에서 이 샘플의 전체 코드를 참고하세요.

## 에이전트 구성 배포

코드 기반 에이전트와 동일한 절차를 사용하여 [Cloud Run](/ko/deploy/cloud-run/) 및 [Agent Runtime](/ko/deploy/agent-runtime/)에 에이전트 구성 기반 에이전트를 배포할 수 있습니다. 에이전트 구성 기반 에이전트를 준비하고 배포하는 방법에 대한 자세한 내용은 [Cloud Run](/ko/deploy/cloud-run/) 및 [Agent Runtime](/ko/deploy/agent-runtime/) 배포 가이드를 참고하세요.

## 알려진 제한 사항 {#known-limitations}

에이전트 구성 기능에는 다음과 같은 제한 사항이 있습니다.

-   **모델 지원:** `model:` 키는 모델 이름 문자열만 허용합니다. `LiteLlm`과 같이 생성자 인수가 필요한 모델을 사용하려면 Python에서 모델을 생성한 후 `model_code:` 키에서 참조하세요. `model_code:` 키는 `name:` 하위 키가 `BaseLlm` 인스턴스의 정규화된 이름인 매핑을 받습니다.

        model_code:
          name: my_library.clients.my_litellm

    `model:` 키와 `model_code:` 키는 동시에 설정할 수 없습니다.
-   **프로그래밍 언어:** 에이전트 구성 기능은 현재 도구 및 프로그래밍 코드가 필요한 기타 기능에 대해 Python 및 Java 코드를 지원합니다.
-   **ADK 도구 지원:** 다음 ADK 도구는 에이전트 구성 기능에서 지원되지만 *모든 도구가 완전히 지원되는 것은 아닙니다*.
    -   `google_search`
    -   `load_artifacts`
    -   `url_context`
    -   `exit_loop`
    -   `preload_memory`
    -   `get_user_choice`
    -   `enterprise_web_search`
    -   `load_web_page`: 웹 페이지에 액세스하려면 정규화된 경로가 필요합니다.
    -   `AgentTool`
    -   `LongRunningFunctionTool`
    -   `VertexAiSearchTool`
    -   `McpToolset`
    -   `ExampleTool`
-   **에이전트 유형 지원:** `LangGraphAgent` 및 `A2aAgent` 유형은 아직 지원되지 않습니다.

## 다음 단계

ADK 에이전트 구성으로 무엇을 어떻게 빌드할지에 대한 아이디어는 ADK [adk-samples](https://github.com/search?q=repo:google/adk-python+path:/%5Econtributing%5C/samples%5C/.*%5C/root_agent%5C.yaml$/&type=code) 저장소의 YAML 기반 에이전트 정의를 참고하세요. 에이전트 구성 형식에서 지원하는 구문 및 설정에 대한 자세한 내용은 [에이전트 구성 구문 참조](/ko/api-reference/agentconfig/)를 참고하세요.
