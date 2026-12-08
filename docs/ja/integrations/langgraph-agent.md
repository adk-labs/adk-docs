---
catalog_title: LangGraph
catalog_description: コンパイル済みの状態グラフをシングルターンまたはマルチターンの ADK エージェントとして実行します
catalog_icon: /integrations/assets/adk.png
catalog_tags: ["connectors"]
---

# ADK 用 LangGraph エージェント

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v0.1.0</span><span class="lst-typescript">TypeScript v2.3.0</span>
</div>

ADK の `LangGraphAgent` クラスを使用すると、コンパイル済みの [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview) 状態グラフを ADK の `BaseAgent` に適合させることができます。既存の LangGraph グラフを ADK アプリケーション内で実行し、ADK セッションのメッセージをグラフに渡して、グラフの最終応答を ADK イベントとして返すことができます。

`LangGraphAgent` は `BaseAgent` を継承しているため、コンパイル済みグラフをスタンドアロンのルートエージェントとしてデプロイしたり、ADK オーケストレーターからサブエージェントとしてタスクを委任したり、[ADK ワークフロー](/ja/workflows/) 内に組み込んだりできます。

## ユースケース

- **既存の LangGraph グラフの再利用**: グラフのノード、エッジ、状態リデューサーを書き換えることなく、コンパイル済みの LangGraph ワークフローを ADK 内で実行します。
- **マルチエージェントオーケストレーション**: ADK の `Agent` またはワークフローエージェントに `LangGraphAgent` をサブエージェントとして接続し、ADK がルーティングを担当して LangGraph が特化したグラフ実行を処理するように構成できます。
- **ステートフルなマルチターン会話**: LangGraph チェックポインターを接続してターンをまたいでグラフの状態を保持するか、チェックポインターを設定しない場合は ADK にセッションイベントから会話履歴をリプレイさせます。

## 前提条件

開始する前に、以下が揃っていることを確認してください。

- ADK Python の場合は Python 3.11 以降、ADK TypeScript の場合は Node.js 24.13.0 以降
- `GOOGLE_API_KEY` としてエクスポートされた [Gemini API キー](https://aistudio.google.com/app/apikey)、または LangChain でサポートされている別のチャットモデルの認証情報

## インストール

`LangGraphAgent` クラスは ADK Python および ADK TypeScript に組み込まれています。対応する ADK パッケージとともに、LangGraph および LangChain チャットモデルプロバイダーパッケージをインストールしてください。

=== "Python"

    ```bash
    pip install "google-adk>=2.15.0" "langgraph>=1.0.10,<2" \
        "langgraph-checkpoint>=4.1.1,<5" langchain-google-genai
    ```

    `pip install "google-adk[extensions]>=2.15.0"` で ADK の `extensions` オプションを通じて LangGraph の依存関係をインストールし、あわせて `langchain-google-genai` などのチャットモデルプロバイダーパッケージをインストールすることもできます。ADK Python では LangGraph はオプショナルな依存関係であるため、`google.adk.agents` ではなく `google.adk.agents.langgraph_agent` から `LangGraphAgent` を直接インポートしてください。

=== "TypeScript"

    ```bash
    npm install @google/adk@^2.3.0 @langchain/langgraph \
        @langchain/core @langchain/google
    ```

## エージェントでの使用

`messages` フィールドを含む状態で LangGraph グラフを構築・コンパイルし、コンパイル済みグラフを `LangGraphAgent` に渡します。

### 基本設定

インメモリチェックポインターを使用して単一ノードの LangGraph グラフをコンパイルし、ADK のルートエージェントとして提供します。

=== "Python"

    ```python
    from google.adk.agents.langgraph_agent import LangGraphAgent
    from langchain_google_genai import ChatGoogleGenerativeAI
    from langgraph.checkpoint.memory import InMemorySaver
    from langgraph.graph import END, MessagesState, START, StateGraph

    model = ChatGoogleGenerativeAI(model="gemini-flash-latest")


    def assistant_node(state: MessagesState) -> dict:
        response = model.invoke(state["messages"])
        return {"messages": [response]}


    builder = StateGraph(MessagesState)
    builder.add_node("assistant", assistant_node)
    builder.add_edge(START, "assistant")
    builder.add_edge("assistant", END)

    graph = builder.compile(checkpointer=InMemorySaver())

    root_agent = LangGraphAgent(
        name="langgraph_assistant",
        description="Answers user questions using a compiled LangGraph workflow.",
        instruction="You are a helpful assistant.",
        graph=graph,
    )
    ```

=== "TypeScript"

    ```typescript
    import { type CompiledGraphLike, LangGraphAgent } from "@google/adk";
    import { ChatGoogle } from "@langchain/google/node";
    import {
      END,
      MemorySaver,
      MessagesValue,
      START,
      StateGraph,
      StateSchema,
    } from "@langchain/langgraph";

    const State = new StateSchema({
      messages: MessagesValue,
    });

    const model = new ChatGoogle({
      model: "gemini-flash-latest",
    });

    const graph = new StateGraph(State)
      .addNode("assistant", async (state) => {
        const response = await model.invoke(state.messages);
        return { messages: [response] };
      })
      .addEdge(START, "assistant")
      .addEdge("assistant", END)
      .compile({ checkpointer: new MemorySaver() });

    const rootAgent = new LangGraphAgent({
      name: "langgraph_assistant",
      description: "Answers user questions using a compiled LangGraph workflow.",
      instruction: "You are a helpful assistant.",
      // CompiledStateGraph is compatible at runtime, but its generic invoke
      // signature requires a CompiledGraphLike assertion in TypeScript.
      graph: graph as unknown as CompiledGraphLike,
    });

    export { rootAgent };
    ```

### サブエージェントとして使用する

親の ADK エージェントから `LangGraphAgent` に特化したリクエストを委任できます。親エージェントが一致するリクエストを LangGraph サブエージェントに適切にルーティングできるよう、明確な `description` を指定してください。

=== "Python"

    ```python
    from google.adk.agents import Agent
    from google.adk.agents.langgraph_agent import LangGraphAgent
    from langchain_google_genai import ChatGoogleGenerativeAI
    from langgraph.checkpoint.memory import InMemorySaver
    from langgraph.graph import END, MessagesState, START, StateGraph

    model = ChatGoogleGenerativeAI(model="gemini-flash-latest")


    def draft_node(state: MessagesState) -> dict:
        response = model.invoke(state["messages"])
        return {"messages": [response]}


    builder = StateGraph(MessagesState)
    builder.add_node("draft", draft_node)
    builder.add_edge(START, "draft")
    builder.add_edge("draft", END)

    research_agent = LangGraphAgent(
        name="research_graph_agent",
        description="Synthesizes research notes into structured summaries.",
        instruction="Summarize the user's topic clearly and concisely.",
        graph=builder.compile(checkpointer=InMemorySaver()),
    )

    root_agent = Agent(
        model="gemini-flash-latest",
        name="coordinator_agent",
        instruction=(
            "Route research summary requests to research_graph_agent. "
            "Answer general questions directly."
        ),
        sub_agents=[research_agent],
    )
    ```

=== "TypeScript"

    ```typescript
    import { type CompiledGraphLike, LangGraphAgent, LlmAgent } from "@google/adk";
    import { ChatGoogle } from "@langchain/google/node";
    import {
      END,
      MemorySaver,
      MessagesValue,
      START,
      StateGraph,
      StateSchema,
    } from "@langchain/langgraph";

    const State = new StateSchema({
      messages: MessagesValue,
    });

    const model = new ChatGoogle({
      model: "gemini-flash-latest",
    });

    const researchGraph = new StateGraph(State)
      .addNode("draft", async (state) => {
        const response = await model.invoke(state.messages);
        return { messages: [response] };
      })
      .addEdge(START, "draft")
      .addEdge("draft", END)
      .compile({ checkpointer: new MemorySaver() });

    const researchAgent = new LangGraphAgent({
      name: "research_graph_agent",
      description: "Synthesizes research notes into structured summaries.",
      instruction: "Summarize the user's topic clearly and concisely.",
      graph: researchGraph as unknown as CompiledGraphLike,
    });

    const rootAgent = new LlmAgent({
      model: "gemini-flash-latest",
      name: "coordinator_agent",
      instruction:
        "Route research summary requests to research_graph_agent. " +
        "Answer general questions directly.",
      subAgents: [researchAgent],
    });

    export { rootAgent };
    ```

## 仕組み

各ターンにおいて、`LangGraphAgent` は次の 4 つのステップで ADK の[セッション](/ja/sessions/)と LangGraph のグラフ状態を橋渡しします。

1. **スレッド ID の導出**: エージェントは、アクティブな ADK セッションから導出された `configurable.thread_id` を含む LangGraph の実行可能（runnable）設定を構築します。
2. **システム指示（instruction）の先頭への追加**: `instruction` を設定しており、かつ現在のスレッドに対してグラフに保存済みのメッセージがまだない場合、エージェントは `instruction` を含むシステムメッセージを先頭に追加します。チェックポインターにそのスレッドの以前のメッセージがすでに保存されている場合、`instruction` は再送信されません。
3. **セッションメッセージの選択**:
   - **チェックポインターがある場合**: エージェントは LangGraph が以前のターンを永続化しているものとみなし、親コーディネーターの委任イベントなどの末尾にある非ユーザーイベントをスキップして、直近の連続したユーザーメッセージのみを送信します。
   - **チェックポインターがない場合**: エージェントは ADK セッションのイベントリストから、すべてのユーザーメッセージと、この `LangGraphAgent` が生成したすべての過去の応答をリプレイします。親コーディネーターなど、他のエージェントが生成したイベントは除外されます。
4. **グラフの呼び出し（invocation）と ADK イベントの出力**: エージェントは `{ "messages": messages }` と実行可能設定を指定してコンパイル済みグラフを呼び出し、返された `messages` リストの最後のメッセージからテキストを抽出して、このエージェントが作成した単一の ADK `Event` を出力（yield）します。

### チェックポインターとスレッドの分離

インメモリまたはデータベースバックエンドのチェックポインターなど、LangGraph チェックポインターを指定してグラフをコンパイルすると、ADK は各セッションを LangGraph のスレッド ID にマッピングします。

- **Python**: セッション ID が一致する場合でもアプリやユーザー間でチェックポイントスレッドを分離するため、ADK は `(app_name, user_id, session_id)` を SHA-256 でハッシュ化して `configurable.thread_id` を自動的に導出します。
- **TypeScript**: ADK は `session.id` をそのまま `configurable.thread_id` として渡します。永続チェックポインターバックエンドを共有する場合は、ユーザーおよびアプリケーション全体でセッション ID が一意になるようにしてください。

!!! warning "Python での永続チェックポインター"

    Python で永続 LangGraph チェックポインターを使用する場合は、`google-adk[extensions]` に含まれる `langgraph-checkpoint>=4.1.1` をインストールし、LangGraph をインポートしてグラフをコンパイルする前に環境変数 `LANGGRAPH_STRICT_MSGPACK=true` を設定してください。この環境変数は、保存されたチェックポイントに対する LangGraph の厳格な msgpack デシリアライズ許可リストを有効にします。チェックポインターの設定およびシリアライズの詳細については、[LangGraph の永続化（persistence）ドキュメント](https://docs.langchain.com/oss/python/langgraph/persistence)を参照してください。

## 設定オプション

`LangGraphAgent` をインスタンス化する際は、以下のオプションを使用します。

=== "Python"

    | オプション | 型 | デフォルト | 説明 |
    | :--- | :--- | :--- | :--- |
    | `name`{ style="white-space: nowrap" } | `str` | 必須 | エージェントツリー内で一意のエージェント識別子です。有効な識別子である必要があり、`"user"` は使用できません。 |
    | `graph`{ style="white-space: nowrap" } | `CompiledStateGraph`{ style="white-space: nowrap" } | 必須 | `messages` 状態キーを持つコンパイル済みの LangGraph グラフです。 |
    | `instruction`{ style="white-space: nowrap" } | `str` | `""` | グラフの状態に既存のメッセージがない場合、システムメッセージとして先頭に追加されるシステム指示です。 |
    | `description`{ style="white-space: nowrap" } | `str` | `""` | エージェントの機能の短い要約です。親エージェントが委任するかどうかを判断する際に使用します。 |

    `LangGraphAgent` クラスは、`sub_agents`、`before_agent_callback`、`after_agent_callback` などの標準的な `BaseAgent` オプションもサポートしています。

=== "TypeScript"

    | オプション | 型 | デフォルト | 説明 |
    | :--- | :--- | :--- | :--- |
    | `name`{ style="white-space: nowrap" } | `string` | 必須 | エージェントツリー内で一意のエージェント識別子です。有効な識別子である必要があり、`"user"` は使用できません。 |
    | `graph`{ style="white-space: nowrap" } | `CompiledGraphLike`{ style="white-space: nowrap" } | 必須 | `messages` 状態キーを持つコンパイル済みの LangGraph グラフです。`@langchain/langgraph` の `CompiledStateGraph` を `CompiledGraphLike` にアサートしてください。 |
    | `instruction`{ style="white-space: nowrap" } | `string` | `""` | グラフの状態に既存のメッセージがない場合、システムメッセージとして先頭に追加されるシステム指示です。 |
    | `description`{ style="white-space: nowrap" } | `string` | `""` | エージェントの機能の短い要約です。親エージェントが委任するかどうかを判断する際に使用します。 |

    `LangGraphAgent` クラスは、`subAgents`、`beforeAgentCallback`、`afterAgentCallback` などの標準的な `BaseAgent` オプションもサポートしています。

## 制限事項

`LangGraphAgent` を使用する前に、以下の制限事項を確認してください。

- **テキスト専用・非ライブ実行**: `LangGraphAgent` クラスは、各 ADK セッションイベントの最初のパートである `parts[0]` のテキストのみをグラフに送信し、最終的に返されたメッセージからもテキストコンテンツのみを抽出します。画像や音声などの非テキストのマルチモーダルパートや双方向ライブストリーミングはサポートされておらず、非テキスト入力を渡すとバリデーションエラーが発生する場合があります。
- **ターンあたり単一の最終イベント**: LangGraph の中間ノードステップやツール呼び出しはグラフ呼び出しの内部で実行され、エージェントがそれらを個別の ADK イベントとしてストリーミングすることはありません。
- **空でない `messages` 出力が必須**: コンパイル済みグラフは、出力の `messages` リストに少なくとも 1 つのメッセージを返す必要があります。

## 追加リソース

- [LangGraph Python ドキュメント](https://docs.langchain.com/oss/python/langgraph/overview)
- [LangGraph JavaScript および TypeScript ドキュメント](https://docs.langchain.com/oss/javascript/langgraph/overview)
- [LangGraph の永続化とチェックポインター（Python）](https://docs.langchain.com/oss/python/langgraph/persistence)
- [LangGraph の永続化とチェックポインター（TypeScript）](https://docs.langchain.com/oss/javascript/langgraph/persistence)
- [PyPI の LangGraph](https://pypi.org/project/langgraph/)
- [GitHub の LangGraph（Python）](https://github.com/langchain-ai/langgraph)
- [GitHub の LangGraph.js（TypeScript）](https://github.com/langchain-ai/langgraphjs)
- [ADK TypeScript `LangGraphAgent` API リファレンス](/ja/api-reference/typescript/classes/LangGraphAgent.html)
- [ADK エージェントの概要](/ja/agents/)
