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

.cv-project-label {
  margin: 0.75rem 0 0.25rem;
}

.cv-project-label + p,
.cv-project-label + ul {
  margin-top: 0;
}

.cv-education {
  display: grid;
  grid-template-columns: 2.75rem minmax(0, 1fr);
  align-items: start;
  gap: 0.75rem;
  padding: 0.65rem 0;
  border-bottom: 1px solid var(--global-border-color, #e1e4e8);
}

.cv-education img {
  width: 2.75rem;
  height: 2.75rem;
  object-fit: contain;
}

.cv-education-heading {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 0.15rem 0.75rem;
}

.cv-education-name {
  margin: 0;
  font-size: 1em;
}

.cv-education-meta {
  font-size: 0.875em;
  white-space: nowrap;
}

.cv-education p {
  margin: 0.25rem 0 0;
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

<div class="cv-education">
  <img src="{{ base_path }}/images/logos/usm_logo.png" alt="">
  <div>
    <div class="cv-education-heading">
      <h2 class="cv-education-name">Universiti Sains Malaysia (USM)</h2>
      <span class="cv-education-meta">GPA 3.3 / 4.0</span>
      <span class="cv-education-meta"><time datetime="2023-10">Oct 2023</time> – <time datetime="2025-03">Mar 2025</time></span>
    </div>
    <p><strong>Master of Computer Science</strong></p>
    <p><strong>Relevant Courses</strong> · Deep Learning, Multimodal Learning, Internet of Things, Algorithm Design</p>
  </div>
</div>

<div class="cv-education">
  <img src="{{ base_path }}/images/logos/yit_logo.png" alt="">
  <div>
    <div class="cv-education-heading">
      <h2 class="cv-education-name">Yingkou Institute of Technology</h2>
      <span class="cv-education-meta">GPA 3.2 / 4.0</span>
      <span class="cv-education-meta"><time datetime="2018-09">Sep 2018</time> – <time datetime="2022-06">Jun 2022</time></span>
    </div>
    <p><strong>Bachelor of Intelligent Science and Technology</strong></p>
    <p><strong>Relevant Courses</strong> · Machine Learning, Data Mining, Big Data Analytics, Data Visualization</p>
    <p><strong>Honors</strong> · Outstanding Graduate</p>
  </div>
</div>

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
    <h4 class="cv-project-label">Project Background</h4>
    <p>Long endpoint detection and response (EDR) logs are costly to analyze and make it difficult to trace a security verdict back to specific events. WatchLog classifies threats and explains its decisions on sequences of up to one million tokens.</p>
    <h4 class="cv-project-label">Solution</h4>
    <ul>
      <li>Designed a <code>kvEmbedding</code> layer to encode key–value events as image tensors, then used temporal cross-attention to compress the resulting video-like sequences into fixed-length representations.</li>
      <li>Trained the model in three stages: image–event alignment, video–log alignment, and supervised fine-tuning for threat classification and natural-language explanations.</li>
    </ul>
    <h4 class="cv-project-label">Results</h4>
    <ul>
      <li>Reached <strong>99.8% binary classification accuracy</strong> and <strong>100% recall</strong> on EDR8M-20R, outperforming traditional methods and fine-tuned LLM baselines.</li>
      <li>Compared with Qwen2.5-7B, achieved <strong>over 200× lower first-token latency</strong> (1.11 s) and used <strong>50.6% less GPU memory</strong> (48.6 GB for 1,024K tokens), enabling single-GPU processing of million-token logs.</li>
    </ul>
    <h3>PSIFrame (Self-Evolving LLM Multi-Agent Framework)</h3>
    <p><time datetime="2025-11">Nov 2025</time> – <time datetime="2026-04">Apr 2026</time></p>
    <h4 class="cv-project-label">Project Background</h4>
    <p>Static workflows and flat tool selection make it hard for agents to adapt when tasks or environments change. PSIFrame routes tasks to relevant tools and revises plans as execution feedback arrives.</p>
    <h4 class="cv-project-label">Solution</h4>
    <ul>
      <li>Built a hierarchical taxonomy graph for tools so agents can route tasks from functional categories down to executable tools.</li>
      <li>Combined Monte Carlo Tree Search (MCTS) with an adversarial debate module to guide planning and backtrack when execution feedback calls for a different approach.</li>
    </ul>
    <h4 class="cv-project-label">Results</h4>
    <ul>
      <li>On MetaTool, improved <strong>NDCG@10 by 21.3%</strong> and <strong>Recall@10 by 19.8%</strong>, while reducing token consumption by <strong>about 50%</strong>.</li>
      <li>On the BenchVerse open-world benchmark, achieved an <strong>80.0% task success rate</strong> versus <strong>68.0%</strong> for MetaAgent.</li>
    </ul>
    <h3>NDR Large Model Distillation</h3>
    <p><time datetime="2026-04">Apr 2026</time> – <time datetime="2026-10">Oct 2026</time></p>
    <h4 class="cv-project-label">Project Background</h4>
    <p>Network detection and response (NDR) alerts require analysts to determine whether an attack succeeded, failed, or was a false positive. The model uses HTTP request and response evidence to produce a structured explanation and verdict.</p>
    <h4 class="cv-project-label">Solution</h4>
    <ul>
      <li>Used <strong>DeepSeek and GPT</strong> to annotate alerts with evidence-based reasoning and final verdicts. Reviewed class-level errors and separated examples with sufficient evidence from ambiguous cases.</li>
      <li>Fine-tuned <strong>Qwen3.5-9B</strong> with LoRA in LLaMA-Factory on reasoning-annotated examples, training it to produce structured request analysis, response analysis, and a three-class verdict.</li>
    </ul>
    <h4 class="cv-project-label">Results</h4>
    <ul>
      <li>The latest fine-tuned model achieved <strong>91.13% three-class accuracy</strong> on a test set of <strong>approximately 10,000 alerts</strong>.</li>
    </ul>
    <h3>EDR Log Analysis Skills</h3>
    <p><time datetime="2026-09">Sep 2026</time> – <time datetime="2026-10">Oct 2026</time></p>
    <h4 class="cv-project-label">Project Background</h4>
    <p>EDR triage requires analysts to determine whether endpoint activity is benign or malicious and to verify the evidence behind each verdict. This project packages that process as a reusable agent skill.</p>
    <h4 class="cv-project-label">Solution</h4>
    <ul>
      <li>Standardized event analysis and evidence reporting so reviewers could trace each verdict back to the underlying endpoint events.</li>
      <li>Benchmarked <strong>Claude Code and Codex</strong> with GLM52, DSv4Pro, and DSv41Flash on the same <strong>200-sample evaluation set</strong>, comparing missed detections, false positives, and runtime.</li>
    </ul>
    <h4 class="cv-project-label">Results</h4>
    <ul>
      <li>Claude Code with DSv41Flash achieved the highest accuracy, at <strong>99.0%</strong>, with <strong>98.0% recall</strong> for malicious activity. Framework rankings varied by base model.</li>
    </ul>
    <h3>SkillSafe</h3>
    <p><time datetime="2026-10">Oct 2026</time> – Present</p>
    <h4 class="cv-project-label">Project Background</h4>
    <p>Agent skills need security review before use. SkillSafe analyzes structured reports to detect risks and assign a severity level, supporting both binary screening and five-level classification.</p>
    <h4 class="cv-project-label">Solution</h4>
    <ul>
      <li>Fine-tuned <strong>Qwen3.5-2B and Qwen3.5-4B</strong> with supervised LoRA training and refined annotations at adjacent severity boundaries.</li>
      <li>Compared a merged AWQ-quantized model with a shared RTN-quantized base that supports multiple LoRA adapters. Evaluated the 4B RTN and BF16 bases with the same adapter and validation set.</li>
    </ul>
    <h4 class="cv-project-label">Results</h4>
    <ul>
      <li>On <strong>914 validation examples</strong>, RTN versus BF16 reached <strong>84.14% vs. 83.92%</strong> five-class accuracy and <strong>93.11% vs. 93.22%</strong> binary accuracy. Output throughput was <strong>485 vs. 535 tokens/s</strong>.</li>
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
    <h3>Multimodal Financial Shared-Service LLM System</h3>
    <p><strong>Technologies</strong> · Qwen-VL, LLaVA, LoRA, SFT, OCR, YOLOv5, CRNN, PyTorch</p>
    <h4 class="cv-project-label">Project Background</h4>
    <p>Financial shared-service teams manually extract and verify information from logistics documents, invoices, and receipts. The system automates document understanding and verification.</p>
    <h4 class="cv-project-label">Solution</h4>
    <ul>
      <li>Fine-tuned multimodal LLMs such as Qwen-VL and LLaVA with LoRA and supervised fine-tuning for document understanding.</li>
      <li>Built invoice and receipt OCR pipelines with YOLOv5 and CRNN, applied object detection to cargo verification under varying lighting, and integrated multimodal reasoning into financial workflows.</li>
    </ul>
    <h4 class="cv-project-label">Results</h4>
    <ul>
      <li>Raised information extraction accuracy from <strong>85% to 96%</strong>. Improved OCR parsing precision by <strong>15%</strong> and reduced per-document processing time by <strong>40%</strong>.</li>
      <li>Reduced manual verification workload by <strong>60%</strong> after integrating multimodal reasoning into the workflow.</li>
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
    <h3>E-commerce Recommendation and Ranking</h3>
    <p><strong>Technologies</strong> · PCA, LDA, SVM, KNN, XGBoost, LightGBM, Collaborative Filtering</p>
    <h4 class="cv-project-label">Project Background</h4>
    <p>E-commerce recommendation systems need to improve click-through and conversion while serving users and items with limited interaction history.</p>
    <h4 class="cv-project-label">Solution</h4>
    <ul>
      <li>Analyzed click-through and conversion data to identify engagement features and deployed recommendation and ranking models with XGBoost and LightGBM.</li>
      <li>Used user- and item-based collaborative filtering and SVD/NMF matrix factorization to address cold start. Applied learning-to-rank methods to improve ranking quality.</li>
    </ul>
    <h4 class="cv-project-label">Results</h4>
    <ul>
      <li>The deployed models improved overall <strong>CTR by 12%</strong> and <strong>CVR by 8%</strong>.</li>
      <li>Increased recommendation coverage by <strong>20%</strong> and improved <strong>NDCG@10 by 5%</strong> through ranking optimization.</li>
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
