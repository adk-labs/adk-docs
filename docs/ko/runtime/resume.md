# 중지된 에이전트 재개

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python v1.16.0</span><span class="lst-java">Java v1.11.0</span><span class="lst-kotlin">Kotlin v0.1.0</span>
</div>

ADK 에이전트의 실행은 네트워크 연결 끊김, 정전 또는 필요한 외부 시스템 오프라인과 같은 다양한 요인으로 인해 중단될 수 있습니다. ADK의 재개 기능을 사용하면 에이전트 워크플로가 중단된 지점부터 다시 시작하여 전체 워크플로를 다시 시작할 필요가 없습니다. ADK Python 1.16 이상에서는 ADK 워크플로를 재개 가능하도록 구성하여 워크플로 실행을 추적한 다음 예기치 않은 중단 후 재개할 수 있습니다.

이 가이드에서는 ADK 에이전트 워크플로를 재개 가능하도록 구성하는 방법을 설명합니다. 사용자 지정 에이전트를 사용하는 경우 재개 가능하도록 업데이트할 수 있습니다. 자세한 내용은 [사용자 지정 에이전트에 재개 추가](#custom-agents)를 참고하세요.

!!! example "Java 실험적 기능"

    `ResumabilityConfig` 클래스와 재개 가능한 `Runner.runAsync` 오버로드는
    ADK Java에서 실험적(Experimental) 릴리스로 제공됩니다. 향후 릴리스에서
    동작이 변경될 수 있습니다.

## 재개 가능 구성 추가

다음 코드 예제와 같이 ADK 워크플로의 `App` 객체에 `ResumabilityConfig`를 설정하여 에이전트 워크플로의 재개 기능을 활성화합니다.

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

!!! warning "주의: 장기 실행 함수, 확인, 인증"
    사용자 입력이 필요한 [장기 실행 함수](/ko/tools-custom/function-tools/#long-run-tool),
    [확인](/ko/tools-custom/confirmation/) 또는
    [인증](/ko/tools-custom/authentication/)을 사용하는 에이전트의 경우,
    재개 가능(resumable) 구성을 추가하면 이러한 기능의 작동 방식이 변경됩니다.
    자세한 내용은 해당 기능에 대한 설명서를 참고하세요.

!!! info "참고: 사용자 지정 에이전트"
    사용자 지정 에이전트의 경우 기본적으로 재개가 지원되지 않습니다.
    재개 기능을 지원하려면 사용자 지정 에이전트에 대한 에이전트 코드를 업데이트해야 합니다.
    증분 재개 기능을 지원하도록 사용자 지정 에이전트를 수정하는 방법에 대한 정보는
    [사용자 지정 에이전트에 재개 추가](#custom-agents)를 참고하세요.

## 중지된 워크플로 재개

ADK 워크플로 실행이 중지되면 워크플로 인스턴스에 대한 호출 ID가 포함된 명령을 사용하여 워크플로를 재개할 수 있습니다. 호출 ID는 워크플로의 [이벤트](/ko/events/#understanding-and-using-events) 기록에서 찾을 수 있습니다. ADK API 서버가 중단되거나 전원이 꺼진 경우 실행 중인지 확인한 다음 다음 API 요청 예제와 같이 다음 명령을 실행하여 워크플로를 재개합니다.

```console
# 필요한 경우 API 서버 다시 시작:
adk api_server my_resumable_agent/

# 에이전트 재개:
curl -X POST http://localhost:8000/run_sse \
 -H "Content-Type: application/json" \
 -d '{
   "app_name": "my_resumable_agent",
   "user_id": "u_123",
   "session_id": "s_abc",
   "invocation_id": "invocation-123",
 }'
```

아래와 같이 `Runner` 객체의 `run_async` 메서드를 사용하여 워크플로를 재개할 수도 있습니다.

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

!!! info "참고"
    ADK 웹 사용자 인터페이스에서 워크플로를 재개하거나 ADK
    명령줄(CLI) 도구를 사용하는 것은 현재 지원되지 않습니다.

## 작동 방식

재개 기능은 [이벤트](/ko/events/) 및 [이벤트 작업](/ko/events/#detecting-actions-and-side-effects)을 사용하여 증분 단계를 포함하여 완료된 에이전트 워크플로 작업을 기록하여 작동합니다. 재개 가능한 워크플로 내에서 에이전트 작업의 완료를 추적합니다. 워크플로가 중단된 후 나중에 다시 시작되면 시스템은 각 에이전트의 완료 상태를 설정하여 워크플로를 재개합니다. 에이전트가 완료되지 않은 경우 워크플로 시스템은 해당 에이전트에 대해 완료된 모든 이벤트를 복원하고 부분적으로 완료된 상태에서 워크플로를 다시 시작합니다. 다중 에이전트 워크플로의 경우 특정 재개 동작은 아래에 설명된 대로 워크플로의 다중 에이전트 클래스에 따라 다릅니다.

-   **순차 에이전트(`SequentialAgent`)**: 저장된 상태에서 `current_sub_agent`를 읽어 시퀀스에서 실행할 다음 하위 에이전트를 찾습니다.
-   **루프 에이전트(`LoopAgent`)**: `current_sub_agent` 및 `times_looped` 값을 사용하여 마지막으로 완료된 반복 및 하위 에이전트에서 루프를 계속합니다.
-   **병렬 에이전트(`ParallelAgent`)**: 이미 완료된 하위 에이전트를 판별하고 완료되지 않은 하위 에이전트만 실행합니다.

이벤트 로깅에는 성공적으로 결과를 반환한 도구의 결과가 포함됩니다. 따라서 에이전트가 함수 도구 A와 B를 성공적으로 실행한 다음 도구 C를 실행하는 동안 실패하면 시스템은 도구 A와 B의 결과를 복원하고 도구 C 요청을 다시 실행하여 워크플로를 재개합니다.

!!! warning "주의: 도구 실행 동작"
    도구가 있는 워크플로를 재개할 때 재개 기능은 에이전트의 도구가 ***최소 한 번*** 실행되도록 보장하므로, 워크플로를 재개할 때 두 번 이상 실행될 수 있습니다. 에이전트가 결제와 같이 중복 실행이 부정적인 영향을 미치는 도구를 사용하는 경우 중복 실행을 확인하고 방지하도록 도구를 구현해야 합니다.

!!! note "참고: 재개를 사용한 워크플로 수정은 지원되지 않음"
    중지된 에이전트 워크플로를 재개하기 전에 수정하지 마세요.
    예를 들어 중지된 워크플로에서 에이전트를 추가하거나 제거한 다음 해당 워크플로를 재개하는 것은 지원되지 않습니다.

## 사용자 지정 에이전트에 재개 추가 {#custom-agents}

사용자 지정 에이전트에는 재개 가능성을 지원하기 위한 특정 구현 요구 사항이 있습니다. 다음 처리 단계로 넘어가기 전에 보존할 수 있는 결과를 생성하는 워크플로 단계를 사용자 지정 에이전트 내에서 정의해야 합니다. 다음 단계에서는 워크플로 재개를 지원하도록 사용자 지정 에이전트를 수정하는 방법을 간략하게 설명합니다.

-   **`CustomAgentState` 클래스 만들기**: `BaseAgentState`를 확장하여 에이전트의 상태를 보존하는 객체를 만듭니다.
    -   **선택 사항: `WorkflowStep` 클래스 만들기**: 사용자 지정 에이전트에 순차적 단계가 있는 경우 에이전트의 개별적이고 저장 가능한 단계를 정의하는 `WorkflowStep` 열거형 객체를 만드는 것이 좋습니다.
-   **초기 에이전트 상태 추가:** 에이전트의 비동기 실행 함수를 수정하여 에이전트의 초기 상태를 설정합니다.
-   **에이전트 상태 체크포인트 추가**: 에이전트의 비동기 실행 함수를 수정하여 에이전트 작업의 각 단계가 완료될 때마다 에이전트 상태를 생성하고 저장합니다.
-   **에이전트 종료 상태 추가:** 에이전트의 전체 작업이 성공적으로 완료되면 `end_of_agent=True` 상태를 포함하도록 에이전트의 비동기 실행 함수를 수정합니다.

다음 예제는 [사용자 지정 에이전트](/ko/agents/custom-agents/#storyflow-agent-code-listing) 가이드에 표시된 예제 `StoryFlowAgent` 클래스에 필요한 코드 수정을 보여줍니다.

```python
class WorkflowStep(int, Enum):
 INITIAL_STORY_GENERATION = 1
 CRITIC_REVISER_LOOP = 2
 POST_PROCESSING = 3
CONDITIONAL_REGENERATION = 4

# BaseAgentState 확장

### class StoryFlowAgentState(BaseAgentState):

###   step = WorkflowStep

@override
async def _run_async_impl(
    self, ctx: InvocationContext
) -> AsyncGenerator[Event, None]:
    """
    스토리 워크플로에 대한 사용자 지정 오케스트레이션 논리를 구현합니다.
    Pydantic에서 할당한 인스턴스 속성(예: self.story_generator)을 사용합니다.
    """
    agent_state = self._load_agent_state(ctx, StoryFlowAgentState)

    if agent_state is None:
      # 에이전트 시작 기록
      agent_state = StoryFlowAgentState(step=WorkflowStep.INITIAL_STORY_GENERATION)
      ctx.set_agent_state(self.name, agent_state=agent_state)
      yield self._create_agent_state_event(ctx)

    next_step = agent_state.step
    logger.info(f"[{self.name}] 스토리 생성 워크플로 시작.")

    # 1단계. 초기 스토리 생성
    if next_step <= WorkflowStep.INITIAL_STORY_GENERATION:
      logger.info(f"[{self.name}] StoryGenerator 실행 중...")
      async for event in self.story_generator.run_async(ctx):
          yield event

      # 진행하기 전에 스토리가 생성되었는지 확인
      if "current_story" not in ctx.session.state or not ctx.session.state[
          "current_story"
      ]:
          return  # 초기 스토리가 실패하면 처리 중지

    agent_state = StoryFlowAgentState(step=WorkflowStep.CRITIC_REVISER_LOOP)
    ctx.set_agent_state(self.name, agent_state=agent_state)
      yield self._create_agent_state_event(ctx)

    # 2단계. 비평가-수정자 루프
    if next_step <= WorkflowStep.CRITIC_REVISER_LOOP:
      logger.info(f"[{self.name}] CriticReviserLoop 실행 중...")
      async for event in self.loop_agent.run_async(ctx):
          logger.info(
              f"[{self.name}] CriticReviserLoop의 이벤트: "
              f"{event.model_dump_json(indent=2, exclude_none=True)}"
          )
          yield event

    agent_state = StoryFlowAgentState(step=WorkflowStep.POST_PROCESSING)
    ctx.set_agent_state(self.name, agent_state=agent_state)
      yield self._create_agent_state_event(ctx)

    # 3단계. 순차적 후처리(문법 및 어조 확인)
    if next_step <= WorkflowStep.POST_PROCESSING:
      logger.info(f"[{self.name}] 후처리 실행 중...")
      async for event in self.sequential_agent.run_async(ctx):
          logger.info(
              f"[{self.name}] 후처리의 이벤트: "
              f"{event.model_dump_json(indent=2, exclude_none=True)}"
          )
          yield event

    agent_state = StoryFlowAgentState(step=WorkflowStep.CONDITIONAL_REGENERATION)
    ctx.set_agent_state(self.name, agent_state=agent_state)
      yield self._create_agent_state_event(ctx)

    # 4단계. 어조 기반 조건부 논리
    if next_step <= WorkflowStep.CONDITIONAL_REGENERATION:
      tone_check_result = ctx.session.state.get("tone_check_result")
      if tone_check_result == "negative":
          logger.info(f"[{self.name}] 어조가 부정적입니다. 스토리 다시 생성 중...")
          async for event in self.story_generator.run_async(ctx):
              logger.info(
                  f"[{self.name}] StoryGenerator(재생성)의 이벤트: "
                  f"{event.model_dump_json(indent=2, exclude_none=True)}"
              )
              yield event
      else:
          logger.info(f"[{self.name}] 어조가 부정적이지 않습니다. 현재 스토리 유지.")

    logger.info(f"[{self.name}] 워크플로 완료.")
    ctx.set_agent_state(self.name, end_of_agent=True)
    yield self._create_agent_state_event(ctx)
```
