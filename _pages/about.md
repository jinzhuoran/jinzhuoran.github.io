---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am now an assistant professor at the [Institute of Automation, Chinese Academy of Sciences (CASIA)](http://www.ia.ac.cn/). Before that, I received my Ph.D. degree from the Natural Language Processing and Knowledge Engineering Group (NLPKE), Institute of Automation, Chinese Academy of Sciences (CASIA), in 2026, advised by [Prof. Jun Zhao](https://zhaojun-nlpr.github.io/). I obtained my B.E. degree in Software Engineering from [Northeastern University (NEU)](https://www.neu.edu.cn/) in 2021. My research interests include **large language models**, **agents**, **natural language processing**, and **knowledge engineering**. I have published over **30 papers** at top-tier conferences, including NeurIPS, ICLR, ACL, AAAI, EMNLP, NAACL, and COLING.

# 🔎 Research

My research aims to **advance intelligent agent systems by making them knowledgeable, multimodal, controllable, and grounded in real-world environments**. Specifically, my work focuses on three closely connected directions:

* **Knowledge for Agent**: Providing knowledge to agents through **agentic environments** and **world models**, enabling them to explore, interact, and accumulate experience.

* **Agent for Knowledge**: Developing agents for **knowledge management** and **knowledge discovery**, enabling them to actively collect, organize, analyze, and update knowledge.

* **Social Intelligence**: Applying agents to **social simulation** and **social governance**, enabling them to model, predict, and guide multi-agent interactions and emergent behaviors.

<div style="border-left: 4px solid #e56565; background: #fff5f5; padding: 0.85em 1em; margin: 1em 0 1.25em 0; border-radius: 6px; box-shadow: 0 1px 4px rgba(0,0,0,0.06);">
  <div style="margin-bottom: 0.45em;">
    <i class="fa-solid fa-envelope" style="color:#e56565; margin-right: 8px" aria-hidden="true"></i>
    <span>If you are interested in my work or want to collaborate, feel free to contact me via: <strong>zhuoran.jin@nlpr.ia.ac.cn</strong>.</span>
  </div>
  <div>
    <i class="fa-solid fa-bullhorn" style="color:#e56565; margin-right: 8px" aria-hidden="true"></i>
    <span style="color:#e56565; font-weight:bold;">诚挚欢迎对大模型与智能体方向感兴趣、并有志于提升科研能力的同学交流探讨，期待一起开展有影响力的高质量研究。</span>
  </div>
</div>

# 🔥 News

* *2026-12*:  🎉 Four papers have been accepted to ICLR 2027.
* *2026-11*:  🏆 My doctoral dissertation was recognized under the Doctoral Dissertation Incentive Program of the Chinese Information Processing Society of China.
* *2026-08*:  🎉 Three papers are accepted by EMNLP 2026.
* *2026-06*:  🎉 One paper is accepted by ECCV 2026.
* *2026-06*:  📰 We released a survey on [Agentic Environment Engineering](https://arxiv.org/pdf/2606.12191), which systematically summarizes recent progress in Environment Modeling, Synthesis, Evaluation, and Application, with nearly 600 papers reviewed.
* *2026-05*:  🏆 I received the President Special Award of UCAS (57 students in UCAS).
* *2026-03*:  🎉 Four papers are accepted by ACL 2026.
* *2026-03*:  🎉 Four papers are accepted by ICLR 2026, including one selected as an Oral presentation (1.1%).
* *2025.09*:  🎉 One paper is accepted by NeurIPS 2025.
* *2025.05*:  🎉 Five paper are accepted by ACL 2025.

# 📝 Publications

## Selected Publications

<style>
  .paper-box-image .pub-figure { position: relative; width: 100%; max-width: 260px; }
  .pub-figure .pub-art { display: block; width: 100%; height: auto; background: white; border: 1px solid #e0e1e2; }
  .pub-figure .badge { top: .45rem; left: .55rem; margin: 0; padding: 0; background: transparent; color: #53575b; font-size: .66rem; }
  @media (hover: hover) and (prefers-reduced-motion: no-preference) {
    .pub-figure:hover .pub-trace { animation: publication-trace 1.1s ease-out both; }
    @keyframes publication-trace {
      from { stroke-dasharray: 1; stroke-dashoffset: 1; }
      to { stroke-dasharray: 1; stroke-dashoffset: 0; }
    }
  }
  .rwku-target, .rwku-start, .rwku-erased { opacity: 0; }
  .rwku-nearby { opacity: .15; }
  @media screen and (prefers-reduced-motion: no-preference) {
    .rwku-target, .rwku-nearby, .rwku-start, .rwku-erased, .rwku-damage {
      animation-duration: 6s; animation-timing-function: ease-in-out; animation-iteration-count: infinite;
    }
    .rwku-target { animation-name: rwku-forget; }
    .rwku-nearby { animation-name: rwku-impair; }
    .rwku-start { animation-name: rwku-identify; }
    .rwku-erased { animation-name: rwku-erased-label; }
    .rwku-damage { animation-name: rwku-damage-label; }
    @keyframes rwku-forget { 0%, 18%, 100% { opacity: 1; } 35%, 90% { opacity: 0; } }
    @keyframes rwku-impair { 0%, 46%, 100% { opacity: 1; } 65%, 90% { opacity: .15; } }
    @keyframes rwku-identify { 0%, 20%, 100% { opacity: 1; } 27%, 96% { opacity: 0; } }
    @keyframes rwku-erased-label { 0%, 28%, 58%, 100% { opacity: 0; } 35%, 51% { opacity: 1; } }
    @keyframes rwku-damage-label { 0%, 59%, 96%, 100% { opacity: 0; } 65%, 90% { opacity: 1; } }
  }
</style>

<div class='paper-box'><div class='paper-box-image'><div class="pub-figure" markdown="0">
<div class="badge">ICLR 2027</div>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 270" class="pub-art" role="img" aria-labelledby="pub-fate-title pub-fate-desc">
  <title id="pub-fate-title">FATE · Eight professions, one product</title>
  <desc id="pub-fate-desc">A doctor, teacher, engineer, photographer, manager, chef, programmer and scientist illustrate how agents in different professions share messages, drafts and charts to deliver a single product.</desc>
  <g fill="none" stroke="#25272a" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round">
    <g stroke="#0073ed" stroke-width="3">
      <path d="M78 78H135 M128 72L135 78L128 84 M201 78H258 M251 72L258 78L251 84"/>
      <path d="M78 151H258 M85 145L78 151L85 157 M251 145L258 151L251 157"/>
      <path d="M78 224H135 M85 218L78 224L85 230 M198 224H261 M254 218L261 224L254 230"/>
      <path d="M45 109V121 M45 181V188 M168 109V124 M168 182V193 M291 109V121 M291 181V193"/>
    </g>
    <g fill="white" stroke-width="3">
      <path d="M92 61H108L117 70V95H92Z M108 61V70H117 M99 78H110 M99 86H107"/>
      <path d="M151 133H185Q194 133 194 142V157Q194 165 185 165H164L152 173V165H151Q142 165 142 157V142Q142 133 151 133Z"/>
      <path d="M157 149H157.1 M168 149H168.1 M179 149H179.1" stroke="#0073ed" stroke-width="6"/>
      <rect x="209" y="208" width="32" height="32" rx="4"/>
      <path d="M217 233V226 M225 233V216 M233 233V221" stroke-width="5" stroke-linecap="butt" stroke="#0073ed"/>
    </g>
    <g fill="#25272a" stroke="none">
      <g transform="translate(45 78)">
        <title>Doctor</title>
        <circle cx="-5" cy="-10" r="11"/>
        <path d="M-25 21Q-25 5-5 5Q15 5 15 21Z"/>
        <path d="M-13 6V12Q-13 17-8 17Q-3 17-3 12V6" fill="none" stroke="white" stroke-width="3"/>
        <path d="M18-17V-3 M11-10H25" stroke="#0073ed" stroke-width="6" stroke-linecap="butt"/>
      </g>
      <g transform="translate(168 78)">
        <title>Teacher</title>
        <rect x="-5" y="-19" width="32" height="25" rx="2" fill="none" stroke="#0073ed" stroke-width="4"/>
        <circle cx="-15" cy="-5" r="11" stroke="white" stroke-width="3"/>
        <path d="M-29 21Q-29 8-15 8Q-1 8-1 21Z"/>
        <path d="M-6 14L14-8" stroke="#25272a" stroke-width="4"/>
      </g>
      <g transform="translate(291 78)">
        <title>Construction engineer</title>
        <circle cy="-8" r="11"/>
        <path d="M-21 21Q-20 6 0 6Q20 6 21 21Z"/>
        <path d="M-14-11Q-14-23 0-23Q14-23 14-11Z" fill="#0073ed"/>
        <path d="M-17-10H17" stroke="#0073ed" stroke-width="5"/>
        <path d="M0-23V-16" stroke="white" stroke-width="3"/>
      </g>
      <g transform="translate(45 151)">
        <title>Photographer</title>
        <circle cy="-11" r="11"/>
        <path d="M-23 20Q-22 5 0 5Q22 5 23 20Z"/>
        <rect x="-15" y="4" width="30" height="19" rx="4" fill="#0073ed" stroke="white" stroke-width="3"/>
        <circle cy="13.5" r="4.5" fill="none" stroke="white" stroke-width="2.5"/>
      </g>
      <g transform="translate(291 151)">
        <title>Project manager</title>
        <circle cy="-11" r="11"/>
        <path d="M-22 21Q-22 8-9 5L0 20L9 5Q22 8 22 21Z"/>
        <path d="M-4 5H4L2 10L4 18L0 22L-4 18L-2 10Z" fill="#0073ed"/>
      </g>
      <g transform="translate(45 224)">
        <title>Chef</title>
        <circle cy="-3" r="10"/>
        <path d="M-20 22Q-18 10 0 10Q18 10 20 22Z"/>
        <path d="M-11-8V-12C-23-15-16-26-8-22Q0-32 8-22C16-26 23-15 11-12V-8Z" fill="white" stroke="#0073ed" stroke-width="3.5"/>
      </g>
      <g transform="translate(168 224)">
        <title>Programmer</title>
        <circle cy="-12" r="10"/>
        <path d="M-24 16Q-22 2 0 2Q22 2 24 16Z"/>
        <rect x="-17" y="2" width="34" height="21" rx="3" fill="#0073ed" stroke="white" stroke-width="3"/>
        <path d="M-4 9L-9 13L-4 17 M4 9L9 13L4 17" stroke="white" fill="none" stroke-width="2.5"/>
        <path d="M-20 23H20" stroke="#0073ed" stroke-width="3"/>
      </g>
      <g transform="translate(291 224)">
        <title>Scientist</title>
        <circle cx="-7" cy="-10" r="11"/>
        <path d="M-26 21Q-26 5-7 5Q12 5 12 21Z"/>
        <path d="M12-6V3L3 20H28L19 3V-6" fill="white" stroke="white" stroke-width="8"/>
        <path d="M12-6V3L3 20H28L19 3V-6 M9-6H22" fill="none" stroke="#0073ed" stroke-width="3.5"/>
        <path d="M8 12H23L27 20H4Z" fill="#0073ed"/>
      </g>
    </g>
    <path d="M326 151H353 M345 143L353 151L345 159" stroke="#0073ed" stroke-width="5" pathLength="1" class="pub-trace"/>
    <path d="M366 125L411 104L456 125V177L411 199L366 177Z M366 125L411 147L456 125 M411 147V199"/>
    <path d="M388 115L433 136V150" stroke="#0073ed" stroke-width="5"/>
    <circle cx="448" cy="182" r="19" fill="#0073ed" stroke="white" stroke-width="4"/>
    <path d="M440 182L446 188L457 176" stroke="white"/>
  </g>
  <text x="411" y="233" font-family="Arial, sans-serif" font-size="22" text-anchor="middle" fill="#25272a">Product</text>
</svg>
</div></div>
<div class='paper-box-text' markdown="1">

[FATE: First Agent Teams Exam](https://openreview.net/forum?id=nsCC8uFBkj) \\
Tianyi Men, Dongqi Huang, Jinshan Gao, **Zhuoran Jin**, Lingshuai Wang, Zhitao He, Kejian Zhu, Shaoping Huang, Lu Wang, Longxiang Wang, Yufei Li, Shengjia Hua, Hongbang Yuan, Bingning Wang, Yupu Hao, Yan Zheng, Chenlong Zhang, Kang Liu, Jun Zhao

[![Paper](https://img.shields.io/badge/Paper-ICLR_2027-b31b1b.svg?logo=openreview)](https://openreview.net/forum?id=nsCC8uFBkj)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div class="pub-figure" markdown="0">
<div class="badge">ICLR 2027</div>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 270" class="pub-art" role="img" aria-labelledby="pub-ask-title pub-ask-desc">
  <title id="pub-ask-title">AskStream · When to ask in a video stream</title>
  <desc id="pub-ask-desc">Illustrative navigation example. The assistant waits until a fork appears, asks which destination the user wants, then uses the reply to recommend the right branch.</desc>
  <g stroke="#25272a" stroke-width="3" stroke-linecap="round" stroke-linejoin="round" fill="none">
    <rect x="23" y="77" width="130" height="89" rx="8"/>
    <rect x="175" y="77" width="130" height="89" rx="8"/>
    <rect x="327" y="77" width="130" height="89" rx="8"/>
    <path d="M24 125L52 101L76 121 M92 120L114 95L152 125 M176 125L204 101L228 121 M244 120L266 95L304 125 M328 125L356 101L380 121 M396 120L418 95L456 125" stroke="#a4a9ae" stroke-width="2.5"/>
    <path d="M24 125H83L52 165 M152 125H93L124 165 M88 131V136 M88 146V157"/>
    <path d="M176 125H185L219 148L207 165 M304 125H295L261 148L273 165 M201 125L240 139L279 125"/>
    <path d="M328 125H337L371 148L359 165 M456 125H447L413 148L425 165 M353 125L392 139L431 125"/>
    <path d="M225 46H255Q267 46 267 58V78Q267 90 255 90H249L235 103V90H225Q213 90 213 78V58Q213 46 225 46Z" stroke="#0073ed" fill="white"/>
    <path d="M232 62C232 50 251 52 248 63C247 68 240 67 240 73 M240 80H240.1" stroke="#0073ed" stroke-width="4"/>
    <path d="M392 156V141Q392 135 399 130L425 110 M410 110H425V125" stroke="#0073ed" stroke-width="5" pathLength="1" class="pub-trace"/>
    <path d="M30 193H450 M441 186L450 193L441 200" stroke="#94999d" stroke-width="2.5"/>
    <circle cx="88" cy="193" r="7" fill="white"/><circle cx="240" cy="193" r="8" fill="#0073ed" stroke="#0073ed"/><circle cx="392" cy="193" r="7" fill="white"/>
  </g>
  <g font-family="Arial, sans-serif" font-size="22" text-anchor="middle" fill="#25272a">
    <text x="88" y="235">Wait</text><text x="240" y="235" fill="#0073ed">Ask</text><text x="392" y="235">Answer</text>
  </g>
</svg>
</div></div>
<div class='paper-box-text' markdown="1">

[AskStream: When and What to Ask Proactively under Uncertainty in Streaming Video Understanding](https://openreview.net/forum?id=KtoceE7tyD) \\
Lu Wang, **Zhuoran Jin**, Longxiang Wang, Junhong Chen, Yupu Hao, Daojian Zeng, Yubo Chen, Kang Liu, Guang Liu, Jun Zhao

[![Paper](https://img.shields.io/badge/Paper-ICLR_2027-b31b1b.svg?logo=openreview)](https://openreview.net/forum?id=KtoceE7tyD) [![arXiv](https://img.shields.io/badge/arXiv-2610.38678-b31b1b.svg?logo=arxiv)](https://arxiv.org/pdf/2610.38678) [![Code](https://img.shields.io/badge/GitHub-Code-black.svg?logo=github)](https://github.com/wanglu-cs/AskStream) [![Dataset](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-Dataset-blue.svg)](https://huggingface.co/datasets/wanglucs/AskStream)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div class="pub-figure" markdown="0">
<div class="badge">ICLR 2027</div>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 270" class="pub-art" role="img" aria-labelledby="pub-mtrl-title pub-mtrl-desc">
  <title id="pub-mtrl-title">Pass@(K, T)</title>
  <desc id="pub-mtrl-desc">Example from Table 1 with K fixed at 8. The red and green bands indicate lower and higher turn budgets T. At 25%, 50%, 75% and 100% of the budget, the base model scores 34.0%, 43.5%, 47.3% and 48.3%, versus 29.2%, 48.0%, 56.0% and 59.0% after RL.</desc>
  <g font-family="Arial, sans-serif" font-size="21" fill="#25272a">
    <text x="285" y="38" font-size="24" text-anchor="middle">Pass@(K, T)</text>
    <rect x="75" y="52" width="157" height="160" fill="#ef4444" fill-opacity=".13"/>
    <rect x="232" y="52" width="157" height="160" fill="#22b66a" fill-opacity=".15"/>
    <g text-anchor="middle" font-size="20">
      <text x="153" y="77" fill="#a93232">Low T</text>
      <text x="311" y="77" fill="#17633d">High T</text>
    </g>
    <g text-anchor="end" fill="#60656a" font-size="18">
      <text x="65" y="98">60%</text><text x="65" y="158">40%</text><text x="65" y="218">20%</text>
    </g>
    <g stroke-linejoin="round" fill="none">
      <path d="M75 92H389 M75 152H389 M75 212H389" stroke="#25272a" stroke-opacity=".15" stroke-width="2"/>
      <path d="M100 170L188 141.5L276 130.1L364 127.1" stroke="#25272a" stroke-width="3.5"/>
      <g stroke="#25272a" fill="white" stroke-width="3">
        <circle cx="100" cy="170" r="6"/><circle cx="188" cy="141.5" r="6"/><circle cx="276" cy="130.1" r="6"/><circle cx="364" cy="127.1" r="6"/>
      </g>
      <path d="M100 184.4L188 128L276 104L364 95" stroke="#0073ed" stroke-width="4" pathLength="1" class="pub-trace"/>
      <g fill="#0073ed">
        <circle cx="100" cy="184.4" r="6"/><circle cx="188" cy="128" r="6"/><circle cx="276" cy="104" r="6"/><circle cx="364" cy="95" r="6"/>
      </g>
    </g>
    <text x="398" y="102" fill="#0073ed">RL</text><text x="398" y="134">Base</text>
    <g text-anchor="middle" font-size="18">
      <text x="100" y="234">25%</text><text x="188" y="234">50%</text><text x="276" y="234">75%</text><text x="364" y="234">100%</text>
    </g>
    <text x="232" y="259" text-anchor="middle">Turn budget (T)</text>
  </g>
</svg>
</div></div>
<div class='paper-box-text' markdown="1">

[What Does Multi-Turn Reinforcement Learning Really Improve in LLM Agents?](https://openreview.net/forum?id=AU1JMnA2cK) \\
Kejian Zhu, **Zhuoran Jin**, Shangqing Tu, Tianyi Men, Yupu Hao, Jiachun Li, Yuanming Zhang, Kang Liu, Jun Zhao

[![Paper](https://img.shields.io/badge/Paper-ICLR_2027-b31b1b.svg?logo=openreview)](https://openreview.net/forum?id=AU1JMnA2cK) [![arXiv](https://img.shields.io/badge/arXiv-2611.06483-b31b1b.svg?logo=arxiv)](https://arxiv.org/pdf/2611.06483)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div class="pub-figure" markdown="0">
<div class="badge">arXiv 2026</div>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 270" class="pub-art" role="img" aria-labelledby="pub-plan-title pub-plan-desc">
  <title id="pub-plan-title">PlanPhys · Three stages of planning ability</title>
  <desc id="pub-plan-desc">Read from left to right. Pre-training on trajectories builds planning ability. In post-training, one teacher shapes the student's own rollouts through on-policy distillation. Several compatible teachers can then contribute shared planning patterns.</desc>
  <g fill="#27292c" font-family="Arial, sans-serif" text-anchor="middle">
    <text x="82" y="75" font-size="21">Pre-training</text>
    <text x="315" y="75" font-size="21">Post-training</text>
    <path d="M22 90V86H142V90 M170 90V86H458V90" fill="none" stroke="#a7aaae" stroke-width="2"/>
    <g fill="none" stroke="#757a7e" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
      <path d="M42 115H58L73 128H89L108 115 M42 123H57L72 136H89L108 123 M42 131H57L71 144H89L108 131"/>
      <path d="M81 146V159 M77 154L81 159L85 154"/>
      <path d="M234 125V157 M230 152L234 157L238 152"/>
      <path d="M359 123Q359 141 389 145 M389 119V157 M419 123Q419 141 389 145 M385 152L389 157L393 152"/>
    </g>
    <g fill="#25272a">
      <rect x="227" y="111" width="14" height="14"/>
      <rect x="352" y="111" width="14" height="14"/>
      <rect x="382" y="105" width="14" height="14"/>
      <rect x="412" y="111" width="14" height="14"/>
    </g>
    <path d="M82 171H222 M234 171H377" stroke="#0073ed" stroke-width="3" fill="none" pathLength="1" class="pub-trace"/>
    <path d="M209 165L220 171L209 177 M364 165L375 171L364 177" stroke="#0073ed" stroke-width="3" fill="none"/>
    <g fill="#0073ed">
      <circle cx="82" cy="171" r="9"/><circle cx="234" cy="171" r="9"/><circle cx="389" cy="171" r="9"/>
    </g>
    <g font-size="20">
      <text x="82" y="208">Trajectories</text>
      <text x="234" y="208">Single-teacher</text>
      <text x="389" y="208">Multi-teacher</text>
    </g>
    <path d="M179 219V224H445V219" stroke="#afb3b8" stroke-width="1.7" fill="none"/>
    <text x="312" y="250" font-size="19" fill="#0064cb">On-policy distillation</text>
  </g>
</svg>
</div></div>
<div class='paper-box-text' markdown="1">

[The Physics of Multi-Turn Long-Horizon Planning: From Pre-training to Post-training via Single- and Multi-Teacher On-Policy Agentic Distillation](https://arxiv.org/pdf/2607.24720) \\
Tianyi Men, **Zhuoran Jin**, Kang Liu, Jun Zhao

[![Paper](https://img.shields.io/badge/Paper-arXiv_2026-b31b1b.svg?logo=arxiv)](https://arxiv.org/pdf/2607.24720) [![Homepage](https://img.shields.io/badge/Homepage-PlanPhys-orange.svg)](https://quester-one.github.io/PlanPhysWebsite/) [![GitHub](https://img.shields.io/badge/GitHub-Code-black.svg?logo=github)](https://github.com/Quester-one/PlanPhysCode) [![Model](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-Model-blue.svg)](https://huggingface.co/MultimodalAgent/TianyiMen_PlanPhys_Models) [![Dataset](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-Dataset-blue.svg)](https://huggingface.co/datasets/MultimodalAgent/TianyiMen_PlanPhys_Datasets)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div class="pub-figure" markdown="0">
<div class="badge">Survey</div>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 270" class="pub-art" role="img" aria-labelledby="pub-aee-title pub-aee-desc">
  <title id="pub-aee-title">Agentic Environment Engineering · A closed interaction loop</title>
  <desc id="pub-aee-desc">An agent acts on a modeled environment. Observations and rewards flow back to the agent, whose next action can change the environment again.</desc>
  <g stroke-linejoin="round" stroke-linecap="round">
    <path d="M119 112C159 48 241 47 307 78 M295 67L309 79L290 80" fill="none" stroke="#191919" stroke-width="2.4"/>
    <path d="M277 124 L281 125 L286 127 L290 128 L295 130 L299 133 L304 136 L308 139 L312 143 L317 147 L321 151 L326 155 L330 159 L335 163 L339 168" fill="none" stroke="#191919" stroke-width="1.8"/>
    <path d="M277 124 L283 119 L289 114 L295 110 L301 107 L307 105 L313 103 L320 102 L326 101 L332 101 L338 100 L344 99 L350 98 L356 96 L362 94" fill="none" stroke="#191919" stroke-width="1.8"/>
    <path d="M289 114 L294 114 L298 115 L302 116 L307 118 L311 121 L316 124 L320 128 L325 132 L329 137 L333 142 L338 148 L342 153 L347 159 L351 164" fill="none" stroke="#969a9e" stroke-width="1"/>
    <path d="M286 127 L292 120 L298 115 L304 111 L310 108 L316 105 L322 105 L328 104 L334 105 L341 106 L347 106 L353 107 L359 106 L365 105 L371 103" fill="none" stroke="#969a9e" stroke-width="1"/>
    <path d="M301 107 L306 107 L310 108 L315 109 L319 111 L323 113 L328 116 L332 120 L337 125 L341 130 L346 135 L350 141 L354 147 L359 152 L363 158" fill="none" stroke="#969a9e" stroke-width="1"/>
    <path d="M295 130 L301 124 L307 118 L313 114 L319 111 L325 109 L331 108 L337 108 L343 109 L349 110 L355 112 L362 112 L368 112 L374 111 L380 109" fill="none" stroke="#969a9e" stroke-width="1"/>
    <path d="M313 103 L318 104 L322 105 L327 106 L331 108 L336 110 L340 114 L344 117 L349 121 L353 125 L358 130 L362 135 L367 140 L371 145 L375 149" fill="none" stroke="#969a9e" stroke-width="1"/>
    <path d="M304 136 L310 129 L316 124 L322 120 L328 116 L334 114 L340 114 L346 114 L352 114 L358 115 L364 116 L370 116 L376 116 L383 115 L389 113" fill="none" stroke="#969a9e" stroke-width="1"/>
    <path d="M326 101 L330 103 L334 105 L339 107 L343 109 L348 112 L352 114 L357 117 L361 120 L365 123 L370 126 L374 129 L379 132 L383 136 L388 139" fill="none" stroke="#969a9e" stroke-width="1"/>
    <path d="M312 143 L319 137 L325 132 L331 128 L337 125 L343 123 L349 121 L355 120 L361 120 L367 120 L373 119 L379 119 L385 118 L391 116 L397 114" fill="none" stroke="#969a9e" stroke-width="1"/>
    <path d="M338 100 L342 103 L347 106 L351 109 L355 112 L360 114 L364 116 L369 118 L373 119 L378 121 L382 122 L386 124 L391 125 L395 126 L400 128" fill="none" stroke="#969a9e" stroke-width="1"/>
    <path d="M321 151 L327 146 L333 142 L340 139 L346 135 L352 133 L358 130 L364 128 L370 126 L376 124 L382 122 L388 120 L394 118 L400 116 L406 113" fill="none" stroke="#969a9e" stroke-width="1"/>
    <path d="M350 98 L354 103 L359 106 L363 110 L368 112 L372 115 L376 116 L381 117 L385 118 L390 118 L394 118 L399 118 L403 118 L407 117 L412 117" fill="none" stroke="#969a9e" stroke-width="1"/>
    <path d="M330 159 L336 156 L342 153 L348 150 L354 147 L361 143 L367 140 L373 136 L379 132 L385 129 L391 125 L397 121 L403 118 L409 114 L415 111" fill="none" stroke="#969a9e" stroke-width="1"/>
    <path d="M362 94 L366 99 L371 103 L375 106 L380 109 L384 111 L389 113 L393 114 L397 114 L402 113 L406 113 L411 112 L415 111 L420 110 L424 109" fill="none" stroke="#191919" stroke-width="1.8"/>
    <path d="M339 168 L345 166 L351 164 L357 161 L363 158 L369 154 L375 149 L382 144 L388 139 L394 133 L400 128 L406 122 L412 117 L418 113 L424 109" fill="none" stroke="#191919" stroke-width="1.8"/>
    <path d="M322 165C258 220 165 220 115 161" fill="none" stroke="#0073ed" stroke-width="3" pathLength="1" class="pub-trace"/>
    <path d="M117 176L113 159L130 164" fill="none" stroke="#0073ed" stroke-width="3"/>
    <circle cx="99" cy="133" r="24" fill="white" stroke="#191919" stroke-width="2.6"/>
    <circle cx="99" cy="133" r="8" fill="#0073ed" stroke="#0073ed" stroke-width="2"/>
    <text x="86" y="207" text-anchor="middle" fill="#45494c" font-family="Arial, sans-serif" font-size="17">Agent</text>
    <text x="359" y="205" text-anchor="middle" fill="#45494c" font-family="Arial, sans-serif" font-size="17">Environment</text>
    <text x="205" y="56" text-anchor="middle" fill="#45494c" font-family="Arial, sans-serif" font-size="17">Action</text>
    <text x="218" y="236" text-anchor="middle" fill="#0073ed" font-family="Arial, sans-serif" font-size="17">Feedback</text>
  </g>
</svg>
</div></div>
<div class='paper-box-text' markdown="1">

[Agentic Environment Engineering for Large Language Models: A Survey of Environment Modeling, Synthesis, Evaluation, and Application](https://arxiv.org/pdf/2606.12191) \\
Jiachun Li<sup>*</sup>, **Zhuoran Jin**<sup>*</sup>, Tianyi Men<sup>*</sup>, Yupu Hao<sup>*</sup>, Kejian Zhu<sup>*</sup>, Lingshuai Wang<sup>*</sup>, Dongqi Huang<sup>*</sup>, Longxiang Wang<sup>*</sup>, Shengjia Hua<sup>*</sup>, Lu Wang<sup>*</sup>, Jinshan Gao<sup>*</sup>, Hongbang Yuan, Ruilin Xu, Kang Liu, Jun Zhao

[![Paper](https://img.shields.io/badge/Paper-Survey-b31b1b.svg?logo=arxiv)](https://arxiv.org/pdf/2606.12191) [![HuggingFace](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-Paper-blue.svg)](https://huggingface.co/papers/2606.12191)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div class="pub-figure" markdown="0">
<div class="badge">ICLR 2026</div>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 270" class="pub-art" role="img" aria-labelledby="pub-omni-title pub-omni-desc">
  <title id="pub-omni-title">Omni-Reward · Preferences condition a comparison</title>
  <desc id="pub-omni-desc">Five input glyphs represent text, image, video, audio and 3D. A free-form criterion guides the comparison of candidates A and B. The highlighted A is an illustrative choice.</desc>
  <g stroke-linejoin="round" stroke-linecap="round">
    <path d="M94 61C139 61 128 135 176 135H208" fill="none" stroke="#d6d8d9" stroke-width="2"/>
    <path d="M94 98C139 98 128 135 176 135H208" fill="none" stroke="#d6d8d9" stroke-width="2"/>
    <path d="M94 135C139 135 128 135 176 135H208" fill="none" stroke="#d6d8d9" stroke-width="2"/>
    <path d="M94 172C139 172 128 135 176 135H208" fill="none" stroke="#d6d8d9" stroke-width="2"/>
    <path d="M94 209C139 209 128 135 176 135H208" fill="none" stroke="#d6d8d9" stroke-width="2"/>
    <g transform="translate(71 61)"><path d="M-10 -7H10 M-10 0H10 M-10 7H4" fill="none" stroke="#191919" stroke-width="2"/></g>
    <g transform="translate(71 98)"><rect x="-12" y="-9" width="24" height="18" fill="none" stroke="#191919" stroke-width="1.7"/><path d="M-10 6L-3 -1L2 4L6 -3L10 1" fill="none" stroke="#191919" stroke-width="1.5"/></g>
    <g transform="translate(71 135)"><rect x="-12" y="-9" width="24" height="18" fill="none" stroke="#191919" stroke-width="1.7"/><path d="M-3 -5L5 0L-3 5Z" fill="#191919"/></g>
    <g transform="translate(71 172)"><path d="M-12 0H-8L-5 -7L-1 8L3 -9L7 4L10 0H13" fill="none" stroke="#191919" stroke-width="2"/></g>
    <g transform="translate(71 209)"><path d="M0 -11L11 -5V6L0 12L-11 6V-5Z M-11 -5L0 1L11 -5 M0 1V12" fill="none" stroke="#191919" stroke-width="1.7"/></g>
    <path d="M224 72V112 M219 105L224 113L229 105" fill="none" stroke="#191919" stroke-width="2"/>
    <text x="227" y="58" text-anchor="middle" fill="#45494c" font-family="Arial, sans-serif" font-size="17">Free-form criterion</text>
    <path d="M224 112L247 135L224 158L201 135Z" fill="#191919"/>
    <path d="M247 135H276C301 135 300 99 325 99H348 M276 135C301 135 300 177 325 177H348" fill="none" stroke="#969a9e" stroke-width="2"/>
    <path d="M247 135H276C301 135 300 99 325 99H348" fill="none" stroke="#0073ed" stroke-width="3" pathLength="1" class="pub-trace"/>
    <rect x="349" y="80" width="55" height="38" fill="#e6f2ff" stroke="#0073ed" stroke-width="2"/>
    <text x="376" y="105" text-anchor="middle" fill="#0073ed" font-family="Arial, sans-serif" font-size="17">A</text>
    <rect x="349" y="158" width="55" height="38" fill="white" stroke="#969a9e" stroke-width="1.7"/>
    <text x="376" y="183" text-anchor="middle" fill="#45494c" font-family="Arial, sans-serif" font-size="17">B</text>
    <text x="378" y="232" text-anchor="middle" fill="#45494c" font-family="Arial, sans-serif" font-size="17">Candidates</text>
  </g>
</svg>
</div></div>
<div class='paper-box-text' markdown="1">

[Omni-Reward: Towards Generalist Omni-Modal Reward Modeling with Free-Form Preferences](https://openreview.net/forum?id=9C4gVbPqSy) \\
**Zhuoran Jin**<sup>*</sup>, Hongbang Yuan<sup>*</sup>, Kejian Zhu<sup>*</sup>, Jiachun Li, Pengfei Cao, Yubo Chen, Kang Liu, Jun Zhao

[![Paper](https://img.shields.io/badge/Paper-ICLR_2026-b31b1b.svg?logo=openreview)](https://openreview.net/forum?id=9C4gVbPqSy) [![Homepage](https://img.shields.io/badge/Homepage-OmniReward-orange.svg)](https://omnireward.github.io/) [![Code](https://img.shields.io/badge/GitHub-Code-black.svg?logo=github)](https://github.com/HongbangYuan/OmniReward) [![OmniRewardBench](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-OmniRewardBench-blue.svg)](https://huggingface.co/datasets/HongbangYuan/OmniRewardBench) [![OmniRewardData](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-OmniRewardData-blue.svg)](https://huggingface.co/datasets/jinzhuoran/OmniRewardData) [![OmniRewardModel](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-OmniRewardModel-blue.svg)](https://huggingface.co/jinzhuoran/OmniRewardModel)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div class="pub-figure" markdown="0">
<div class="badge">ICLR 2026</div>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 270" class="pub-art" role="img" aria-labelledby="pub-mmrv-title pub-mmrv-desc">
  <title id="pub-mmrv-title">MMR-V · Distant frames supply the evidence</title>
  <desc id="pub-mmrv-desc">The black frame is the moment named by the question. Two non-adjacent blue frames provide evidence that must be connected to interpret it.</desc>
  <g stroke-linejoin="round" stroke-linecap="round">
    <path d="M33 98H446 M33 159H446" fill="none" stroke="#b4b7ba" stroke-width="1.4"/>
    <rect x="35" y="106" width="54" height="45" fill="#e5f1ff" stroke="#0073ed" stroke-width="2.3"/>
    <path d="M41 143L54 124L65 136L75 128L83 138" fill="none" stroke="#0073ed" stroke-width="1.6"/>
    <circle cx="70" cy="117" r="3.4" fill="#0073ed" stroke="#0073ed" stroke-width="1"/>
    <rect x="94" y="106" width="54" height="45" fill="#f6f6f6" stroke="#d6d8d9" stroke-width="1.3"/>
    <path d="M100 143L113 126L124 136L134 128L142 138" fill="none" stroke="#bdc0c2" stroke-width="1.6"/>
    <circle cx="128" cy="118" r="3.4" fill="#d6d8d9" stroke="#d6d8d9" stroke-width="1"/>
    <rect x="153" y="106" width="54" height="45" fill="#f6f6f6" stroke="#d6d8d9" stroke-width="1.3"/>
    <path d="M159 143L172 128L183 136L193 128L201 138" fill="none" stroke="#bdc0c2" stroke-width="1.6"/>
    <circle cx="186" cy="119" r="3.4" fill="#d6d8d9" stroke="#d6d8d9" stroke-width="1"/>
    <rect x="212" y="106" width="54" height="45" fill="#191919" stroke="#191919" stroke-width="1.3"/>
    <text x="239" y="135" text-anchor="middle" fill="white" font-family="Arial, sans-serif" font-size="17">?</text>
    <rect x="271" y="106" width="54" height="45" fill="#f6f6f6" stroke="#d6d8d9" stroke-width="1.3"/>
    <path d="M277 143L290 126L301 136L311 128L319 138" fill="none" stroke="#bdc0c2" stroke-width="1.6"/>
    <circle cx="302" cy="118" r="3.4" fill="#d6d8d9" stroke="#d6d8d9" stroke-width="1"/>
    <rect x="330" y="106" width="54" height="45" fill="#e5f1ff" stroke="#0073ed" stroke-width="2.3"/>
    <path d="M336 143L349 128L360 136L370 128L378 138" fill="none" stroke="#0073ed" stroke-width="1.6"/>
    <circle cx="360" cy="119" r="3.4" fill="#0073ed" stroke="#0073ed" stroke-width="1"/>
    <rect x="389" y="106" width="54" height="45" fill="#f6f6f6" stroke="#d6d8d9" stroke-width="1.3"/>
    <path d="M395 143L408 124L419 136L429 128L437 138" fill="none" stroke="#bdc0c2" stroke-width="1.6"/>
    <circle cx="418" cy="117" r="3.4" fill="#d6d8d9" stroke="#d6d8d9" stroke-width="1"/>
    <path d="M62 102C71 51 198 38 237 101 M357 102C348 64 282 49 244 101" fill="none" stroke="#0073ed" stroke-width="3" pathLength="1" class="pub-trace"/>
    <path d="M232 89L237 101L224 97 M246 89L244 101L257 97" fill="none" stroke="#0073ed" stroke-width="2"/>
    <path d="M60 160V182 M239 160V200 M357 160V182" fill="none" stroke="#969a9e" stroke-width="1.5"/>
    <text x="65" y="205" text-anchor="middle" fill="#0073ed" font-family="Arial, sans-serif" font-size="17">Evidence</text>
    <text x="239" y="227" text-anchor="middle" fill="#45494c" font-family="Arial, sans-serif" font-size="17">Question frame</text>
    <text x="357" y="205" text-anchor="middle" fill="#0073ed" font-family="Arial, sans-serif" font-size="17">Evidence</text>
  </g>
</svg>
</div></div>
<div class='paper-box-text' markdown="1">

[MMR-V: What's Left Unsaid? A Benchmark for Multimodal Deep Reasoning in Videos](https://openreview.net/forum?id=xk8EqWDPQw) \\
Kejian Zhu, **Zhuoran Jin**, Hongbang Yuan, Jiachun Li, Shangqing Tu, Pengfei Cao, Yubo Chen, Kang Liu, Jun Zhao

[![Paper](https://img.shields.io/badge/Paper-ICLR_2026-b31b1b.svg?logo=acclaim)](https://openreview.net/forum?id=xk8EqWDPQw) [![Homepage](https://img.shields.io/badge/Homepage-MMR_V-orange.svg)](https://mmr-v.github.io/) [![HuggingFace](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-MMR_V_Bench-blue.svg)](https://huggingface.co/datasets/JokerJan/MMR-VBench)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div class="pub-figure" markdown="0">
<div class="badge">NeurIPS 2024</div>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 270" class="pub-art" role="img" aria-labelledby="pub-rwku-title pub-rwku-desc">
  <title id="pub-rwku-title">RWKU · Forgetting can damage neighboring knowledge</title>
  <desc id="pub-rwku-desc">The left network is the original knowledge. On the right, the blue target disappears first. Several neighboring facts and their links then fade, while more distant facts remain. This illustrates a side effect measured by RWKU's neighbor probes.</desc>
  <defs>
    <g id="rwku-retained" stroke-linejoin="round">
      <path d="M-74 -7L-48 -48L5 -58L57 -39L78 7L49 48L-8 57L-56 42Z M-74 -7L-33 14L-56 42 M5 -58L57 -39 M49 48L-8 57" fill="none" stroke="#b2b6b9" stroke-width="2.5"/>
      <g fill="white" stroke="#73777a" stroke-width="2">
        <circle cx="-74" cy="-7" r="5"/><circle cx="-48" cy="-48" r="5"/>
        <circle cx="5" cy="-58" r="5"/><circle cx="57" cy="-39" r="5"/>
        <circle cx="78" cy="7" r="5"/><circle cx="49" cy="48" r="5"/>
        <circle cx="-8" cy="57" r="5"/><circle cx="-56" cy="42" r="5"/>
      </g>
      <circle cx="-33" cy="14" r="6" fill="#242629"/>
    </g>
    <g id="rwku-nearby" fill="#242629">
      <path d="M-48 -48L-24 -29L17 -32L28 31L49 48 M28 31L78 7 M-24 -29L-33 14" fill="none" stroke="#75797d" stroke-width="2.5"/>
      <circle cx="-24" cy="-29" r="7"/><circle cx="17" cy="-32" r="7"/><circle cx="28" cy="31" r="7"/>
    </g>
    <g id="rwku-target">
      <path d="M-24 -29L0 0L17 -32 M-33 14L0 0L28 31" fill="none" stroke="#0073ed" stroke-width="2.5"/>
      <circle r="10" fill="#0073ed"/>
    </g>
  </defs>
  <g transform="translate(111 139)">
    <use href="#rwku-retained"/><use href="#rwku-nearby"/><use href="#rwku-target"/>
  </g>
  <path d="M211 139H259 M249 131L259 139L249 147" fill="none" stroke="#25272a" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
  <g transform="translate(368 139)">
    <use href="#rwku-retained"/>
    <use href="#rwku-nearby" class="rwku-nearby"/>
    <circle r="12" fill="white" stroke="#0073ed" stroke-width="2" stroke-dasharray="3 5"/>
    <use href="#rwku-target" class="rwku-target"/>
  </g>
  <g text-anchor="middle" font-family="Arial, sans-serif" font-size="20">
    <text x="111" y="235" fill="#33383d">Before unlearning</text>
    <text x="368" y="235" class="rwku-start" fill="#33383d">Target identified</text>
    <text x="368" y="235" class="rwku-erased" fill="#0064cb">Target erased</text>
    <text x="368" y="235" class="rwku-damage" fill="#33383d">Neighbors impaired</text>
  </g>
</svg>
</div></div>
<div class='paper-box-text' markdown="1">

[RWKU: Benchmarking Real-World Knowledge Unlearning for Large Language Models](http://papers.nips.cc/paper_files/paper/2024/hash/b1f78dfc9ca0156498241012aec4efa0-Abstract-Datasets_and_Benchmarks_Track.html) \\
**Zhuoran Jin**, Pengfei Cao, Chenhao Wang, Zhitao He, Hongbang Yuan, Jiachun Li, Yubo Chen, Kang Liu, Jun Zhao

[![Paper](https://img.shields.io/badge/Paper-NeurIPS_2024-b31b1b.svg?logo=neurips)](http://papers.nips.cc/paper_files/paper/2024/hash/b1f78dfc9ca0156498241012aec4efa0-Abstract-Datasets_and_Benchmarks_Track.html) [![Homepage](https://img.shields.io/badge/Homepage-RWKU-orange.svg)](https://rwku-bench.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-black.svg?logo=github)](https://github.com/jinzhuoran/RWKU) [![HuggingFace](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-RWKU-blue.svg)](https://huggingface.co/datasets/jinzhuoran/RWKU)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div class="pub-figure" markdown="0">
<div class="badge">ACL 2024</div>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 480 270" class="pub-art" role="img" aria-labelledby="pub-ph3-title pub-ph3-desc">
  <title id="pub-ph3-title">PH3 · Pruning a conflicting attention head</title>
  <desc id="pub-ph3-desc">In the paper’s counterfactual capital example, memory favors Paris while the supplied context says Rome. Interrupting the memory-head pathway lets the context signal reach the answer.</desc>
  <g stroke-linejoin="round" stroke-linecap="round">
    <text x="82" y="76" text-anchor="middle" fill="#45494c" font-family="Arial, sans-serif" font-size="17">Memory</text>
    <text x="81" y="180" text-anchor="middle" fill="#45494c" font-family="Arial, sans-serif" font-size="17">Context</text>
    <path d="M39 97H139C170 97 178 112 208 112H219" fill="none" stroke="#191919" stroke-width="3"/>
    <path d="M241 112C282 112 280 139 321 139H358" fill="none" stroke="#969a9e" stroke-width="2" stroke-dasharray="4 6"/>
    <path d="M39 196H137C190 196 189 163 232 163C276 163 276 139 321 139H358" fill="none" stroke="#0073ed" stroke-width="3" pathLength="1" class="pub-trace"/>
    <circle cx="39" cy="97" r="5" fill="#191919" stroke="#191919" stroke-width="2"/>
    <circle cx="39" cy="196" r="5" fill="#0073ed" stroke="#0073ed" stroke-width="2"/>
    <path d="M223 119L232 102 M231 119L240 102" fill="none" stroke="#191919" stroke-width="2.4"/>
    <circle cx="304" cy="143" r="5.6" fill="white" stroke="#0073ed" stroke-width="2"/>
    <path d="M349 133L359 139L349 145" fill="none" stroke="#0073ed" stroke-width="2.5"/>
    <rect x="367" y="117" width="77" height="43" fill="#e6f2ff" stroke="#0073ed" stroke-width="1.8"/>
    <text x="405" y="145" text-anchor="middle" fill="#0073ed" font-family="Arial, sans-serif" font-size="17">Rome</text>
    <text x="231" y="84" text-anchor="middle" fill="#45494c" font-family="Arial, sans-serif" font-size="17">Pruned head</text>
    <text x="84" y="122" text-anchor="middle" fill="#969a9e" font-family="Arial, sans-serif" font-size="17">Paris</text>
    <text x="82" y="221" text-anchor="middle" fill="#0073ed" font-family="Arial, sans-serif" font-size="17">Rome</text>
  </g>
</svg>
</div></div>
<div class='paper-box-text' markdown="1">

[Cutting Off the Head Ends the Conflict: A Mechanism for Interpreting and Mitigating Knowledge Conflicts in Language Models](https://aclanthology.org/2024.findings-acl.70) \\
**Zhuoran Jin**, Pengfei Cao, Hongbang Yuan, Yubo Chen, Jiexin Xu, Huaijun Li, Xiaojian Jiang, Kang Liu, Jun Zhao

[![Paper](https://img.shields.io/badge/Paper-ACL_2024-b31b1b.svg?logo=acclaim)](https://aclanthology.org/2024.findings-acl.70/)

</div>
</div>

## 2027

* [FATE: First Agent Teams Exam](https://openreview.net/forum?id=nsCC8uFBkj). **ICLR 2027**.<br>
  Tianyi Men, Dongqi Huang, Jinshan Gao, **Zhuoran Jin**, Lingshuai Wang, Zhitao He, Kejian Zhu, Shaoping Huang, Lu Wang, Longxiang Wang, Yufei Li, Shengjia Hua, Hongbang Yuan, Bingning Wang, Yupu Hao, Yan Zheng, Chenlong Zhang, Kang Liu, Jun Zhao

* [AskStream: When and What to Ask Proactively under Uncertainty in Streaming Video Understanding](https://openreview.net/forum?id=KtoceE7tyD). **ICLR 2027**.<br>
  Lu Wang, **Zhuoran Jin**, Longxiang Wang, Junhong Chen, Yupu Hao, Daojian Zeng, Yubo Chen, Kang Liu, Guang Liu, Jun Zhao

* [What Does Multi-Turn Reinforcement Learning Really Improve in LLM Agents?](https://openreview.net/forum?id=AU1JMnA2cK). **ICLR 2027**.<br>
  Kejian Zhu, **Zhuoran Jin**, Shangqing Tu, Tianyi Men, Yupu Hao, Jiachun Li, Yuanming Zhang, Kang Liu, Jun Zhao

* [GOOSE: Which Video Does Not Belong? Multi-Video Reasoning for Out-of-Context Detection in Event Streams](https://openreview.net/forum?id=OQAHOUe5wE). **ICLR 2027**.<br>
  Shaoping Huang, Shuwen Xu, Haolin Ren, Zhaoxuan Wang, Jiahao Su, Kejian Zhu, Jiachun Li, Yumin.Zhong, Chenhao Yuan, **Zhuoran Jin**, Shizhu He, Kang Liu, Jun Zhao

## 2026

* [Environments as Scaffold: Enriching Feedback to Bootstrap Self-Evolving Agents in Long-Horizon Tasks](https://arxiv.org/pdf/2609.08404). **arXiv 2026**.<br>
  Hongbang Yuan, **Zhuoran Jin**, Yixin Cao

* [SFT Conflicts, RL Coexists: A Theoretical and Empirical Analysis of Multi-Task Learning for LLMs](https://arxiv.org/pdf/2608.03573). **arXiv 2026**.<br>
  Kejian Zhu, **Zhuoran Jin**, Shangqing Tu, Hongbang Yuan, Yushi Bai, Kang Liu, Juanzi Li, Jun Zhao

* [Beyond Simply Environment Scaling: Designing Effective Environment Distributions for Multimodal Agent Learning](https://arxiv.org/pdf/2608.03571). **arXiv 2026**.<br>
  Kejian Zhu, **Zhuoran Jin**, Dongqi Huang, Hongbang Yuan, Yupu Hao, Kang Liu, Jun Zhao

* [The Physics of Multi-Turn Long-Horizon Planning: From Pre-training to Post-training via Single- and Multi-Teacher On-Policy Agentic Distillation](https://arxiv.org/pdf/2607.24720). **arXiv 2026**.<br>
  Tianyi Men, **Zhuoran Jin**, Kang Liu, Jun Zhao

* [SwarmBench: Can Large Language Models Act as Agent Swarm Orchestrators?](https://arxiv.org/pdf/2608.30661). **EMNLP Findings 2026**.<br>
  Jinshan Gao, **Zhuoran Jin**, Tianyi Men, Kang Liu, Jun Zhao

* [From Perception to Simulation: Unveiling and Empowering Mental Spatial Dynamics in MLLMs](https://aclanthology.org/2026.findings-emnlp.1497/). **EMNLP Findings 2026**.<br>
  Jiachun Li, **Zhuoran Jin**, Kang Liu, Jun Zhao

* [ExpRL: Unified Non-Parametric and Parametric Experience Learning for LLM Agent Evolution](https://aclanthology.org/2026.findings-emnlp.1666/). **EMNLP Findings 2026**.<br>
  **Zhuoran Jin**<sup>*</sup>, Lingshuai Wang<sup>*</sup>, Yupu Hao, Tianyi Men, Zhitao He, Daojian Zeng, Kang Liu, Jun Zhao

* [Think While Watching: Online Streaming Segment-Level Memory for Multi-Turn Video Reasoning in Multimodal Large Language Models](https://arxiv.org/pdf/2603.11896). **ECCV 2026**.<br>
  Lu Wang, **Zhuoran Jin**, Yupu Hao, Yubo Chen, Kang Liu, Yulong Ao, Jun Zhao

* [Look Light, Think Heavy: What Multimodal Chain-of-Thought Reasoning Can and Cannot Do](https://aclanthology.org/2026.acl-long.387/). **ACL 2026**.<br>
  **Zhuoran Jin**, Kejian Zhu, Hongbang Yuan, Yupu Hao, Pengfei Cao, Yubo Chen, Kang Liu, Jun Zhao

* [Empowering GUI Agents via Autonomous Experience Exploration and Hindsight Experience Utilization for Task Planning](https://aclanthology.org/2026.acl-long.1670/). **ACL 2026**.<br>
  Tianyi Men, **Zhuoran Jin**, Pengfei Cao, Yubo Chen, Kang Liu, Jun Zhao

* [Towards Explainable Diagnosis: A Self-learned Explanatory Knowledge Base Approach](https://aclanthology.org/2026.acl-long.1700/). **ACL 2026**.<br>
  Dongqi Huang, Tong Zhou, **Zhuoran Jin**, Shenghui Shi, maoyujiao, Kang Liu, Jun Zhao, Yubo Chen

* [Pushing the Limits of LLM Tool Calling via Experiential Knowledge Integration and Activation](https://aclanthology.org/2026.findings-acl.710/). **ACL Findings 2026**.<br>
  Yupu Hao, **Zhuoran Jin**, Huanxuan Liao, Kang Liu, Jun Zhao

* [Omni-Reward: Towards Generalist Omni-Modal Reward Modeling with Free-Form Preferences](https://openreview.net/forum?id=9C4gVbPqSy). **ICLR 2026 (<span style="color:#FF0000;"><strong>Oral</strong></span>)**.<br>
  **Zhuoran Jin**<sup>*</sup>, Hongbang Yuan<sup>*</sup>, Kejian Zhu<sup>*</sup>, Jiachun Li, Pengfei Cao, Yubo Chen, Kang Liu, Jun Zhao

* [MMR-Life: Piecing Together Real-life Scenes for Multimodal Multi-image Reasoning](https://openreview.net/forum?id=ds8bBklDV5). **ICLR 2026**.<br>
  Jiachun Li, Shaoping Huang, **Zhuoran Jin**, Chenlong Zhang, Pengfei Cao, Yubo Chen, Kang Liu, Jun Zhao

* [MMR-V: What's Left Unsaid? A Benchmark for Multimodal Deep Reasoning in Videos](https://openreview.net/forum?id=xk8EqWDPQw). **ICLR 2026**.<br>
  Kejian Zhu, **Zhuoran Jin**, Hongbang Yuan, Jiachun Li, Shangqing Tu, Pengfei Cao, Yubo Chen, Kang Liu, Jun Zhao

* [Fixing the Broken Compass: Diagnosing and Improving Inference-Time Reward Modeling](https://openreview.net/forum?id=hsBBYOqph2). **ICLR 2026**.<br>
  Jiachun Li, Pengfei Cao, **Zhuoran Jin**, Yubo Chen, Jiexin Xu, Huaijun Li, Xiaojian Jiang, Kang Liu, Jun Zhao

## 2025

* [RULE: Reinforcement UnLEarning Achieves Forget-retain Pareto Optimality](https://openreview.net/forum?id=heIh4lkBEd). **NeurIPS 2025**.<br>
  Chenlong Zhang, **Zhuoran Jin**, Hongbang Yuan, Jiaheng Wei, Tong Zhou, Kang Liu, Jun Zhao, Yubo Chen

* [Agent-RewardBench: Towards a Unified Benchmark for Reward Modeling across Perception, Planning, and Safety in Real-World Multimodal Agents](https://aclanthology.org/2025.acl-long.857/). **ACL 2025**.<br>
  Tianyi Men, **Zhuoran Jin**, Pengfei Cao, Yubo Chen, Kang Liu, Jun Zhao

* [A Troublemaker with Contagious Jailbreak Makes Chaos in Honest Towns](https://aclanthology.org/2025.acl-long.859/). **ACL 2025 (<span style="color:#FF0000;"><strong>SAC Highlights</strong></span>)**.<br>
  Tianyi Men, Pengfei Cao, **Zhuoran Jin**, Yubo Chen, Kang Liu, Jun Zhao

* [Evaluating Personalized Tool-Augmented LLMs from the Perspectives of Personalization and Proactivity](https://aclanthology.org/2025.acl-long.1064/). **ACL 2025**.<br>
  Yupu Hao, Pengfei Cao, **Zhuoran Jin**, Huanxuan Liao, Yubo Chen, Kang Liu, Jun Zhao

* [Establishing Trustworthy LLM Evaluation via Shortcut Neuron Analysis](https://aclanthology.org/2025.acl-long.192/). **ACL 2025**.<br>
  Kejian Zhu, Shangqing Tu, **Zhuoran Jin**, Lei Hou, Juanzi Li, Jun Zhao

* [RAG-RewardBench: Benchmarking Reward Models in Retrieval Augmented Generation for Preference Alignment](https://aclanthology.org/2025.findings-acl.877/). **ACL Findings 2025**.<br>
  **Zhuoran Jin**, Hongbang Yuan, Tianyi Men, Pengfei Cao, Yubo Chen, Kang Liu, Jun Zhao

* [MIRAGE: Evaluating and Explaining Inductive Reasoning Process in Language Models](https://openreview.net/forum?id=tZCqSVncRf/). **ICLR 2025**.<br>
  Jiachun Li, Pengfei Cao, **Zhuoran Jin**, Yubo Chen, Kang Liu, Jun Zhao

* [DTELS: Towards Dynamic Granularity of Timeline Summarization](https://aclanthology.org/2025.naacl-long.136/). **NAACL 2025**.<br>
  Chenlong Zhang, Tong Zhou, Pengfei Cao, **Zhuoran Jin**, Yubo Chen, Kang Liu, Jun Zhao

* [Beyond Under-Alignment: Atomic Preference Enhanced Factuality Tuning for Large Language Models](https://aclanthology.org/2025.findings-naacl.354/). **NAACL Findings 2025**.<br>
  Hongbang Yuan, Yubo Chen, Pengfei Cao, **Zhuoran Jin**, Kang Liu

* [Towards Robust Knowledge Unlearning: An Adversarial Framework for Assessing and Improving Unlearning Robustness in Large Language Models](https://ojs.aaai.org/index.php/AAAI/inproceedings/view/34769). **AAAI 2025**.<br>
  Hongbang Yuan<sup>*</sup>, **Zhuoran Jin**<sup>*</sup>, Pengfei Cao, Yubo Chen, Kang Liu, Jun Zhao

* [CITI: Enhancing Tool Utilizing Ability in Large Language Models Without Sacrificing General Performance](https://ojs.aaai.org/index.php/AAAI/article/view/34573). **AAAI 2025**.<br>
  Yupu Hao, Pengfei Cao, **Zhuoran Jin**, Huanxuan Liao, Yubo Chen, Kang Liu, Jun Zhao

## 2024

* [RWKU: Benchmarking Real-World Knowledge Unlearning for Large Language Models](http://papers.nips.cc/paper_files/paper/2024/hash/b1f78dfc9ca0156498241012aec4efa0-Abstract-Datasets_and_Benchmarks_Track.html). **NeurIPS 2024**.<br>
  **Zhuoran Jin**, Pengfei Cao, Chenhao Wang, Zhitao He, Hongbang Yuan, Jiachun Li, Yubo Chen, Kang Liu, Jun Zhao

* [Whispers that Shake Foundations: Analyzing and Mitigating False Premise Hallucinations in Large Language Models](https://aclanthology.org/2024.emnlp-main.155). **EMNLP 2024**.<br>
  Hongbang Yuan, Pengfei Cao, **Zhuoran Jin**, Yubo Chen, Daojian Zeng, Kang Liu, Jun Zhao

* [Unlocking the Future: Exploring Look-Ahead Planning Mechanistic Interpretability in Large Language Models](https://aclanthology.org/2024.emnlp-main.440). **EMNLP 2024**.<br>
  Tianyi Men, Pengfei Cao, **Zhuoran Jin**, Yubo Chen, Kang Liu, Jun Zhao

* [LINKED: Eliciting, Filtering and Integrating Knowledge in Large Language Model for Commonsense Reasoning](https://aclanthology.org/2024.findings-emnlp.519). **EMNLP Findings 2024**.<br>
  Jiachun Li, Pengfei Cao, Chenhao Wang, **Zhuoran Jin**, Yubo Chen, Kang Liu, Xiaojian Jiang, Jiexin Xu, Jun Zhao

* [AgentsCourt: Building Judicial Decision-Making Agents with Court Debate Simulation and Legal Knowledge Augmentation](https://aclanthology.org/2024.findings-emnlp.549). **EMNLP Findings 2024**.<br>
  Zhitao He, Pengfei Cao, Chenhao Wang, **Zhuoran Jin**, Yubo Chen, Jiexin Xu, Huaijun Li, Kang Liu, Jun Zhao

* [Focus on Your Question! Interpreting and Mitigating Toxic CoT Problems in Commonsense Reasoning](https://aclanthology.org/2024.acl-long.499). **ACL 2024**.<br>
  Jiachun Li, Pengfei Cao, Chenhao Wang, **Zhuoran Jin**, Yubo Chen, Daojian Zeng, Kang Liu, Jun Zhao

* [MULFE: A Multi-Level Benchmark for Free Text Model Editing](https://aclanthology.org/2024.acl-long.732/). **ACL 2024**.<br>
  Chenhao Wang, Pengfei Cao, **Zhuoran Jin**, Yubo Chen, Daojian Zeng, Kang Liu, Jun Zhao

* [Cutting Off the Head Ends the Conflict: A Mechanism for Interpreting and Mitigating Knowledge Conflicts in Language Models](https://aclanthology.org/2024.findings-acl.70). **ACL Findings 2024**.<br>
  **Zhuoran Jin**, Pengfei Cao, Hongbang Yuan, Yubo Chen, Jiexin Xu, Huaijun Li, Xiaojian Jiang, Kang Liu, Jun Zhao

* [Tug-of-War between Knowledge: Exploring and Resolving Knowledge Conflicts in Retrieval-Augmented Language Models](https://aclanthology.org/2024.lrec-main.1466). **COLING 2024**.<br>
  **Zhuoran Jin**, Pengfei Cao, Yubo Chen, Kang Liu, Xiaojian Jiang, Jiexin Xu, Qiuxia Li, Jun Zhao

* [Zero-Shot Cross-Lingual Document-Level Event Causality Identification with Heterogeneous Graph Contrastive Transfer Learning](https://aclanthology.org/2024.lrec-main.1551). **COLING 2024**.<br>
  Zhitao He, Pengfei Cao, **Zhuoran Jin**, Yubo Chen, Kang Liu, Zhiqiang Zhang, Mengshu Sun, Jun Zhao

## 2023

* [InstructoR: Instructing Unsupervised Conversational Dense Retrieval with Large Language Models](https://aclanthology.org/2023.findings-emnlp.443/). **EMNLP Findings 2023**.<br>
  **Zhuoran Jin**, Pengfei Cao, Yubo Chen, Kang Liu, Jun Zhao

* [Alignment Precedes Fusion: Open-Vocabulary Named Entity Recognition as Context-Type Semantic Matching](https://aclanthology.org/2023.findings-emnlp.974/). **EMNLP Findings 2023**.<br>
  **Zhuoran Jin**, Pengfei Cao, Zhitao He, Yubo Chen, Kang Liu, Jun Zhao

* [Zero-Shot Cross-Lingual Event Argument Extraction with Language-Oriented Prefix-Tuning](https://ojs.aaai.org/index.php/AAAI/article/view/26482). **AAAI 2023**.<br>
  Pengfei Cao<sup>*</sup>, **Zhuoran Jin**<sup>*</sup>, Yubo Chen, Kang Liu, Jun Zhao

## 2022 and Earlier

* [A Good Neighbor, A Found Treasure: Mining Treasured Neighbors for Knowledge Graph Entity Typing](https://aclanthology.org/2022.emnlp-main.31/). **EMNLP 2022**.<br>
  **Zhuoran Jin**, Pengfei Cao, Yubo Chen, Kang Liu, Jun Zhao

* [CogKTR: A Knowledge-Enhanced Text Representation Toolkit for Natural Language Understanding](https://aclanthology.org/2022.emnlp-demos.1/). **EMNLP Demo 2022**.<br>
  **Zhuoran Jin**<sup>*</sup>, Tianyi Men<sup>*</sup>, Hongbang Yuan<sup>*</sup>, Yuyang Zhou, Pengfei Cao, Yubo Chen, Zhipeng Xue, Kang Liu, Jun Zhao

* [CogKGE: A Knowledge Graph Embedding Toolkit and Benchmark for Representing Multi-source and Heterogeneous Knowledge](https://aclanthology.org/2022.acl-demo.16/). **ACL Demo 2022**.<br>
  **Zhuoran Jin**<sup>*</sup>, Tianyi Men<sup>*</sup>, Hongbang Yuan<sup>*</sup>, Zhitao He, Dianbo Sui, Chenhao Wang, Zhipeng Xue, Yubo Chen, Jun Zhao

* [CogIE: An Information Extraction Toolkit for Bridging Texts and CogNet](https://aclanthology.org/2021.acl-demo.11/). **ACL Demo 2021**.<br>
  **Zhuoran Jin**, Yubo Chen, Dianbo Sui, Chenhao Wang, Zhipeng Xue, Jun Zhao

# 🎖 Honors and Awards

* *2026*, Doctoral Dissertation Incentive Program, Chinese Information Processing Society of China. (中国中文信息学会博士学位论文激励计划)

* *2026*, President Special Award, Chinese Academy of Sciences. (中国科学院院长特别奖，中科院研究生最高奖项)

* *2026*, Outstanding Doctor Graduates, Beijing. (北京市优秀毕业生)

* *2026*, Outstanding Graduates, University of Chinese Academy of Sciences. (中国科学院大学优秀毕业生)

* *2025*, Wang Shouwu Scholarship, University of Chinese Academy of Sciences. (王守武奖学金)

* *2023*, Second Prize of the Pandeng Scholarship, Institute of Automation. (攀登奖学金二等奖)

* *2022*, Merit Student, University of Chinese Academy of Sciences. (中国科学院大学优秀学生)

* *2021*, Outstanding Graduate, Liaoning Province. (辽宁省优秀毕业生)

# 💼 Services

* *2025-2026*, Teaching Assistant of Knowledge Engineering, University of Chinese Academy of Sciences.

* *2022-2024*, Student Executive Committee Member, Youth Working Committee, Chinese Information Processing Society of China. (中文信息学会青工委学生委员)

* *2023*, Program Chair, The China Student Symposium on Natural Language Processing, CSSNLP 2023. (CSSNLP 2023 程序委员会主席)

* *2022*, Program Chair, EMNLP 2022 Paper Pre-Presentation Session. (EMNLP 2022 论文预讲会主席)

* Regular reviewer for NeurIPS, ICLR, ICML, ACL, EMNLP, NAACL, and TNNLS.

# 📖 Educations

* *2021.09 - 2026.06*, Ph.D., School of Artificial Intelligence, University of Chinese Academy of Sciences, supervised by [Prof. Jun Zhao](https://zhaojun-nlpr.github.io/).

* *2017.09 - 2021.06*, B.E., School of Software Engineering, Northeastern University.

<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/jsvectormap@1.7.0/dist/jsvectormap.min.css">
<style>
  #visitor-panel { width: 50%; max-width: 24rem; margin: 2.5rem auto 1rem; text-align: center; }
  #visitor-panel .visitor-frame { position: relative; }
  #visitor-map { width: 100%; aspect-ratio: 2 / 1; }
  #visitor-panel .visitor-controls { position: absolute; top: 0; left: 0; display: grid; gap: 2px; }
  #visitor-panel .visitor-controls[hidden] { display: none; }
  #visitor-panel button { width: 1.5rem; height: 1.5rem; padding: 0; background: white; color: #365971; border: 1px solid #c9d7e2; border-radius: .25rem; font: 1rem/1 sans-serif; cursor: pointer; }
  #visitor-panel button:hover, #visitor-panel button:focus-visible { border-color: #42749b; }
  #visitor-panel .visitor-note { margin: .35rem 0 0; color: #536675; font-size: .75em; line-height: 1.5; font-variant-numeric: tabular-nums; }
  #visitor-panel .visitor-note:empty { margin: 0; }
  #visitor-panel .visitor-note a { color: inherit; }
  @media (max-width: 640px) { #visitor-panel { width: 100%; max-width: 21rem; } }
</style>

<footer id="visitor-panel" markdown="0">
  <div class="visitor-frame" id="-visitors">
    <div id="visitor-map" role="group" aria-label="Interactive world map of recent page views"></div>
    <div class="visitor-controls" hidden>
      <button type="button" id="visitor-zoom-in" aria-label="Zoom in">+</button>
      <button type="button" id="visitor-zoom-out" aria-label="Zoom out">−</button>
    </div>
  </div>
  <p class="visitor-note"><a href="https://www.stats4u.net/en/live/9913673967">Page views <span id="visitor-views">—</span></a> · <span id="visitor-period">Recent countries/regions <span id="visitor-countries">—</span></span> · <a href="https://info.flagcounter.com/XS2j">Archive</a></p>
  <p class="visitor-note" id="visitor-detail" aria-live="polite"></p>
</footer>

<script defer src="https://cdn.jsdelivr.net/npm/jsvectormap@1.7.0/dist/jsvectormap.min.js"></script>
<script defer src="https://cdn.jsdelivr.net/npm/jsvectormap@1.7.0/dist/maps/world.js"></script>
<script>
document.addEventListener("DOMContentLoaded", function () {
  const counter = "9913673967";
  const detail = document.getElementById("visitor-detail");
  const names = new Intl.DisplayNames(["en"], { type: "region" });
  const format = new Intl.NumberFormat("en");
  let hits = null;
  let capped = false;
  let map;

  function describe(code) {
    if (!/^[A-Z]{2}$/.test(code)) return "Regional counts unavailable";
    const name = names.of(code);
    if (!hits || (capped && !hits.has(code))) return name + " · Counts unavailable";
    const count = hits.get(code) || 0;
    return name + " · " + format.format(count) + (count === 1 ? " recent view" : " recent views");
  }

  try {
    map = new jsVectorMap({
      selector: "#visitor-map",
      map: "world",
      backgroundColor: "transparent",
      draggable: true,
      zoomOnScroll: false,
      zoomInButton: "#visitor-zoom-in",
      zoomOutButton: "#visitor-zoom-out",
      regionStyle: {
        initial: { fill: "#d9e3eb", stroke: "#fff", strokeWidth: .7 },
        hover: { fill: "#86acc6" }
      },
      series: { regions: [{ attribute: "fill" }] },
      onRegionTooltipShow: function (event, tooltip, code) { tooltip.text(describe(code)); },
      onRegionClick: function (event, code) { detail.textContent = describe(code); }
    });
    document.querySelector("#visitor-panel .visitor-controls").hidden = false;
    if (window.ResizeObserver) {
      new ResizeObserver(function () { map.updateSize(); }).observe(document.getElementById("visitor-map"));
    }
  } catch {
    document.querySelector("#visitor-panel .visitor-frame").hidden = true;
    detail.textContent = "The interactive map could not be loaded.";
  }

  async function loadStats() {
    try {
      const response = await fetch("https://www.stats4u.net/live/" + counter + "/stats.json", {
        cache: "no-store", signal: AbortSignal.timeout(10000)
      });
      if (!response.ok) throw new Error("Statistics unavailable");
      const stats = await response.json();
      if (!Number.isSafeInteger(stats.totals.all) || !Array.isArray(stats.countries)) {
        throw new Error("Incomplete statistics");
      }
      hits = new Map();
      for (const row of stats.countries) {
        if (/^[A-Z]{2}$/.test(row.country_code) && row.country_code !== "XX" && row.hits > 0) {
          hits.set(row.country_code, row.hits);
        }
      }
      capped = stats.countries.length >= 100;
      document.getElementById("visitor-views").textContent = format.format(stats.totals.all);
      document.getElementById("visitor-countries").textContent = format.format(hits.size) + (capped ? "+" : "");
      document.getElementById("visitor-period").title = stats.from + " – " + stats.to;
      if (map) {
        const colors = {};
        for (const code of hits.keys()) colors[code] = "#497fa6";
        map.series.regions[0].setAttributes(colors);
      }
    } catch {
      detail.textContent = "Live counts unavailable.";
    }
  }

  if (location.hostname === "jinzhuoran.github.io") {
    const beacon = new Image(1, 1);
    beacon.referrerPolicy = "origin";
    const fallback = setTimeout(loadOnce, 3000);
    function loadOnce() {
      clearTimeout(fallback);
      beacon.onload = beacon.onerror = null;
      loadStats();
    }
    beacon.onload = beacon.onerror = loadOnce;
    beacon.src = "https://www.stats4u.net/c/" + counter + "-980.png?p=" + encodeURIComponent(location.origin + "/");
  } else {
    loadStats();
  }
});
</script>
