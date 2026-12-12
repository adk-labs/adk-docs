# 停止したエージェントを再開する

<div class="language-support-tag">
  <span class="lst-supported">ADKでサポート</span><span class="lst-python">Python v1.16.0</span><span class="lst-java">Java v1.11.0</span><span class="lst-kotlin">Kotlin v0.1.0</span>
</div>

ADKエージェントの実行は、ネットワーク接続の切断、停電、または必要な外部システムのオフラインなど、さまざまな要因によって中断される可能性があります。ADKの再開機能を使用すると、エージェントワークフローが中断したところから再開できるため、ワークフロー全体を再起動する必要がありません。ADK Python 1.16以降では、ADKワークフローを再開可能に構成して、ワークフローの実行を追跡し、予期しない中断の後に再開できるようにできます。

このガイドでは、ADKエージェントワークフローを再開可能に構成する方法について説明します。カスタムエージェントを使用している場合は、それらを再開可能に更新できます。詳細については、[カスタムエージェントに再開を追加する](#custom-agents)を参照してください。

!!! example "Java での試験運用機能"

    `ResumabilityConfig` クラスと再開可能な `Runner.runAsync` オーバーロードは、
    ADK Java における試験運用版（Experimental）リリースです。今後のリリースで
    動作が変更される可能性があります。

## 再開可能な構成を追加する

次のコード例に示すように、ADK ワークフローの `App` オブジェクトに `ResumabilityConfig` を適用して、エージェントワークフローの再開機能を有効にします。

=== "Python"

    ```python
    app = App(
        name='my_resumable_agent',
        root_agent=root_agent,
        # Set the resumability config to enable resumability.
        resumability_config=ResumabilityConfig(
            is_resumable=True,
        ),
    )
    ```

=== "Java"

    ```java
    import com.google.adk.apps.App;
    import com.google.adk.apps.ResumabilityConfig;
    import com.google.adk.runner.Runner;

    App app =
        App.builder()
            .name("my_resumable_agent")
            .rootAgent(rootAgent)
            // Set the resumability config to enable resumability.
            .resumabilityConfig(
                ResumabilityConfig.builder()
                    .resumable(true)
                    .build())
            .build();

    Runner runner = Runner.builder().app(app).build();
    ```

=== "Kotlin"

    ```kotlin
    --8<-- "examples/kotlin/snippets/runtime/RunConfigExample.kt:resumability_config"
    ```

!!! warning "注意：長時間実行される関数、ツール実行の確認、認証"
    [長時間実行される関数](/ja/tools-custom/function-tools/#long-run-tool)、
    [ツール実行の確認（Tool Confirmation）](/ja/tools-custom/confirmation/)、または
    [認証](/ja/tools-custom/authentication/)などユーザー入力を必要とする機能を使用するエージェントでは、
    再開可能な構成を追加するとこれらの機能の動作方法が変わります。
    詳細については、各機能のドキュメントを参照してください。

!!! info "注：カスタムエージェント"
    カスタムエージェントでは、デフォルトで再開はサポートされていません。
    再開機能をサポートするには、カスタムエージェントのエージェントコードを更新する必要があります。
    増分再開機能をサポートするようにカスタムエージェントを変更する方法については、
    [カスタムエージェントに再開を追加する](#custom-agents)を参照してください。

## 停止したワークフローを再開する

ADK ワークフローの実行が停止した場合、ワークフローインスタンスの呼び出し ID（`invocation_id`）を指定してワークフローを再開できます。呼び出し ID は、ワークフローの[イベント](/ja/events/#understanding-and-using-events)履歴から確認できます。ADK API サーバーが中断または停止していた場合は起動していることを確認したうえで、次の API リクエスト例に示すようにコマンドを実行してワークフローを再開します。

```console
# 必要に応じてAPIサーバーを再起動します。
adk api_server my_resumable_agent/

# エージェントを再開します。
curl -X POST http://localhost:8000/run_sse \
 -H "Content-Type: application/json" \
 -d '{
   "app_name": "my_resumable_agent",
   "user_id": "u_123",
   "session_id": "s_abc",
   "invocation_id": "invocation-123",
 }'
```

以下に示すように、`Runner` オブジェクトの `run_async` メソッドを使用してワークフローを再開することもできます。

=== "Python"

    ```python
    async for event in runner.run_async(user_id='u_123', session_id='s_abc',
        invocation_id='invocation-123'):
      print(event)

    # When new_message is set to a function response,
    # we are trying to resume a long running function.
    ```

=== "Java"

    ```java
    import com.google.adk.agents.RunConfig;
    import com.google.adk.events.Event;
    import io.reactivex.rxjava3.core.Flowable;

    Flowable<Event> events =
        runner.runAsync(
            "u_123",
            "s_abc",
            "invocation-123",
            /* newMessage= */ null,
            RunConfig.builder().build(),
            /* stateDelta= */ null);

    events.blockingForEach(System.out::println);

    // When newMessage is set to a Content containing a FunctionResponse,
    // the runner resumes a paused long-running function call.
    ```

=== "Kotlin"

    ```kotlin
    --8<-- "examples/kotlin/snippets/runtime/RunConfigExample.kt:resume_usage"
    ```

!!! info "注"
    ADK Webユーザーインターフェイスからワークフローを再開したり、ADK
    コマンドライン（CLI）ツールを使用したりすることは現在サポートされていません。

## 仕組み

再開機能は、[イベント](/ja/events/)および[イベントアクション](/ja/events/#detecting-actions-and-side-effects)を使用して増分ステップを含む完了済みのエージェントワークフロータスクをログに記録し、再開可能なワークフロー内でエージェントタスクの完了状況を追跡することで機能します。ワークフローが中断され、後から再開されると、システムは各エージェントの完了状態を設定してワークフローを再開します。エージェントが完了していなかった場合、ワークフローシステムはそのエージェントの完了済みイベントをすべて復元し、途中まで完了した状態からワークフローを再開します。マルチエージェントワークフローの場合、具体的な再開動作はワークフロー内のマルチエージェントクラスに応じて次のように異なります。

-   **`SequentialAgent`（シーケンシャルエージェント）**：保存された状態から `current_sub_agent` を読み取り、シーケンス内で次に実行すべきサブエージェントを特定します。
-   **`LoopAgent`（ループエージェント）**：`current_sub_agent` と `times_looped` の値を使用して、最後に完了した反復とサブエージェントからループを続行します。
-   **`ParallelAgent`（パラレルエージェント）**：すでに完了したサブエージェントを判別し、未完了のサブエージェントのみを実行します。

イベントログには、正常に結果を返したツールの実行結果も含まれます。したがって、エージェントが関数ツール A と B を正常に実行し、ツール C の実行中に失敗した場合、システムはツール A と B の結果を復元し、ツール C のリクエストを再実行してワークフローを再開します。

!!! warning "注意：ツールの実行動作"
    ツールを使用するワークフローを再開する場合、再開機能によってエージェントのツールは***少なくとも 1 回（at-least-once）***実行されることが保証されるため、再開時に複数回実行される可能性があります。決済処理など重複実行が悪影響を及ぼすツールをエージェントが使用する場合は、重複実行をチェックして防止する（べき等にする）ようにツールを実装してください。

!!! note "注：再開によるワークフローの変更はサポートされていません"
    停止したエージェントワークフローを再開する前に変更しないでください。
    たとえば、停止したワークフローにエージェントを追加または削除してから再開することはサポートされていません。

## カスタムエージェントに再開を追加する {#custom-agents}

カスタムエージェントで再開可能性をサポートするには、特定の実装要件を満たす必要があります。次の処理ステップに引き継ぐ前に保存可能な結果を生成するワークフローステップを、カスタムエージェント内で設計・定義する必要があります。以下の手順は、ワークフローの再開をサポートするようにカスタムエージェントを変更する方法の概要です。

-   **`CustomAgentState` クラスの作成**：`BaseAgentState` を継承して、エージェントの状態を保持するオブジェクトを作成します。
    -   **オプションで `WorkflowStep` クラスの作成**：カスタムエージェントにシーケンシャルなステップがある場合は、保存可能な個別のステップを定義する `WorkflowStep` 列挙型（Enum）の作成を検討してください。
-   **初期エージェント状態の追加**：エージェントの非同期実行メソッド（`_run_async_impl`）を変更して、エージェントの初期状態を設定します。
-   **エージェント状態チェックポイントの追加**：エージェントの非同期実行メソッドを変更して、エージェント全体のタスクにおける各ステップが完了するごとにエージェント状態を生成・保存します。
-   **エージェント状態を追跡するための完了ステータスの追加**：エージェント全体のタスクが正常に完了した時点で `end_of_agent=True` ステータスを設定するように、エージェントの非同期実行メソッドを変更します。

次の例は、[カスタムエージェント](/ja/agents/custom-agents/#storyflow-agent-code-listing)ガイドに示されている `StoryFlowAgent` クラスの例に必要なコード変更を示しています。

```python
class WorkflowStep(int, Enum):
 INITIAL_STORY_GENERATION = 1
 CRITIC_REVISER_LOOP = 2
 POST_PROCESSING = 3
CONDITIONAL_REGENERATION = 4

# BaseAgentStateを拡張

### class StoryFlowAgentState(BaseAgentState):

###   step = WorkflowStep

@override
async def _run_async_impl(
    self, ctx: InvocationContext
) -> AsyncGenerator[Event, None]:
    """
    ストーリーワークフローのカスタムオーケストレーションロジックを実装します。
    Pydanticによって割り当てられたインスタンス属性（例：self.story_generator）を使用します。
    """
    agent_state = self._load_agent_state(ctx, StoryFlowAgentState)

    if agent_state is None:
      # エージェントの開始を記録します
      agent_state = StoryFlowAgentState(step=WorkflowStep.INITIAL_STORY_GENERATION)
      ctx.set_agent_state(self.name, agent_state=agent_state)
      yield self._create_agent_state_event(ctx)

    next_step = agent_state.step
    logger.info(f"[{self.name}] ストーリー生成ワークフローを開始しています。")

    # ステップ1. 初期ストーリー生成
    if next_step <= WorkflowStep.INITIAL_STORY_GENERATION:
      logger.info(f"[{self.name}] StoryGeneratorを実行しています...")
      async for event in self.story_generator.run_async(ctx):
          yield event

      # 続行する前にストーリーが生成されたかどうかを確認します
      if "current_story" not in ctx.session.state or not ctx.session.state[
          "current_story"
      ]:
          return  # 初期ストーリーが失敗した場合は処理を停止します

    agent_state = StoryFlowAgentState(step=WorkflowStep.CRITIC_REVISER_LOOP)
    ctx.set_agent_state(self.name, agent_state=agent_state)
      yield self._create_agent_state_event(ctx)

    # ステップ2. 批評家-改訂者ループ
    if next_step <= WorkflowStep.CRITIC_REVISER_LOOP:
      logger.info(f"[{self.name}] CriticReviserLoopを実行しています...")
      async for event in self.loop_agent.run_async(ctx):
          logger.info(
              f"[{self.name}] CriticReviserLoopからのイベント： "
              f"{event.model_dump_json(indent=2, exclude_none=True)}"
          )
          yield event

    agent_state = StoryFlowAgentState(step=WorkflowStep.POST_PROCESSING)
    ctx.set_agent_state(self.name, agent_state=agent_state)
      yield self._create_agent_state_event(ctx)

    # ステップ3. シーケンシャル後処理（文法とトーンのチェック）
    if next_step <= WorkflowStep.POST_PROCESSING:
      logger.info(f"[{self.name}] 後処理を実行しています...")
      async for event in self.sequential_agent.run_async(ctx):
          logger.info(
              f"[{self.name}] 後処理からのイベント： "
              f"{event.model_dump_json(indent=2, exclude_none=True)}"
          )
          yield event

    agent_state = StoryFlowAgentState(step=WorkflowStep.CONDITIONAL_REGENERATION)
    ctx.set_agent_state(self.name, agent_state=agent_state)
      yield self._create_agent_state_event(ctx)

    # ステップ4. トーンベースの条件付きロジック
    if next_step <= WorkflowStep.CONDITIONAL_REGENERATION:
      tone_check_result = ctx.session.state.get("tone_check_result")
      if tone_check_result == "negative":
          logger.info(f"[{self.name}] トーンが否定的です。ストーリーを再生成しています...")
          async for event in self.story_generator.run_async(ctx):
              logger.info(
                  f"[{self.name}] StoryGeneratorからのイベント（再生成）： "
                  f"{event.model_dump_json(indent=2, exclude_none=True)}"
              )
              yield event
      else:
          logger.info(f"[{self.name}] トーンは否定的ではありません。現在のストーリーを維持します。")

    logger.info(f"[{self.name}] ワークフローが終了しました。")
    ctx.set_agent_state(self.name, end_of_agent=True)
    yield self._create_agent_state_event(ctx)
```
