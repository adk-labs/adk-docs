<!-- Second Section · Agent Graph: 8-node governed-run diagram in one outline container.
     Request -> Decision -> [Agent || Model] (+ skipped Code rule) -> Policy check -> Approve -> Resolved.
     Edges are measured from real node boxes by js/how.js and driven reversibly by scroll or node/action clicks. -->
<section id="how" class="sec how" data-module="how" aria-labelledby="how-title">
  <div class="wrap">
    <header class="sec-head" data-reveal>
      <h2 id="how-title" class="h2">워크플로, 모델, 코드로 에이전트를&nbsp;구축하세요.</h2>
    </header>

    <figure class="how-card" data-how-card aria-describedby="how-audit-cap">
      <div class="how-stage" data-how-stage>
        <div class="how-run" data-how-run>
          <svg class="how-edges how-svg" data-how-svg aria-hidden="true" focusable="false"></svg>
          <button class="how-n" type="button" data-id="req" data-how-step="0" data-s="idle" aria-label="요청: 모든 채널">
            <svg class="how-ic" viewBox="0 0 16 16" aria-hidden="true" focusable="false"><path d="M3 8h9.5M9 4.5 12.5 8 9 11.5"/></svg>
            <span class="how-nt"><span class="how-t">요청</span><span class="how-s">모든 채널</span></span>
          </button>
          <button class="how-n" type="button" data-id="tri" data-how-step="1" data-s="idle" aria-label="결정: 의도 라우팅">
            <svg class="how-ic" viewBox="0 0 16 16" aria-hidden="true" focusable="false"><path d="M2.5 8h3.5M6 8l3.5-3.5h4M6 8l3.5 3.5h4"/></svg>
            <span class="how-nt"><span class="how-t">결정</span><span class="how-s">의도 라우팅</span></span>
          </button>
          <button class="how-n" type="button" data-id="tool" data-how-step="2" data-s="idle" aria-label="에이전트: 주문 도구">
            <svg class="how-ic" viewBox="0 0 16 16" aria-hidden="true" focusable="false"><rect x="2.5" y="4.5" width="11" height="7.5" rx="3.75"/><circle cx="6.25" cy="8.25" r="0.75" fill="currentColor"/><circle cx="9.75" cy="8.25" r="0.75" fill="currentColor"/><path d="M8 4.5V2.5"/></svg>
            <span class="how-nt"><span class="how-t">에이전트</span><span class="how-s">주문 도구</span></span>
          </button>
          <button class="how-n" type="button" data-id="model" data-how-step="2" data-s="idle" aria-label="모델: gemini-pro">
            <svg class="how-ic" viewBox="0 0 16 16" aria-hidden="true" focusable="false"><path d="M8 2.25c.45 3.05 2.25 4.85 5.5 5.75-3.25.9-5.05 2.7-5.5 5.75C7.55 10.7 5.75 8.9 2.5 8c3.25-.9 5.05-2.7 5.5-5.75Z"/></svg>
            <span class="how-nt"><span class="how-t">모델</span><span class="how-s">gemini</span></span>
          </button>
          <button class="how-n how-n--skip" type="button" data-id="code" data-how-step="2" data-s="idle" aria-label="코드 규칙: 건너뜀">
            <svg class="how-ic" viewBox="0 0 16 16" aria-hidden="true" focusable="false"><path d="M6 4.5 2.5 8 6 11.5M10 4.5 13.5 8 10 11.5"/></svg>
            <span class="how-nt"><span class="how-t">코드 규칙</span><span class="how-s">건너뜀</span></span>
          </button>
          <button class="how-n" type="button" data-id="policy" data-how-step="3" data-s="idle" aria-label="정책 검사: 지출 한도">
            <svg class="how-ic" viewBox="0 0 16 16" aria-hidden="true" focusable="false"><path d="M8 2.25 12.75 4v3.75c0 2.9-2.05 4.95-4.75 5.95-2.7-1-4.75-3.05-4.75-5.95V4Z"/><path d="M5.9 8.1 7.4 9.6l2.9-3"/></svg>
            <span class="how-nt"><span class="how-t">정책 검사</span><span class="how-s">지출 한도</span></span>
          </button>
          <button class="how-n" type="button" data-id="ok" data-how-step="4" data-s="idle" aria-label="승인: 사람 검토">
            <svg class="how-ic" viewBox="0 0 16 16" aria-hidden="true" focusable="false"><circle cx="7" cy="5" r="2.35"/><path d="M2.75 13.25c.4-2.45 2.1-3.85 4.25-3.85.6 0 1.15.1 1.65.3M9.6 12.1l1.5 1.5 2.7-2.95"/></svg>
            <span class="how-nt"><span class="how-t">승인</span><span class="how-s">사람 검토</span></span>
          </button>
          <button class="how-n" type="button" data-id="done" data-how-step="5" data-s="idle" aria-label="해결됨: 환불 완료">
            <svg class="how-ic" viewBox="0 0 16 16" aria-hidden="true" focusable="false"><circle cx="8" cy="8" r="5.75"/><path d="M5.6 8.1 7.3 9.8l3.2-3.4"/></svg>
            <span class="how-nt"><span class="how-t">해결됨</span><span class="how-s">환불 완료</span></span>
          </button>
        </div>
        <p class="how-cap" data-how-cap aria-hidden="true">
          <span class="how-cap-t" data-how-cap-t>요청</span><span class="how-cap-s" data-how-cap-s>모든 채널</span>
        </p>
      </div>

      <figcaption id="how-audit-cap" class="how-foot">
        <p class="how-foot-text">자율 에이전트, 결정론적 워크플로 로직, 적합한 모델, 그리고 사람의 검토를 결합해 팀이 언제나 정확한 결과를 얻을 수 있도록 지원합니다. <span class="tg-quote-sep" aria-hidden="true">·</span> <a class="inline-link" href="graphs/">자세히 알아보기</a></p>
      </figcaption>
    </figure>
  </div>
</section>
