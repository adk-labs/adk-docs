<!-- Questions. One source of truth: the five canonical pairs live once in the list below, followed by the open-ended
     "Ask anything else" row. With JavaScript off, all five questions and answers show as plain text. -->
<section id="faq" class="sec faq" data-module="faq" aria-labelledby="faq-title">
  <div class="wrap">
    <div class="sec-head" data-reveal><h2 id="faq-title" class="h2">자주 묻는 질문</h2></div>
    <div class="faq-body" data-reveal>
      <ol class="faq-list" data-faq-src>
        <li class="faq-item">
          <h3 class="faq-h"><span class="faq-q">Claude, GPT, 오픈 웨이트 모델 및 기존 도구와 함께 ADK를 사용할 수 있나요?</span></h3>
          <div class="faq-p"><div class="faq-pi"><p class="faq-a">네. ADK는 Apache 2.0 오픈 소스이며 모델에 구애받지 않습니다. <a class="inline-link" href="agents/models/litellm/">LiteLLM</a>을 통해 Gemini, Claude, GPT, Llama, Mistral, DeepSeek 등 100개 이상의 모델로 에이전트를 실행하거나 Ollama로 로컬에서 실행할 수 있으며, 모든 MCP 서버 또는 A2A 엔드포인트에 연결할 수 있습니다.</p></div></div>
        </li>
        <li class="faq-item">
          <h3 class="faq-h"><span class="faq-q">LangGraph, CrewAI를 사용하거나 모델 API를 직접 호출하는 대신 ADK를 사용하는 이유는 무엇인가요?</span></h3>
          <div class="faq-p"><div class="faq-pi"><p class="faq-a">직접 모델 API를 호출하는 방식은 단일 턴(single-turn) 프롬프트에 적합합니다. ADK는 다단계 오케스트레이션, 내장 경로(trajectory) 평가, 실시간 양방향 음성 스트리밍, 그리고 Python, Go, TypeScript, Java, Kotlin을 위한 5가지 언어별 관용적 SDK를 제공합니다. 아키텍처 개요는 <a class="inline-link" href="get-started/about/">ADK 소개</a>를 참조하세요.</p></div></div>
        </li>
        <li class="faq-item">
          <h3 class="faq-h"><span class="faq-q">프로덕션 환경에서 에이전트를 거버넌스하고 호출할 수 있는 도구를 어떻게 제어하나요?</span></h3>
          <div class="faq-p"><div class="faq-pi"><p class="faq-a">ADK에서 에이전트 거버넌스란 에이전트가 접근하고 수행할 수 있는 작업을 코드로 정의하는 것을 의미합니다. 도구 콜백과 가드레일을 사용하여 허용된 작업을 제한하고, 민감한 도구를 실행하기 전에 사람의 도구 실행 승인(Tool Confirmation)을 추가하며, 샌드박스에서 코드 실행을 격리하고, 전용 에이전트 또는 사용자 ID로 권한 범위를 지정하세요. 언어별 최신 SDK 지원 현황은 <a class="inline-link" href="safety/">안전성(Safety)</a> 및 <a class="inline-link" href="tools-custom/confirmation/">도구 실행 승인(Tool Confirmation)</a> 문서를 참조하세요.</p></div></div>
        </li>
        <li class="faq-item">
          <h3 class="faq-h"><span class="faq-q">프로덕션 환경에서 에이전트가 수행한 작업을 어떻게 감사(audit)하나요?</span></h3>
          <div class="faq-p"><div class="faq-pi"><p class="faq-a">모든 사용자 메시지, 모델 응답, 도구 호출, 승인 및 상태 변경 사항은 타임스탬프, 작성자(author), 호출(invocation) ID가 포함된 구조화된 <a class="inline-link" href="events/">Event</a>로 기록됩니다. 이벤트를 자체 데이터베이스에 영구 저장하거나, Agent Analytics 플러그인을 통해 BigQuery로 스트리밍하거나, OpenTelemetry 트레이스와 로그를 Cloud Trace, Datadog, Arize, Langfuse로 내보낼 수 있습니다. 언어별 지원 현황은 <a class="inline-link" href="observability/">관측성(Observability) 문서</a>를 참조하세요.</p></div></div>
        </li>
        <li class="faq-item">
          <h3 class="faq-h"><span class="faq-q">ADK는 누가 개발하고 유지관리하나요? Google Cloud에 종속되어 있나요?</span></h3>
          <div class="faq-p"><div class="faq-pi"><p class="faq-a">ADK는 Apache 2.0 오픈 소스 라이선스 하에 Google이 개발 및 유지관리하며, <a class="inline-link" href="https://github.com/google/adk-python" target="_blank" rel="noopener">GitHub</a>에서 활발한 공개 릴리스와 이슈 트래킹이 이루어지고 있고 Google 내부 팀뿐만 아니라 외부 기업에서도 사용되고 있습니다. ADK는 모델과 배포 환경에 구애받지 않으므로 LiteLLM 및 Ollama를 통해 Gemini, Claude, GPT 또는 로컬 모델을 실행하고 Docker나 Kubernetes가 실행되는 곳이라면 어디든 배포할 수 있습니다.</p></div></div>
        </li>
      </ol>
    </div>
  </div>
</section>
