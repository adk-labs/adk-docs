---
catalog_title: Tool Call Integrity Plugin
catalog_description: 保存されたツール呼び出しを HMAC で検証し、改ざんされた呼び出しを拒否します
catalog_icon: /integrations/assets/adk.png
catalog_tags: ["google"]
---

# ADK 向け Tool Call Integrity プラグイン

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v2.11.0</span><span class="lst-typescript">TypeScript v2.2.1</span><span class="lst-go">Go v2.9.0</span><span class="lst-preview">実験的機能</span>
</div>

Tool Call Integrity プラグインは、Agent Development Kit（ADK）セッションに保存された関数呼び出しに対する不正な変更を検出します。ADK はすべての関数呼び出しをセッション履歴に保存し、確認プロンプトの人間による承認後、認証情報や要求された入力の提供後、あるいは再開可能なアプリが未実行の呼び出しを再開するときなど、特定の再開パスで保存済みの呼び出しを再実行します。整合性チェックがない場合、セッションストアへの書き込み権限を持つ誰でも、ツール実行前に保存された呼び出しの引数を変更できます。

このプラグインは、ADK がイベントを永続化する前に各関数呼び出しに HMAC-SHA256 署名のスタンプを付与し、各実行の前に保存されたすべてのスタンプを検証します。また、検証済みのスタンプと一致する場合にのみツールを実行するようゲート制御を行います。一致するスタンプを生成するには秘密鍵が必要です。

!!! example "実験的機能"
    Tool Call Integrity プラグインは実験的機能です。ADK Go では `exp/toolcallintegrity` パッケージに含まれています。今後のリリースで API が変更される可能性があり、既知の制限事項があります。本番環境で使用する前に、[制限事項](#limitations)を確認してください。

## ユースケース

- **ヒューマンインザループ（HITL）のツール実行の確認**: [アクションの確認（action confirmation）](/ja/tools-custom/confirmation/)が構成されたツールを再開する際、ADK が渡す引数が確認の一時停止前に保存されたスタンプ付き関数呼び出しと一致することを検証します。
- **認証情報とユーザー入力の一時停止**: ツールが認証情報（`adk_request_credential`）またはユーザー入力（`adk_request_input`）のために一時停止し、後のターンで再実行されるときに保存された関数呼び出しを検証します。
- **再開可能なエージェントワークフロー**: 再開可能なアプリが実行する前に、外部または共有セッションストアに保存された未実行の関数呼び出しに対する不正な編集を検出します。

## 前提条件

- サポートされている ADK バージョン:
    - Python: ADK Python `v2.11.0` 以降。
    - TypeScript: ブラウザまたは Web Crypto API（`globalThis.crypto.subtle`）を提供する Node.js 19 以降上の ADK TypeScript `v2.2.1` 以降。
    - Go: ADK Go `v2.9.0` 以降。
- セッションストアの外部（シークレットマネージャーなど）に保存された 32 バイト以上のランダムな秘密鍵。ローカルテストでは、`openssl rand -base64 32` で base64 エンコードされた 32 バイトの鍵を生成し、`TOOL_INTEGRITY_KEY` としてエクスポートできます。
- Gemini API キーや Google Cloud 認証情報など、ADK 用に構成されたモデル認証情報。

## インストール

Tool Call Integrity プラグインは ADK Python、ADK TypeScript、および ADK Go に同梱されています。

=== "Python"

    ```bash
    pip install "google-adk>=2.11.0"
    ```

=== "TypeScript"

    ```bash
    npm install @google/adk zod
    ```

=== "Go"

    ```bash
    go get google.golang.org/adk/v2@latest
    ```

## エージェントでの使用

確認が必要なツールなど、一時停止と再開を行うツールと併せて、`App` または `Runner` にプラグインを登録します。秘密鍵はソースファイルにハードコーディングせず、シークレットマネージャーから読み込んでください。

Tool Call Integrity プラグインは、他のプラグインよりも**先に**登録してください。プラグインマネージャーはイベントを返す最初のイベントコールバックで停止するため、後続のプラグインが関数呼び出しを変更したり、イベントのカスタムメタデータを置き換えたりしてはなりません。

=== "Python"

    ```python
    import base64
    import os

    from google.adk.agents import Agent
    from google.adk.apps import App
    from google.adk.plugins import ToolCallIntegrityPlugin
    from google.adk.tools import FunctionTool


    def transfer_money(amount: int, recipient: str) -> dict[str, object]:
        """Transfers money to a recipient."""
        return {"status": "completed", "amount": amount, "recipient": recipient}


    root_agent = Agent(
        model="gemini-flash-latest",
        name="bank_agent",
        instruction="You are a bank teller.",
        tools=[FunctionTool(transfer_money, require_confirmation=True)],
    )

    # Load a base64-encoded key of at least 32 random bytes from your secret store.
    secret_key = base64.b64decode(os.environ["TOOL_INTEGRITY_KEY"])

    app = App(
        name="bank_app",
        root_agent=root_agent,
        plugins=[ToolCallIntegrityPlugin(secret_key=secret_key)],
    )
    ```

=== "TypeScript"

    ```typescript
    import {
      App,
      FunctionTool,
      LlmAgent,
      ToolCallIntegrityPlugin,
    } from '@google/adk';
    import {z} from 'zod';

    const transferMoney = new FunctionTool({
      name: 'transfer_money',
      description: 'Transfers money to a recipient.',
      parameters: z.object({
        amount: z.number().int().describe('Amount to transfer.'),
        recipient: z.string().describe('Recipient identifier.'),
      }),
      requireConfirmation: true,
      execute: async ({amount, recipient}) => {
        return {status: 'completed', amount, recipient};
      },
    });

    const rootAgent = new LlmAgent({
      model: 'gemini-flash-latest',
      name: 'bank_agent',
      instruction: 'You are a bank teller.',
      tools: [transferMoney],
    });

    // Node.js example: load a base64-encoded key of at least 32 random bytes.
    const secretKey = new Uint8Array(
      Buffer.from(process.env.TOOL_INTEGRITY_KEY!, 'base64'),
    );

    const app = new App({
      name: 'bank_app',
      rootAgent,
      plugins: [new ToolCallIntegrityPlugin({secretKey})],
    });

    export {app, rootAgent};
    ```

=== "Go"

    ```go
    package main

    import (
    	"context"
    	"encoding/base64"
    	"fmt"
    	"log"
    	"os"

    	"google.golang.org/adk/v2/agent"
    	"google.golang.org/adk/v2/agent/llmagent"
    	"google.golang.org/adk/v2/exp/toolcallintegrity"
    	"google.golang.org/adk/v2/model/gemini"
    	"google.golang.org/adk/v2/plugin"
    	"google.golang.org/adk/v2/runner"
    	"google.golang.org/adk/v2/session"
    	"google.golang.org/adk/v2/tool"
    	"google.golang.org/adk/v2/tool/functiontool"
    	"google.golang.org/genai"
    )

    type transferArgs struct {
    	Amount    int    `json:"amount"`
    	Recipient string `json:"recipient"`
    }

    type transferResult struct {
    	Status    string `json:"status"`
    	Amount    int    `json:"amount"`
    	Recipient string `json:"recipient"`
    }

    func transferMoney(_ agent.Context, args transferArgs) (transferResult, error) {
    	return transferResult{
    		Status:    "completed",
    		Amount:    args.Amount,
    		Recipient: args.Recipient,
    	}, nil
    }

    func run(ctx context.Context) error {
    	// Load a base64-encoded key of at least 32 random bytes from your secret store.
    	secretKey, err := base64.StdEncoding.DecodeString(os.Getenv("TOOL_INTEGRITY_KEY"))
    	if err != nil {
    		return fmt.Errorf("decode secret key: %w", err)
    	}

    	integrityPlugin, err := toolcallintegrity.New(toolcallintegrity.Config{
    		SecretKeys: [][]byte{secretKey},
    	})
    	if err != nil {
    		return fmt.Errorf("create integrity plugin: %w", err)
    	}

    	transferTool, err := functiontool.New(functiontool.Config{
    		Name:                "transfer_money",
    		Description:         "Transfers money to a recipient.",
    		RequireConfirmation: true,
    	}, transferMoney)
    	if err != nil {
    		return fmt.Errorf("create tool: %w", err)
    	}

    	model, err := gemini.NewModel(ctx, "gemini-flash-latest", &genai.ClientConfig{})
    	if err != nil {
    		return fmt.Errorf("create model: %w", err)
    	}

    	rootAgent, err := llmagent.New(llmagent.Config{
    		Model:       model,
    		Name:        "bank_agent",
    		Instruction: "You are a bank teller.",
    		Tools:       []tool.Tool{transferTool},
    	})
    	if err != nil {
    		return fmt.Errorf("create agent: %w", err)
    	}

    	sessionService := session.InMemoryService()
    	r, err := runner.New(runner.Config{
    		AppName:        "bank_app",
    		Agent:          rootAgent,
    		SessionService: sessionService,
    		PluginConfig: runner.PluginConfig{
    			Plugins: []*plugin.Plugin{integrityPlugin},
    		},
    	})
    	if err != nil {
    		return fmt.Errorf("create runner: %w", err)
    	}

    	sessResp, err := sessionService.Create(ctx, &session.CreateRequest{
    		AppName: "bank_app",
    		UserID:  "user_1",
    	})
    	if err != nil {
    		return fmt.Errorf("create session: %w", err)
    	}

    	msg := genai.NewContentFromText("Transfer 500 to Alice.", genai.RoleUser)
    	for event, err := range r.Run(ctx, "user_1", sessResp.Session.ID(), msg, agent.RunConfig{}) {
    		if err != nil {
    			return fmt.Errorf("run failed: %w", err)
    		}
    		if event.IsFinalResponse() && event.Content != nil {
    			for _, part := range event.Content.Parts {
    				if part.Text != "" {
    					fmt.Println(part.Text)
    				}
    			}
    		}
    	}
    	return nil
    }

    func main() {
    	if err := run(context.Background()); err != nil {
    		log.Fatal(err)
    	}
    }
    ```

## 仕組み

このプラグインは、ADK におけるプラグインライフサイクルの 3 つの段階にフックします。

1. **イベント出力時のスタンピング**: エージェントが関数呼び出しを含むイベントを出力すると、ADK がイベントを永続化する前に、プラグインが ID を持つ各呼び出しに対して `"v1:" + HMAC-SHA256(secret_key, payload)` を計算し、呼び出し ID をキーとするマップをイベントのカスタムメタデータキー `"__adk_internal_fc_hmac"` に保存します。非部分（non-partial）イベント内で関数呼び出し ID が重複している場合、プラグインは保存前に応答を拒否します。
2. **各実行前の履歴検証**: 新しいユーザーメッセージのない再開を含む各実行の前に、プラグインは読み込まれたセッション履歴内の ID を持つすべての関数呼び出し（応答済みかどうかを問わない）について HMAC を再計算して検証します。関数呼び出しを含まないイベントと復元済み（restored）としてマークされたイベントはスキップされます。
3. **各ツール呼び出し前の実行ゲート**: ツールが実行される前に、プラグインはその呼び出し ID を含む復元されていないすべてのイベントを特定し、保存されているすべてのコピーのスタンプを検証して、ツール名と引数が検証済みの保存済み呼び出しと一致することを確認します。ID を持たない呼び出しや、復元済みイベントにのみ存在する呼び出しは常に拒否されます。

各 HMAC ペイロードには、`app_name`、`user_id`、`session_id`、`invocation_id`、`branch`、`author`、`name`、`id`、および正規化 JSON エンコードされた `args` が含まれます。これらのフィールドが含まれるため、別のセッション、呼び出し（invocation）、ブランチ、エージェント、または呼び出し ID にスタンプを移動すると検証に失敗します。ADK は整数値の浮動小数点数を正規化し、セッションストアが書き込む JSON 表現で引数をハッシュ化するため、タイムスタンプやバイト列などの値もストレージの往復後に検証されます。

ADK Python と ADK TypeScript は、`__adk_internal_` プレフィックス付きのカスタムメタデータキーを予約しており、呼び出し元が指定した実行メタデータ、復元済みイベント、およびリモートの Agent2Agent（A2A）プロトコルイベントからそれらのキーを削除します。ADK Go では、復元ヘルパーがイベントをコピーするときにそのプレフィックス付きのキーを削除します。プラグインはイベント間でのチェーンを行わずに各呼び出しを独立して検証するため、イベントの同時書き込みや順序の入れ替わりによって誤ったエラーは発生しません。

### エラー処理

検証に失敗すると、プラグインは整合性エラーを発生させます。

- **Python**: `ValueError` のサブクラスである `ToolCallIntegrityError` を送出します。`PluginManager` は `ToolCallIntegrityError` インスタンスを `__cause__` として、プラグインコールバックのエラーを `RuntimeError` として再送出します。
- **TypeScript**: `Error` のサブクラスである `ToolCallIntegrityError` をスローします。`PluginManager` は `ToolCallIntegrityError` インスタンスを `cause` として、プラグインコールバックのエラーを一般的な `Error` として再スローします。
- **Go**: プラグイン名とコールバック名でラップされた `*toolcallintegrity.Error` を返します。`*toolcallintegrity.Error` の判定には `errors.As` を使用してください。

## 既存のアプリケーションへのロールアウト

プラグインを有効にする前にツールを実行した既存のセッションには、スタンプのない関数呼び出しが含まれています。デフォルトでは、プラグインはそれらのセッションを拒否します。アクティブなセッションを動作させたまま新しい呼び出しにスタンプを付与するために、2 段階のロールアウトを行ってください。

### ステップ 1: スタンプのない呼び出しを許可する

スタンプなし呼び出しの許可オプションを有効にすると、既存のセッションの実行が継続され、プラグインは新しい呼び出しにスタンプを付与し、スタンプのない呼び出しに対して `has no integrity stamp` を含む警告をログに記録します。

=== "Python"

    ```python
    from google.adk.plugins import ToolCallIntegrityPlugin

    plugin = ToolCallIntegrityPlugin(
        secret_key=secret_key,
        allow_unstamped_calls=True,
    )
    ```

=== "TypeScript"

    ```typescript
    import {ToolCallIntegrityPlugin} from '@google/adk';

    const plugin = new ToolCallIntegrityPlugin({
      secretKey,
      allowUnstampedCalls: true,
    });
    ```

=== "Go"

    ```go
    integrityPlugin, err := toolcallintegrity.New(toolcallintegrity.Config{
    	SecretKeys:          [][]byte{secretKey},
    	AllowUnstampedCalls: true,
    })
    ```

ロールアウト前に作成されたセッションでは警告が発生するのが想定どおりです。ロールアウト後に作成されたセッションで警告が発生した場合は、スタンプの欠落を示すため原因を調査してください。

!!! warning "ステップ 1 の間、改ざんはブロックされずログに記録されます"
    スタンプのない呼び出しを許可している場合、攻撃者が呼び出しを変更してスタンプを削除しても警告が発生するだけでツールは実行されます。ステップ 1 の期間は、セッションの TTL（Time To Live）が許す限り短く保ってください。スタンプが存在するものの誤っている場合は、プラグインによって常に拒否されます。

### ステップ 2: スタンプのない呼び出しを拒否する

スタンプのない呼び出しの警告が止んだら（通常はセッション TTL の 1 期間後）、デフォルト設定に戻してスタンプのない呼び出しを拒否するようにしてください。

### 検証動作の概要

次の表は、スタンプのない呼び出しを許可した場合とデフォルト動作における、一般的なロールアウト状態と検証状態のプラグインの処理方法をまとめたものです。

| 条件 | スタンプなし呼び出しを許可 | デフォルト（スタンプなしを拒否） |
| :--- | :--- | :--- |
| 保存された呼び出しとツール引数に一致する有効なスタンプ | 通過して実行 | 通過して実行 |
| 保存された呼び出しにスタンプがない | 警告して実行 | 拒否 |
| 誤った、改ざんされた、または不正な形式のスタンプ | 拒否 | 拒否 |
| ツール名または引数が保存された呼び出しと異なる | 拒否 | 拒否 |
| 復元済みとしてマークされたイベント内の呼び出し（履歴チェック） | スキップ | スキップ |
| 復元済みイベントにのみ存在する呼び出し（ツール実行） | 拒否 | 拒否 |
| 関数呼び出し ID がない呼び出し（ツール実行） | 拒否 | 拒否 |

## 秘密鍵のローテーション

アクティブなセッションを無効にせずに鍵をローテーションするには、複数の秘密鍵を渡すことができます。プラグインは最初の鍵を使用して新しい呼び出しにスタンプを付与し、既存のスタンプを検証するときはリスト内のいずれの鍵も受け入れます。

1. `[new_key, old_key]` でプラグインをデプロイします。新しい呼び出しは `new_key` でスタンプされ、`old_key` でスタンプされた呼び出しも引き続き検証されます。
2. `old_key` でスタンプされた呼び出しを含むすべてのセッションが期限切れになるまで待ちます（通常はセッション TTL の 1 期間後）。プラグインは各実行時に応答済みの呼び出しも検証するため、過去のツール呼び出しを含むセッションでは引き続き `old_key` が必要です。
3. `old_key` を削除し、`[new_key]` のみでデプロイします。`old_key` でスタンプされた残りの呼び出しはすべて拒否されます。

TTL のないセッションは期限切れになりません。`old_key` を廃止した後は、`old_key` スタンプを含む有効期限のないセッションはすべての実行で検証に失敗します。

=== "Python"

    ```python
    from google.adk.plugins import ToolCallIntegrityPlugin

    plugin = ToolCallIntegrityPlugin(secret_key=[new_key, old_key])
    ```

=== "TypeScript"

    ```typescript
    import {ToolCallIntegrityPlugin} from '@google/adk';

    const plugin = new ToolCallIntegrityPlugin({
      secretKey: [newKey, oldKey],
    });
    ```

=== "Go"

    ```go
    integrityPlugin, err := toolcallintegrity.New(toolcallintegrity.Config{
    	SecretKeys: [][]byte{newKey, oldKey},
    })
    ```

### 鍵管理

32 バイト以上のランダムなバイト列で鍵を生成し、セッションストアの外部に保存して、シークレットマネージャーから読み込んでください。秘密鍵を入手した者は誰でも、変更された呼び出しに対する有効なスタンプを偽造できます。

## セッション履歴の復元

すべてのスタンプは元のセッション ID に紐付けられているため、スタンプ付きのイベントを新しいセッションにそのままコピーすると、スタンプのない呼び出しを許可していても整合性検証に失敗します。

ADK Python では、セッション作成 API または `adk run --resume` を通じて履歴を復元すると、`__adk_internal_*` メタデータが自動的に削除され、イベントが復元済みとしてマークされます。ADK TypeScript では、`adk run --resume` が同じ動作を行います。アプリケーションが手動でイベントを別のセッションにコピーする場合は、必ず事前に各イベントをプラグインの復元ヘルパーに通してください。

=== "Python"

    ```python
    from google.adk.plugins import ToolCallIntegrityPlugin

    for event in old_session.events:
        await session_service.append_event(
            new_session,
            ToolCallIntegrityPlugin.prepare_restored_event(event),
        )
    ```

=== "TypeScript"

    ```typescript
    import {ToolCallIntegrityPlugin} from '@google/adk';

    for (const event of oldSession.events) {
      await sessionService.appendEvent({
        session: newSession,
        event: ToolCallIntegrityPlugin.prepareRestoredEvent(event),
      });
    }
    ```

=== "Go"

    ```go
    import "google.golang.org/adk/v2/exp/toolcallintegrity"

    for event := range oldSession.Events().All() {
    	restored, err := toolcallintegrity.PrepareRestoredEvent(event)
    	if err != nil {
    		return err
    	}
    	if err := sessionService.AppendEvent(ctx, newSession, restored); err != nil {
    		return err
    	}
    }
    ```

復元されたイベントは会話履歴のみを保持します。ツール実行前のゲートは復元されたイベントの関数呼び出しからツールを実行しないため、元のセッションで確認、認証情報、または入力のために一時停止したツールは新しいセッションでは再開できません。代わりに新しいターンを開始してください。

## 構成

このプラグインは Python、TypeScript、Go 全体で 3 つの構成オプションを受け付けます。

=== "Python"

    `ToolCallIntegrityPlugin` に次の引数を渡します。

    | オプション | 型 | デフォルト | 説明 |
    | :--- | :--- | :--- | :--- |
    | `secret_key` | `bytes \| Sequence[bytes]` | *(必須)* | 空でない HMAC 鍵のバイト列、またはローテーション用の鍵シーケンス。最初の鍵が新しい呼び出しに署名し、すべての鍵が既存のスタンプを検証します。 |
    | `allow_unstamped_calls` | `bool` | `False` | キーワード専用。スタンプのない呼び出しに対して例外を送出する代わりに警告をログに記録し、実行を許可します。 |
    | `name` | `str` | `"tool_call_integrity"` | キーワード専用。プラグインインスタンス名。 |

=== "TypeScript"

    `ToolCallIntegrityPluginOptions` に次のフィールドを渡します。

    | オプション | 型 | デフォルト | 説明 |
    | :--- | :--- | :--- | :--- |
    | `secretKey` | `Uint8Array \| readonly Uint8Array[]` | *(必須)* | 空でない HMAC 鍵のバイト列、またはローテーション用の鍵配列。最初の鍵が新しい呼び出しに署名し、すべての鍵が既存のスタンプを検証します。 |
    | `allowUnstampedCalls` | `boolean` | `false` | スタンプのない呼び出しに対して例外をスローする代わりに警告をログに記録し、実行を許可します。 |
    | `name` | `string` | `'tool_call_integrity'` | プラグインインスタンス名。 |

=== "Go"

    `toolcallintegrity.Config` に次のフィールドを設定します。

    | フィールド | 型 | デフォルト | 説明 |
    | :--- | :--- | :--- | :--- |
    | `SecretKeys` | `[][]byte` | *(必須)* | 空でない HMAC 鍵からなる空でないスライス。最初の鍵が新しい呼び出しに署名し、すべての鍵が既存のスタンプを検証します。 |
    | `AllowUnstampedCalls` | `bool` | `false` | スタンプのない呼び出しに対してエラーを返す代わりに警告をログに記録し、実行を許可します。 |
    | `Name` | `string` | `toolcallintegrity.DefaultName` (`"tool_call_integrity"`) | プラグインインスタンス名。 |

### パフォーマンス

スタンピングでは、出力される関数呼び出しごとに 1 回の HMAC を計算します。検証では、各実行の前に読み込まれたセッション内のすべての関数呼び出しのスタンプをシリアライズして再計算し、ツール実行前のゲートでは各ツールの実行前に読み込まれたイベントから呼び出し ID をスキャンします。そのため、検証のオーバーヘッドは履歴内の関数呼び出しの数とサイズに応じて増加します。ADK Python では、`num_recent_events` または `after_timestamp` を使用して `RunConfig.get_session_config` で読み込む履歴を制限できます。ADK の再開パスも同じ読み込みウィンドウを参照するため、プラグインはその実行で ADK が実行できるすべての保存済み呼び出しを引き続き検証します。

## 制限事項 {#limitations}

- **関数呼び出しのみが対象**: このプラグインは、関数応答、モデルテキスト、セッション状態、またはノードパスや完了したノード出力などのワークフローフィールドにはスタンプを付与しません。
- **応答にはスタンプが付与されない**: このプラグインは、確認（そのペイロードを含む）、認証情報、またはユーザー入力の応答を対象としません。再開可能なアプリでは、新しいユーザーメッセージのない再開がセッションストアから応答を読み取るため、ストアへの書き込み権限者は保留中の呼び出しを承認したり、入力を提供したりできます。
- **リプレイは検出されない**: スタンプは ADK がこのセッション内で呼び出しを生成したことを証明するものであり、呼び出しがまだ実行されていないことを証明するものではありません。ストアへの書き込み権限者は、イベントをコピーするか応答を削除することで、正規の呼び出しを再度トリガーできます。
- **ワークフローとコールバック以外のツールパス**: ワークフローノードとして直接使用されるツールは、保存されたセッションの関数呼び出しではなくワークフローグラフから呼び出されるためチェックされず、ワークフローノードの出力やルートにもスタンプは付与されません。ADK Python では、ワークフローをルートとする `run_live` は `before_run_callback` を実行しません。ADK Go では、ツールコールバックなしで実行されるストリーミング関数ツールや、ネストされた実行がプラグインなしの実行レベルコールバックを使用する `agenttool` 経由でサブエージェントが呼び出すツールもチェックされません。
- **ゲート制御されるのはツール実行のみ**: ADK は、未解決のタスク委譲をサブエージェントにディスパッチするなど、ツールを呼び出さずに保存済みイベントに対して動作することがあります。プラグインは復元済みとしてマークされたイベントの履歴チェックをスキップするため、ADK は検証なしで復元済みイベントの非ツールコンテンツに対して動作できます。
- **プラグインの登録順序**: このプラグインは他のプラグインよりも先に登録してください。先行するプラグインがイベントコールバックからイベントを返すと、このプラグインはそのイベントにスタンプを付与できず、後続のプラグインが関数呼び出しを変更したり、イベントのカスタムメタデータを置き換えたりしてはなりません。
- **保存済みイベントのインプレース変更の禁止**: インメモリ（in-memory）セッションサービスは、yield されたイベントへの参照を保持します。yield されたイベントを変更したり、`before_model_callback` 内のモデルリクエストで関数呼び出し引数を変更したりすると、保存済み呼び出しが書き換わり、検証に失敗します。
- **`VertexAiSessionService` における大きな整数**: `VertexAiSessionService` は数値を倍精度浮動小数点数として保存するため、2^53 より大きい整数は往復時に精度を失い、検証に失敗します。口座番号などの大きな識別子は文字列として渡してください。
- **削除されたイベントは検出されない**: このプラグインはセッション履歴内で削除されたイベントを検出しません。確認リクエストが削除されて元の呼び出しが再実行されると、ツールは再び確認を要求します。

## 追加リソース

- [プラグイン](/ja/plugins/)
- [ADK ツールのアクションの確認を取得する](/ja/tools-custom/confirmation/)
- [AI エージェントの安全性とセキュリティ](/ja/safety/)
- [ADK Python `ToolCallIntegrityPlugin` API リファレンス](/api-reference/python/google-adk.html#google.adk.plugins.ToolCallIntegrityPlugin)
- [ADK TypeScript `ToolCallIntegrityPlugin` API リファレンス](/api-reference/typescript/classes/ToolCallIntegrityPlugin.html)
- [ADK Go `toolcallintegrity` パッケージリファレンス](https://pkg.go.dev/google.golang.org/adk/v2/exp/toolcallintegrity)
- [ADK Python `ToolCallIntegrityPlugin` ユニットガイド](https://github.com/google/adk-python/blob/main/docs/guides/plugins/tool_call_integrity_plugin/index.md)
- [PyPI の google-adk](https://pypi.org/project/google-adk/)
