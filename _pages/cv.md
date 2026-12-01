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
/* These archive styles are loaded only on the CV page. */
.archive {
  font-family: inherit;
  font-size: 1rem;
  line-height: 1.58;
}

.archive h1, .archive h2, .archive h3, .archive h4 {
  font-family: inherit;
  line-height: 1.25;
  text-wrap: pretty;
}

.archive > h1.page__title { display: none; }

.archive > h1:not(.page__title) {
  margin: 2.4rem 0 1rem;
  padding-bottom: 0.45rem;
  border-bottom: 1px solid var(--global-border-color);
  font-size: clamp(1.55rem, 3vw, 1.85rem);
  letter-spacing: -0.025em;
  scroll-margin-top: 5rem;
}

.archive > h2, .cv-entry-content > h2 {
  margin: 1.1rem 0 0.4rem;
  font-size: 1.3rem;
}

.cv-entry-content > h2 { margin-top: 0; }

.cv-nav {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem 1rem;
  font-size: 0.875rem;
}

.cv-nav-icon { display: none; }

.archive .cv-nav a { text-underline-offset: 0.2em; }

@media (min-width: 64em) {
  .archive {
    --cv-nav-width: 11rem;
    --cv-nav-gap: 1.5rem;
    padding-inline-end: calc(var(--cv-nav-width) + var(--cv-nav-gap));
  }

  .cv-nav {
    position: sticky;
    top: 5rem;
    float: right;
    width: var(--cv-nav-width);
    margin-inline-end: calc(-1 * (var(--cv-nav-width) + var(--cv-nav-gap)));
    flex-direction: column;
    flex-wrap: nowrap;
    gap: 0.15rem;
    padding: 0.4rem;
    border: 1px solid var(--global-border-color);
    border-radius: 0.7rem;
    background: var(--global-bg-color);
    max-height: calc(100vh - 6rem);
    overflow-y: auto;
    box-sizing: border-box;
  }

  .archive .cv-nav a {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.4rem 0.5rem;
    border-inline-start: 3px solid transparent;
    border-radius: 0.35rem;
    color: var(--global-text-color);
    font-weight: 550;
    line-height: 1.35;
    text-decoration: none;
  }

  .cv-nav-icon { display: inline-block; width: 1.2em; text-align: center; }
  .archive .cv-nav a:hover, .archive .cv-nav a:focus-visible {
    background: color-mix(in srgb, currentColor 7%, transparent);
  }
  .archive .cv-nav a[aria-current="location"] {
    color: var(--global-link-color);
    background: color-mix(in srgb, currentColor 12%, transparent);
    border-inline-start-color: currentColor;
    font-weight: 700;
  }

  .archive > #education { margin-top: 0; }
}

.cv-entry, .cv-education {
  display: grid;
  grid-template-columns: 2.8rem minmax(0, 1fr);
  gap: 0.9rem;
  max-width: 82ch;
  margin-block: 1rem 1.6rem;
}

.cv-entry-logo img, .cv-education > img {
  width: 2.8rem;
  height: 2.8rem;
  object-fit: contain;
}

.cv-education-heading {
  display: flex;
  align-items: baseline;
  flex-wrap: wrap;
  gap: 0.15rem 0.85rem;
}

.archive .cv-education-name { margin: 0; font-size: 1.12rem; }

.cv-education-meta, .cv-entry-content p:has(time), .cv-entry-content > h2 + p + p {
  color: var(--global-text-color);
  color: color-mix(in srgb, var(--global-text-color) 88%, var(--global-bg-color));
  font-size: 0.875rem;
}

.cv-education-meta { white-space: nowrap; }
.cv-education p, .cv-entry-content p { margin: 0.25rem 0; }

.cv-entry-content h3 {
  margin: 1.4rem 0 0.35rem;
  font-size: 1.12rem;
}

.cv-entry-content .cv-project-label {
  margin: 0.8rem 0 0.2rem;
  font-size: 0.94rem;
  font-weight: 650;
}

.cv-entry-content ul { margin: 0.25rem 0 0.75rem; padding-inline-start: 1.25rem; }
.cv-entry-content li { margin: 0.25rem 0; }
.cv-entry-content h3:has(+ p time) { border-top: 1px solid var(--global-border-color); padding-top: 1rem; }

.cv-publication-list .publication-card__poster { display: none; }
.cv-publication-list .publication-card__meta { margin-bottom: 0.25rem; }
.cv-publication-list h3 { font-size: 1.08rem; }

@media (max-width: 600px) {
  .cv-entry { display: block; }
  .cv-entry-logo { float: left; margin-right: 0.65rem; }
  .cv-entry-logo img { width: 2rem; height: 2rem; }
  .cv-entry-content h3 { clear: both; }
  .cv-education { grid-template-columns: 2rem minmax(0, 1fr); gap: 0.65rem; }
  .cv-education > img { width: 2rem; height: 2rem; }
}
</style>

<div id="cv-top"></div>
<nav class="cv-nav" aria-label="CV contents">
  <a href="#education"><span class="cv-nav-icon" aria-hidden="true">🎓</span>Education</a>
  <a href="#work-experience"><span class="cv-nav-icon" aria-hidden="true">💼</span>Work Experience</a>
  <a href="#research-experience"><span class="cv-nav-icon" aria-hidden="true">🔬</span>Research Experience</a>
  <a href="#technical-skills"><span class="cv-nav-icon" aria-hidden="true">🛠️</span>Technical Skills</a>
  <a href="#awards-and-honors"><span class="cv-nav-icon" aria-hidden="true">🏆</span>Awards and Honors</a>
  <a href="#academic-vision"><span class="cv-nav-icon" aria-hidden="true">🌍</span>Academic Vision</a>
  <a href="#publications"><span class="cv-nav-icon" aria-hidden="true">📚</span>Publications</a>
</nav>

# Education

<div class="cv-education">
  <img src="{{ base_path }}/images/logos/usm_logo.png" alt="">
  <div>
    <div class="cv-education-heading">
      <h2 class="cv-education-name"><a href="https://www.usm.my/">Universiti Sains Malaysia (USM)</a></h2>
      <span class="cv-education-meta">GPA 3.3 / 4.0</span>
      <span class="cv-education-meta"><time datetime="2023-10">Oct 2023</time> – <time datetime="2025-03">Mar 2025</time></span>
    </div>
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
  </div>
</div>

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

# Technical Skills

**Programming Languages** · Python, C++, SQL

**Frameworks** · PyTorch, PyTorch Geometric, DGL, Scikit-Learn

**Research Areas** · Graph Neural Networks, Continual Learning, Large Language Models, Multimodal Learning, AI Security

**Tools** · Linux, Git, LaTeX, Docker, LlamaFactory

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

# Academic Vision

* Multimodal Large Language Models
* Multi-Agent Collaboration
* Continual Learning
* Graph Learning
* AI Security

# Publications

  <div class="cv-publication-list"><ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul></div>

[Back to top](#cv-top)

<script>
(() => {
  const desktop = window.matchMedia('(min-width: 64em)');
  const sections = Array.from(document.querySelectorAll('.cv-nav a'), link => ({
    link, heading: document.getElementById(link.hash.slice(1))
  }));
  let current;
  function update() {
    let next;
    if (desktop.matches) {
      const margin = parseFloat(getComputedStyle(sections[0].heading).scrollMarginTop) + 2;
      next = sections[0].link;
      for (const {link, heading} of sections) {
        if (heading.getBoundingClientRect().top > margin) break;
        next = link;
      }
      if (window.scrollY + window.innerHeight >= document.documentElement.scrollHeight - 2) {
        next = sections[sections.length - 1].link;
      }
    }
    if (next === current) return;
    current?.removeAttribute('aria-current');
    next?.setAttribute('aria-current', 'location');
    current = next;
  }
  window.addEventListener('scroll', update, {passive: true});
  window.addEventListener('resize', update);
  window.addEventListener('pageshow', update);
  update();
})();
</script>
