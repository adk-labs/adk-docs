# エージェント向けの Google 検索グラウンディング

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v0.1.0</span><span class="lst-typescript">TypeScript v0.2.0</span><span class="lst-java">Java v0.1.0</span>
</div>

[Google 検索グラウンディングツール](/ja/integrations/google-search/)は、AI エージェントを Google 検索に直接接続する Agent Development Kit (ADK) の強力な機能です。ウェブからのリアルタイムで信頼できる情報へのアクセスをエージェントに与えることで、最近の出来事、現在の天気、株価、またはモデルのトレーニングウィンドウ外のその他の動的データに関する質問に回答できるようになります。エージェントは検索するタイミングを自動的に判断し、適切な引用元とともに結果を応答にシームレスに組み込みます。

## グラウンディング対応エージェントを作成する

Google 検索グラウンディング（Grounding）を有効にするには、エージェント定義に検索ツールを含めます。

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

## Google 検索によるグラウンディングの仕組み

グラウンディング（Grounding）は、エージェントをウェブからのリアルタイム情報に接続し、より正確で最新の応答を生成できるようにするプロセスです。ユーザーのプロンプトがモデルのトレーニング対象外の情報や時間的制約のある情報を必要とする場合、エージェントの基盤となる大規模言語モデル（LLM）は、関連する事実を見つけるために `google_search` ツールを呼び出すことをインテリジェントに判断します。

### データフロー図

この図は、ユーザーのクエリがグラウンディングされた応答になるまでのステップバイステップのプロセスを示しています。

![Google 検索グラウンディングのデータフロー](../assets/google_search_grd_dataflow.png)

### 詳細な説明

グラウンディングエージェントは、図に示されているデータフローを使用して、外部情報を取得、処理し、ユーザーに提示される最終的な回答に組み込みます。

1. **ユーザーのクエリ**: エンドユーザーは、質問をしたりコマンドを与えたりして、エージェントと対話します。
2. **ADK のオーケストレーション**: Agent Development Kit は、エージェントの動作をオーケストレーションし、ユーザーのメッセージをエージェントのコアに渡します。
3. **LLM 分析とツール呼び出し**: エージェントの LLM（例: Gemini モデル）はプロンプトを分析します。外部の最新情報が必要であると判断した場合、`google_search` ツールを呼び出すことでグラウンディングメカニズムをトリガーします。これは、最近のニュース、天気、またはモデルのトレーニングデータにない事実に関するクエリに回答するのに最適です。
4. **グラウンディングサービスとの対話**: `google_search` ツールは、Google 検索インデックスに 1 つ以上のクエリを作成して送信する内部グラウンディングサービスと対話します。
5. **コンテキストの注入**: グラウンディングサービスは関連するウェブページとスニペットを取得し、最終的な応答が生成される前にこれらの検索結果をモデルのコンテキストに統合します。この重要なステップにより、モデルは事実に基づくリアルタイムデータをもとに「推論」できます。
6. **グラウンディングされた応答の生成**: 新しい検索結果を受け取った LLM は、取得した情報を取り入れた応答を生成します。
7. **情報源を伴う応答の提示**: ADK は、必要な情報源の URL と `groundingMetadata` を含む最終的なグラウンディングされた応答を受け取り、出典表示とともにユーザーに提示します。これにより、エンドユーザーは情報を検証し、エージェントの回答への信頼を築くことができます。

### エラー応答とグラウンディングメタデータの理解

エージェントが Google 検索を使用して応答をグラウンディングする場合、最終的なテキスト回答だけでなく、その回答を生成するために使用した情報源を含む詳細な情報セットを返します。このメタデータは、応答を検証し、元の情報源に帰属表示を提供するために非常に重要です。

#### グラウンディングされた応答の例

以下は、グラウンディングされたクエリ後にモデルによって返されるコンテンツオブジェクトの例です。

**最終回答テキスト:**

```text
"はい、インテルマイアミは FIFA クラブワールドカップで最後の試合に勝利しました。2 回目のグループステージマッチで FC ポルトを 2-1 で破りました。この大会での最初の試合は、アル・アハリ FC との 0-0 の引き分けでした。インテルマイアミは、2025 年 6 月 23 日月曜日にパルメイラスと 3 回目のグループステージマッチを行う予定です。"
```

**グラウンディングメタデータスニペット:**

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
        "text": "2 回目のグループステージマッチで FC ポルトを 2-1 で破りました。"
      }
    },
    {
      "groundingChunkIndices": [1],
      "segment": {
        "startIndex": 127,
        "endIndex": 196,
        "text": "この大会での最初の試合は、アル・アハリ FC との 0-0 の引き分けでした。"
      }
    },
    {
      "groundingChunkIndices": [0, 2],
      "segment": {
        "startIndex": 197,
        "endIndex": 303,
        "text": "インテルマイアミは、2025 年 6 月 23 日月曜日にパルメイラスと 3 回目のグループステージマッチを行う予定です。"
      }
    }
  ],
  "searchEntryPoint": { ... }
}
```

#### 応答の解釈方法

メタデータは、モデルが生成したテキストと、それをサポートする情報源との間のリンクを提供します。以下に段階的な内訳を示します。

1. **groundingChunks**: これは、モデルが参照したウェブページのリストです。各チャンクには、ウェブページのタイトルと情報源にリンクする `uri` が含まれています。
2. **groundingSupports**: このリストは、最終的な回答の特定の文を `groundingChunks` の情報源に接続します。
   * **segment**: このオブジェクトは、`startIndex`、`endIndex`、およびテキスト自体によって定義される、最終的なテキスト回答の特定の部分を識別します。
   * **groundingChunkIndices**: この配列には、`groundingChunks` にリストされている情報源に対応するインデックス番号が含まれています。たとえば、「FC ポルトを 2-1 で破りました...」という文は、インデックス 0 と 1 の `groundingChunks` の情報によって裏付けられています。

### Google 検索でグラウンディングされた応答を表示する方法

グラウンディングを使用する上で重要な部分は、引用や検索候補を含む情報をエンドユーザーに正しく表示することです。これにより、信頼が構築され、ユーザーは情報を検証できます。

#### 検索候補の表示

`groundingMetadata` の `searchEntryPoint` オブジェクトには、検索クエリの候補を表示するための事前フォーマットされた HTML が含まれています。これらは通常、ユーザーが関連トピックを探索できるように、クリック可能なチップとしてレンダリングされます。

**`searchEntryPoint` からレンダリングされた HTML:** メタデータは、Google ロゴや関連クエリのチップを含む検索候補バーをレンダリングするために必要な HTML と CSS を提供します。この HTML をアプリケーションのフロントエンドに直接統合すると、候補は意図どおりに表示されます。

詳細については、Google Cloud ドキュメントの[Google 検索候補の使用](https://cloud.google.com/vertex-ai/generative-ai/docs/grounding/grounding-search-suggestions)を参照してください。
