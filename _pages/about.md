---
permalink: /
title: ""
excerpt: ""
author_profile: false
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

<div class="intro">
<img class="intro-photo" src="{{ site.author.avatar }}" alt="Portrait of Chi Gui">
<div class="intro-body" markdown="1">
<h1 class="intro-name">Chi Gui <span class="intro-name-zh">桂驰</span></h1>
<p class="intro-role">Ph.D. student, Computer Science, Northwestern University</p>

I am a Ph.D. student in Computer Science at Northwestern University, advised by Prof. [Manling Li](https://limanling.github.io/).

I study how to evaluate and improve AI agents. Most of my current work measures what general-purpose AI agents can do with robots in simulation: whether an agent can read a robot's interface, write and train control programs for it, and get better from one attempt to the next. All of this work is open academic research on public benchmarks and simulators. I am also interested in how AI-generated content affects people's work, in particular how unnecessary content and poor organization change editing effort, work quality, and user experience.

Before Northwestern, I completed my M.S. in Computer Science at the University of Illinois Urbana-Champaign, advised by Prof. [Vikram Adve](https://vikram.cs.illinois.edu/), and my B.S. in Computer Science and Engineering at the Chinese University of Hong Kong, Shenzhen, where I was mentored by Prof. [Benyou Wang](https://wabyking.github.io/old.html).

<div class="btn-row intro-links">
<a class="link-btn" href="mailto:{{ site.author.email }}"><i class="fas fa-envelope" aria-hidden="true"></i> Email</a>
<a class="link-btn" href="{{ site.author.googlescholar }}"><i class="fas fa-graduation-cap" aria-hidden="true"></i> Google Scholar</a>
<a class="link-btn" href="https://github.com/{{ site.author.github }}"><i class="fab fa-github" aria-hidden="true"></i> GitHub</a>
</div>
</div>
</div>

# News {#news}

{% include news.html %}

# Current Projects {#projects}

{% include project-cards.html %}

# Publications {#publications}

{% include publication-cards.html %}

# Education {#education}

<ul class="edu-list">
<li><span class="edu-years">2026.09 – present</span><span class="edu-text"><strong>Ph.D. in Computer Science</strong>, Northwestern University. Advisor: Prof. Manling Li.</span></li>
<li><span class="edu-years">2024.08 – 2026.05</span><span class="edu-text"><strong>M.S. in Computer Science</strong>, University of Illinois Urbana-Champaign. Advisor: Prof. Vikram Adve.</span></li>
<li><span class="edu-years">2020.09 – 2024.05</span><span class="edu-text"><strong>B.S. in Computer Science and Engineering</strong>, The Chinese University of Hong Kong, Shenzhen. Mentor: Prof. Benyou Wang.</span></li>
</ul>
