<!-- Agents CLI lifecycle section (#deploy):
     Borrows the 4-step lifecycle stepper & live coding-agent session window from google/agents-cli,
     styled strictly in u1's design system (--sec-bg/--sec-alt monochrome surfaces, --r-box/--r-cmd/--r-control
     100% smoothed corners, 4 semantic accent tokens, full syntax highlighting, zero shadows/emojis/capsules). -->
<section id="deploy" class="sec ss-sec" data-module="journey" aria-labelledby="deploy-title">
  <div class="wrap ss-wrap">
    <header class="sec-head" data-reveal>
      <h2 class="h2" id="deploy-title">ライフサイクル全体を、ひとつのコマンドラインで。</h2>
      <p class="sub">コーディングエージェントが評価に合格するまで構築し、本番環境へデプロイし、ライブトレースから&nbsp;学習します。</p>
    </header>

    <div class="ss" data-ss>
      <div class="ss-side">
        <ol class="ss-steps" aria-label="4つのステップ">
          <li class="ss-step is-cur">
            <button type="button" class="ss-hd" id="ss-hd-build" aria-controls="ss-build" aria-current="step">
              <span class="ss-node" aria-hidden="true">1</span>
              <span class="ss-nm">ビルド</span>
              <span class="ss-oc">1つのツールを備えた動作するエージェント</span>
            </button>
            <div class="ss-more"><div class="ss-more-in">
              <span class="ss-oc ss-oc2">1つのツールを備えた動作するエージェント</span>
              <a class="ss-guide" href="get-started/agents-cli/">開発ガイド<svg class="ext-arrow" viewBox="0 0 12 12" aria-hidden="true"><path d="M3.5 8.5 8.5 3.5M4.5 3.5h4v4"/></svg></a>
            </div></div>
          </li>
          <li class="ss-step">
            <button type="button" class="ss-hd" id="ss-hd-evaluate" aria-controls="ss-evaluate">
              <span class="ss-node" aria-hidden="true">2</span>
              <span class="ss-nm">評価</span>
              <span class="ss-oc">5点満点中4.71点（目標基準4.5点を上回る）</span>
            </button>
            <div class="ss-more"><div class="ss-more-in">
              <span class="ss-oc ss-oc2">5点満点中4.71点（目標基準4.5点を上回る）</span>
              <a class="ss-guide" href="evaluate/">評価ガイド<svg class="ext-arrow" viewBox="0 0 12 12" aria-hidden="true"><path d="M3.5 8.5 8.5 3.5M4.5 3.5h4v4"/></svg></a>
            </div></div>
          </li>
          <li class="ss-step">
            <button type="button" class="ss-hd" id="ss-hd-deploy" aria-controls="ss-deploy">
              <span class="ss-node" aria-hidden="true">3</span>
              <span class="ss-nm">デプロイ</span>
              <span class="ss-oc">大規模なトラフィックに対応できるようエージェントを準備</span>
            </button>
            <div class="ss-more"><div class="ss-more-in">
              <span class="ss-oc ss-oc2">大規模なトラフィックに対応できるようエージェントを準備</span>
              <a class="ss-guide" href="deploy/">デプロイガイド<svg class="ext-arrow" viewBox="0 0 12 12" aria-hidden="true"><path d="M3.5 8.5 8.5 3.5M4.5 3.5h4v4"/></svg></a>
            </div></div>
          </li>
          <li class="ss-step">
            <button type="button" class="ss-hd" id="ss-hd-observe" aria-controls="ss-observe">
              <span class="ss-node" aria-hidden="true">4</span>
              <span class="ss-nm">観測</span>
              <span class="ss-oc">本番実行をトレースし、評価データへ変換</span>
            </button>
            <div class="ss-more"><div class="ss-more-in">
              <span class="ss-oc ss-oc2">本番実行をトレースし、評価データへ変換</span>
              <a class="ss-guide" href="observability/traces/">トレースガイド<svg class="ext-arrow" viewBox="0 0 12 12" aria-hidden="true"><path d="M3.5 8.5 8.5 3.5M4.5 3.5h4v4"/></svg></a>
            </div></div>
          </li>
          <li class="ss-loop" aria-hidden="true">
            <svg class="ss-ret" focusable="false">
              <defs><linearGradient id="ss-grad" gradientUnits="userSpaceOnUse" x1="0" y1="1" x2="0" y2="0"><stop offset="0" class="ss-g-b" /><stop offset="1" class="ss-g-y" /></linearGradient></defs>
              <path class="ss-ret-base" />
              <path class="ss-ret-fill" pathLength="1" stroke="url(#ss-grad)" />
              <path class="ss-ret-head" />
            </svg>
          </li>
        </ol>
      </div>

      <div class="ss-wins">
        <!-- Stage 1: Build -->
        <section class="ss-win is-cur" id="ss-build" role="region" aria-labelledby="ss-hd-build">
          <div class="ss-bar">
            <span class="ss-bar-file">agents-cli · build</span>
            <button type="button" class="ss-replay" data-ss-replay="0" aria-label="ビルドステージを再生" title="ステージを再生"><svg viewBox="0 0 16 16" width="13" height="13" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8a5 5 0 1 1 1.4 3.5"/><path d="M3 4.5V8h3.5"/></svg><span>再生</span></button>
          </div>
          <div class="ss-body ss-chat" tabindex="0">
            <div class="ss-msg ss-you"><span class="sr-only">ユーザー: </span><p>注文を検索するサポートエージェントを作成してください。</p></div>
            <p class="ss-skl"><span class="ss-skl-i" aria-hidden="true"></span><code>scaffold</code> スキルを使用中</p>
            <div class="ss-tool"><span class="ss-tl sr-only">ターミナル</span><pre class="ss-sh ss-tb"><span class="ss-ln ss-cmd"><span class="jr-ps" aria-hidden="true">$ </span><span class="ss-nw tk-f">agents-cli</span> <span class="ss-nw tk-a">create</span> <span class="ss-nw tk-v">support-agent</span> <span class="ss-nw"><span class="tk-k">--agent</span> <span class="tk-s">adk_python</span></span> <span class="ss-nw tk-k">--prototype</span></span>
<span class="ss-ln ss-out"><svg class="ss-chk" viewBox="0 0 16 16" width="13" height="13" aria-hidden="true"><path d="M3.5 8.5l3 3 6-7"/></svg>Success! Your agent project is ready.</span></pre></div>
            <div class="ss-tool"><span class="ss-tl">app/agent.py</span><div class="ss-code"><pre class="jr-pre ss-pre"><code><span class="line ss-add"><span class="ss-lt"><span class="tk-k">def</span> <span class="tk-f">lookup_order</span><span class="tk-p">(</span><span class="tk-a">order_id</span><span class="tk-p">:</span> <span class="tk-t">str</span><span class="tk-p">) -&gt;</span> <span class="tk-t">dict</span><span class="tk-p">:</span></span></span>
<span class="line ss-add"><span class="ss-lt">    <span class="tk-k">return</span> <span class="tk-p">{</span><span class="tk-s">"order_id"</span><span class="tk-p">:</span> <span class="tk-v">order_id</span><span class="tk-p">,</span> <span class="tk-s">"status"</span><span class="tk-p">:</span> <span class="tk-s">"shipped"</span><span class="tk-p">}</span></span></span>
<span class="line"></span>
<span class="line"><span class="tk-v">root_agent</span> <span class="tk-p">=</span> <span class="tk-f">Agent</span><span class="tk-p">(</span></span>
<span class="line">    <span class="tk-a">name</span><span class="tk-p">=</span><span class="tk-s">"support_agent"</span><span class="tk-p">,</span></span>
<span class="line">    <span class="tk-a">instruction</span><span class="tk-p">=</span><span class="tk-s">"You answer questions about orders."</span><span class="tk-p">,</span></span>
<span class="line ss-add"><span class="ss-lt">    <span class="tk-a">tools</span><span class="tk-p">=[</span><span class="tk-v">lookup_order</span><span class="tk-p">],</span></span></span>
<span class="line"><span class="tk-p">)</span></span></code></pre></div></div>
            <div class="ss-msg ss-ag"><span class="sr-only">コーディングエージェント: </span><p>プロジェクトを作成し、<code>lookup_order</code> ツールを実装しました。</p><span class="ss-dots" aria-hidden="true"><i></i><i></i><i></i></span></div>
          </div>
          <div class="ss-ask" aria-hidden="true"><span class="ss-ask-t"></span><span class="ss-ask-ph">コーディングエージェントに質問する</span><span class="ss-send"></span></div>
        </section>

        <!-- Stage 2: Evaluate -->
        <section class="ss-win" id="ss-evaluate" role="region" aria-labelledby="ss-hd-evaluate">
          <div class="ss-bar">
            <span class="ss-bar-file">agents-cli · evaluate</span>
            <button type="button" class="ss-replay" data-ss-replay="1" aria-label="評価ステージを再生" title="ステージを再生"><svg viewBox="0 0 16 16" width="13" height="13" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8a5 5 0 1 1 1.4 3.5"/><path d="M3 4.5V8h3.5"/></svg><span>再生</span></button>
          </div>
          <div class="ss-body ss-chat" tabindex="0">
            <div class="ss-msg ss-you"><span class="sr-only">ユーザー: </span><p>リリース前に評価してください。目標は5点満点中4.5点です。</p></div>
            <p class="ss-skl"><span class="ss-skl-i" aria-hidden="true"></span><code>eval</code> スキルを使用中</p>
            <div class="ss-tool"><span class="ss-tl sr-only">ターミナル</span><pre class="jr-pre ss-pre ss-term ss-tb"><span class="ss-ln ss-cmd"><span class="jr-ps" aria-hidden="true">$ </span><span class="ss-nw tk-f">agents-cli</span> <span class="ss-nw tk-a">eval</span> <span class="ss-nw tk-a">run</span></span>
<span class="ss-rule">Step 1/2: eval generate</span>
<span class="ss-rule">Step 2/2: eval grade</span>
<span class="ss-ln ss-key">RESULT: PASS (custom_response_quality 4.71 &gt;= 4.50)</span></pre></div>
            <div class="ss-tool ss-card"><span class="ss-tl">評価結果</span>
              <div class="ss-tb ss-ev" style="--v:0.942;--b:0.9">
                <div class="ss-ev-l">
                  <span class="ss-k">平均スコア</span>
                  <span class="ss-ev-n">4.71<span class="ss-ev-of"> / 5</span></span>
                  <span class="ss-ok"><svg class="ss-chk" viewBox="0 0 16 16" width="13" height="13" aria-hidden="true"><path d="M3.5 8.5l3 3 6-7"/></svg>目標基準4.5点を上回る</span>
                </div>
                <div class="ss-ev-r">
                  <ol class="ss-ev-cs" aria-label="7件の各ケースのスコア">
                    <li style="--h:1;--k:0"><span class="ss-ev-c" aria-hidden="true"></span><span class="ss-ev-cn">5</span></li>
                    <li style="--h:1;--k:1"><span class="ss-ev-c" aria-hidden="true"></span><span class="ss-ev-cn">5</span></li>
                    <li class="is-low" style="--h:0.8;--k:2"><span class="ss-ev-c" aria-hidden="true"></span><span class="ss-ev-cn">4</span></li>
                    <li style="--h:1;--k:3"><span class="ss-ev-c" aria-hidden="true"></span><span class="ss-ev-cn">5</span></li>
                    <li style="--h:1;--k:4"><span class="ss-ev-c" aria-hidden="true"></span><span class="ss-ev-cn">5</span></li>
                    <li class="is-low" style="--h:0.8;--k:5"><span class="ss-ev-c" aria-hidden="true"></span><span class="ss-ev-cn">4</span></li>
                    <li style="--h:1;--k:6"><span class="ss-ev-c" aria-hidden="true"></span><span class="ss-ev-cn">5</span></li>
                  </ol>
                  <span class="ss-k">7件のケース、エラー0件</span>
                </div>
              </div>
            </div>
            <div class="ss-msg ss-ag"><span class="sr-only">コーディングエージェント: </span><p>注文ケースを4件追加して合計7件にし、評価を実行しました。</p><span class="ss-dots" aria-hidden="true"><i></i><i></i><i></i></span></div>
          </div>
          <div class="ss-ask" aria-hidden="true"><span class="ss-ask-t"></span><span class="ss-ask-ph">コーディングエージェントに質問する</span><span class="ss-send"></span></div>
        </section>

        <!-- Stage 3: Deploy -->
        <section class="ss-win" id="ss-deploy" role="region" aria-labelledby="ss-hd-deploy">
          <div class="ss-bar">
            <span class="ss-bar-file">agents-cli · deploy</span>
            <button type="button" class="ss-replay" data-ss-replay="2" aria-label="デプロイステージを再生" title="ステージを再生"><svg viewBox="0 0 16 16" width="13" height="13" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8a5 5 0 1 1 1.4 3.5"/><path d="M3 4.5V8h3.5"/></svg><span>再生</span></button>
          </div>
          <div class="ss-body ss-chat" tabindex="0">
            <div class="ss-msg ss-you"><span class="sr-only">ユーザー: </span><p>良さそうです。Cloud Runにデプロイしてください。</p></div>
            <p class="ss-skl"><span class="ss-skl-i" aria-hidden="true"></span><code>deploy</code> スキルを使用中</p>
            <div class="ss-tool"><span class="ss-tl sr-only">ターミナル</span><pre class="jr-pre ss-pre ss-term ss-tb"><span class="ss-ln ss-cmd"><span class="jr-ps" aria-hidden="true">$ </span><span class="ss-nw tk-f">agents-cli</span> <span class="ss-nw tk-a">scaffold</span> <span class="ss-nw tk-a">enhance</span> <span class="ss-nw tk-v">.</span> <span class="ss-nw"><span class="tk-k">--deployment-target</span> <span class="tk-s">cloud_run</span></span></span>
<span class="ss-ln ss-ok"><svg class="ss-chk" viewBox="0 0 16 16" width="13" height="13" aria-hidden="true"><path d="M3.5 8.5l3 3 6-7"/></svg>Enhancement complete!</span>
<span class="ss-ln ss-cmd"><span class="jr-ps" aria-hidden="true">$ </span><span class="ss-nw tk-f">agents-cli</span> <span class="ss-nw tk-a">deploy</span> <span class="ss-nw"><span class="tk-k">--project</span> <span class="tk-s">my-project</span></span></span>
<span class="ss-ln ss-ok"><svg class="ss-chk" viewBox="0 0 16 16" width="13" height="13" aria-hidden="true"><path d="M3.5 8.5l3 3 6-7"/></svg>Deployed to Cloud Run.</span></pre></div>
            <div class="ss-tool ss-card"><span class="ss-tl">デプロイ先</span>
              <div class="ss-tb ss-svc">
                <ul class="ss-tg" aria-label="デプロイ先の選択肢">
                  <li>Agent Runtime</li>
                  <li class="is-sel" aria-current="true"><svg class="ss-chk" viewBox="0 0 16 16" width="12" height="12" aria-hidden="true"><path d="M3.5 8.5l3 3 6-7"/></svg>Cloud Run</li>
                  <li>GKE</li>
                </ul>
                <div class="ss-svc-top"><span class="ss-svc-n">support-agent</span><span class="ss-svc-st"><i aria-hidden="true"></i>稼働中</span></div>
                <p class="ss-svc-kv"><span class="ss-k">リージョン</span> us-east1 <span class="ss-k">リビジョン</span> support-agent-00001-k7d</p>
                <div class="ss-svc-tr"><span class="ss-k">トラフィック</span><span class="ss-svc-bar"><span class="ss-svc-f" style="--t:1">100%</span></span></div>
                <span class="ss-svc-url">support-agent-123456789012.us-east1.run.app</span>
              </div>
            </div>
            <div class="ss-msg ss-ag"><span class="sr-only">コーディングエージェント: </span><p>プロジェクトにCloud Runを追加し、デプロイしました。</p><span class="ss-dots" aria-hidden="true"><i></i><i></i><i></i></span></div>
          </div>
          <div class="ss-ask" aria-hidden="true"><span class="ss-ask-t"></span><span class="ss-ask-ph">コーディングエージェントに質問する</span><span class="ss-send"></span></div>
        </section>

        <!-- Stage 4: Observe -->
        <section class="ss-win" id="ss-observe" role="region" aria-labelledby="ss-hd-observe">
          <div class="ss-bar">
            <span class="ss-bar-file">agents-cli · observe</span>
            <button type="button" class="ss-replay" data-ss-replay="3" aria-label="観測ステージを再生" title="ステージを再生"><svg viewBox="0 0 16 16" width="13" height="13" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true"><path d="M3 8a5 5 0 1 1 1.4 3.5"/><path d="M3 4.5V8h3.5"/></svg><span>再生</span></button>
          </div>
          <div class="ss-body ss-chat" tabindex="0">
            <div class="ss-msg ss-you"><span class="sr-only">ユーザー: </span><p>本番環境でもツールを呼び出していますか？</p></div>
            <p class="ss-skl"><span class="ss-skl-i" aria-hidden="true"></span><code>observability</code> スキルを使用中</p>
            <div class="ss-tool"><span class="ss-tl sr-only">ターミナル</span><pre class="ss-sh ss-tb"><span class="ss-ln ss-cmd"><span class="jr-ps" aria-hidden="true">$ </span><span class="ss-nw tk-f">agents-cli</span> <span class="ss-nw tk-a">run</span> <span class="ss-nw tk-k">--url</span> <span class="ss-nw tk-v">https://</span><wbr><span class="ss-nw tk-v">support-agent-</span><wbr><span class="ss-nw tk-v">482910375521.us-east1.run.app</span> <span class="ss-nw"><span class="tk-k">--mode</span> <span class="tk-s">a2a</span></span> <span class="ss-nw tk-s">"Where is order 1042?"</span></span></pre></div>
            <div class="ss-tool"><span class="ss-tl">トレースエクスプローラー</span>
              <div class="ss-trace ss-tb">
                <div class="ss-axis" aria-hidden="true">
                  <span style="--x:0">0</span>
                  <span style="--x:0.249">0.6 s</span>
                  <span style="--x:0.498">1.2 s</span>
                  <span style="--x:0.747">1.8 s</span>
                  <span style="--x:0.996">2.4 s</span>
                </div>
                <ol class="ss-wf" aria-label="スパンと所要時間">
                  <li class="ss-span k-run" style="--d:0;--x:0;--w:1">
                    <span class="ss-sn">invoke_workflow support_agent</span>
                    <span class="ss-sd">2.41 s</span>
                    <span class="ss-track" aria-hidden="true"><span class="ss-sb"></span></span>
                  </li>
                  <li class="ss-span k-run" style="--d:1;--x:0.0017;--w:0.9963">
                    <span class="ss-sn">invoke_agent support_agent</span>
                    <span class="ss-sd">2.40 s</span>
                    <span class="ss-track" aria-hidden="true"><span class="ss-sb"></span></span>
                  </li>
                  <li class="ss-span k-model" style="--d:2;--x:0.0041;--w:0.4025">
                    <span class="ss-sn">call_llm</span>
                    <span class="ss-sd">970 ms</span>
                    <span class="ss-track" aria-hidden="true"><span class="ss-sb"></span></span>
                  </li>
                  <li class="ss-span k-tool" style="--d:2;--x:0.4087;--w:0.0519">
                    <span class="ss-sn">execute_tool lookup_order</span>
                    <span class="ss-sd">125 ms</span>
                    <span class="ss-track" aria-hidden="true"><span class="ss-sb"></span></span>
                  </li>
                  <li class="ss-span k-model" style="--d:2;--x:0.4631;--w:0.532">
                    <span class="ss-sn">call_llm</span>
                    <span class="ss-sd">1.28 s</span>
                    <span class="ss-track" aria-hidden="true"><span class="ss-sb"></span></span>
                  </li>
                </ol>
              </div>
            </div>
            <div class="ss-msg ss-ag"><span class="sr-only">コーディングエージェント: </span><p>テストリクエストを送信し、トレースを開きました。</p><span class="ss-dots" aria-hidden="true"><i></i><i></i><i></i></span></div>
          </div>
          <div class="ss-ask" aria-hidden="true"><span class="ss-ask-t"></span><span class="ss-ask-ph">コーディングエージェントに質問する</span><span class="ss-send"></span></div>
        </section>
      </div>
    </div>
  </div>
</section>
