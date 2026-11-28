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

Hi, I'm Chi Gui. I am a Ph.D. student in Computer Science at Northwestern University, advised by Prof. [Manling Li](https://limanling.github.io/).

I study how to evaluate and improve AI agents. Most of my current work measures what general-purpose AI agents can do with robots in simulation: whether an agent can read a robot's interface, write and train control programs for it, and get better from one attempt to the next. All of this work is open academic research on public benchmarks and simulators. I am also interested in how AI-generated content affects people's work, in particular how unnecessary content and poor organization change editing effort, work quality, and user experience.

Previously, I completed my M.S. in Computer Science at the University of Illinois Urbana-Champaign, advised by Prof. [Vikram Adve](https://vikram.cs.illinois.edu/). Before that, I received my B.S. in Computer Science and Engineering from the Chinese University of Hong Kong, Shenzhen, where I was mentored by Prof. [Benyou Wang](https://wabyking.github.io/old.html).

<!-- # 🔬 Research

My research aims to build **grounded and generalizable agents** that learn from
continuous interaction with the world. I focus on how reinforcement learning can
shape reasoning behaviors for reliable long-horizon decision-making. My interests
include:

- **Reasoning-Centric RL 🧠**: Eliciting robust reasoning through
  multi-turn and long-horizon reinforcement learning.
- **Interactive Agents 🔍**: Enabling agents to actively seek information and decide
  when to ask, reason, or act under incomplete inputs.
- **Multi-Agent Learning 🤝**: Studying RL for collaborative multi-agent settings. -->


# 🚀 Current Projects

- **[Embodied Olympics](http://www.mll.lab.northwestern.edu/embodied-agent-olympics/)**: a benchmark in which AI agents act as engineers for simulated robots that play sports. Each agent writes and tunes the control program for its robot, then the programs compete in matches such as soccer, table tennis, and badminton. We use it to study how well agents build working robot skills and how much they improve over a series of matches.

- **[Embodied First Exam](https://embodied-first-exam.ai/)** ([arXiv:2611.12177](https://arxiv.org/abs/2611.12177)): an agentic robotics benchmark that tests coding agents on 1,156 robot tasks in 35 suites with 47 robots. An agent may control the robot directly, write code, or train a policy.

# 📝 Publications 
\* indicates equal contribution.

- [“Embodied First Exam”](https://arxiv.org/abs/2611.12177), Kangrui Wang, Qineng Wang, Changhe Chen, Pingyue Zhang, **Chi Gui**, Feishi Wang, Canyu Chen, Wenli Xiao, Xiaoyu Huang, Tonghe Zhang, Linjie Li, Zihan Wang, Minyeong Kim, Yiyou Sun, Mingkai Deng, Jinyu Hou, Qi Zhu, Han Liu, Eric P. Xing, Huaxiu Yao, Zhiwen Fan, Yuejiang Liu, Dawn Song, Pieter Abbeel, Li Fei-Fei, Jiajun Wu, Yuke Zhu, Guanya Shi, Ruohan Zhang, Manling Li, arXiv preprint, 2026

- [“AgriManager: A Framework and Benchmark for LLM-RL Generalization in Agricultural Management”](https://agrimanager-framework.github.io/), **Chi Gui**, Junwen Zheng, Ritwik Nigam, Qianlan Yang, Meagan Lang, Vardhan Dongre, Jeremiah Barr, Yu-Xiong Wang, Vikram Adve, NeurIPS, 2026

- [“RAGEN-2: Reasoning Collapse in Agentic RL”](https://arxiv.org/abs/2604.06268), Zihan Wang *, **Chi Gui** *, Xing Jin *, Qineng Wang *, Licheng Liu *, Kangrui Wang, Shiqi Chen, Linjie Li, Zhengyuan Yang, Pingyue Zhang, Yiping Lu, Jiajun Wu, Li Fei-Fei, Lijuan Wang, Yejin Choi, Manling Li, ICML, 2026 (**Oral**)

- [“MIRAGE: A Benchmark for Multimodal Information-Seeking and Reasoning in Agricultural Expert-Guided Conversations”](https://arxiv.org/abs/2506.20100), Vardhan Dongre *, **Chi Gui** *, Shubham Garg, Hooshang Nayyeri, Gokhan Tur, Dilek Hakkani-Tür, Vikram S. Adve, NeurIPS Datasets & Benchmarks Track, 2025

- [“COD, Towards an Interpretable and Controllable Medical Agent using Chain of Diagnosis”](https://arxiv.org/abs/2407.13301), Junying Chen *, **Chi Gui** *, Anningzhe Gao, Ke Ji, Xidong Wang, Xiang Wan, Benyou Wang, ACL Findings, 2025
  
- [“HuatuoGPT-Vision, Towards Injecting Medical Visual Knowledge into Multimodal LLMs at Scale”](https://arxiv.org/abs/2406.19280), Junying Chen, **Chi Gui**, Anningzhe Gao, Shunian Chen, Guiming Hardy Chen, Xidong Wang, Ruifei Zhang, Zhenyang Cai, Ke Ji, Guangjun Yu, Xiang Wan, Benyou Wang, Proceeding of EMNLP, 2024

- [“Joint Optimization of Speaker Extraction and Diarization”](https://drive.google.com/file/d/10RNzRyDHseDmn73n-YiQn1zLFi9ueX17/view), Junyi Ao, **Chi Gui**, Meng Ge, Jingru Lin, Shuai Wang, Haizhou Li, Proceeding of National Conference on Man-Machine Speech Communication, 2023

# 📖 Education

* **2026.09 - present**, Ph.D. in Computer Science, Northwestern University.
* **2024.08 - 2026.05**, M.S. in Computer Science, University of Illinois Urbana-Champaign.
* **2020.09 - 2024.05**, B.S. in Computer Science and Engineering, The Chinese University of Hong Kong, Shenzhen.
