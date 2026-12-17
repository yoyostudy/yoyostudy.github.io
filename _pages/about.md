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
I'm a 2nd year PhD student in Computer Science at Simon Fraser University, fortunate to be supervised by Dr. [Linyi Li](https://cs.sfu.ca/~linyi/) in the [Trustworthy AI (TAI) Lab](https://sfu-tai.github.io/). 

I am broadly interested in LLMs. My research centers on two questions.

<div markdown="1" style="margin-inline-start: clamp(1em, 3vw, 2em);">

**1) What model designs and training algorithms shape LLM behavior?**<br>
I study Transformer architectures and training algorithms for long-context modeling and continual learning&nbsp;<span style="white-space: nowrap;">[<a class="small-link" href="s5_blog_preview_conclusion.html" title="When Attention Learns Group Composition (blog)" aria-label="1. When Attention Learns Group Composition (blog)">1</a>, <a class="small-link" href="https://arxiv.org/abs/2612.19383" title="Adaptive Supervision Helps Tiny Recursive Models Learn Better (paper)" aria-label="2. Adaptive Supervision Helps Tiny Recursive Models Learn Better (paper)">2</a>]</span>.

**2) Can we use a model’s behavior to infer and refine its design?**<br>
I probe frontier LLMs through red teaming&nbsp;<span style="white-space: nowrap;">[<a class="small-link" href="https://ieeexplore.ieee.org/abstract/document/10825267" title="AutoRed: Automated Attack Scenario Generation Framework for Red Teaming of LLMs (paper)" aria-label="3. AutoRed: Automated Attack Scenario Generation Framework for Red Teaming of LLMs (paper)">3</a>]</span> and evaluation.

</div>

I’m currently interested in the Latent Feedback Transformer studied by <a class="small-link" href="https://arxiv.org/abs/2611.20404" title="Latent Feedback Is a Compute and Data Amplifier" style="white-space: nowrap;">Huang et al. (2026)</a> and the Full-Bandwidth Transformer introduced by <a class="small-link" href="https://arxiv.org/abs/2608.08888" title="Full-Bandwidth Transformer" style="white-space: nowrap;">Xi Wang et al. (2026)</a>.

# 🔥 News
- *2026.12*: New preprint on arXiv: [Adaptive Supervision Helps Tiny Recursive Models Learn Better](https://arxiv.org/abs/2612.19383){:.news-link}.
- *2026.11*: Dumped my first blog on model depth: [When Attention Learns Group Composition](s5_blog_preview_conclusion.html){:.news-link}.
- *2026.01*: Completed PhD coursework and breadth exam requirements.
- *2025.06*: &nbsp;🎉🎉 Participated in a hackathon with developers from my team at SAP about AI model governance.

# 📝 Publications 

<div style="display:flex;gap:12px;margin-bottom:1.5em;">
  <a href="../images/astrm.png" target="_blank" style="flex-shrink:0;align-self:flex-start;"><img src="../images/astrm.png" alt="AS-TRM: the focus set adapts to the current state" style="width:200px;display:block;border-radius:6px;"></a>
  <div style="display:flex;flex-direction:column;">
    <div>
    <strong><a href="https://arxiv.org/abs/2612.19383" target="_blank" style="color:#000;">Adaptive Supervision Helps Tiny Recursive Models Learn Better</a></strong><br>
    <strong>Zhe Wang</strong>, <a href="https://siqil.github.io" target="_blank">Siqi Liu</a>, <a href="https://cs.sfu.ca/~linyi/" target="_blank">Linyi Li</a><br>
    <em>arXiv preprint, 2026</em> [<a class="small-link" href="https://arxiv.org/abs/2612.19383" target="_blank">arXiv</a>] [<a class="small-link" href="files/astrm_slides.pdf" target="_blank">Slides</a>]<br>
    <strong>AS-TRM</strong> adapts supervision to each reasoning step, enabling tiny recursive models to train faster, converge to smaller residuals, and scale better at test time.
    </div>
    <div style="margin-top:auto;padding-top:8px;font-size:0.8em;line-height:1.1;color:#8a8f94;">#looped-models&ensp;#curriculum-learning</div>
  </div>
</div>

<div style="display:flex;gap:12px;">
  <img src="../images/autored.png" alt="AutoRed" style="width:200px;align-self:flex-start;flex-shrink:0;border-radius:6px;object-fit:cover;">
  <div style="display:flex;flex-direction:column;">
    <div>
    <strong><a href="https://ieeexplore.ieee.org/abstract/document/10825267" target="_blank" style="color:#000;">AutoRed: Automated Attack Scenario Generation Framework for Red Teaming of LLMs</a></strong><br>
    <strong>Zhe Wang</strong>, <a href="https://www.sfu.ca/~mat15/" target="_blank">M. A. Tayebi</a><br>
    <em>IEEE BigData 2024</em><br>
    We present <strong>AutoRed</strong>, a red-teaming framework that proactively generates adversarial prompts to challenge LLMs’ refusal strategies and safety alignment.
    </div>
    <div style="margin-top:auto;padding-top:8px;font-size:0.8em;line-height:1.1;color:#8a8f94;">#llm-alignment</div>
  </div>
</div>

<!-- # 🎖 Honors and Awards
- *2017.10* **First Prize**, Zhoushan division of the Zhejiang Provincial High School Mathematics Olympiad. -->

# ✍️ Blog
{: id="-blog"}
- **[When Attention Learns Group Composition](s5_blog_preview_conclusion.html){:.title-link}**

# 💬 Talks & Presentations
- *2026.10*, Paper Forward Session, SFU: _Ongoing work on looped models_ ([slides](files/astrm_slides.pdf){:.small-link})
- *2026.09*, RBC office: _Ongoing work on looped models_ ([slides](files/astrm_slides.pdf){:.small-link})
- *2025.06*, AI Lunch and Learn, SAP Canada, Vancouver office: _The Art of LLM Evaluation_

# 📖 Education
- *2025.09 - Present*, Ph.D., Computer Science at Simon Fraser University
- *2022.09 - 2024.05*, M.Sc., Computer Science at Simon Fraser University
- *2018.09 - 2022.07*, B.Sc., Mathematics and Applied Mathematics at The Chinese University of Hong Kong, Shenzhen

# 💻 Internships
- *2026.01 - 2026.09*, Mitacs Research Intern, RBC Borealis, Canada. Mentored by [Siqi Liu](https://siqil.github.io).
- *2024.09 - 2025.08*, Research and Development Intern, SAP, Canada. Mentored by Millie Lou.
- *2023.07 - 2023.09*, Machine Learning Research Intern, Hanglok-Tech, China.

# 🖋️Services
- Conference Reviewer: WWW, EMNLP
