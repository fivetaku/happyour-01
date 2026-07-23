---
marp: true
theme: happyour
size: 16:9
title: "AI, 어디서부터 시작해야 할까요? — HAPPYOUR #01"
author: "이철로 (지피타쿠)"
---

<!-- _class: mid -->
<img class="bg" src="assets/bg-light.png" alt="">
  <div class="cover-eyebrow">HAPPYOUR #01 · 2026.07.24</div>
  <h1 class="display">AI, 어디서부터<br>시작해야 할까요<span class="q-mark">?</span></h1>
  <div class="cover-by"><b>클코대장 지피타쿠</b> · 이철로</div>

<!--
【1부. 질문 (표지 · 강사 소개) — 4분】
▸ [화면: 1 표지 — AI, 어디서부터 시작해야 할까요?]

안녕하세요. 클코대장 지피타쿠입니다. 본격적으로 시작하기 전에, 혹시… 저 아시는 분 계신가요? (손 확인)

(거의 없을 때) 네, 별로 없으시네요. (사이) 괜찮습니다. 오히려 오늘 강연이 필요한 이유예요. 아직 클로드코드라는 도구를 활용하시는 분이 그만큼 많지 않다는 뜻이거든요.
(몇 명 있을 때) 오, 계시네요. 반갑습니다. 든든합니다. 이따 네트워킹 때 꼭 인사 나눠요.
-->
---

<!-- _class: mid -->
<style>
  .intro { display: flex; align-items: center; gap: 120px; height: 100%; }
  .intro > img { flex: none; width: 540px; border-radius: 14px;
                 border: 1px solid var(--hair); box-shadow: 0 26px 70px rgba(0,0,0,.11); }
  .intro .txt { flex: 1; min-width: 0; }
  .intro .name { font-size: 76px; font-weight: 800; letter-spacing: -0.03em; line-height: 1.24; margin-bottom: 56px; }
  .intro .career { list-style: none; display: flex; flex-direction: column; gap: 30px; }
  .intro .career li { font-size: 40px; font-weight: 500; line-height: 1.45; color: var(--ink);
                      padding-left: 54px; position: relative; white-space: nowrap; }
  .intro .career li::before { content: ''; position: absolute; left: 0; top: 0.52em;
                              width: 28px; height: 6px; background: var(--coral); border-radius: 3px; }
  .intro .career b { color: var(--coral); font-weight: 800; }
  .intro .career .co { display: block; font-size: 33px; color: var(--mist); font-weight: 400; margin-top: 6px; white-space: nowrap; }
  .intro .tag { margin-top: 52px; padding-top: 40px; border-top: 1px solid var(--hair);
                font-size: 35px; font-weight: 500; color: var(--mist); white-space: nowrap; }
  .intro .tag b { color: var(--coral); font-weight: 800; }
</style>
<div class="intro">
    <img src="assets/threads-card.png" alt="스레드 클코대장 지피타쿠 — 팔로워 3.8만">
    <div class="txt">
      <div class="name">이철로<br><span class="coral">지피타쿠</span> — 클코대장</div>
      <ul class="career">
        <li>현) <b>AX with</b> — AX 컨설팅 &amp; AI 교육 설계</li>
        <li>현) <b>1인 개발자</b> — AI 기반 서비스 개발</li>
        <li>전) <b>R&amp;D 메카니컬 엔지니어 10년</b>
            <span class="co">(GENTLE MONSTER, LG INNOTEK 등)</span></li>
      </ul>
      <div class="tag">10년 R&amp;D 엔지니어가 <b>클로드코드 만나고 일을 바꿨거든요</b></div>
    </div>
  </div>
  <div class="pageno">02</div>

<!--
【1부. 질문 (표지 · 강사 소개) — 4분】
▸ [화면: 2 강사 소개 — 스레드 카드]

간단히 소개드리면, 저는 스레드에서 클로드코드 관련 컨텐츠를 쓰고 있고요, 클로드코드 사용자들이 더 쉽고 편리하게 쓸 수 있도록 오픈소스 도구를 만들어서 배포하고 있습니다. 원래는 10년 차 메카니컬 엔지니어였어요. 개발자가 아니었습니다. 그런데 클로드코드를 만나고 가능성을 봤고, 10년 하던 본업을 내려놓고 새로운 커리어로 전환했습니다. 지금은 이게 본업이에요. 스레드 팔로워가 3.8만 명 정도 되는데, 클로드코드만 다루는 사람 중에서는 제가 아마 제일 유명할 겁니다. (사이) 방금 아무도 손 안 드셨지만요. (웃음 대기)

하나만 더 여쭤볼게요. 지금 "나는 AI를 좀 잘 쓰고 있다", 이렇게 생각하시는 분? (손 확인)
(있으면 — 한 분만, 30초) 오, 주로 어떤 업무에 쓰세요? … 좋습니다. 그 얘기, 이따 그대로 나옵니다.
(없으면) 손 드시기 애매하죠. (사이) 당연합니다. 저도 처음엔 그랬어요.

그런데 오늘 모임 이름이 해피아워잖아요. 솔직히 고백하면, 저는 오늘 아침에 일어날 때 하나도 해피하지 않았습니다. (웃음 대기) 저는 AI를 본업으로 하다 보니까 낮밤이 바뀐 올빼미 생활을 해요. AI 서비스 업데이트가 보통 새벽 2시, 3시에 나오거든요. 시차 때문에. 그래서 아침 7시에, 출근도 하기 전에, 자기계발을 하겠다고 모이는 분들은 대체 어떤 분들일까 — 진짜 궁금하고 설렜습니다. 와서 뵈니까 알겠네요. 뭔가 바꾸고 싶어서 잠을 줄인 분들이시죠. 반갑습니다.

오늘이 해피아워 1회차인데, 제가 첫 번째 연사를 맡아서 여러분과 만나게 돼 영광입니다. 여러분도 1회차, 저도 1호 연사예요. 오늘 뭔가 어색한 부분이 있다면, 제가 아직 잠이 덜 깨서 그런 거니까 너그럽게 이해해주세요. (웃음 대기)

자, 포스터에 있던 질문 그대로 갑니다. AI, 어디서부터 시작해야 할까요. (사이) 막상 시작하려면 막막하죠. 뭐부터 손대야 할지 모르겠고요. 오늘은 그 막막함을 풀어드리려고 나왔습니다. 50분 뒤에, 이 질문에 각자 자기 답을 갖고 나가시는 게 오늘 목표예요. 두 가지만 챙겨 가시면 됩니다. 하나, AI를 잘 쓴다는 게 대체 뭔지 — 그 기준. 둘, 내일 아침에 당장 시작할 수 있는 방법. 이 두 개면 충분합니다. 가보겠습니다.

**→ 전환**: 먼저, 요즘 회사들 실제 풍경부터 보겠습니다.



【2부. AX의 현실과 한계 — 12분】
-->
---

<!-- _class: mid -->
<div class="stat-label">업무에 생성형 AI를 쓰는 한국 근로자</div>
  <div class="stat-row">
    <div class="stat coral">51.8%</div>
    <div class="stat-vs">미국은 26.5%</div>
  </div>
  <div class="foot">출처: 한국은행, BOK 이슈노트 2025-22호 「AI의 빠른 확산과 생산성 효과: 가계조사를 바탕으로」(2025, 취업자 5,512명)</div>

<!--
【2부. AX의 현실과 한계 — 12분】
▸ [화면: 3 — 51.8% (미국 26.5%)]

우리나라 직장인 절반이 이미 AI로 일합니다. 회사도 다들 AI 쓰라고 하고요. (사이) 작년에 한국은행이 취업자 5천 명한테 물었는데, 51.8%가 업무에 생성형 AI를 쓴다고 답했어요. 미국이 26.5%니까, 딱 두 배입니다. 우리, 생각보다 많이 쓰고 있어요.
-->
---

<!-- _class: mid -->
<!-- 멘트: 손 한번 들어볼게요. 업무에 AI 쓰시는 분? 어떻게 쓰고 계세요? — (예상 답: 리서치·이미지·메일·회의록·문서) -->
<h2 class="hero">업무에 AI,<br>어떻게 활용하고 계세요<span class="q-mark">?</span></h2>
  <div class="pageno">04</div>

<!--
【2부. AX의 현실과 한계 — 12분】
▸ [화면: 4 — 손들기 폴 (업무에 AI, 어떻게 활용하고 계세요?)]

여기서 손 한번 들어볼게요. AI 업무에 쓰시는 분? (손 확인) 어떤 거 쓰세요? (몇 분 답 받기) 네, 아마 리서치하고, 이미지 만들고, 메일 쓰고, 회의록이랑 문서 정리하고. 대부분 이 언저리일 겁니다. (사이) 근데요, 이렇게 많이들 쓰는데 왜 내 일은 그대로일까요. 회사 풍경을 잠깐 보겠습니다.
-->
---

<!-- _class: bleed -->
<style>
  /* 일러스트 속 빈 프로젝션 스크린 안에 신년사 문구를 얹는다 */
  .screen-quote {
    position: absolute; left: 660px; top: 130px; width: 1170px; height: 460px;
    display: flex; align-items: center; justify-content: center; text-align: center;
    z-index: 2;
  }
  .screen-quote p {
    font-size: 54px; font-weight: 700; line-height: 1.62; color: #2A2A30;
    letter-spacing: -0.02em; word-break: keep-all;
  }
  .screen-quote b { color: var(--coral); }
</style>
<!-- 멘트(말): "올해 초에 다들 이런 거 들으셨죠. 이렇게 AI를 적극 활용해서 혁신하라고는 하는데 —" (다음 장으로) -->
<img class="bg" src="assets/situation1-newyear.png" alt="신년사 장면">
  <div class="screen-quote">
    <p>"<b>AX</b>로 일하는 방식을 근본부터 바꾸고<br>
    선제적으로 미래를 준비해, 2026년<br>
    <b>한 단계 더 도약</b>하는 해로 만들어 갑시다"</p>
  </div>

<!--
【2부. AX의 현실과 한계 — 12분】
▸ [화면: 5 — 장면① 신년사 인용 ("AX로 일하는 방식을 근본부터 바꾸고… 2026년 한 단계 더 도약하는 해로")]

올해 초에 다들 이런 거 들으셨죠. 회사는 신년사마다 AI로 가자고 합니다. 이렇게 AI를 적극 활용해서 혁신하라고는 하는데 —
-->
---

<!-- _class: bleed -->
<style>
  /* .line은 스태킹 예외 목록에 포함된 클래스 — scene 변형만 덧입힌다 */
  section.bleed .line.scene {
    font-size: 74px; line-height: 1.45; bottom: 100px;
    letter-spacing: -0.028em;
  }
  .line.scene .dim2 { font-weight: 600; color: #4A4A52; font-size: 62px; }
</style>
<!-- 멘트(말): "정작 요구하는 만큼 필요한 지원을 해주지도 않고, 우리 일은 많아졌는데 월급은 그대로인 상황이 벌어집니다." -->
<img class="bg" src="assets/situation2-credit.png" alt="크레딧 소진 장면">
  <div class="scrim"></div>
  <div class="line scene">"AI로 자동화해서 <b class="coral">생산성 3배</b>로 갑시다"<br>
  <span class="dim2">— 지원은 제미나이 계정 하나</span></div>

<!--
【2부. AX의 현실과 한계 — 12분】
▸ [화면: 6 — 장면② 지원 ("생산성 3배로 갑시다" — 지원은 제미나이 계정 하나)]

— 정작 요구하는 만큼 필요한 지원을 해주지도 않고, 우리 일은 많아졌는데 월급은 그대로인 상황이 벌어집니다. (사이) AI 할 시간을 빼주는 것도 아니고, 잘한다고 뭘 더 주는 것도 아니에요. 계정만 던져주고 각자 알아서 하라죠. 일만 늘어요.
-->
---

<!-- _class: mid -->
<h2 class="hero">여유도, 동기도<br>없으니까</h2>
  <div class="pageno">07</div>

<!--
【2부. AX의 현실과 한계 — 12분】
▸ [화면: 7 — 착지 (여유도, 동기도 없으니까)]

그러니까 멈춘 겁니다. 게을러서가 아니라, 여유도 없고 그럴 이유도 없어서요. (사이) 저는 이게 누구 개인 탓이라고 생각하지 않아요. 다들 이 전환이 처음이고, 지금은 그 과도기니까요.

**→ 전환**: 그런데도 저는, 그냥 기다리면 안 된다고 봅니다.



【3부. 우리의 자세 — 8분】
-->
---

<!-- _class: mid -->
<img class="bg" src="assets/bg-light.png" alt="">
  <h2 class="hero">그래도,<br>시간을 내야 합니다</h2>
  <div class="pageno">08</div>

<!--
【3부. 우리의 자세 — 8분】
▸ [화면: 8 — 그래도, 시간을 내야 합니다]

그런데 저는, 그래도 시간을 내야 한다고 봅니다. 회사가 안 챙겨줘도요. (사이) 회사 차원에서 이게 정리되려면 몇 년이 걸릴지 몰라요. 그 사이에도 내 일은 계속 쌓이고요. 내 보고서, 내 기획안, 내 야근은 회사의 AI 전략이 완성될 때까지 기다려주지 않습니다. 그래서 회사를 기다리는 대신, 개인 시간을 조금 내서 먼저 배우는 거예요. 오늘 아침 7시에 여기 나오신 것처럼요. (사이) 사실 여러분, 이미 시작하셨습니다.
-->
---

<!-- _class: mid -->
<div class="stat-label">AI 스킬 임금 프리미엄</div>
  <div class="stat-row"><div class="stat coral">+62%</div></div>
  <div class="foot">출처: PwC, Global AI Jobs Barometer(2026)</div>

<!--
【3부. 우리의 자세 — 8분】
▸ [화면: 9 — +62% (PwC)]

정신력으로 버티라는 얘기가 아니에요. 값이 매겨져 있습니다. AI 잘 쓰는 사람 몸값에 프리미엄이 62% 붙어 있어요. 이직할 때도 그렇고, 앞으로도 그렇고. 안 쓰는 사람은 이 생산성을 못 따라갑니다.
-->
---

<!-- _class: stage mid -->
<h2 class="hero">이건 비밀입니다</h2>

<!--
【3부. 우리의 자세 — 8분】
▸ [화면: 10 — 이건 비밀입니다 (암전)]

근데 하나 말씀드릴 게 있어요. (사이) 이건, 비밀입니다. (웃음 대기) 회사에서 "나 AI 잘 써요" 하고 티 내는 순간, AI 관련 일이 전부 나한테 옵니다. 몸값은 오르는데 일도 같이 몰려와요. 그러니까 오늘 배운 건, 조용히 나만 잘 쓰시는 걸로. (웃음 대기)
-->
---

<!-- _class: mid -->
<!-- 멘트: 아까 쓰신다던 그 도구들, 다 좋은데 문제가 있어요. … 회사 일은 자료가 쌓여서 자산이 되는 게 중요한데, 이 방식으론 쓰기도 쌓기도 힘들어요. -->
<img class="bg" src="assets/bg-light.png" alt="">
  <h2 class="headline">쓰던 AI의 한계</h2>
  <ul class="bullets" style="margin-top: 76px">
    <li>새 대화마다, <b>처음부터 다시 설명</b></li>
    <li>회사 자료는 <b>매번 따로 업로드</b></li>
    <li>답변은 <b>클라우드에만</b> 남음</li>
  </ul>
  <div class="limits-land" style="margin-top: 76px">자료가 흩어져서, 쌓이지 않습니다</div>
  <div class="pageno">11</div>

<!--
【3부. 우리의 자세 — 8분】
▸ [화면: 11 — 쓰던 AI의 한계 (새 대화마다 다시 설명 / 회사 자료 매번 업로드 / 답변 클라우드에만 → 자료가 흩어져서, 쌓이지 않습니다)]

자, 그럼 어떻게 잘 쓰느냐. 그 전에, 지금 우리가 쓰는 AI가 왜 답답한지부터 짚을게요. (사이) 첫째, 새 대화를 열 때마다 처음부터 다시 설명해야 합니다. 어제 그렇게 알려줬는데, 오늘 아침이면 남남이에요. 둘째, 회사 자료는 매번 내가 직접 올려줘야 하고요. 셋째, 애써 뽑은 답변은 그 채팅 안에만 남습니다. (사이) 그래서 제일 아픈 게 이거예요. 자료가 여기저기 흩어져서, 쌓이질 않아요. 일은 했는데 회사에도 나한테도 남는 게 없는 거죠. 회사 일은 자산으로 쌓여야 하는데 말이에요.
-->
---

<!-- _class: mid -->
<div class="loop-wrap">
    <div class="txt">
      <div class="eyebrow">그래서, 저는</div>
      <h2 class="headline"><span class="coral">클로드코드</span>를<br>씁니다</h2>
    </div>
    <img class="loop-img" src="assets/agent-loop.png" alt="에이전트 루프: 의도 파악 → 분석 → 계획 → 실행 → 검토 → 수정 순환">
  </div>
  <div class="pageno">12</div>

<!--
【3부. 우리의 자세 — 8분】
▸ [화면: 12 — 그래서, 저는 클로드코드를 씁니다 (+ 에이전트 루프)]

그래서 저는 클로드코드라는 도구를 씁니다. 원래는 개발자들 쓰라고 나온 건데, 얘가 일하는 방식이 재밌어요. 일을 시키면 — 의도를 파악하고, 분석하고, 계획을 세우고, 실행하고, 검토하고, 부족하면 고칩니다. 될 때까지 반복해요. (사이) 이 순서, 어디서 많이 보셨죠? 우리가 일하는 순서랑 똑같습니다. 시키면 사람처럼 일하는 거예요. 무엇보다, 내 컴퓨터 폴더를 직접 읽고 씁니다. 매번 파일 올릴 필요가 없어요. (사이) 화면이 검어서 코딩처럼 보이는데, 겁먹지 마세요. 한글로 말 걸면 한글로 답합니다. 폴더랑 문서 다루는 도구예요. 타자만 칠 줄 알면 됩니다.

**→ 전환**: 말로 하면 안 믿기시죠. 그냥 보여드릴게요. 지금부터는 실제 화면입니다.



【4부. 실습 — AI랑 같이 일해보겠습니다 (라이브, 슬라이드 없음) — 15분】

> 정본 시나리오: `_demos/데모-시나리오.md` (v2 크림 트렌드). 사전 녹화 백업 필수. 라이브 실패 시 즉시 녹화 전환. 터미널 글자 최대.

[행동: 화면 전환 — ~/idea-lab에서 클로드코드 실행 상태]

**[실습 0 — 폴더 소개 (1분)]**
이게 제 idea-lab이라는 폴더입니다. 기준, 회의록, 아이디어, 리서치, 결과물. 다섯 개가 전부예요. 특별한 프로그램이 아니라, 여러분 컴퓨터에 있는 그 폴더랑 똑같은 폴더입니다. 제 일의 판단 기준이랑 지난 기록들이 문서로 들어 있어요.

**[실습 1 — 데이터 수집·트렌드 분석 (8분)]**
[행동: "크림에서 반팔티 남녀 인기 트렌드 리포트 만들어줘"]
마케터분들, 기획하시는 분들 많으시죠. 제일 흔한 일부터 해볼게요. 트렌드 조사요. 크림이라는 패션 거래 플랫폼 아시죠? 요즘 뭐가 인기인지 여기만큼 정직한 데가 없습니다. (대기 멘트 — 에이전트 루프 콜백: "지금 얘가 사이트 뒤지고, 이미지 챙기고, 리포트 만들고 있어요. 아까 그 순서 그대로죠.")

**[실습 2 — 자산화 (3분)]**
[행동: "5월 리포트랑 비교해서 순위가 어떻게 바뀌었는지 알려줘"]
자, 여기가 핵심이에요. 지난 5월에 만들어둔 리포트랑 비교시켜 볼게요. (결과) 채팅창이었으면 5월에 나눈 대화는 벌써 날아갔을 겁니다. 근데 폴더에 파일로 남아 있으니까, 오늘 걸로 바로 이어집니다.

**[실습 3 — 옵션, 07:45 전이면 (2분)]**
[행동: "이 트렌드로 어그로성 컨텐츠 하나 기획하자"]
일부러 좀 무리한 걸 시켜볼게요. (결과 — 기준 근거로 반박) 보셨죠? 무조건 "네" 하는 게 아니라, 제가 세워둔 기준을 근거로 반박합니다. 아부하는 챗봇이 아니라 같이 판단해주는 동료예요.

**[데모 마무리 — 3부 복선 회수 + 관통 메시지]**
아까 자료가 흩어져서 안 쌓인다고 했죠? 방금 한 것들, 전부 폴더에 파일로 남았습니다. 어디서 했는지 찾을 필요가 없어요. (사이) 그리고 이게 오늘 제일 드리고 싶은 말인데요 — AI 쓰겠다고 뭔가 거창한 새 일을 만들지 마세요. 그냥 평소 하던 일 하나를, 오늘 보신 방식으로 한 번만 얹어보세요. 그럼 그다음에 뭘 더 할 수 있는지가 보이고, 하고 싶은 것도 생깁니다.

**→ 전환**: 그래서, 오늘 뭘 가져가시면 되는지 정리하고 마치겠습니다.



【5부. 마무리 — 12분(Q&A 포함)】
-->
---

<!-- _class: mid -->
<style>
  .gift { display: flex; flex-direction: column; }
  .gift-row { padding: 46px 0; border-bottom: 1px solid var(--hair); }
  .gift-row:last-child { border-bottom: 0; }
  .gift-row .head { font-size: 60px; font-weight: 800; letter-spacing: -0.025em; }
  .gift-row .head .desc { font-weight: 500; color: var(--mist); }
  .gift-row .url { margin-top: 14px; font-size: 36px; font-weight: 500; color: #9B9BA2; }
</style>
<h2 class="headline">가져가실 것</h2>
  <div class="gift" style="margin-top: 60px">
    <div class="gift-row">
      <div class="head">Claude Code 101 <span class="desc">— 클로드코드 핵심 가이드</span></div>
      <div class="url">cc101.axwith.com</div>
    </div>
    <div class="gift-row">
      <div class="head">아이디어랩 <span class="desc">— 아이데이션 워크스페이스</span></div>
      <div class="url">github.com/fivetaku/idea-lab</div>
    </div>
    <div class="gift-row">
      <div class="head">지피타쿠 플러그인 <span class="desc">— 클로드코드 도구 모음</span></div>
      <div class="url">github.com/fivetaku/gptaku_plugins</div>
    </div>
  </div>
  <div class="closing-foot" style="margin-top: 54px">스레드 @gptaku_ai · 아워로그 @ourlogmag</div>
  <div class="pageno">13</div>

<!--
【5부. 마무리 — 12분(Q&A 포함)】
▸ [화면: 13 — 가져가실 것 (cc101.axwith.com · github.com/fivetaku/idea-lab · github.com/fivetaku/gptaku_plugins · 스레드 @gptaku_ai · 아워로그 @ourlogmag)]

자, 오늘 딱 세 개만 가져가세요. (사이) 하나, cc101.axwith.com. 설치부터 첫 대화까지 그대로 따라 하는 가이드예요. 오늘 집에 가서 30분이면 됩니다. 둘, 여기 idea-lab. 방금 보신 그 폴더 구조를 그대로 열어서 "셋업할게" 한마디 하시면, 여러분 일에 맞춰 세팅됩니다. 셋, gptaku_plugins. 제가 직접 만들어 쓰는 클로드코드 도구 모음이고요. (사이) 오늘 못다 한 얘기는 스레드나 아워로그로 이어가요. Claude Code 이미 쓰시는 분들, 에이전트 얘기 하고 싶은 분들은 이따 네트워킹 때 커피 들고 오세요.

포스터의 그 질문으로 돌아갈게요. AI, 어디서부터 시작해야 할까요. (사이) 내 일이 있는 곳에서요. 내 폴더, 내 문서, 오늘 어차피 할 일 하나. 거기서 시작하시면 됩니다. 아침 7시에 나오신 여러분은, 이미 그 시작을 하신 분들이고요. (사이) 감사합니다.
-->
---

<!-- _class: stage mid -->
<h2 class="hero">Q<span class="q-mark">&amp;</span>A</h2>
  <div class="qa-sub sub">편하게 물어보세요. 네트워킹 때도 계속 받습니다.</div>

<!--
【5부. 마무리 — 12분(Q&A 포함)】
▸ [화면: 14 — Q&A (암전)]

편하게 물어보세요. 네트워킹 때도 계속 받습니다.
-->
