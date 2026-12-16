# クイックスタート: A2A 経由でリモートエージェントを利用する

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-typescript">TypeScript v2.5.0</span>
</div>

このクイックスタートでは、[Agent2Agent（A2A）プロトコル](https://a2a-protocol.org/)を使用して、Agent Development Kit（ADK）TypeScript エージェントからリモートエージェントを利用する方法を説明します。`RemoteA2AAgent` を使用することで、リモートの A2A サービスをローカルの ADK エージェントツリー内の標準的なサブエージェントとして扱うことができます。

## 概要

この例では、ローカルでサイコロを振り、リモートの A2A エージェントを呼び出して素数かどうかを判定するマルチエージェントシステムを構築します。

```text
┌─────────────────┐    ┌──────────────────┐    ┌────────────────────┐
│   Root Agent    │───▶│   Roll Agent     │    │   Remote Prime     │
│   (Local)       │    │   (Local)        │    │   Agent            │
│                 │    │                  │    │  (localhost:8001)  │
│                 │───▶│                  │◀───│                    │
└─────────────────┘    └──────────────────┘    └────────────────────┘
```

このサンプルは次の 3 つのエージェントで構成されています。

- **Root Agent** (`root_agent`): 専門のサブエージェントにタスクを委譲するローカルの `LlmAgent` オーケストレーターです。
- **Roll Agent** (`roll_agent`): 関数ツールを使用してサイコロを振るローカルのサブエージェントです。
- **Prime Agent** (`prime_agent`): ポート 8001 で実行されている別の A2A サーバーに素数判定を委譲する `RemoteA2AAgent` です。

## プロジェクトのセットアップ

A2A クライアントサポートは `@google/adk` に組み込まれているため、別の A2A パッケージをインストールする必要はありません。ADK TypeScript 環境をまだセットアップしていない場合は、[ADK 向け TypeScript クイックスタート](../get-started/typescript.md) に従って Node.js をインストールし、プロジェクトを初期化して、`.env` ファイルに `GEMINI_API_KEY` を設定してください。

リポジトリをクローンし、[`a2a_basic` サンプル](https://github.com/google/adk-docs/tree/main/examples/typescript/snippets/a2a/a2a_basic) に移動して依存関係をインストールします。

```bash
cd examples/typescript/snippets/a2a/a2a_basic
npm install
```

サンプルディレクトリには以下のファイルが含まれています。

```text
a2a_basic/
├── remote_a2a/
│   └── check_prime_agent.ts   # Remote agent exposed over A2A.
├── agent.ts                   # Local root agent consuming the remote agent.
├── callbacks.ts               # Request callback and metadata example.
├── package.json
└── tsconfig.json
```

## リモートエージェントサーバーの公開と起動

ローカルでリモートエージェントの利用をテストするには、`check_prime_agent` をホストする別の A2A サーバーを起動します。A2A はワイヤプロトコルであるため、リモートサーバーは ADK Python、ADK TypeScript、ADK Go、ADK Java、または任意の A2A 互換フレームワークで実行できます。

サンプルでは、`remote_a2a/check_prime_agent.ts` にリモートの素数判定エージェントを定義しています。

```typescript title="a2a_basic/remote_a2a/check_prime_agent.ts"
--8<-- "examples/typescript/snippets/a2a/a2a_basic/remote_a2a/check_prime_agent.ts"
```

`adk web` がデフォルトで使用するポート 8000 との競合を避けるため、ポート 8001 で `--a2a` フラグを指定して ADK API サーバーを起動します。

```bash
npx adk api_server --a2a --port 8001 remote_a2a
```

!!! note "ローカル開発専用"

    このコマンドは、テスト用に localhost 上で認証なしのローカルサーバーを起動します。ローカルマシンの外部に A2A サーバーを公開する前に、必ず認証を設定してください。

### リモートエージェントカードの確認

A2A プロトコルでは、各リモートエージェントが自身の ID、機能、および RPC エンドポイントを記述した**エージェントカード（agent card）**を `/.well-known/agent-card.json` で公開する必要があります。`npx adk api_server --a2a` を実行すると、ADK は `/a2a/APP_NAME/.well-known/agent-card.json` にこのカードを自動生成して提供します（`APP_NAME` は `check_prime_agent` などのエージェントファイル名またはディレクトリ名です）。

カードにアクセスできることを確認します。

```bash
- **HTTP or HTTPS URL:** Pass the agent's base URL (such as
  `http://localhost:8001/a2a/check_prime_agent/`); `RemoteA2AAgent` resolves
  `.well-known/agent-card.json` relative to it lazily on first invocation. By
```

!!! note "A2A プロトコルバージョン"

    ADK TypeScript は `@a2a-js/sdk` 0.3.x を使用しており、トップレベルの `url` および `preferredTransport` フィールドを含む A2A 0.3 エージェントカードを前提としています。

## リモートエージェントへの接続

`@google/adk/a2a` またはトップレベルの `@google/adk` パッケージから `RemoteA2AAgent` をインポートし、リモートエージェントの `name`、`description`、`agentCard` を指定して `primeAgent` を設定した上で、ローカル `LlmAgent` の `subAgents` に `primeAgent` を渡します。

```typescript title="a2a_basic/agent.ts"
--8<-- "examples/typescript/snippets/a2a/a2a_basic/agent.ts"
```

`agentCard` プロパティは次の 3 つの形式を受け入れます。

- **HTTP または HTTPS URL:** 初回呼び出し時に `RemoteA2AAgent` を使用してエージェントカードを遅延解決します。デフォルトでは、取得されたカードは HTTPS または localhost などのループバックホスト上の HTTP 経由で RPC エンドポイントを提供し、カード URL と同じオリジンを共有している必要があります。信頼できる内部デプロイでこれらのチェックを緩和するには、`resolveAgentCardOptions` を使用してください。
- **ローカルファイルパスまたは `file://` URL:** ディスクからエージェントカード JSON を読み込みます。
- **事前ロードされた `AgentCard` オブジェクト:** ネットワークフェッチを行わずにインメモリのカードオブジェクトを直接使用します。

独自の A2A クライアントライフサイクルや接続プールを管理する場合は、`agentCard` の代わりに事前初期化された `client` を渡してください。

## 利用側エージェントの実行

別のターミナルで `a2a_basic/` ディレクトリから ADK Web インターフェースを起動します。

```bash
npx adk web
```

ブラウザで http://localhost:8000 を開き、エージェントセレクターから `agent` を選択して、次のプロンプトを試してください。

**`roll_agent` を使用したローカルのサイコロ振り:**

```text
User: Roll a 6-sided die
Agent: I rolled a 6-sided die and got 4.
```

**A2A 経由で `prime_agent` に委譲されるリモートの素数判定:**

```text
User: Is 7 a prime number?
Agent: Yes, 7 is a prime number.
```

**ローカルの `roll_agent` に続いてリモートの `prime_agent` を使用する組み合わせワークフロー:**

```text
User: Roll a 10-sided die and check if the result is prime.
Agent: I rolled a 7, and 7 is a prime number.
```

## 高度な設定: コールバックとメタデータ

`beforeRequestCallbacks` と `afterRequestCallbacks` を使用して送信 A2A リクエストと受信 A2A ストリームイベントを検査または変更し、`metadata` でリクエストレベルのメタデータを付与できます。

```typescript title="a2a_basic/callbacks.ts"
--8<-- "examples/typescript/snippets/a2a/a2a_basic/callbacks.ts:callbacks"
```

- **`beforeRequestCallbacks`**: リモートエージェントへ各リクエストを送信する前に実行されます。`params` をインプレースで変更してメタデータやメッセージ設定を調整するか、拒否された（rejected）`Promise` を返してリクエストを中止します。
- **`afterRequestCallbacks`**: 各 A2A レスポンスイベントが到着した後、ADK がそれを ADK `Event` に変換する前に実行されます。それ以降の処理を停止するには、拒否された `Promise` を返します。

カスタムの `client` や `clientFactory` オーバーライド、`messageSendConfig`、`resolveAgentCardOptions` を含むすべての設定オプションについては、[`RemoteA2AAgentConfig` API リファレンス](../api-reference/typescript/interfaces/RemoteA2AAgentConfig.html)を参照してください。

## 次のステップ

- [**A2A の概要**](./intro.md): ADK で A2A エージェントカード、タスク、およびメッセージ交換がどのように機能するかを学びます。
- [**A2A プロトコルの概要**](./index.md): サポートされているすべての ADK 言語における公開および利用のクイックスタートを確認します。
- [**ADK 向け TypeScript クイックスタート**](../get-started/typescript.md): ADK TypeScript のプロジェクトセットアップ、CLI コマンド、およびローカルデバッグを復習します。
