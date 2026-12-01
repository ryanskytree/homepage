---
permalink: /
title: "About"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

## Biography

I am **Xuling Zhang**, an Algorithm Engineer at 360 Company, with a profound interest in **Multimodal Large Language Models, Multi-Agent Collaboration, and World Models**. My research expertise spans various domains including Graph Machine Learning, Continual Learning, and AI Security, focusing on developing efficient, scalable, and interpretable learning systems.

My academic journey includes pursuing a Master of Computer Science at Universiti Sains Malaysia (USM). I had the privilege of being a visiting student at Shenzhen Institute of Advanced Technology, Chinese Academy of Sciences, mentored by <a href="https://minyang.me/">Prof. Min Yang</a> and <a href="https://www.xinhai.co/">Prof. Minghuan Tan</a>. Additionally, I gained valuable experience as an intern at The Hong Kong University of Science and Technology (Guangzhou) under the guidance of <a href="https://yangmenglinsite.github.io/">Prof. Menglin Yang</a>. My work has been published in leading conferences such as ICASSP and ICML.

Feel free to reach out to me at <a href="mailto:xling.zhang@outlook.com">xling.zhang@outlook.com</a>.

---

## Selected Publications

<ul>
{% assign recent_publications = site.publications | sort: "date" | reverse %}
{% for publication in recent_publications limit: 3 %}
  {% assign publication_url = publication.link | default: publication.url %}
  {% unless publication.link %}
    {% assign publication_url = publication_url | relative_url %}
  {% endunless %}
  <li><a href="{{ publication_url | escape }}">{{ publication.title | escape }}</a> · {{ publication.venue | escape }}</li>
{% endfor %}
</ul>

[View all publications]({{ '/publications/' | relative_url }})

---

# Research Interests

*   Continual Learning
*   Continual Graph Learning
*   Graph Neural Networks (GNNs)
*   Graph Diffusion Models
*   Dynamic Graph Learning
*   AI Security
*   Endpoint Detection and Response (EDR)
*   Multimodal Large Language Models
*   Explainable AI
*   Retrieval-Augmented Intelligence

---

# Timeline

<div class="timeline">
  <div class="timeline-item">
    <div class="timeline-date">Aug 2025 – Present</div>
    <div class="timeline-content">
      <img class="timeline-logo" src="/homepage/images/logos/360_logo.png" alt="360 Company Logo">
      <span>360 Company</span> - Algorithm Engineer
    </div>
  </div>

  <div class="timeline-item">
    <div class="timeline-date">Feb 2025 – Jun 2025</div>
    <div class="timeline-content">
      <img class="timeline-logo" src="/homepage/images/logos/sf_tech_logo.png" alt="SF Technology Logo">
      <span>SF Technology</span> - AI Engineer Intern
    </div>
  </div>

  <div class="timeline-item">
    <div class="timeline-date">Jan 2025 – Aug 2025</div>
    <div class="timeline-content">
      <img class="timeline-logo" src="/homepage/images/logos/hkust_gz_logo.svg" alt="HKUST (Guangzhou) Logo">
      <span>Hong Kong University of Science and Technology (Guangzhou)</span> - Research Assistant
    </div>
  </div>

  <div class="timeline-item">
    <div class="timeline-date">Dec 2024 – Jun 2025</div>
    <div class="timeline-content">
      <img class="timeline-logo" src="/homepage/images/logos/siat_cas_logo.png" alt="SIAT CAS Logo">
      <span>Shenzhen Institute of Advanced Technology, Chinese Academy of Sciences</span> - Research Collaborator
    </div>
  </div>

  <div class="timeline-item">
    <div class="timeline-date">Jun 2024 – Dec 2024</div>
    <div class="timeline-content">
      <img class="timeline-logo" src="/homepage/images/logos/lazada_logo.png" alt="Lazada Logo">
      <span>Lazada</span> - Data Mining & Recommendation Intern
    </div>
  </div>

  <div class="timeline-item">
    <div class="timeline-date">Oct 2023 – Mar 2025</div>
    <div class="timeline-content">
      <img class="timeline-logo" src="/homepage/images/logos/usm_logo.png" alt="USM Logo">
      <span>Universiti Sains Malaysia (USM)</span> - Master of Computer Science
    </div>
  </div>

  <div class="timeline-item">
    <div class="timeline-date">Sep 2018 – Jun 2022</div>
    <div class="timeline-content">
      <img class="timeline-logo" src="/homepage/images/logos/yit_logo.png" alt="Yingkou Institute of Technology Logo">
      <span>Yingkou Institute of Technology</span> - Bachelor of Intelligent Science and Technology
    </div>
  </div>
</div>