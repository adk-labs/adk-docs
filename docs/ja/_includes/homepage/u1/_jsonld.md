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
      "inLanguage": "ja",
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
      "description": "Google の Agent Development Kit (ADK) は、任意のモデルを用いて Python、TypeScript、Go、Java、Kotlin で本番用 AI エージェントを構築するためのオープンソースフレームワークです。",
      "disambiguatingDescription": "AI エージェントの構築、評価、デプロイを行うための Google のオープンソース・モデル非依存フレームワークです。Android Open Accessory Development Kit や Windows Assessment and Deployment Kit（Windows ADK）とは異なります。",
      "applicationCategory": "DeveloperApplication",
      "applicationSubCategory": "AI エージェントフレームワーク",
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
        "監査証跡: すべてのモデル呼び出し、ツール呼び出し、状態変更を保存可能なイベントとして記録",
        "コードベースのルール: ガードレール、ツール実行の確認と承認フロー",
        "モデルの自由な選択: LiteLLM または Ollama を介した Gemini、Claude、GPT、Gemma および 100 以上のモデル",
        "5 つのオープンソース SDK: Python、TypeScript、Go、Java、Kotlin",
        "CI での評価と OpenTelemetry トレース",
        "同じエージェントコードを Docker、Kubernetes (GKE)、Cloud Run、または Agent Runtime にデプロイ可能",
        "MCP および A2A プロトコル対応"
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
      "name": "ADK: 制御可能なエージェントのための Google の Agent Development Kit",
      "isPartOf": {
        "@id": "https://adk.dev/#website"
      },
      "about": {
        "@id": "https://adk.dev/#adk"
      },
      "inLanguage": "ja",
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
          "name": "Claude、GPT、オープンウェイトモデル、既存のツールで ADK を使用できますか？",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "はい。ADK は Apache 2.0 ライセンスのオープンソースであり、特定のモデルに依存しません。Gemini、Claude、GPT、Llama、Mistral、DeepSeek など 100 以上のモデルを LiteLLM 経由で実行したり、Ollama でローカル実行したりできるほか、任意の MCP サーバーや A2A エンドポイントに接続できます。"
          }
        },
        {
          "@type": "Question",
          "name": "LangGraph や CrewAI、あるいはモデル API の直接呼び出しではなく ADK を使う理由は何ですか？",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "モデル API の直接呼び出しは単一ターン（single-turn）のプロンプトに適しています。ADK は、マルチステップのオーケストレーション、組み込みのトラジェクトリ評価、リアルタイムの双方向音声ストリーミング、さらに Python、Go、TypeScript、Java、Kotlin の 5 つの言語に最適化された SDK を提供します。詳細な比較については ADK フレームワーク比較を参照してください。"
          }
        },
        {
          "@type": "Question",
          "name": "本番環境でエージェントをガバナンスし、呼び出し可能なツールをどのように制御しますか？",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "ADK におけるエージェントのガバナンスとは、エージェントがアクセス・実行できる内容をコードで定義することを意味します。ツールコールバックとガードレールを使用して許可されたアクションを制限し、機密性の高いツールの実行前に人間によるツール実行の確認（Tool Confirmation）を追加し、サンドボックス内でコード実行を分離し、専用のエージェントまたはユーザー ID で権限スコープを設定できます。各言語の最新の SDK サポート状況については、安全性（Safety）およびツール実行の確認（Tool Confirmation）のドキュメントを参照してください。"
          }
        },
        {
          "@type": "Question",
          "name": "本番環境でエージェントが何を実行したかをどのように監査しますか？",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "すべてのユーザーメッセージ、モデル応答、ツール呼び出し、承認、状態変更は、タイムスタンプ、作成者（author）、呼び出し（invocation）ID を含む構造化された Event として記録されます。イベントを独自のデータベースに永続化したり、Agent Analytics プラグインで BigQuery にストリーミングしたり、OpenTelemetry のトレースとログを Cloud Trace、Datadog、Arize、Langfuse にエクスポートしたりできます。言語ごとのサポート状況についてはオブザーバビリティ（Observability）ドキュメントを参照してください。"
          }
        },
        {
          "@type": "Question",
          "name": "ADK は誰が開発・保守していますか？また、Google Cloud にロックインされていますか？",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "ADK は Apache 2.0 オープンソースライセンスのもとで Google が開発・保守しており、GitHub で公開リリースと課題管理が活発に行われ、Google 社内のチームだけでなく外部企業でも利用されています。ADK はモデルおよびデプロイ環境に依存しないため、LiteLLM や Ollama を通じて Gemini、Claude、GPT、またはローカルモデルを実行し、Docker や Kubernetes が動作するあらゆる環境にデプロイできます。"
          }
        }
      ]
    }
  ]
}
  </script>
