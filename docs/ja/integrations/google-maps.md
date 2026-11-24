---
catalog_title: Google Maps
catalog_description: 場所や位置情報データに基づいてエージェントの応答をグラウンディングします
catalog_icon: /integrations/assets/gemini-spark.svg
catalog_tags: ["google", "search"]
---

# ADK 向け Google Maps グラウンディングツール

<div class="language-support-tag">
  <span class="lst-supported">ADK でサポート</span><span class="lst-python">Python</span><span class="lst-typescript">TypeScript</span><span class="lst-go">Go</span><span class="lst-java">Java</span><span class="lst-kotlin">Kotlin</span><span class="lst-preview">プレビュー</span>
</div>

Google Maps グラウンディング（Grounding）ツールは、Gemini モデルを通じて Agent Development Kit（ADK）エージェントを Google Maps の地理空間データに接続します。ユーザーが位置情報に関する質問をすると、モデルはローカルのツールコードを実行することなく内部的に Google Maps を呼び出し、場所、レビュー、営業時間、経路などの事実情報を取得します。

!!! example "プレビュー（Preview）"

    Google Maps グラウンディングツールはプレビューリリースです。制限事項がある場合があり、本番環境での使用は推奨されません。

!!! warning "サービス利用要件"

    Google Maps でグラウンディングされた結果を表示する場合は、関連する Google Maps の出典と帰属表示（attribution）をアプリケーション内に必ず表示する必要があります。表示、帰属表示、および利用要件の詳細については、[Gemini API](https://ai.google.dev/gemini-api/docs/maps-grounding#service-usage-requirements) または [Agent Platform](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/grounding/grounding-with-google-maps) の Google Maps グラウンディングドキュメントを参照してください。

## ユースケース

- **周辺のスポット検索とおすすめ**: ユーザーの好みや地理座標に合わせて、近くのレストラン、カフェ、サービスをおすすめします。
- **特定の場所に関する質問への回答**: 営業時間、おすすめメニュー、バリアフリー情報、EV 充電ステーション、ユーザーレビューの要約などに関する質問に回答します。
- **旅行・旅程プランニング**: 1 日のプラン作成、移動時間の見積もり、ルート上のスポット検索を行います。

## 前提条件

- サポートされている Gemini モデル。サポート対象モデルの一覧は、[Gemini API](https://ai.google.dev/gemini-api/docs/maps-grounding#supported-models) または [Agent Platform](https://cloud.google.com/vertex-ai/generative-ai/docs/grounding/grounding-with-google-maps#supported-models) のドキュメントを参照してください。
- `GOOGLE_GENAI_USE_ENTERPRISE=TRUE`、`GOOGLE_CLOUD_PROJECT`、`GOOGLE_CLOUD_LOCATION` を設定した [Google Cloud Agent Platform](/ja/get-started/google-cloud/) の認証情報。
- 対象言語の ADK のインストール。インストール手順は [ADK クイックスタート](/ja/get-started/) を参照してください。

## エージェントでの使用方法

組み込みの Google Maps グラウンディングツールをエージェントのツールリストに追加します。モデルはユーザーのプロンプトに基づいて、いつ Google Maps にクエリを実行するかを自動的に判断します。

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

## 位置コンテキストの提供

ユーザーが「近くのカフェを教えて」といった近隣検索クエリを尋ねた際、モデルがそのエリアに適した結果を返せるよう、エージェントのコンテンツ生成設定に地理座標を渡すことができます。ADK Python、ADK TypeScript、ADK Go、ADK Java では、検索設定（`retrieval_config`）に緯度と経度を設定できます。ADK Kotlin では、プロンプトまたはエージェントの指示に都市名、エリア、または住所を直接指定してください。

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

## グラウンディングメタデータの確認

モデルが Google Maps を使って応答をグラウンディングすると、応答イベントにグラウンディングチャンクの一覧を含むグラウンディングメタデータ（`groundingMetadata`）が含まれます。各 Maps チャンクには場所のタイトル（`title`）、Google Maps URI（`uri`）、プレイス ID（`placeId`）が含まれており、アプリケーションで必要な出典とリンクをレンダリングできます。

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

各 Maps グラウンディングチャンクの `title` と `uri` の値を使用し、[Gemini API](https://ai.google.dev/gemini-api/docs/maps-grounding#service-usage-requirements) または [Agent Platform](https://cloud.google.com/vertex-ai/generative-ai/docs/grounding/grounding-with-google-maps#service-usage-requirements) の表示および帰属表示の要件に従って Google Maps の出典リンクを表示してください。

## 利用可能なツール

| ツール名 | SDK シンボル | 説明 |
| :--- | :--- | :--- |
| `google_maps` | Python: `google_maps_grounding` (`GoogleMapsGroundingTool`)<br>TypeScript: `GOOGLE_MAPS_GROUNDING` (`GoogleMapsGroundingTool`)<br>Go: `geminitool.GoogleMaps`<br>Java: `GoogleMapsTool.INSTANCE` (`GoogleMapsTool`)<br>Kotlin: `GoogleMapsTool` | Gemini モデルリクエストでサーバー側の Google Maps グラウンディングを有効にします。 |

## 制限事項

- **Gemini モデル専用**: このツールはサポートされている Gemini モデルでのみ動作します。非 Gemini モデルおよび Gemini 1.x モデルはサポートされていません。
- **ローカル関数としては実行不可**: Google Maps グラウンディングは Gemini バックエンド内で実行されるため、クライアント側の関数宣言は提供されず、ローカル関数として直接呼び出すことはできません。
- **他のツールとの併用制限**: Gemini モデルのバージョンによっては、同じエージェント内で組み込みグラウンディングツールを他のツールと併用できない場合があります。エージェントを `AgentTool` でラップするなどの回避策については、[ADK ツールの制限事項](/ja/tools/limitations/#one-tool-one-agent) を参照してください。
- **組み込みグラウンディングと MCP（Model Context Protocol）の使い分け**: Google Maps の場所、レビュー、経路に関する Gemini モデル内グラウンディングにはこの組み込みツールを使用します。クライアント側のツール呼び出しが必要な場合や、非 Gemini モデルを Google Maps Grounding Lite に接続する場合は、[MCP ツール](/ja/tools-custom/mcp-tools/) を参照してください。

## 追加リソース

- [Google Maps グラウンディング（Gemini API）](https://ai.google.dev/gemini-api/docs/maps-grounding)
- [Google Maps グラウンディング（Agent Platform）](https://cloud.google.com/vertex-ai/generative-ai/docs/grounding/grounding-with-google-maps)
- [Google マップおよび Google Earth に関する法的通知](https://www.google.com/help/legalnotices_maps/)
- [ADK 向け Google 検索ツール](/ja/integrations/google-search/)
- [ADK ツールの制限事項](/ja/tools/limitations/)
