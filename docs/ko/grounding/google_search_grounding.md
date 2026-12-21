# 에이전트를 위한 Google 검색 그라운딩

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v0.1.0</span><span class="lst-typescript">TypeScript v0.2.0</span><span class="lst-java">Java v0.1.0</span>
</div>

[Google 검색 그라운딩 도구](/ko/integrations/google-search/)는 AI 에이전트를 Google 검색에 직접 연결하는 ADK(Agent Development Kit)의 강력한 기능입니다. 에이전트에게 웹에서 공신력 있는 실시간 정보에 대한 액세스 권한을 제공하면 최신 이벤트, 현재 날씨, 주가 또는 모델의 학습 윈도우 범위를 벗어난 기타 동적 데이터에 대한 질문에 답변할 수 있습니다. 에이전트는 언제 검색할지 자동으로 판단하며, 적절한 인용 출처와 함께 검색 결과를 응답에 매끄럽게 통합합니다.

## 그라운딩된 에이전트 생성하기

Google 검색 그라운딩(Grounding)을 활성화하려면 에이전트 정의에 검색 도구를 포함합니다.

=== "Python"

    ```python
    from google.adk.agents import Agent
    from google.adk.tools import google_search

    root_agent = Agent(
        name="google_search_agent",
        model="gemini-flash-latest",
        instruction="Answer questions using Google Search when needed. Always cite sources.",
        description="Professional search assistant with Google Search capabilities",
        tools=[google_search]
    )
    ```

=== "TypeScript"

    ```typescript
    import { LlmAgent, GOOGLE_SEARCH } from '@google/adk';

    const rootAgent = new LlmAgent({
        name: "google_search_agent",
        model: "gemini-flash-latest",
        instruction: "Answer questions using Google Search when needed. Always cite sources.",
        description: "Professional search assistant with Google Search capabilities",
        tools: [GOOGLE_SEARCH],
    });
    ```

=== "Java"

    ```java
    import com.google.adk.agents.LlmAgent;
    import com.google.adk.tools.GoogleSearchTool;

    LlmAgent rootAgent = LlmAgent.builder()
        .name("google_search_agent")
        .model("gemini-flash-latest")
        .instruction("Answer questions using Google Search when needed. Always cite sources.")
        .description("Professional search assistant with Google Search capabilities")
        .tools(GoogleSearchTool.INSTANCE)
        .build();
    ```

## Google 검색 그라운딩 작동 방식

그라운딩(Grounding)은 에이전트를 웹의 실시간 정보와 연결하여 더 정확하고 최신 상태의 응답을 생성할 수 있도록 하는 프로세스입니다. 사용자 프롬프트에 모델이 학습하지 않은 정보나 시의성이 중요한 정보가 필요한 경우, 에이전트의 기반 대규모 언어 모델(LLM)은 관련 사실을 찾기 위해 `google_search` 도구를 호출할지 지능적으로 판단합니다.

### 데이터 흐름 다이어그램

다음 다이어그램은 사용자 질의가 그라운딩된 응답으로 이어지는 단계별 프로세스를 보여줍니다.

![Google 검색 그라운딩 데이터 흐름](../assets/google_search_grd_dataflow.png)

### 상세 설명

그라운딩 에이전트는 다이어그램에 설명된 데이터 흐름을 사용하여 외부 정보를 조회하고 처리하여 사용자에게 제공되는 최종 답변에 통합합니다.

1. **사용자 쿼리**: 최종 사용자가 질문을 하거나 요청을 보내 에이전트와 상호작용합니다.
2. **ADK 오케스트레이션**: Agent Development Kit가 에이전트의 동작을 오케스트레이션하고 사용자의 메시지를 에이전트 코어로 전달합니다.
3. **LLM 분석 및 도구 호출**: 에이전트의 LLM(예: Gemini 모델)이 프롬프트를 분석합니다. 외부의 최신 정보가 필요하다고 판단하면 `google_search` 도구를 호출하여 그라운딩 메커니즘을 트리거합니다. 이는 최신 뉴스, 날씨 또는 모델의 학습 데이터에 없는 사실에 대한 질의에 답변할 때 적합합니다.
4. **그라운딩 서비스 상호작용**: `google_search` 도구는 내부 그라운딩 서비스와 상호작용하며, 이 서비스는 하나 이상의 검색 쿼리를 구성해 Google 검색 인덱스로 전송합니다.
5. **컨텍스트 주입**: 그라운딩 서비스는 관련 웹페이지와 스니펫을 가져온 뒤, 최종 응답이 생성되기 전에 이러한 검색 결과를 모델의 컨텍스트에 통합합니다. 이 핵심 단계를 통해 모델은 실시간 사실 데이터를 바탕으로 "추론"할 수 있습니다.
6. **그라운딩된 응답 생성**: 최신 검색 결과를 전달받은 LLM은 조회된 정보를 반영하여 응답을 생성합니다.
7. **출처와 함께 응답 표시**: ADK는 출처 URL과 `groundingMetadata`가 포함된 최종 그라운딩 응답을 수신하여 출처 표시와 함께 사용자에게 전달합니다. 이를 통해 최종 사용자는 정보를 직접 검증할 수 있으며 에이전트 답변에 대한 신뢰도가 높아집니다.

### 오류 응답 및 그라운딩 메타데이터 이해하기

에이전트가 Google 검색을 사용하여 응답을 그라운딩하면 최종 텍스트 답변뿐만 아니라 해당 답변을 생성하는 데 사용한 출처에 관한 상세 메타데이터도 함께 반환합니다. 이 메타데이터는 응답을 검증하고 원본 출처를 표시하는 데 핵심적인 역할을 합니다.

#### 그라운딩된 응답의 예시

다음은 그라운딩된 쿼리 후 모델이 반환한 콘텐츠 객체의 예시입니다.

**최종 답변 텍스트:**

```text
"네, 인터 마이애미는 FIFA 클럽 월드컵에서 마지막 경기에서 승리했습니다. 2차 조별 리그 경기에서 FC 포르투를 2-1로 이겼습니다. 토너먼트의 첫 경기는 알 아흘리 FC와 0-0 무승부였습니다. 인터 마이애미는 2025년 6월 23일 월요일에 팔메이라스를 상대로 3차 조별 리그 경기를 치를 예정입니다."
```

**그라운딩 메타데이터 스니펫:**

```json
"groundingMetadata": {
  "groundingChunks": [
    { "web": { "title": "mlssoccer.com", "uri": "..." } },
    { "web": { "title": "intermiamicf.com", "uri": "..." } },
    { "web": { "title": "mlssoccer.com", "uri": "..." } }
  ],
  "groundingSupports": [
    {
      "groundingChunkIndices": [0, 1],
      "segment": {
        "startIndex": 65,
        "endIndex": 126,
        "text": "2차 조별 리그 경기에서 FC 포르투를 2-1로 이겼습니다."
      }
    },
    {
      "groundingChunkIndices": [1],
      "segment": {
        "startIndex": 127,
        "endIndex": 196,
        "text": "토너먼트의 첫 경기는 알 아흘리 FC와 0-0 무승부였습니다."
      }
    },
    {
      "groundingChunkIndices": [0, 2],
      "segment": {
        "startIndex": 197,
        "endIndex": 303,
        "text": "인터 마이애미는 2025년 6월 23일 월요일에 팔메이라스를 상대로 3차 조별 리그 경기를 치를 예정입니다."
      }
    }
  ],
  "searchEntryPoint": { ... }
}
```

#### 응답을 해석하는 방법

메타데이터는 모델이 생성한 텍스트와 이를 뒷받침하는 출처 간의 연결 정보를 제공합니다. 단계별 구조는 다음과 같습니다.

1. **groundingChunks**: 모델이 참조한 웹페이지 목록입니다. 각 청크에는 웹페이지의 제목과 출처로 연결되는 `uri`가 포함됩니다.
2. **groundingSupports**: 최종 답변의 특정 문장을 `groundingChunks`의 출처에 연결하는 목록입니다.
   * **segment**: `startIndex`, `endIndex`, 그리고 텍스트 자체로 정의되는 최종 텍스트 답변의 특정 구간을 식별합니다.
   * **groundingChunkIndices**: `groundingChunks`에 나열된 출처에 해당하는 인덱스 번호 배열입니다. 예를 들어, "FC 포르투를 2-1로 이겼습니다..."라는 문장은 인덱스 0과 1의 `groundingChunks` 정보로 뒷받침됩니다.

### Google 검색 그라운딩 응답 표시 방법

그라운딩을 사용할 때는 인용 출처와 검색 제안을 포함한 정보를 최종 사용자에게 올바르게 표시하는 것이 중요합니다. 이를 통해 신뢰를 높이고 사용자가 정보를 직접 검증할 수 있습니다.

#### 검색 제안 표시

`groundingMetadata`의 `searchEntryPoint` 객체에는 추천 검색어를 표시하기 위해 미리 서식이 지정된 HTML이 포함되어 있습니다. 일반적으로 사용자가 관련 주제를 탐색할 수 있도록 클릭 가능한 칩(chip) 형태로 렌더링됩니다.

**`searchEntryPoint`에서 렌더링된 HTML:** 메타데이터는 Google 로고와 관련 검색어 칩이 포함된 검색 제안 바를 렌더링하는 데 필요한 HTML 및 CSS를 제공합니다. 이 HTML을 애플리케이션의 프런트엔드에 직접 통합하면 검색 제안이 의도한 대로 표시됩니다.

자세한 내용은 Google Cloud 문서의 [Google 검색 제안 사용](https://cloud.google.com/vertex-ai/generative-ai/docs/grounding/grounding-search-suggestions)을 참고하세요.
