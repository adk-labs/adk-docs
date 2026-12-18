<!-- Structured data from the prototype build (redesign/u1/prod/index.html). -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://adk.dev/#google",
      "name": "Google",
      "url": "https://about.google/",
      "sameAs": [
        "https://www.wikidata.org/wiki/Q95",
        "https://en.wikipedia.org/wiki/Google"
      ]
    },
    {
      "@type": "WebSite",
      "@id": "https://adk.dev/#website",
      "url": "https://adk.dev/",
      "name": "Agent Development Kit (ADK)",
      "inLanguage": "ko",
      "publisher": {
        "@id": "https://adk.dev/#google"
      }
    },
    {
      "@type": "SoftwareApplication",
      "@id": "https://adk.dev/#adk",
      "name": "Agent Development Kit",
      "alternateName": [
        "ADK",
        "Google ADK",
        "Google Agent Development Kit",
        "Agent Development Kit (ADK)"
      ],
      "description": "Google의 Agent Development Kit (ADK)는 어떤 모델과도 함께 Python, TypeScript, Go, Java, Kotlin으로 프로덕션 AI 에이전트를 구축하기 위한 오픈 소스 프레임워크입니다.",
      "disambiguatingDescription": "AI 에이전트를 구축, 평가, 배포하기 위한 Google의 오픈 소스, 모델 비종속적 프레임워크입니다. Android Open Accessory Development Kit이나 Windows Assessment and Deployment Kit(Windows ADK)과는 무관합니다.",
      "applicationCategory": "DeveloperApplication",
      "applicationSubCategory": "AI 에이전트 프레임워크",
      "operatingSystem": "Linux, macOS, Windows",
      "programmingLanguage": [
        "Python",
        "TypeScript",
        "Go",
        "Java",
        "Kotlin"
      ],
      "license": "https://www.apache.org/licenses/LICENSE-2.0",
      "isAccessibleForFree": true,
      "offers": {
        "@type": "Offer",
        "price": "0",
        "priceCurrency": "USD"
      },
      "url": "https://adk.dev/",
      "downloadUrl": "https://pypi.org/project/google-adk/",
      "featureList": [
        "감사 추적: 모든 모델 호출, 도구 호출 및 상태 변경 사항이 저장 가능한 이벤트로 기록됨",
        "코드 기반 규칙: 가드레일, 도구 실행 승인 및 승인 흐름",
        "모델 선택 자유: LiteLLM 또는 Ollama를 통한 Gemini, Claude, GPT, Gemma 및 100개 이상의 모델",
        "5가지 오픈 소스 SDK: Python, TypeScript, Go, Java, Kotlin",
        "CI 평가 및 OpenTelemetry 트레이싱",
        "동일한 에이전트 코드를 Docker, Kubernetes(GKE), Cloud Run 또는 Agent Runtime에 배포",
        "MCP 및 A2A 프로토콜 지원"
      ],
      "author": {
        "@id": "https://adk.dev/#google"
      },
      "publisher": {
        "@id": "https://adk.dev/#google"
      },
      "sameAs": [
        "https://github.com/google/adk-python",
        "https://github.com/google/adk-js",
        "https://github.com/google/adk-go",
        "https://github.com/google/adk-java",
        "https://github.com/google/adk-kotlin",
        "https://github.com/google/adk-docs",
        "https://pypi.org/project/google-adk/",
        "https://www.npmjs.com/package/@google/adk",
        "https://pkg.go.dev/google.golang.org/adk/v2",
        "https://central.sonatype.com/artifact/com.google.adk/google-adk",
        "https://central.sonatype.com/artifact/com.google.adk/google-adk-kotlin-core"
      ],
      "dateModified": "2026-12-17"
    },
    {
      "@type": "WebPage",
      "@id": "https://adk.dev/#webpage",
      "url": "https://adk.dev/",
      "name": "ADK: 제어 가능한 에이전트를 위한 Google의 Agent Development Kit",
      "isPartOf": {
        "@id": "https://adk.dev/#website"
      },
      "about": {
        "@id": "https://adk.dev/#adk"
      },
      "inLanguage": "ko",
      "dateModified": "2026-12-08"
    },
    {
      "@type": "FAQPage",
      "@id": "https://adk.dev/#faq",
      "isPartOf": {
        "@id": "https://adk.dev/#webpage"
      },
      "mainEntity": [
        {
          "@type": "Question",
          "name": "Claude, GPT, 오픈 웨이트 모델 및 기존 도구와 함께 ADK를 사용할 수 있나요?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "네. ADK는 Apache 2.0 오픈 소스이며 모델에 구애받지 않습니다. LiteLLM을 통해 Gemini, Claude, GPT, Llama, Mistral, DeepSeek 등 100개 이상의 모델로 에이전트를 실행하거나 Ollama로 로컬에서 실행할 수 있으며, 모든 MCP 서버 또는 A2A 엔드포인트에 연결할 수 있습니다."
          }
        },
        {
          "@type": "Question",
          "name": "LangGraph, CrewAI를 사용하거나 모델 API를 직접 호출하는 대신 ADK를 사용하는 이유는 무엇인가요?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "직접 모델 API를 호출하는 방식은 단일 턴(single-turn) 프롬프트에 적합합니다. ADK는 다단계 오케스트레이션, 내장 경로(trajectory) 평가, 실시간 양방향 음성 스트리밍, 그리고 Python, Go, TypeScript, Java, Kotlin을 위한 5가지 언어별 관용적 SDK를 제공합니다. 자세한 비교는 ADK 프레임워크 비교 문서를 참조하세요."
          }
        },
        {
          "@type": "Question",
          "name": "프로덕션 환경에서 에이전트를 거버넌스하고 호출할 수 있는 도구를 어떻게 제어하나요?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "ADK에서 에이전트 거버넌스란 에이전트가 접근하고 수행할 수 있는 작업을 코드로 정의하는 것을 의미합니다. 도구 콜백과 가드레일을 사용하여 허용된 작업을 제한하고, 민감한 도구를 실행하기 전에 사람의 도구 실행 승인(Tool Confirmation)을 추가하며, 샌드박스에서 코드 실행을 격리하고, 전용 에이전트 또는 사용자 ID로 권한 범위를 지정하세요. 언어별 최신 SDK 지원 현황은 안전성(Safety) 및 도구 실행 승인(Tool Confirmation) 문서를 참조하세요."
          }
        },
        {
          "@type": "Question",
          "name": "프로덕션 환경에서 에이전트가 수행한 작업을 어떻게 감사(audit)하나요?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "모든 사용자 메시지, 모델 응답, 도구 호출, 승인 및 상태 변경 사항은 타임스탬프, 작성자(author), 호출(invocation) ID가 포함된 구조화된 Event로 기록됩니다. 이벤트를 자체 데이터베이스에 영구 저장하거나, Agent Analytics 플러그인을 통해 BigQuery로 스트리밍하거나, OpenTelemetry 트레이스와 로그를 Cloud Trace, Datadog, Arize, Langfuse로 내보낼 수 있습니다. 언어별 지원 현황은 관측성(Observability) 문서를 참조하세요."
          }
        },
        {
          "@type": "Question",
          "name": "ADK는 누가 개발하고 유지관리하나요? Google Cloud에 종속되어 있나요?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "ADK는 Apache 2.0 오픈 소스 라이선스 하에 Google이 개발 및 유지관리하며, GitHub에서 활발한 공개 릴리스와 이슈 트래킹이 이루어지고 있고 Google 내부 팀뿐만 아니라 외부 기업에서도 사용되고 있습니다. ADK는 모델과 배포 환경에 구애받지 않으므로 LiteLLM 및 Ollama를 통해 Gemini, Claude, GPT 또는 로컬 모델을 실행하고 Docker나 Kubernetes가 실행되는 곳이라면 어디든 배포할 수 있습니다."
          }
        }
      ]
    }
  ]
}
  </script>
