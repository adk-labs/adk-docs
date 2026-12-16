# 빠른 시작: A2A를 통해 원격 에이전트 소비하기

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-typescript">TypeScript v2.5.0</span>
</div>

이 빠른 시작에서는 [Agent2Agent(A2A) 프로토콜](https://a2a-protocol.org/)을 사용하여 에이전트 개발 키트(ADK) TypeScript 에이전트에서 원격 에이전트를 소비하는 방법을 보여줍니다. `RemoteA2AAgent`를 사용하면 원격 A2A 서비스를 로컬 ADK 에이전트 트리 내의 표준 서브에이전트처럼 다룰 수 있습니다.

## 개요

이 예제에서는 로컬에서 주사위를 굴리고 원격 A2A 에이전트를 호출하여 소수 여부를 확인하는 다중 에이전트 시스템을 구축합니다.

```text
┌─────────────────┐    ┌──────────────────┐    ┌────────────────────┐
│   Root Agent    │───▶│   Roll Agent     │    │   Remote Prime     │
│   (Local)       │    │   (Local)        │    │   Agent            │
│                 │    │                  │    │  (localhost:8001)  │
│                 │───▶│                  │◀───│                    │
└─────────────────┘    └──────────────────┘    └────────────────────┘
```

이 샘플은 세 개의 에이전트로 구성됩니다.

- **Root Agent** (`root_agent`): 전문화된 서브에이전트에게 작업을 위임하는 로컬 `LlmAgent` 오케스트레이터입니다.
- **Roll Agent** (`roll_agent`): 함수 도구를 사용하여 주사위를 굴리는 로컬 서브에이전트입니다.
- **Prime Agent** (`prime_agent`): 포트 8001에서 실행 중인 별도의 A2A 서버에 소수 판별을 위임하는 `RemoteA2AAgent`입니다.

## 프로젝트 설정

A2A 클라이언트 지원은 `@google/adk`에 내장되어 있으므로 별도의 A2A 패키지를 설치할 필요가 없습니다. 아직 ADK TypeScript 환경을 설정하지 않았다면 [ADK용 TypeScript 빠른 시작](../get-started/typescript.md)을 따라 Node.js를 설치하고 프로젝트를 초기화한 뒤 `.env` 파일에 `GEMINI_API_KEY`를 구성하세요.

저장소를 복제한 후 [`a2a_basic` 샘플](https://github.com/google/adk-docs/tree/main/examples/typescript/snippets/a2a/a2a_basic) 디렉터리로 이동하여 종속성을 설치합니다.

```bash
cd examples/typescript/snippets/a2a/a2a_basic
npm install
```

샘플 디렉터리에는 다음 파일들이 포함되어 있습니다.

```text
a2a_basic/
├── remote_a2a/
│   └── check_prime_agent.ts   # Remote agent exposed over A2A.
├── agent.ts                   # Local root agent consuming the remote agent.
├── callbacks.ts               # Request callback and metadata example.
├── package.json
└── tsconfig.json
```

## 원격 에이전트 서버 노출 및 시작

로컬에서 원격 에이전트 소비를 테스트하려면 `check_prime_agent`를 호스팅하는 별도의 A2A 서버를 시작하세요. A2A는 와이어 프로토콜이므로 원격 서버는 ADK Python, ADK TypeScript, ADK Go, ADK Java 또는 모든 A2A 호환 프레임워크에서 실행될 수 있습니다.

샘플은 `remote_a2a/check_prime_agent.ts`에 원격 소수 판별 에이전트를 정의합니다.

```typescript title="a2a_basic/remote_a2a/check_prime_agent.ts"
--8<-- "examples/typescript/snippets/a2a/a2a_basic/remote_a2a/check_prime_agent.ts"
```

`adk web`이 기본적으로 사용하는 포트 8000과의 충돌을 피하기 위해 포트 8001에서 `--a2a` 플래그와 함께 ADK API 서버를 시작합니다.

```bash
npx adk api_server --a2a --port 8001 remote_a2a
```

!!! note "로컬 개발 전용"

    이 명령은 테스트를 위해 localhost에서 인증되지 않은 로컬 서버를 시작합니다. 로컬 머신 외부로 A2A 서버를 공개하기 전에 반드시 인증을 구성하세요.

### 원격 에이전트 카드 확인

A2A 프로토콜에서는 각 원격 에이전트가 `/.well-known/agent-card.json` 경로에 자신의 ID, 기능 및 RPC 엔드포인트를 설명하는 **에이전트 카드(agent card)**를 게시해야 합니다. `npx adk api_server --a2a`를 실행하면 ADK는 `/a2a/APP_NAME/.well-known/agent-card.json` 경로에 이 카드를 자동으로 생성하여 제공합니다. 여기서 `APP_NAME`은 `check_prime_agent`와 같은 에이전트 파일 또는 디렉터리 이름입니다.

카드에 접근할 수 있는지 확인합니다.

```bash
- **HTTP or HTTPS URL:** Pass the agent's base URL (such as
  `http://localhost:8001/a2a/check_prime_agent/`); `RemoteA2AAgent` resolves
  `.well-known/agent-card.json` relative to it lazily on first invocation. By
```

!!! note "A2A 프로토콜 버전"

    ADK TypeScript는 `@a2a-js/sdk` 0.3.x를 사용하며, 이는 최상위 `url` 및 `preferredTransport` 필드가 포함된 A2A 0.3 에이전트 카드를 요구합니다.

## 원격 에이전트에 연결

`@google/adk/a2a` 또는 최상위 `@google/adk` 패키지에서 `RemoteA2AAgent`를 가져와 원격 에이전트의 `name`, `description` 및 `agentCard`로 `primeAgent`를 구성한 다음, 로컬 `LlmAgent`의 `subAgents`에 `primeAgent`를 전달합니다.

```typescript title="a2a_basic/agent.ts"
--8<-- "examples/typescript/snippets/a2a/a2a_basic/agent.ts"
```

`agentCard` 속성은 세 가지 형태를 허용합니다.

- **HTTP 또는 HTTPS URL:** `RemoteA2AAgent`를 사용하여 첫 호출 시 지연 방식으로(lazily) 에이전트 카드를 확인합니다. 기본적으로 가져온 카드는 HTTPS 또는 localhost와 같은 루프백 호스트의 HTTP를 통해 RPC 엔드포인트를 제공해야 하며 카드 URL과 동일한 출처(origin)를 공유해야 합니다. 신뢰할 수 있는 내부 배포에서 이러한 검사를 완화하려면 `resolveAgentCardOptions`를 사용하세요.
- **로컬 파일 경로 또는 `file://` URL:** 디스크에서 에이전트 카드 JSON을 읽습니다.
- **사전 로드된 `AgentCard` 객체:** 네트워크 요청 없이 인메모리 카드 객체를 직접 사용합니다.

자체 A2A 클라이언트 라이프사이클이나 연결 풀을 관리하는 경우 `agentCard` 대신 사전에 초기화된 `client`를 전달하세요.

## 소비 에이전트 실행

별도의 터미널에서 `a2a_basic/` 디렉터리로 이동하여 ADK 웹 인터페이스를 시작합니다.

```bash
npx adk web
```

브라우저에서 http://localhost:8000을 열고 에이전트 선택기에서 `agent`를 선택한 뒤 다음 프롬프트를 시도해 보세요.

**`roll_agent`를 사용한 로컬 주사위 굴리기:**

```text
User: Roll a 6-sided die
Agent: I rolled a 6-sided die and got 4.
```

**A2A를 통해 `prime_agent`에 위임된 원격 소수 판별:**

```text
User: Is 7 a prime number?
Agent: Yes, 7 is a prime number.
```

**로컬 `roll_agent`에 이어 원격 `prime_agent`를 사용하는 결합 워크플로:**

```text
User: Roll a 10-sided die and check if the result is prime.
Agent: I rolled a 7, and 7 is a prime number.
```

## 고급 구성: 콜백 및 메타데이터

`beforeRequestCallbacks` 및 `afterRequestCallbacks`를 사용하여 나가는 A2A 요청과 들어오는 A2A 스트림 이벤트를 검사하거나 수정하고, `metadata`로 요청 수준의 메타데이터를 첨부할 수 있습니다.

```typescript title="a2a_basic/callbacks.ts"
--8<-- "examples/typescript/snippets/a2a/a2a_basic/callbacks.ts:callbacks"
```

- **`beforeRequestCallbacks`**: 원격 에이전트로 각 요청을 보내기 전에 실행됩니다. `params`를 직접 변경하여 메타데이터나 메시지 구성을 조정하거나, 거부된(rejected) `Promise`를 반환하여 요청을 중단할 수 있습니다.
- **`afterRequestCallbacks`**: 각 A2A 응답 이벤트가 도착한 후 ADK가 이를 ADK `Event`로 변환하기 전에 실행됩니다. 추가 처리를 중지하려면 거부된 `Promise`를 반환하세요.

커스텀 `client` 및 `clientFactory` 재정의, `messageSendConfig`, `resolveAgentCardOptions`를 포함한 모든 구성 옵션은 [`RemoteA2AAgentConfig` API 레퍼런스](../api-reference/typescript/interfaces/RemoteA2AAgentConfig.html)를 참조하세요.

## 다음 단계

- [**A2A 소개**](./intro.md): ADK에서 A2A 에이전트 카드, 작업(tasks) 및 메시지 교환이 어떻게 작동하는지 알아봅니다.
- [**A2A 프로토콜 개요**](./index.md): 지원되는 모든 ADK 언어의 노출 및 소비 빠른 시작을 살펴봅니다.
- [**ADK용 TypeScript 빠른 시작**](../get-started/typescript.md): ADK TypeScript의 프로젝트 설정, CLI 명령 및 로컬 디버깅을 복습합니다.
