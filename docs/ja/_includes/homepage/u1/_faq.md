<!-- Questions. One source of truth: the five canonical pairs live once in the list below, followed by the open-ended
     "Ask anything else" row. With JavaScript off, all five questions and answers show as plain text. -->
<section id="faq" class="sec faq" data-module="faq" aria-labelledby="faq-title">
  <div class="wrap">
    <div class="sec-head" data-reveal><h2 id="faq-title" class="h2">よくある質問</h2></div>
    <div class="faq-body" data-reveal>
      <ol class="faq-list" data-faq-src>
        <li class="faq-item">
          <h3 class="faq-h"><span class="faq-q">Claude、GPT、オープンウェイトモデル、既存のツールで ADK を使用できますか？</span></h3>
          <div class="faq-p"><div class="faq-pi"><p class="faq-a">はい。ADK は Apache 2.0 ライセンスのオープンソースであり、特定のモデルに依存しません。Gemini、Claude、GPT、Llama、Mistral、DeepSeek など 100 以上のモデルを <a class="inline-link" href="agents/models/litellm/">LiteLLM</a> 経由で実行したり、Ollama でローカル実行したりできるほか、任意の MCP サーバーや A2A エンドポイントに接続できます。</p></div></div>
        </li>
        <li class="faq-item">
          <h3 class="faq-h"><span class="faq-q">LangGraph や CrewAI、あるいはモデル API の直接呼び出しではなく ADK を使う理由は何ですか？</span></h3>
          <div class="faq-p"><div class="faq-pi"><p class="faq-a">モデル API の直接呼び出しは単一ターン（single-turn）のプロンプトに適しています。ADK は、マルチステップのオーケストレーション、組み込みのトラジェクトリ評価、リアルタイムの双方向音声ストリーミング、さらに Python、Go、TypeScript、Java、Kotlin の 5 つの言語に最適化された SDK を提供します。アーキテクチャの概要については <a class="inline-link" href="get-started/about/">ADK について</a> を参照してください。</p></div></div>
        </li>
        <li class="faq-item">
          <h3 class="faq-h"><span class="faq-q">本番環境でエージェントをガバナンスし、呼び出し可能なツールをどのように制御しますか？</span></h3>
          <div class="faq-p"><div class="faq-pi"><p class="faq-a">ADK におけるエージェントのガバナンスとは、エージェントがアクセス・実行できる内容をコードで定義することを意味します。ツールコールバックとガードレールを使用して許可されたアクションを制限し、機密性の高いツールの実行前に人間によるツール実行の確認（Tool Confirmation）を追加し、サンドボックス内でコード実行を分離し、専用のエージェントまたはユーザー ID で権限スコープを設定できます。各言語の最新の SDK サポート状況については、<a class="inline-link" href="safety/">安全性（Safety）</a>および<a class="inline-link" href="tools-custom/confirmation/">ツール実行の確認（Tool Confirmation）</a>のドキュメントを参照してください。</p></div></div>
        </li>
        <li class="faq-item">
          <h3 class="faq-h"><span class="faq-q">本番環境でエージェントが何を実行したかをどのように監査しますか？</span></h3>
          <div class="faq-p"><div class="faq-pi"><p class="faq-a">すべてのユーザーメッセージ、モデル応答、ツール呼び出し、承認、状態変更は、タイムスタンプ、作成者（author）、呼び出し（invocation）ID を含む構造化された <a class="inline-link" href="events/">Event</a> として記録されます。イベントを独自のデータベースに永続化したり、Agent Analytics プラグインで BigQuery にストリーミングしたり、OpenTelemetry のトレースとログを Cloud Trace、Datadog、Arize、Langfuse にエクスポートしたりできます。言語ごとのサポート状況については <a class="inline-link" href="observability/">オブザーバビリティ（Observability）ドキュメント</a> を参照してください。</p></div></div>
        </li>
        <li class="faq-item">
          <h3 class="faq-h"><span class="faq-q">ADK は誰が開発・保守していますか？また、Google Cloud にロックインされていますか？</span></h3>
          <div class="faq-p"><div class="faq-pi"><p class="faq-a">ADK は Apache 2.0 オープンソースライセンスのもとで Google が開発・保守しており、<a class="inline-link" href="https://github.com/google/adk-python" target="_blank" rel="noopener">GitHub</a> で公開リリースと課題管理が活発に行われ、Google 社内のチームだけでなく外部企業でも利用されています。ADK はモデルおよびデプロイ環境に依存しないため、LiteLLM や Ollama を通じて Gemini、Claude、GPT、またはローカルモデルを実行し、Docker や Kubernetes が動作するあらゆる環境にデプロイできます。</p></div></div>
        </li>
      </ol>
    </div>
  </div>
</section>
