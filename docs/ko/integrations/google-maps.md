---
catalog_title: Google Maps
catalog_description: 장소 및 위치 데이터를 기반으로 에이전트 응답을 그라운딩합니다
catalog_icon: /integrations/assets/gemini-spark.svg
catalog_tags: ["google", "search"]
---

# ADK용 Google Maps 그라운딩 도구

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python</span><span class="lst-typescript">TypeScript</span><span class="lst-go">Go</span><span class="lst-java">Java</span><span class="lst-kotlin">Kotlin</span><span class="lst-preview">프리뷰</span>
</div>

Google Maps 그라운딩(Grounding) 도구는 Gemini 모델을 통해 Agent Development Kit(ADK) 에이전트를 Google Maps 지리공간 데이터에 연결합니다. 사용자가 위치 기반 질문을 하면, 모델은 로컬 도구 코드를 실행하지 않고도 내부적으로 Google Maps를 호출하여 장소, 리뷰, 영업시간, 길찾기 등에 대한 사실 정보를 조회합니다.

!!! example "프리뷰 (Preview)"

    Google Maps 그라운딩 도구는 프리뷰 릴리스입니다. 일부 제한 사항이 있을 수 있으며 프로덕션 환경에서의 사용은 권장되지 않습니다.

!!! warning "서비스 사용 요구 사항"

    Google Maps 기반으로 그라운딩된 결과를 표시할 때는 애플리케이션에 관련 Google Maps 출처와 저작자 표시(attribution)를 반드시 함께 표시해야 합니다. 전체 표시, 출처 표기 및 사용 요구 사항은 [Gemini API](https://ai.google.dev/gemini-api/docs/maps-grounding#service-usage-requirements) 또는 [Agent Platform](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/grounding/grounding-with-google-maps)의 Google Maps 그라운딩 문서를 참고하세요.

## 사용 사례

- **주변 장소 탐색 및 추천**: 사용자 선호도와 지리적 좌표에 맞춰 인근 레스토랑, 카페 또는 서비스를 추천합니다.
- **장소별 상세 질의응답**: 영업시간, 대표 메뉴, 접근성, 전기차 충전소, 고객 리뷰 요약 등 특정 장소에 관한 질문에 답변합니다.
- **여행 및 일정 계획**: 일일 일정을 구성하고, 이동 시간을 추정하며, 경로상의 주요 명소(POI)를 찾습니다.

## 사전 요구 사항

- 지원되는 Gemini 모델. 지원 모델 목록은 [Gemini API](https://ai.google.dev/gemini-api/docs/maps-grounding#supported-models) 또는 [Agent Platform](https://cloud.google.com/vertex-ai/generative-ai/docs/grounding/grounding-with-google-maps#supported-models) 문서를 참고하세요.
- `GOOGLE_GENAI_USE_ENTERPRISE=TRUE`, `GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_LOCATION`을 설정하여 구성된 [Google Cloud Agent Platform](/ko/get-started/google-cloud/) 자격 증명.
- 대상 언어에 맞는 ADK 설치. 설치 방법은 [ADK 빠른 시작](/ko/get-started/)을 참고하세요.

## 에이전트와 함께 사용하기

내장 Google Maps 그라운딩 도구를 에이전트의 도구 목록에 추가합니다. 모델은 사용자의 프롬프트를 바탕으로 Google Maps를 조회할 시점을 스스로 판단합니다.

=== "Python"

    ```python
    from google.adk.agents import Agent
    from google.adk.tools import google_maps_grounding

    root_agent = Agent(
        name="maps_grounding_agent",
        model="gemini-flash-latest",
        description="Answers location and place questions using Google Maps.",
        instruction=(
            "You are a local guide. Use Google Maps to answer questions about "
            "places, business hours, reviews, and nearby recommendations."
        ),
        tools=[google_maps_grounding],
    )
    ```

=== "TypeScript"

    ```typescript
    import { GOOGLE_MAPS_GROUNDING, LlmAgent } from "@google/adk";

    const rootAgent = new LlmAgent({
      name: "maps_grounding_agent",
      model: "gemini-flash-latest",
      description: "Answers location and place questions using Google Maps.",
      instruction:
        "You are a local guide. Use Google Maps to answer questions about " +
        "places, business hours, reviews, and nearby recommendations.",
      tools: [GOOGLE_MAPS_GROUNDING],
    });

    export { rootAgent };
    ```

=== "Go"

    ```go
    package main

    import (
    	"context"
    	"log"

    	"google.golang.org/adk/v2/agent"
    	"google.golang.org/adk/v2/agent/llmagent"
    	"google.golang.org/adk/v2/model/gemini"
    	"google.golang.org/adk/v2/tool"
    	"google.golang.org/adk/v2/tool/geminitool"
    	"google.golang.org/genai"
    )

    func newMapsAgent(ctx context.Context) (agent.Agent, error) {
    	model, err := gemini.NewModel(ctx, "gemini-flash-latest", &genai.ClientConfig{})
    	if err != nil {
    		return nil, err
    	}

    	return llmagent.New(llmagent.Config{
    		Name:        "maps_grounding_agent",
    		Model:       model,
    		Description: "Answers location and place questions using Google Maps.",
    		Instruction: "You are a local guide. Use Google Maps to answer questions about places, business hours, reviews, and nearby recommendations.",
    		Tools:       []tool.Tool{geminitool.GoogleMaps{}},
    	})
    }

    func main() {
    	if _, err := newMapsAgent(context.Background()); err != nil {
    		log.Fatal(err)
    	}
    }
    ```

=== "Java"

    ```java
    import com.google.adk.agents.LlmAgent;
    import com.google.adk.tools.GoogleMapsTool;

    LlmAgent rootAgent =
        LlmAgent.builder()
            .name("maps_grounding_agent")
            .model("gemini-flash-latest")
            .description("Answers location and place questions using Google Maps.")
            .instruction(
                "You are a local guide. Use Google Maps to answer questions about "
                    + "places, business hours, reviews, and nearby recommendations.")
            .tools(GoogleMapsTool.INSTANCE)
            .build();
    ```

=== "Kotlin"

    ```kotlin
    import com.google.adk.kt.agents.Instruction
    import com.google.adk.kt.agents.LlmAgent
    import com.google.adk.kt.models.Gemini
    import com.google.adk.kt.tools.GoogleMapsTool

    val rootAgent =
        LlmAgent(
            name = "maps_grounding_agent",
            model = Gemini(name = "gemini-flash-latest"),
            description = "Answers location and place questions using Google Maps.",
            instruction =
                Instruction(
                    "You are a local guide. Use Google Maps to answer questions about " +
                        "places, business hours, reviews, and nearby recommendations.",
                ),
            tools = listOf(GoogleMapsTool()),
        )
    ```

## 위치 컨텍스트 제공

사용자가 "내 근처 카페 추천해 줘"와 같은 근접성 질의를 할 때, 모델이 해당 지역에 맞는 결과를 반환할 수 있도록 에이전트의 콘텐츠 생성 설정에 지리적 좌표를 전달할 수 있습니다. ADK Python, ADK TypeScript, ADK Go, ADK Java에서는 검색 설정(`retrieval_config`)에 위도와 경도 좌표를 지정할 수 있습니다. ADK Kotlin에서는 프롬프트나 에이전트 지침에 도시, 지역 또는 주소를 직접 명시하세요.

=== "Python"

    ```python
    from google.adk.agents import Agent
    from google.adk.tools import google_maps_grounding
    from google.genai import types

    root_agent = Agent(
        name="maps_grounding_agent",
        model="gemini-flash-latest",
        description="Answers location-aware questions using Google Maps.",
        instruction=(
            "Recommend nearby places based on the user's location and preferences."
        ),
        tools=[google_maps_grounding],
        generate_content_config=types.GenerateContentConfig(
            tool_config=types.ToolConfig(
                retrieval_config=types.RetrievalConfig(
                    lat_lng=types.LatLng(
                        latitude=37.7749,
                        longitude=-122.4194,
                    ),
                    language_code="en_US",
                )
            )
        ),
    )
    ```

=== "TypeScript"

    ```typescript
    import { GOOGLE_MAPS_GROUNDING, LlmAgent } from "@google/adk";

    const rootAgent = new LlmAgent({
      name: "maps_grounding_agent",
      model: "gemini-flash-latest",
      description: "Answers location-aware questions using Google Maps.",
      instruction:
        "Recommend nearby places based on the user's location and preferences.",
      tools: [GOOGLE_MAPS_GROUNDING],
      generateContentConfig: {
        toolConfig: {
          retrievalConfig: {
            latLng: {
              latitude: 37.7749,
              longitude: -122.4194,
            },
            languageCode: "en_US",
          },
        },
      },
    });

    export { rootAgent };
    ```

=== "Go"

    ```go
    package main

    import (
    	"context"
    	"log"

    	"google.golang.org/adk/v2/agent"
    	"google.golang.org/adk/v2/agent/llmagent"
    	"google.golang.org/adk/v2/model/gemini"
    	"google.golang.org/adk/v2/tool"
    	"google.golang.org/adk/v2/tool/geminitool"
    	"google.golang.org/genai"
    )

    func newLocalizedMapsAgent(ctx context.Context) (agent.Agent, error) {
    	model, err := gemini.NewModel(ctx, "gemini-flash-latest", &genai.ClientConfig{})
    	if err != nil {
    		return nil, err
    	}

    	return llmagent.New(llmagent.Config{
    		Name:        "maps_grounding_agent",
    		Model:       model,
    		Description: "Answers location-aware questions using Google Maps.",
    		Instruction: "Recommend nearby places based on the user's location and preferences.",
    		Tools:       []tool.Tool{geminitool.GoogleMaps{}},
    		GenerateContentConfig: &genai.GenerateContentConfig{
    			ToolConfig: &genai.ToolConfig{
    				RetrievalConfig: &genai.RetrievalConfig{
    					LatLng: &genai.LatLng{
    						Latitude:  genai.Ptr(37.7749),
    						Longitude: genai.Ptr(-122.4194),
    					},
    					LanguageCode: "en_US",
    				},
    			},
    		},
    	})
    }

    func main() {
    	if _, err := newLocalizedMapsAgent(context.Background()); err != nil {
    		log.Fatal(err)
    	}
    }
    ```

=== "Java"

    ```java
    import com.google.adk.agents.LlmAgent;
    import com.google.adk.tools.GoogleMapsTool;
    import com.google.genai.types.GenerateContentConfig;
    import com.google.genai.types.LatLng;
    import com.google.genai.types.RetrievalConfig;
    import com.google.genai.types.ToolConfig;

    LlmAgent rootAgent =
        LlmAgent.builder()
            .name("maps_grounding_agent")
            .model("gemini-flash-latest")
            .description("Answers location-aware questions using Google Maps.")
            .instruction(
                "Recommend nearby places based on the user's location and preferences.")
            .tools(GoogleMapsTool.INSTANCE)
            .generateContentConfig(
                GenerateContentConfig.builder()
                    .toolConfig(
                        ToolConfig.builder()
                            .retrievalConfig(
                                RetrievalConfig.builder()
                                    .latLng(
                                        LatLng.builder()
                                            .latitude(37.7749)
                                            .longitude(-122.4194)
                                            .build())
                                    .languageCode("en_US")
                                    .build())
                            .build())
                    .build())
            .build();
    ```

## 그라운딩 메타데이터 확인

모델이 Google Maps로 응답을 그라운딩하면, 응답 이벤트에 그라운딩 청크 목록이 포함된 그라운딩 메타데이터(`groundingMetadata`)가 함께 반환됩니다. 각 Maps 청크는 애플리케이션에서 필수 출처와 링크를 렌더링할 수 있도록 장소 이름(`title`), Google Maps URI(`uri`), 장소 ID(`placeId`)를 제공합니다.

```json
{
  "groundingChunks": [
    {
      "maps": {
        "uri": "https://maps.google.com/?cid=...",
        "title": "Example Cafe",
        "placeId": "places/..."
      }
    }
  ]
}
```

각 Maps 그라운딩 청크의 `title` 및 `uri` 값을 사용하여 [Gemini API](https://ai.google.dev/gemini-api/docs/maps-grounding#service-usage-requirements) 또는 [Agent Platform](https://cloud.google.com/vertex-ai/generative-ai/docs/grounding/grounding-with-google-maps#service-usage-requirements)의 표시 및 출처 표기 요구 사항에 따라 Google Maps 출처 링크를 표시하세요.

## 사용 가능한 도구

| 도구 이름 | SDK 심볼 | 설명 |
| :--- | :--- | :--- |
| `google_maps` | Python: `google_maps_grounding` (`GoogleMapsGroundingTool`)<br>TypeScript: `GOOGLE_MAPS_GROUNDING` (`GoogleMapsGroundingTool`)<br>Go: `geminitool.GoogleMaps`<br>Java: `GoogleMapsTool.INSTANCE` (`GoogleMapsTool`)<br>Kotlin: `GoogleMapsTool` | Gemini 모델 요청에서 서버 측 Google Maps 그라운딩을 활성화합니다. |

## 제한 사항

- **Gemini 모델 전용**: 이 도구는 지원되는 Gemini 모델에서만 작동합니다. 비-Gemini 모델이나 Gemini 1.x 모델은 지원하지 않습니다.
- **로컬 함수 실행 불가**: Google Maps 그라운딩은 Gemini 백엔드 내부에서 실행되므로 클라이언트 측 함수 선언을 제공하지 않으며, 로컬 함수처럼 직접 호출할 수 없습니다.
- **다른 도구와의 병용 제한**: Gemini 모델 버전에 따라 내장 그라운딩 도구를 같은 에이전트 내에서 다른 도구와 함께 사용하지 못할 수 있습니다. 에이전트를 `AgentTool`로 래핑하는 등의 우회 방법은 [ADK 도구 제한 사항](/ko/tools/limitations/#one-tool-one-agent)을 참고하세요.
- **내장 그라운딩 대 MCP(Model Context Protocol)**: Google Maps 장소, 리뷰, 길찾기에 대해 Gemini 모델 내부 그라운딩이 필요하다면 이 내장 도구를 사용하세요. 클라이언트 측 도구 호출이 필요하거나 비-Gemini 모델을 Google Maps Grounding Lite에 연결하려면 [MCP 도구](/ko/tools-custom/mcp-tools/)를 참고하세요.

## 추가 리소스

- [Google Maps 그라운딩 (Gemini API)](https://ai.google.dev/gemini-api/docs/maps-grounding)
- [Google Maps 그라운딩 (Agent Platform)](https://cloud.google.com/vertex-ai/generative-ai/docs/grounding/grounding-with-google-maps)
- [Google Maps 및 Google Earth 법적 고지](https://www.google.com/help/legalnotices_maps/)
- [ADK용 Google Search 도구](/ko/integrations/google-search/)
- [ADK 도구 제한 사항](/ko/tools/limitations/)
