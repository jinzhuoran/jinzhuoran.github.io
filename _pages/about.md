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

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">arXiv 2026</div><img src='images/publication/plan.png' alt="The Physics of Multi-Turn Long-Horizon Planning" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[The Physics of Multi-Turn Long-Horizon Planning: From Pre-training to Post-training via Single- and Multi-Teacher On-Policy Agentic Distillation](https://arxiv.org/pdf/2607.24720) \\
Tianyi Men, **Zhuoran Jin**, Kang Liu, Jun Zhao

[![Paper](https://img.shields.io/badge/Paper-arXiv_2026-b31b1b.svg?logo=arxiv)](https://arxiv.org/pdf/2607.24720) [![Homepage](https://img.shields.io/badge/Homepage-PlanPhys-orange.svg)](https://quester-one.github.io/PlanPhysWebsite/) [![GitHub](https://img.shields.io/badge/GitHub-Code-black.svg?logo=github)](https://github.com/Quester-one/PlanPhysCode) [![Model](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-Model-blue.svg)](https://huggingface.co/MultimodalAgent/TianyiMen_PlanPhys_Models) [![Dataset](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-Dataset-blue.svg)](https://huggingface.co/datasets/MultimodalAgent/TianyiMen_PlanPhys_Datasets)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">Survey</div><img src='images/publication/aee.png' alt="Agentic Environment Engineering" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Agentic Environment Engineering for Large Language Models: A Survey of Environment Modeling, Synthesis, Evaluation, and Application](https://arxiv.org/pdf/2606.12191) \\
Jiachun Li<sup>*</sup>, **Zhuoran Jin**<sup>*</sup>, Tianyi Men<sup>*</sup>, Yupu Hao<sup>*</sup>, Kejian Zhu<sup>*</sup>, Lingshuai Wang<sup>*</sup>, Dongqi Huang<sup>*</sup>, Longxiang Wang<sup>*</sup>, Shengjia Hua<sup>*</sup>, Lu Wang<sup>*</sup>, Jinshan Gao<sup>*</sup>, Hongbang Yuan, Ruilin Xu, Kang Liu, Jun Zhao

[![Paper](https://img.shields.io/badge/Paper-Survey-b31b1b.svg?logo=arxiv)](https://arxiv.org/pdf/2606.12191) [![HuggingFace](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-Paper-blue.svg)](https://huggingface.co/papers/2606.12191)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2026</div><img src='images/publication/omni.png' alt="Omni-Reward" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Omni-Reward: Towards Generalist Omni-Modal Reward Modeling with Free-Form Preferences](https://openreview.net/forum?id=9C4gVbPqSy) \\
**Zhuoran Jin**<sup>*</sup>, Hongbang Yuan<sup>*</sup>, Kejian Zhu<sup>*</sup>, Jiachun Li, Pengfei Cao, Yubo Chen, Kang Liu, Jun Zhao

[![Paper](https://img.shields.io/badge/Paper-ICLR_2026-b31b1b.svg?logo=openreview)](https://openreview.net/forum?id=9C4gVbPqSy) [![Homepage](https://img.shields.io/badge/Homepage-OmniReward-orange.svg)](https://omnireward.github.io/) [![Code](https://img.shields.io/badge/GitHub-Code-black.svg?logo=github)](https://github.com/HongbangYuan/OmniReward) [![OmniRewardBench](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-OmniRewardBench-blue.svg)](https://huggingface.co/datasets/HongbangYuan/OmniRewardBench) [![OmniRewardData](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-OmniRewardData-blue.svg)](https://huggingface.co/datasets/jinzhuoran/OmniRewardData) [![OmniRewardModel](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-OmniRewardModel-blue.svg)](https://huggingface.co/jinzhuoran/OmniRewardModel)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ICLR 2026</div><img src='images/publication/mmrv.png' alt="MMR-V" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[MMR-V: What's Left Unsaid? A Benchmark for Multimodal Deep Reasoning in Videos](https://openreview.net/forum?id=xk8EqWDPQw) \\
Kejian Zhu, **Zhuoran Jin**, Hongbang Yuan, Jiachun Li, Shangqing Tu, Pengfei Cao, Yubo Chen, Kang Liu, Jun Zhao

[![Paper](https://img.shields.io/badge/Paper-ICLR_2026-b31b1b.svg?logo=acclaim)](https://openreview.net/forum?id=xk8EqWDPQw) [![Homepage](https://img.shields.io/badge/Homepage-MMR_V-orange.svg)](https://mmr-v.github.io/) [![HuggingFace](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-MMR_V_Bench-blue.svg)](https://huggingface.co/datasets/JokerJan/MMR-VBench)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">NeurIPS 2024</div><img src='images/publication/rwku.png' alt="RWKU" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[RWKU: Benchmarking Real-World Knowledge Unlearning for Large Language Models](http://papers.nips.cc/paper_files/paper/2024/hash/b1f78dfc9ca0156498241012aec4efa0-Abstract-Datasets_and_Benchmarks_Track.html) \\
**Zhuoran Jin**, Pengfei Cao, Chenhao Wang, Zhitao He, Hongbang Yuan, Jiachun Li, Yubo Chen, Kang Liu, Jun Zhao

[![Paper](https://img.shields.io/badge/Paper-NeurIPS_2024-b31b1b.svg?logo=neurips)](http://papers.nips.cc/paper_files/paper/2024/hash/b1f78dfc9ca0156498241012aec4efa0-Abstract-Datasets_and_Benchmarks_Track.html) [![Homepage](https://img.shields.io/badge/Homepage-RWKU-orange.svg)](https://rwku-bench.github.io/) [![GitHub](https://img.shields.io/badge/GitHub-Code-black.svg?logo=github)](https://github.com/jinzhuoran/RWKU) [![HuggingFace](https://img.shields.io/badge/%F0%9F%A4%97%20HuggingFace-RWKU-blue.svg)](https://huggingface.co/datasets/jinzhuoran/RWKU)

</div>
</div>

<div class='paper-box'><div class='paper-box-image'><div><div class="badge">ACL 2024</div><img src='images/publication/ph3.png' alt="PH3" width="100%"></div></div>
<div class='paper-box-text' markdown="1">

[Cutting Off the Head Ends the Conflict: A Mechanism for Interpreting and Mitigating Knowledge Conflicts in Language Models](https://aclanthology.org/2024.findings-acl.70) \\
**Zhuoran Jin**, Pengfei Cao, Hongbang Yuan, Yubo Chen, Jiexin Xu, Huaijun Li, Xiaojian Jiang, Kang Liu, Jun Zhao

[![Paper](https://img.shields.io/badge/Paper-ACL_2024-b31b1b.svg?logo=acclaim)](https://aclanthology.org/2024.findings-acl.70/)

</div>
</div>

## 2026

* [What Does Multi-Turn Reinforcement Learning Really Improve in LLM Agents?](https://arxiv.org/pdf/2611.06483). **arXiv 2026**.<br>
  Kejian Zhu, **Zhuoran Jin**, Shangqing Tu, Tianyi Men, Yupu Hao, Jiachun Li, Kang Liu, Jun Zhao

* [AskStream: When and What to Ask Proactively under Uncertainty in Streaming Video Understanding](https://arxiv.org/pdf/2610.38678). **arXiv 2026**.<br>
  Lu Wang, **Zhuoran Jin**, Longxiang Wang, Junhong Chen, Yupu Hao, Yao Xu, Daojian Zeng, Yubo Chen, Kang Liu, Guang Liu, Jun Zhao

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

# 🌍 Visitors

<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/jsvectormap@1.7.0/dist/jsvectormap.min.css">
<style>
  #visitor-panel { max-width: 44rem; }
  #visitor-panel .visitor-totals { display: flex; flex-wrap: wrap; gap: 1rem 2.5rem; margin: 0 0 1rem; }
  #visitor-panel dt { font-size: .8em; font-weight: normal; color: #536675; }
  #visitor-panel dd { margin: .15rem 0 0; font-size: 1.5em; font-weight: 600; font-variant-numeric: tabular-nums; line-height: 1.2; }
  #visitor-panel .visitor-frame { position: relative; overflow: hidden; background: #f6f9fc; border: 1px solid #dce5ec; border-radius: .45rem; }
  #visitor-map { width: 100%; height: clamp(200px, 41vw, 330px); }
  #visitor-panel .visitor-controls { position: absolute; top: .6rem; left: .6rem; display: grid; gap: 3px; }
  #visitor-panel .visitor-controls[hidden] { display: none; }
  #visitor-panel button { width: 2rem; height: 2rem; padding: 0; background: white; color: #365971; border: 1px solid #c9d7e2; border-radius: .25rem; font: 600 1.1rem/1 sans-serif; cursor: pointer; }
  #visitor-panel button:hover, #visitor-panel button:focus-visible { border-color: #42749b; }
  #visitor-panel .visitor-note { margin: .5rem 0 0; font-size: .8em; color: #536675; }
</style>

<div id="visitor-panel" markdown="0">
  <dl class="visitor-totals">
    <div><dt>Total page views</dt><dd id="visitor-views">—</dd></div>
    <div><dt>Recent countries / regions</dt><dd id="visitor-countries">—</dd></div>
  </dl>
  <div class="visitor-frame">
    <div id="visitor-map" role="group" aria-label="Interactive world map of recent page views"></div>
    <div class="visitor-controls" hidden>
      <button type="button" id="visitor-zoom-in" aria-label="Zoom in">+</button>
      <button type="button" id="visitor-zoom-out" aria-label="Zoom out">−</button>
    </div>
  </div>
  <p class="visitor-note" id="visitor-detail" aria-live="polite">Drag to pan or select a country or region to see recent page views.</p>
  <p class="visitor-note"><span id="visitor-period"></span><a href="https://www.stats4u.net/en/live/9913673967">Visitor statistics</a> · <a href="https://info.flagcounter.com/XS2j">Earlier statistics</a></p>
</div>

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
      document.getElementById("visitor-period").textContent = "Map period " + stats.from + " – " + stats.to + " · ";
      if (map) {
        const colors = {};
        for (const code of hits.keys()) colors[code] = "#497fa6";
        map.series.regions[0].setAttributes(colors);
      }
    } catch {
      document.getElementById("visitor-period").textContent = "Live counts unavailable · ";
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
