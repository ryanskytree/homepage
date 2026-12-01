---
layout: archive
title: "Xuling Zhang's CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

<style>
.cv-entry {
  display: flex;
  align-items: flex-start;
  gap: 1.2rem;
  margin-bottom: 1.5rem;
}

.cv-entry-logo {
  flex-shrink: 0;
  width: 64px;
  height: 64px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.cv-entry-logo img {
  max-width: 64px;
  max-height: 64px;
  object-fit: contain;
  border-radius: 8px;
}

.cv-entry-content {
  flex: 1;
}

.cv-entry-content h2 {
  margin-top: 0;
  margin-bottom: 0.3rem;
}

.cv-education {
  border-bottom: 1px solid var(--global-border-color, #e1e4e8);
}

.cv-education summary {
  display: grid;
  grid-template-columns: 2.75rem minmax(0, 1fr) auto;
  align-items: center;
  gap: 0.75rem;
  padding: 0.75rem 0;
  cursor: pointer;
  list-style: none;
}

.cv-education summary::-webkit-details-marker {
  display: none;
}

.cv-education summary::after {
  content: "";
  width: 0.45rem;
  height: 0.45rem;
  margin: 0 0.35rem 0 0.15rem;
  border-inline-end: 2px solid;
  border-block-end: 2px solid;
  transform: rotate(45deg);
}

.cv-education[open] summary::after {
  transform: rotate(225deg);
}

.cv-education summary img {
  width: 2.75rem;
  height: 2.75rem;
  object-fit: contain;
}

.cv-education-name {
  display: block;
}

.cv-education-meta {
  display: flex;
  flex-wrap: wrap;
  gap: 0.15rem 0.85rem;
  font-size: 0.875em;
}

.cv-education-body {
  padding: 0 0 0.75rem 3.5rem;
}

.cv-education-body p {
  margin: 0 0 0.35rem;
}

@media (max-width: 600px) {
  .cv-entry {
    flex-direction: column;
    align-items: center;
    text-align: center;
  }
  .cv-entry-logo {
    margin-bottom: 0.5rem;
  }
}

/* Custom CV right-side TOC */
.cv-page-anchor {
  position: absolute;
  top: 0;
}

.cv-toc-right {
  position: fixed;
  top: 96px;
  right: 24px;
  width: 220px;
  max-height: calc(100vh - 120px);
  overflow-y: auto;
  background: var(--global-bg-color, #fff);
  border: 1px solid var(--global-border-color, #e1e4e8);
  border-radius: 12px;
  padding: 1rem;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
  z-index: 1000;
}

.cv-toc-right h4 {
  margin: 0 0 0.8rem 0;
  font-size: 1rem;
  color: var(--global-text-color, #333);
}

.cv-toc-right .toc-icon {
  width: 1.2rem;
  text-align: center;
  margin-right: 0.45rem;
  color: #8b7d73;
}

.cv-publication-list .publication-card__poster {
  display: none;
}

.cv-publication-list .publication-card__meta {
  margin-bottom: 0.25rem;
}

.cv-toc-right ul {
  list-style: none;
  margin: 0;
  padding: 0;
}

.cv-toc-right li {
  margin: 0 0 0.35rem 0;
}

.cv-toc-right a,
.cv-back-to-top {
  display: block;
  width: 100%;
  color: var(--global-text-color, #555);
  text-decoration: none;
  padding: 0.45rem 0.7rem;
  border-radius: 8px;
  border-left: 3px solid transparent;
  transition: all 0.25s ease;
  box-sizing: border-box;
}

.cv-toc-right a:hover,
.cv-back-to-top:hover {
  color: var(--global-link-color, #0366d6);
  background: rgba(3, 102, 214, 0.06);
}

.cv-toc-right a.active {
  color: var(--global-link-color, #0366d6);
  background: rgba(3, 102, 214, 0.10);
  border-left-color: var(--global-link-color, #0366d6);
  font-weight: 600;
}

.cv-toc-divider {
  height: 1px;
  margin: 0.9rem 0;
  background: var(--global-border-color, #e1e4e8);
}

.cv-back-to-top {
  font-weight: 600;
}

@media (max-width: 1400px) {
  .cv-toc-right {
    right: 12px;
    width: 200px;
  }
}

@media (max-width: 1200px) {
  .cv-toc-right {
    display: none;
  }
}
</style>

<div id="cv-top" class="cv-page-anchor"></div>

<nav class="cv-toc-right" id="cv-toc">
  <h4>Contents</h4>
  <ul>
    <li><a href="#education"><span class="toc-icon">🎓</span>Education</a></li>
    <li><a href="#work-experience"><span class="toc-icon">💼</span>Work Experience</a></li>
    <li><a href="#research-experience"><span class="toc-icon">🔬</span>Research Experience</a></li>
    <li><a href="#technical-skills"><span class="toc-icon">🛠️</span>Technical Skills</a></li>
    <li><a href="#awards-and-honors"><span class="toc-icon">🏆</span>Awards and Honors</a></li>
    <li><a href="#academic-vision"><span class="toc-icon">🌍</span>Academic Vision</a></li>
    <li><a href="#publications"><span class="toc-icon">📚</span>Publications</a></li>
  </ul>
  <div class="cv-toc-divider"></div>
  <a href="#cv-top" class="cv-back-to-top">↑ Back to Top</a>
</nav>

# Education

<details class="cv-education">
  <summary>
    <img src="{{ base_path }}/images/logos/usm_logo.png" alt="">
    <span>
      <strong class="cv-education-name">Universiti Sains Malaysia (USM)</strong>
      <span class="cv-education-meta">
        <span>GPA 3.3 / 4.0</span>
        <span><time datetime="2023-10">Oct 2023</time> – <time datetime="2025-03">Mar 2025</time></span>
      </span>
    </span>
  </summary>
  <div class="cv-education-body">
    <p><strong>Master of Computer Science</strong></p>
    <p><strong>Relevant Courses</strong> · Deep Learning, Multimodal Learning, Internet of Things, Algorithm Design</p>
  </div>
</details>

<details class="cv-education">
  <summary>
    <img src="{{ base_path }}/images/logos/yit_logo.png" alt="">
    <span>
      <strong class="cv-education-name">Yingkou Institute of Technology</strong>
      <span class="cv-education-meta">
        <span>GPA 3.2 / 4.0</span>
        <span><time datetime="2018-09">Sep 2018</time> – <time datetime="2022-06">Jun 2022</time></span>
      </span>
    </span>
  </summary>
  <div class="cv-education-body">
    <p><strong>Bachelor of Intelligent Science and Technology</strong></p>
    <p><strong>Honors</strong> · Outstanding Graduate</p>
    <p><strong>Relevant Courses</strong> · Machine Learning, Data Mining, Big Data Analytics, Data Visualization</p>
  </div>
</details>

---

# Work Experience

<div class="cv-entry">
  <div class="cv-entry-logo">
    <img src="{{ base_path }}/images/logos/360_logo.png" alt="360 Logo">
  </div>
  <div class="cv-entry-content">
    <h2>360 Digital Security Group</h2>
    <p><strong>Large Model Algorithm Engineer</strong></p>
    <p>Aug 2025 – Present</p>
    <h3>WatchLog (EDR Log Security Analysis Framework) <span class="venue-chip">ICML 2026</span> <span class="oral-chip">Regular</span></h3>
    <p><time datetime="2025-08">Aug 2025</time> – <time datetime="2025-12">Dec 2025</time></p>
    <ul>
      <li>Proposed and developed <strong>WatchLog</strong>, a multimodal LLM framework that transforms ultra-long EDR log sequences (up to 1M tokens) into video-like structures for efficient and interpretable event reasoning.</li>
      <li>Designed a novel <code>kvEmbedding</code> layer to encode key-value log events into image tensors, and applied temporal cross-attention to compress long sequences into fixed-length representations, significantly reducing computational overhead.</li>
      <li>Implemented a three-stage training pipeline (image-event alignment, video-log alignment, and supervised fine-tuning) to simultaneously output threat categories and natural language reasoning traces.</li>
      <li>Achieved <strong>99.8% binary classification accuracy</strong> and <strong>100% recall</strong> on the custom EDR8M-20R dataset, outperforming traditional methods and fine-tuned LLMs.</li>
      <li>Reduced inference latency by <strong>over 200x</strong> (first-token latency of 1.11s) and GPU memory usage by <strong>50.6%</strong> (48.6GB for 1024K tokens) compared to Qwen2.5-7B, enabling single-GPU processing of million-token logs.</li>
    </ul>
    <h3>PSIFrame (Self-Evolving LLM Multi-Agent Framework)</h3>
    <p><time datetime="2025-11">Nov 2025</time> – <time datetime="2026-04">Apr 2026</time></p>
    <ul>
      <li>Developed <strong>PSIFrame</strong>, a self-evolving multi-agent framework designed to overcome the limitations of static workflows and flat tool selection in dynamic, open-world environments.</li>
      <li>Constructed a hierarchical Taxonomy Graph for tool organization, enabling top-down, task-aware routing through functional and executable agents.</li>
      <li>Integrated Monte Carlo Tree Search (MCTS) with an adversarial debate module for adaptive planning, execution, and dynamic backtracking based on environmental feedback.</li>
      <li>Improved tool retrieval <strong>NDCG@10 by 21.3%</strong> and <strong>Recall@10 by 19.8%</strong> on the MetaTool dataset, while <strong>reducing token consumption by ~50%</strong>.</li>
      <li>Achieved an <strong>80.0% task success rate</strong> on a custom open-world multi-agent benchmark (BenchVerse), significantly outperforming baselines like MetaAgent (68.0%).</li>
    </ul>
    <h3>NDR Large Model Distillation</h3>
    <p><time datetime="2026-04">Apr 2026</time> – <time datetime="2026-10">Oct 2026</time></p>
    <ul>
      <li>Fine-tuned <strong>Qwen3-14B</strong> with LLaMA-Factory in a CoE architecture for network detection and response (NDR) alert triage.</li>
      <li>Structured model outputs around HTTP request and response evidence and a three-class verdict: successful attack, unsuccessful attempt, or false positive.</li>
      <li>Used class-level confusion analysis to review underrepresented verdicts and separated examples with sufficient evidence from ambiguous cases before selecting training candidates.</li>
      <li>In a November 2026 follow-up, identified <strong>65 training candidates from 1,365 targeted reviews</strong>. On the full 10,000-alert set, agreement with the original labels was <strong>77.93%</strong> in review v4 versus <strong>73.80%</strong> in v3, including provisional verdicts.</li>
    </ul>
    <h3>EDR Log Analysis Skills</h3>
    <p><time datetime="2026-09">Sep 2026</time> – <time datetime="2026-10">Oct 2026</time></p>
    <ul>
      <li>Developed a reusable agent skill for endpoint detection and response (EDR) log triage, producing benign or malicious verdicts with supporting event evidence.</li>
      <li>Standardized evidence reporting so reviewers could trace each verdict back to the underlying endpoint events.</li>
      <li>Benchmarked <strong>Claude Code and Codex</strong> with three base models (GLM52, DSv4Pro, and DSv41Flash) on the same <strong>200-sample evaluation set</strong>, comparing missed detections, false positives, and runtime.</li>
      <li>Achieved <strong>99.0% accuracy</strong> and <strong>98.0% malicious-event recall</strong> with Claude Code and DSv41Flash, the highest-accuracy pairing in the benchmark. Framework rankings varied with the base model.</li>
    </ul>
    <h3>SkillSafe</h3>
    <p><time datetime="2026-10">Oct 2026</time> – Present</p>
    <ul>
      <li>Developing a model that classifies the severity of security risks in agent skills from structured reports.</li>
      <li>Fine-tuning <strong>Qwen3.5-2B and Qwen3.5-4B</strong> with supervised LoRA training and refining labels at adjacent severity boundaries. Evaluating binary risk detection and five-level severity classification separately.</li>
      <li>Compared an AWQ-quantized merged model with an RTN-quantized base that can serve multiple LoRA adapters. Benchmarked the 4B RTN base and BF16 baseline with the same adapter.</li>
      <li>On the same <strong>914-example validation set</strong>, RTN versus BF16 reached <strong>84.14% vs. 83.92%</strong> five-class accuracy and <strong>93.11% vs. 93.22%</strong> binary accuracy. Output throughput was <strong>485 vs. 535 tokens/s</strong>.</li>
    </ul>
  </div>
</div>

---

<div class="cv-entry">
  <div class="cv-entry-logo">
    <img src="{{ base_path }}/images/logos/sf_tech_logo.png" alt="SF Technology Logo">
  </div>
  <div class="cv-entry-content">
    <h2>SF Technology</h2>
    <p><strong>AI Engineer Intern</strong></p>
    <p>Feb 2025 – Jun 2025</p>
    <h3>Project</h3>
    <p>Multimodal Financial Shared-Service LLM System</p>
    <p><strong>Technologies</strong> · Qwen, LoRA, SFT, OCR, YOLOv5, PyTorch</p>
    <h3>Contributions</h3>
    <ul>
      <li>Fine-tuned multimodal LLMs (e.g., Qwen-VL, LLaVA) using LoRA and SFT for logistics and financial document understanding, improving information extraction accuracy from 85% to 96%.</li>
      <li>Built and optimized OCR pipelines using YOLOv5 and CRNN for complex invoice and receipt parsing, increasing parsing precision by 15% and reducing processing time per document by 40%.</li>
      <li>Applied object detection models for automated cargo verification and anomaly detection, enhancing the robust performance of the vision system under varying lighting conditions.</li>
      <li>Integrated multimodal reasoning capabilities into financial shared-service workflows, reducing manual verification workload by 60%.</li>
    </ul>
  </div>
</div>

---

<div class="cv-entry">
  <div class="cv-entry-logo">
    <img src="{{ base_path }}/images/logos/lazada_logo.png" alt="Lazada Logo">
  </div>
  <div class="cv-entry-content">
    <h2>Lazada</h2>
    <p><strong>Data Mining & Recommendation Intern</strong></p>
    <p>Jun 2024 – Dec 2024</p>
    <p><strong>Technologies</strong> · PCA, LDA, SVM, KNN, XGBoost, Collaborative Filtering</p>
    <h3>Contributions</h3>
    <ul>
      <li>Conducted deep-dive CTR and CVR analysis on user behavior data to identify key features driving user engagement and conversion.</li>
      <li>Built and deployed robust recommendation and ranking models using XGBoost and LightGBM, improving overall CTR by 12% and CVR by 8%.</li>
      <li>Implemented collaborative filtering algorithms (UserCF, ItemCF) and matrix factorization techniques (SVD, NMF) to alleviate the cold-start problem, increasing recommendation coverage by 20%.</li>
      <li>Applied Learning-to-Rank (L2R) techniques to optimize the ranking phase of the recommendation pipeline, yielding a 5% improvement in NDCG@10.</li>
    </ul>
  </div>
</div>

---

# Research Experience

<div class="cv-entry">
  <div class="cv-entry-logo">
    <img src="{{ base_path }}/images/logos/hkust_gz_logo.svg" alt="HKUST(GZ) Logo">
  </div>
  <div class="cv-entry-content">
    <h2>Hong Kong University of Science and Technology (Guangzhou)</h2>
    <p><strong>Research Assistant</strong></p>
    <p>Jan 2025 – Aug 2025</p>
    <h3>Topic</h3>
    <p>Replay-Free Continual Graph Learning</p>
    <h3>Research Problem</h3>
    <p>Graph neural networks suffer from catastrophic forgetting when new classes or tasks arrive continuously.</p>
    <h3>Contributions</h3>
    <ul>
      <li>Designed an analytic learning framework for continual graph learning.</li>
      <li>Eliminated replay buffers to preserve privacy and reduce storage cost.</li>
      <li>Developed recursive least squares based memory updates.</li>
      <li>Constructed recursive correlation memory matrices for stable knowledge retention.</li>
      <li>Improved training efficiency while maintaining competitive performance.</li>
    </ul>
    <h3>Representative Work</h3>
    <p>AL-GNN: Privacy-Preserving and Replay-Free Continual Graph Learning via Analytic Learning</p>
  </div>
</div>

---

<div class="cv-entry">
  <div class="cv-entry-logo">
    <img src="{{ base_path }}/images/logos/siat_cas_logo.png" alt="SIAT CAS Logo">
  </div>
  <div class="cv-entry-content">
    <h2>Shenzhen Institute of Advanced Technology, Chinese Academy of Sciences</h2>
    <p><strong>Research Collaborator</strong></p>
    <p>Dec 2024 – Jun 2025</p>
    <h3>Topic</h3>
    <p>Multimodal Large Language Model Alignment</p>
    <h3>Research Problem</h3>
    <p>Existing multimodal foundation models show weak generalization on scientific and chemical reasoning tasks.</p>
    <h3>Contributions</h3>
    <ul>
      <li>Built a benchmark covering eight multimodal chemistry tasks.</li>
      <li>Investigated DPO and GRPO based multimodal alignment strategies.</li>
      <li>Improved cross-modal consistency through balanced optimization.</li>
      <li>Enhanced transferability across heterogeneous reasoning tasks.</li>
    </ul>
  </div>
</div>

---

# Technical Skills

**Programming Languages** · Python, C++, SQL

**Frameworks** · PyTorch, PyTorch Geometric, DGL, Scikit-Learn

**Research Areas** · Graph Neural Networks, Continual Learning, Large Language Models, Multimodal Learning, AI Security

**Tools** · Linux, Git, LaTeX, Docker, LlamaFactory

---

# Awards and Honors

## Research

* ICASSP 2026 Oral Paper

## Competitions

* Challenge Cup Liaoning Provincial Silver Award
* China Computer Design Competition National Third Prize
* ACM Provincial Bronze Medal
* Blue Bridge Cup National Award

## Scholarships

* National Encouragement Scholarship (Three Times)

## Honors

* Outstanding Graduate
* Outstanding Communist Youth League Member

---

# Academic Vision

* Multimodal Large Language Models
* Multi-Agent Collaboration
* Continual Learning
* Graph Learning
* AI Security

---

# Publications
======
  <div class="cv-publication-list"><ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul></div>

<script>
document.addEventListener('DOMContentLoaded', function() {
  // Smooth scrolling for TOC links
  var tocLinks = document.querySelectorAll('.cv-toc-right a[href^="#"]');
  tocLinks.forEach(function(link) {
    link.addEventListener('click', function(e) {
      e.preventDefault();
      var targetId = this.getAttribute('href').substring(1);
      var target = document.getElementById(targetId);
      if (target) {
        target.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    });
  });

  // Highlight current section in TOC on scroll
  var sections = [];
  tocLinks.forEach(function(link) {
    var id = link.getAttribute('href').substring(1);
    var el = document.getElementById(id);
    if (el) sections.push({ id: id, el: el, link: link });
  });

  function updateActive() {
    var scrollPos = window.scrollY + 120;
    var current = null;
    for (var i = 0; i < sections.length; i++) {
      if (sections[i].el.offsetTop <= scrollPos) {
        current = sections[i];
      }
    }
    tocLinks.forEach(function(l) { l.classList.remove('active'); });
    if (current) current.link.classList.add('active');
  }

  window.addEventListener('scroll', updateActive);
  updateActive();
});
</script>
