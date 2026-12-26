---
catalog_title: Tool Call Integrity Plugin
catalog_description: 저장된 도구 호출을 HMAC으로 검증하여 변조된 호출을 거부합니다
catalog_icon: /integrations/assets/adk.png
catalog_tags: ["google"]
---

# ADK용 Tool Call Integrity 플러그인

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v2.11.0</span><span class="lst-typescript">TypeScript v2.2.1</span><span class="lst-go">Go v2.9.0</span><span class="lst-preview">실험적</span>
</div>

Tool Call Integrity 플러그인은 Agent Development Kit(ADK) 세션에 저장된 함수 호출의 무단 변경을 탐지합니다. ADK는 모든 함수 호출을 세션 기록에 저장하며, 사람이 승인 프롬프트를 승인하거나 자격 증명 또는 요청된 입력을 제공한 이후, 혹은 재개 가능한 앱이 미실행 호출을 재개하는 등 특정 재개 경로에서 저장된 호출을 다시 실행합니다. 무결성 검사가 없으면 세션 저장소에 쓰기 권한이 있는 누구나 도구가 실행되기 전에 저장된 호출의 인수를 변경할 수 있습니다.

이 플러그인은 ADK가 이벤트를 영구 저장하기 전에 각 함수 호출에 HMAC-SHA256 서명 스탬프를 찍고, 매 실행 전에 저장된 모든 스탬프를 검증하며, 검증된 스탬프와 일치하는 호출일 때만 도구가 실행되도록 실행을 제어합니다. 일치하는 스탬프를 생성하려면 비밀 키가 필요합니다.

!!! example "실험적 기능"
    Tool Call Integrity 플러그인은 실험적 기능입니다. ADK Go에서는 `exp/toolcallintegrity` 패키지에 제공됩니다. 향후 릴리스에서 API가 변경될 수 있으며 알려진 제한 사항이 있습니다. 프로덕션 환경에서 사용하기 전에 [제한 사항](#limitations)을 검토하세요.

## 사용 사례

- **휴먼 인 더 루프(HITL) 도구 실행 승인**: [작업 승인(action confirmation)](/ko/tools-custom/confirmation/)이 구성된 도구를 재개할 때 ADK가 전달하는 인수가 승인 일시 정지 전에 저장된 스탬프가 찍힌 함수 호출과 일치하는지 검증합니다.
- **자격 증명 및 사용자 입력 일시 정지**: 도구가 자격 증명(`adk_request_credential`) 또는 사용자 입력(`adk_request_input`)을 기다리기 위해 일시 정지된 후 이후 턴(turn)에서 다시 실행될 때 저장된 함수 호출을 검증합니다.
- **재개 가능한 에이전트 워크플로**: 재개 가능한 앱이 외부 또는 공유 세션 저장소에 저장된 미실행 함수 호출을 실행하기 전에 무단 수정 여부를 탐지합니다.

## 사전 요구 사항

- 지원되는 ADK 버전:
    - Python: ADK Python `v2.11.0` 이상.
    - TypeScript: 브라우저 또는 Web Crypto API(`globalThis.crypto.subtle`)를 제공하는 Node.js 19 이상의 ADK TypeScript `v2.2.1` 이상.
    - Go: ADK Go `v2.9.0` 이상.
- 세션 저장소 외부(예: 시크릿 매니저)에 저장된 32바이트 이상의 무작위 비밀 키. 로컬 테스트에서는 `openssl rand -base64 32`로 base64 인코딩된 32바이트 키를 생성하여 `TOOL_INTEGRITY_KEY` 환경 변수로 내보낼 수 있습니다.
- Gemini API 키 또는 Google Cloud 자격 증명과 같이 ADK에 구성된 모델 자격 증명.

## 설치

Tool Call Integrity 플러그인은 ADK Python, ADK TypeScript 및 ADK Go에 기본 포함되어 있습니다.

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

## 에이전트와 함께 사용

도구 실행 승인이 필요한 도구와 같이 일시 정지 후 재개되는 도구와 함께 `App` 또는 `Runner`에 플러그인을 등록합니다. 비밀 키는 소스 파일에 하드코딩하지 말고 시크릿 매니저에서 불러오세요.

Tool Call Integrity 플러그인은 다른 플러그인보다 **먼저** 등록하세요. 플러그인 매니저는 이벤트를 반환하는 첫 번째 이벤트 콜백에서 멈추며, 이후에 실행되는 플러그인이 함수 호출을 변경하거나 이벤트 사용자 지정 메타데이터를 교체해서는 안 됩니다.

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

## 작동 방식

이 플러그인은 ADK 플러그인 라이프사이클의 세 단계에 훅(hook)을 연결합니다.

1. **이벤트 발행 시 스탬핑**: 에이전트가 함수 호출이 포함된 이벤트를 발행할 때, ADK가 이벤트를 영구 저장하기 전에 플러그인이 ID가 있는 각 호출에 대해 `"v1:" + HMAC-SHA256(secret_key, payload)`를 계산하고 호출 ID를 키로 하는 맵을 `"__adk_internal_fc_hmac"` 이벤트 사용자 지정 메타데이터 키 아래에 저장합니다. 부분(partial) 이벤트가 아닌 이벤트에서 함수 호출 ID가 중복되면 저장 전에 응답을 거부합니다.
2. **매 실행 전 기록 검증**: 새 사용자 메시지가 없는 재개 실행을 포함하여 매 실행 전에 플러그인이 로드된 세션 기록의 ID가 있는 모든 함수 호출에 대해 응답 여부와 관계없이 HMAC을 다시 계산하고 검증합니다. 함수 호출이 없는 이벤트와 복원됨(restored)으로 표시된 이벤트는 건너뜁니다.
3. **각 도구 호출 전 실행 게이트**: 도구가 실행되기 전에 플러그인이 해당 호출 ID를 포함하는 복원되지 않은 모든 이벤트를 찾고, 저장된 모든 사본의 스탬프를 검증하며, 도구 이름과 인수가 검증된 저장 호출과 일치하는지 확인합니다. ID가 없는 호출과 복원된 이벤트에만 존재하는 호출은 항상 거부합니다.

각 HMAC 페이로드는 `app_name`, `user_id`, `session_id`, `invocation_id`, `branch`, `author`, `name`, `id`, 그리고 정규화된(canonical) JSON 인코딩 `args`를 포함합니다. 이러한 필드가 페이로드에 포함되므로 스탬프를 다른 세션, 호출(invocation), 브랜치, 에이전트 또는 호출 ID로 옮기면 검증에 실패합니다. ADK는 정수 값의 부동소수점 숫자를 정규화하고 세션 저장소가 기록하는 JSON 표현으로 인수를 해싱하므로 타임스탬프나 바이트 같은 값도 저장소를 왕복한 뒤 정상적으로 검증됩니다.

ADK Python과 ADK TypeScript는 `__adk_internal_` 접두사가 붙은 사용자 지정 메타데이터 키를 예약하고, 호출자가 제공한 실행 메타데이터, 복원된 이벤트 및 원격 A2A(Agent2Agent) 프로토콜 이벤트에서 해당 키를 제거합니다. ADK Go에서는 복원 헬퍼가 이벤트를 복사할 때 해당 접두사가 붙은 키를 제거합니다. 이 플러그인은 이벤트 간 체이닝 없이 각 호출을 독립적으로 검증하므로 동시 이벤트 쓰기나 순서가 바뀐 쓰기로 인한 오탐이 발생하지 않습니다.

### 오류 처리

검증에 실패하면 플러그인이 무결성 오류를 발생시킵니다.

- **Python**: `ValueError`의 하위 클래스인 `ToolCallIntegrityError`를 발생시킵니다. `PluginManager`는 `ToolCallIntegrityError` 인스턴스를 `__cause__`로 담아 플러그인 콜백 오류를 `RuntimeError`로 다시 발생시킵니다.
- **TypeScript**: `Error`의 하위 클래스인 `ToolCallIntegrityError`를 던집니다(throw). `PluginManager`는 `ToolCallIntegrityError` 인스턴스를 `cause`로 담아 플러그인 콜백 오류를 일반 `Error`로 다시 던집니다.
- **Go**: 플러그인 이름과 콜백 이름으로 래핑된 `*toolcallintegrity.Error`를 반환합니다. `errors.As`를 사용하여 `*toolcallintegrity.Error`를 매칭하세요.

## 기존 애플리케이션에 롤아웃

플러그인을 활성화하기 전에 도구를 실행한 기존 세션에는 스탬프가 없는 함수 호출이 포함되어 있습니다. 기본적으로 플러그인은 이러한 세션을 거부합니다. 활성 세션을 계속 유지하면서 새 호출에 스탬프를 찍으려면 다음 2단계 롤아웃을 사용하세요.

### 1단계: 스탬프가 없는 호출 허용

스탬프 없는 호출 허용 옵션을 활성화하면 기존 세션이 계속 실행되며, 플러그인은 새 호출에 스탬프를 찍고 스탬프가 없는 호출에 대해 `has no integrity stamp`가 포함된 경고를 로깅합니다.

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

롤아웃 전에 생성된 세션에서는 경고가 발생하는 것이 정상입니다. 롤아웃 이후에 생성된 세션에서 경고가 발생하면 스탬프가 누락된 것이므로 원인을 조사하세요.

!!! warning "1단계에서는 변조가 차단되지 않고 로깅만 됩니다"
    스탬프가 없는 호출을 허용하면 공격자가 호출을 수정하고 스탬프를 제거하더라도 경고만 발생하고 도구는 계속 실행됩니다. 세션 TTL(Time To Live)이 허용하는 한 1단계를 최대한 짧게 유지하세요. 스탬프가 존재하지만 잘못된 경우에는 플러그인이 항상 거부합니다.

### 2단계: 스탬프가 없는 호출 거부

스탬프가 없는 호출에 대한 경고가 더 이상 발생하지 않으면(일반적으로 세션 TTL 1회 경과 후) 스탬프가 없는 호출을 거부하도록 기본 설정으로 되돌리세요.

### 검증 동작 요약

다음 표는 스탬프가 없는 호출을 허용할 때와 기본 동작에서 일반적인 롤아웃 및 검증 상태를 플러그인이 처리하는 방식을 요약한 것입니다.

| 조건 | 스탬프 없는 호출 허용 활성화 | 기본값(스탬프 없는 호출 거부) |
| :--- | :--- | :--- |
| 저장된 호출 및 도구 인수와 일치하는 유효한 스탬프 | 통과 및 실행 | 통과 및 실행 |
| 저장된 호출에 스탬프 없음 | 경고 후 실행 | 거부 |
| 잘못되었거나 변조되었거나 형식이 올바르지 않은 스탬프 | 거부 | 거부 |
| 도구 이름 또는 인수가 저장된 호출과 다름 | 거부 | 거부 |
| 복원됨으로 표시된 이벤트의 호출(기록 검증) | 건너뜀 | 건너뜀 |
| 복원된 이벤트에만 존재하는 호출(도구 실행) | 거부 | 거부 |
| 함수 호출 ID가 없는 호출(도구 실행) | 거부 | 거부 |

## 비밀 키 로테이션

활성 세션을 무효화하지 않고 키를 로테이션하려면 여러 비밀 키를 전달할 수 있습니다. 플러그인은 첫 번째 키로 새 호출에 스탬프를 찍고, 기존 스탬프를 검증할 때는 목록의 모든 키를 허용합니다.

1. `[new_key, old_key]`로 플러그인을 배포합니다. 새 호출은 `new_key`로 스탬프가 찍히며, `old_key`로 스탬프가 찍힌 호출도 계속 검증됩니다.
2. `old_key`로 스탬프가 찍힌 호출이 포함된 모든 세션이 만료될 때까지 기다립니다(일반적으로 세션 TTL 1회 경과 후). 플러그인은 매 실행마다 이미 응답된 호출도 검증하므로 이전 도구 호출이 있는 세션에는 여전히 `old_key`가 필요합니다.
3. `old_key`를 제거하고 `[new_key]`만으로 배포합니다. 이제 `old_key`로 스탬프가 찍힌 남은 호출은 모두 거부됩니다.

TTL이 없는 세션은 만료되지 않습니다. `old_key`를 폐기하면 `old_key` 스탬프가 포함된 만료되지 않는 세션은 매 실행마다 검증에 실패합니다.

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

### 키 관리

32바이트 이상의 무작위 바이트로 키를 생성하고 세션 저장소 외부에 저장한 뒤 시크릿 매니저에서 불러오세요. 비밀 키를 획득한 사람은 누구나 수정된 호출에 대해 유효한 스탬프를 위조할 수 있습니다.

## 세션 기록 복원

모든 스탬프는 원래 세션 ID에 바인딩되어 있으므로 스탬프가 찍힌 이벤트를 새 세션으로 그대로 복사하면 스탬프가 없는 호출을 허용하는 경우에도 무결성 검증에 실패합니다.

ADK Python에서는 세션 생성 API 또는 `adk run --resume`을 통해 기록을 복원하면 `__adk_internal_*` 메타데이터가 자동으로 제거되고 이벤트가 복원됨으로 표시됩니다. ADK TypeScript에서는 `adk run --resume`이 동일하게 동작합니다. 애플리케이션에서 이벤트를 다른 세션으로 수동 복사할 때는 항상 먼저 각 이벤트를 플러그인의 복원 헬퍼에 통과시키세요.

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

복원된 이벤트는 대화 기록만 보존합니다. 도구 실행 전 게이트는 복원된 이벤트의 함수 호출에서 도구를 절대 실행하지 않으므로 원래 세션에서 승인, 자격 증명 또는 입력을 기다리며 일시 정지된 도구는 새 세션에서 재개할 수 없습니다. 대신 새 턴(turn)을 시작하세요.

## 구성

이 플러그인은 Python, TypeScript, Go 전반에서 세 가지 구성 옵션을 지원합니다.

=== "Python"

    `ToolCallIntegrityPlugin`에 다음 인수를 전달합니다.

    | 옵션 | 타입 | 기본값 | 설명 |
    | :--- | :--- | :--- | :--- |
    | `secret_key` | `bytes \| Sequence[bytes]` | *(필수)* | 비어 있지 않은 HMAC 키 바이트 또는 로테이션용 키 시퀀스입니다. 첫 번째 키로 새 호출에 서명하며, 모든 키로 기존 스탬프를 검증합니다. |
    | `allow_unstamped_calls` | `bool` | `False` | 키워드 전용 인수입니다. 스탬프가 없는 호출에 대해 예외를 발생시키는 대신 경고를 로깅하고 실행을 허용합니다. |
    | `name` | `str` | `"tool_call_integrity"` | 키워드 전용 인수입니다. 플러그인 인스턴스 이름입니다. |

=== "TypeScript"

    `ToolCallIntegrityPluginOptions`에 다음 필드를 전달합니다.

    | 옵션 | 타입 | 기본값 | 설명 |
    | :--- | :--- | :--- | :--- |
    | `secretKey` | `Uint8Array \| readonly Uint8Array[]` | *(필수)* | 비어 있지 않은 HMAC 키 바이트 또는 로테이션용 키 배열입니다. 첫 번째 키로 새 호출에 서명하며, 모든 키로 기존 스탬프를 검증합니다. |
    | `allowUnstampedCalls` | `boolean` | `false` | 스탬프가 없는 호출에 대해 예외를 던지는 대신 경고를 로깅하고 실행을 허용합니다. |
    | `name` | `string` | `'tool_call_integrity'` | 플러그인 인스턴스 이름입니다. |

=== "Go"

    `toolcallintegrity.Config`에 다음 필드를 설정합니다.

    | 필드 | 타입 | 기본값 | 설명 |
    | :--- | :--- | :--- | :--- |
    | `SecretKeys` | `[][]byte` | *(필수)* | 비어 있지 않은 HMAC 키들의 비어 있지 않은 슬라이스입니다. 첫 번째 키로 새 호출에 서명하며, 모든 키로 기존 스탬프를 검증합니다. |
    | `AllowUnstampedCalls` | `bool` | `false` | 스탬프가 없는 호출에 대해 오류를 반환하는 대신 경고를 로깅하고 실행을 허용합니다. |
    | `Name` | `string` | `toolcallintegrity.DefaultName` (`"tool_call_integrity"`) | 플러그인 인스턴스 이름입니다. |

### 성능

스탬핑은 발행된 함수 호출마다 하나의 HMAC을 계산합니다. 검증은 매 실행 전에 로드된 세션의 모든 함수 호출에 대해 스탬프를 직렬화하고 다시 계산하며, 도구 실행 전 게이트는 각 도구가 실행되기 전에 로드된 이벤트에서 해당 호출 ID를 스캔하므로 검증 오버헤드는 기록 내 함수 호출의 개수와 크기에 비례하여 증가합니다. ADK Python에서는 `num_recent_events` 또는 `after_timestamp`와 함께 `RunConfig.get_session_config`를 사용하여 로드되는 기록 범위를 제한할 수 있습니다. ADK의 재개 경로는 동일하게 로드된 윈도우를 읽으므로 플러그인은 해당 실행에서 ADK가 실행할 수 있는 모든 저장된 호출을 여전히 검증합니다.

## 제한 사항 {#limitations}

- **함수 호출만 대상**: 이 플러그인은 함수 응답, 모델 텍스트, 세션 상태 또는 노드 경로 및 완료된 노드 출력과 같은 워크플로 필드에는 스탬프를 찍지 않습니다.
- **응답은 스탬프가 찍히지 않음**: 이 플러그인은 승인 페이로드를 포함한 도구 실행 승인, 자격 증명 또는 사용자 입력 응답을 보호하지 않습니다. 재개 가능한 앱에서 새 사용자 메시지가 없는 재개 실행은 세션 저장소에서 응답을 읽으므로 저장소 쓰기 권한자가 대기 중인 호출을 승인하거나 입력을 제공할 수 있습니다.
- **재전송(Replay)은 탐지되지 않음**: 스탬프는 ADK가 이 세션에서 해당 호출을 생성했음을 증명할 뿐, 아직 실행되지 않았음을 증명하지는 않습니다. 저장소 쓰기 권한자는 이벤트를 복사하거나 응답을 삭제하여 정당한 호출을 다시 트리거할 수 있습니다.
- **워크플로 및 비콜백 도구 경로**: 워크플로 노드로 직접 사용되는 도구는 저장된 세션 함수 호출이 아니라 워크플로 그래프에서 호출되므로 플러그인이 검사하지 않으며, 워크플로 노드 출력이나 경로에도 스탬프를 찍지 않습니다. ADK Python에서는 워크플로 루트가 있는 `run_live`가 `before_run_callback`을 실행하지 않습니다. ADK Go에서는 도구 콜백 없이 실행되는 스트리밍 함수 도구와, 중첩 실행이 플러그인 없는 별도의 실행 수준 콜백을 사용하는 `agenttool`을 통해 서브 에이전트가 호출하는 도구도 검사하지 않습니다.
- **도구 실행만 제어**: ADK는 미해결 작업 위임을 서브 에이전트로 디스패치하는 등 도구를 호출하지 않고도 저장된 이벤트를 처리할 수 있습니다. 플러그인은 복원됨으로 표시된 이벤트에 대한 기록 검증을 건너뛰므로 ADK는 검증 없이 복원된 이벤트의 비도구 콘텐츠에 대해 동작할 수 있습니다.
- **플러그인 등록 순서**: 이 플러그인은 다른 플러그인보다 먼저 등록하세요. 앞선 플러그인이 이벤트 콜백에서 이벤트를 반환하면 이 플러그인이 이벤트에 스탬프를 찍을 수 없으며, 뒤따르는 플러그인이 함수 호출을 수정하거나 이벤트 사용자 지정 메타데이터를 교체해서는 안 됩니다.
- **저장된 이벤트의 인플레이스 변경 금지**: 인메모리(in-memory) 세션 서비스는 반환(yield)된 이벤트에 대한 참조를 유지합니다. 반환된 이벤트를 수정하거나 `before_model_callback` 내부의 모델 요청에서 함수 호출 인수를 변경하면 저장된 호출이 바뀌어 검증에 실패합니다.
- **`VertexAiSessionService`의 큰 정수**: `VertexAiSessionService`는 숫자를 배정밀도 부동소수점으로 저장하므로 2^53보다 큰 정수는 저장소 왕복 시 정밀도를 잃고 검증에 실패합니다. 계좌 번호 같은 큰 식별자는 문자열로 전달하세요.
- **삭제된 이벤트는 탐지되지 않음**: 이 플러그인은 세션 기록에서 삭제된 이벤트를 탐지하지 않습니다. 승인 요청이 삭제되고 원래 호출이 다시 실행되면 도구는 다시 승인을 요청합니다.

## 추가 리소스

- [플러그인](/ko/plugins/)
- [ADK 도구의 작업 승인 받기](/ko/tools-custom/confirmation/)
- [AI 에이전트의 안전과 보안](/ko/safety/)
- [ADK Python `ToolCallIntegrityPlugin` API 레퍼런스](/api-reference/python/google-adk.html#google.adk.plugins.ToolCallIntegrityPlugin)
- [ADK TypeScript `ToolCallIntegrityPlugin` API 레퍼런스](/api-reference/typescript/classes/ToolCallIntegrityPlugin.html)
- [ADK Go `toolcallintegrity` 패키지 레퍼런스](https://pkg.go.dev/google.golang.org/adk/v2/exp/toolcallintegrity)
- [ADK Python `ToolCallIntegrityPlugin` 단위 가이드](https://github.com/google/adk-python/blob/main/docs/guides/plugins/tool_call_integrity_plugin/index.md)
- [PyPI의 google-adk](https://pypi.org/project/google-adk/)
