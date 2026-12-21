---
catalog_title: AG-UI
catalog_description: ストリーミング、状態同期、エージェント型アクション対応の対話型チャット UI を構築します
catalog_icon: /integrations/assets/ag-ui.png
---

# ADK 向け AG-UI ユーザーインターフェース

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python</span><span class="lst-typescript">TypeScript</span><span class="lst-go">Go</span><span class="lst-java">Java</span>
</div>

リッチで応答性の高い UI を備えた本格的なアプリケーションに ADK エージェントを組み込めます。
[AG-UI](https://docs.ag-ui.com/) は、エージェントとユーザー間のストリーミングイベント、
クライアント状態、双方向通信を処理するオープンプロトコルです。

[AG-UI](https://github.com/ag-ui-protocol/ag-ui) は、モバイルから Web、さらにはコマンドラインまで、
幅広い技術スタックでリッチクライアントを構築するための一貫したインターフェースを提供します。
AG-UI をサポートするクライアントには次のようなものがあります。

- [CopilotKit](https://copilotkit.ai) は、エージェントを Web アプリケーションと緊密に統合するためのツールとコンポーネントを提供します。
- [Kotlin](https://github.com/ag-ui-protocol/ag-ui/tree/main/sdks/community/kotlin)、[Java](https://github.com/ag-ui-protocol/ag-ui/tree/main/sdks/community/java)、[Go](https://github.com/ag-ui-protocol/ag-ui/tree/main/sdks/community/go/example/client) 向けのクライアント、および TypeScript による [CLI 実装](https://github.com/ag-ui-protocol/ag-ui/tree/main/apps/client-cli-example/src)

このチュートリアルでは、CopilotKit を使用して ADK エージェントをバックエンドに持つサンプルアプリを作成し、
AG-UI がサポートする主な機能を紹介します。

## クイックスタート

まず、ADK エージェントとシンプルな Web クライアントを備えたサンプルアプリケーションを作成しましょう。

1. アプリを作成します。

    ```bash
    npx copilotkit@latest create -f adk
    ```

2. Google API キーを設定します。

    ```bash
    export GOOGLE_API_KEY="your-api-key"
    ```

3. 依存関係をインストールして実行します。

    ```bash
    npm install && npm run dev
    ```

このコマンドで 2 つのサーバーが起動します。

- **http://localhost:3000** - Web UI（ブラウザでこの URL を開いてください）
- **http://localhost:8000** - ADK エージェント API（バックエンド専用）

ブラウザで [http://localhost:3000](http://localhost:3000) を開き、エージェントとチャットしてみてください。

## 機能

### チャット

チャットはエージェントを提供するうえで馴染み深いインターフェースであり、AG-UI はユーザーとエージェント間のメッセージストリーミングを処理します。

```tsx title="src/app/page.tsx"
<CopilotSidebar
  clickOutsideToClose={false}
  defaultOpen={true}
  labels={{
    title: "Popup Assistant",
    initial: "👋 Hi, there! You're chatting with an agent. This agent comes with a few tools to get you started..."
  }}
/>
```

チャット UI の詳細については、[CopilotKit のドキュメント](https://docs.copilotkit.ai/adk/agentic-chat-ui)をご覧ください。

### 生成 UI

AG-UI を使用すると、ツール情報を生成 UI（Generative UI）と共有してユーザーに表示できます。

```tsx title="src/app/page.tsx"
useRenderToolCall(
  {
    name: "get_weather",
    description: "Get the weather for a given location.",
    parameters: [{ name: "location", type: "string", required: true }],
    render: ({ args }) => {
      return <WeatherCard location={args.location} themeColor={themeColor} />;
    },
  },
  [themeColor],
);
```

生成 UI の詳細については、[CopilotKit のドキュメント](https://docs.copilotkit.ai/adk/generative-ui)をご覧ください。

### 共有状態

ADK エージェントはステートフルに構成でき、エージェントと UI の間で状態を同期することで、高度でスムーズなユーザーエクスペリエンスを実現できます。状態は双方向に同期できるため、ユーザーやアプリケーションの他の部分による変更をエージェントが自動的に認識できます。

```tsx title="src/app/page.tsx"
const { state, setState } = useCoAgent<AgentState>({
  name: "my_agent",
  initialState: {
    proverbs: [
      "A journey of a thousand miles begins with a single step.",
    ],
  },
})
```

共有状態の詳細については、[CopilotKit のドキュメント](https://docs.copilotkit.ai/adk/shared-state)をご覧ください。

## リソース

AG-UI を使用して UI に組み込めるその他の機能については、CopilotKit のドキュメントを参照してください。

- [Display Components](https://docs.copilotkit.ai/google-adk/generative-ui/display)
- [ヒューマンインザループ（Human in the Loop）](https://docs.copilotkit.ai/adk/human-in-the-loop)
- [フロントエンドアクション](https://docs.copilotkit.ai/adk/frontend-actions)

または、[AG-UI Dojo](https://dojo.ag-ui.com) で実際に試してみてください。
