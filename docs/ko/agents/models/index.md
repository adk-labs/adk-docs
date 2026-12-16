# ADK 에이전트를 위한 AI 모델

<div class="language-support-tag">
  <span class="lst-supported">ADK에서 지원</span><span class="lst-python">Python</span><span class="lst-typescript">TypeScript</span><span class="lst-go">Go</span><span class="lst-java">Java</span>
</div>

Agent Development Kit (ADK)는 유연한 설계를 갖추고 있어, 다양한 대규모 언어 모델(LLM)을
에이전트에 통합할 수 있습니다. 이 섹션에서는 Gemini를 중심으로 하여,
외부에서 호스팅되거나 로컬에서 실행되는 인기 모델들을 효과적으로 통합하는 방법을 설명합니다.

ADK는 모델 통합을 위해 여러 가지 메커니즘을 제공합니다.

1. **직접 문자열/레지스트리:** Google AI Studio 또는 Agent Platform을 통해
   접근하는 Gemini 모델, Agent Platform 엔드포인트에서 호스팅되는 모델처럼
   Google Cloud와 긴밀하게 통합된 모델에 사용합니다. 모델 이름 또는 엔드포인트
   리소스 문자열을 전달하면 ADK 내부 레지스트리가 이를 적절한 백엔드 클라이언트로
   해석합니다.

      *  [Gemini 모델](/ko/agents/models/google-gemini/)
      *  [Claude 모델](/ko/agents/models/anthropic/)
      *  [Agent Platform 호스팅 모델](/ko/agents/models/agent-platform/)

2. **모델 커넥터:** Google 생태계 외부 모델이나 특정 클라이언트 설정이 필요한 모델의 경우,
   `ApigeeLlm` 또는 `LiteLlm` 같은 특정 래퍼 클래스를 인스턴스화해
   이를 `LlmAgent`의 `model` 매개변수로 전달합니다.

      *  [Apigee 모델](/ko/agents/models/apigee/)
      *  [LiteLLM 모델](/ko/agents/models/litellm/)
      *  [Ollama 모델 호스팅](/ko/agents/models/ollama/)
      *  [vLLM 모델 호스팅](/ko/agents/models/vllm/)
      *  [LiteRT-LM 모델 호스팅](/ko/agents/models/litert-lm/)

3. **[모델 폴백(Model fallbacks)](/ko/agents/models/fallback/):**
   순서대로 지정된 모델 목록을 시도하고, 요청에서 재시도 가능한 오류가 반환되면
   자동으로 백업 모델로 페일오버(failover)합니다.

4. **[모델 라우팅](/ko/agents/models/routing/):** 라우터 함수를 사용해 런타임에
   여러 모델 중 하나를 동적으로 선택하고, 오류가 발생하면 자동으로 다른 모델로
   폴백할 수 있습니다.

5. **[분류기(Classifier) 모델](/ko/agents/models/classifiers/):** 모델에 타입이 지정된
   질문을 던져 확률 분포를 반환받고, 그 응답에 따라 그래프 워크플로를 라우팅하는
   데 사용합니다.
