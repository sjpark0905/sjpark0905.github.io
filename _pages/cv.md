---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 5
description: Curriculum Vitae of Seong-Joon Park
---

<style>
  /* Hide Ctrl+K search button */
  .nav-item:has(#search-toggle),
  #search-toggle,
  ninja-keys {
    display: none !important;
  }

  /* Theme palette: dark Stony Brook crimson (#7a1c1c) */
  :root {
    --global-theme-color: #7a1c1c;
    --global-hover-color: #7a1c1c;
    --sb-crimson: #7a1c1c;
    --sb-on-crimson: #ffffff;
    --sb-heading: #111113;
    --sb-body: #1f2328;
    --sb-muted: #6b7280;
    --sb-faint: #9ca3af;
    --sb-nav: #52525b;
    --sb-border: #e4e4e7;
    --sb-hairline: #e8e8eb;
    --sb-card: #ffffff;
    --sb-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, 'Liberation Mono', monospace;
  }

  html[data-theme='dark'] {
    --global-theme-color: #e08a8a;
    --global-hover-color: #e08a8a;
    --sb-crimson: #e08a8a;
    --sb-on-crimson: #1c1c1d;
    --sb-heading: #f4f4f5;
    --sb-body: #d4d4d8;
    --sb-muted: #a1a1aa;
    --sb-faint: #8a8a93;
    --sb-nav: #c4c4cc;
    --sb-border: #3f3f46;
    --sb-hairline: #333338;
    --sb-card: #212529;
  }

  /* Navbar */
  #navbar {
    border-bottom: 1px solid var(--sb-hairline);
  }
  #navbar .navbar-brand.title {
    font-weight: 700 !important;
    font-size: 1.05rem;
    color: var(--sb-heading) !important;
    letter-spacing: -0.01em;
  }
  #navbar .navbar-nav .nav-item .nav-link {
    font-size: 1rem;
    font-weight: 400;
    color: var(--sb-nav) !important;
    padding: 0.5rem 0.8rem;
  }
  #navbar .navbar-nav .nav-item .nav-link:hover {
    color: var(--sb-crimson) !important;
  }
  #navbar .navbar-nav .nav-item.active > .nav-link {
    position: relative;
    color: var(--sb-crimson) !important;
    font-weight: 600;
  }
  @media (min-width: 576px) {
    #navbar .navbar-nav .nav-item.active > .nav-link::after {
      content: '';
      position: absolute;
      left: 0.8rem;
      right: 0.8rem;
      bottom: -9px;
      height: 3px;
      background: var(--sb-crimson);
      border-radius: 2px;
    }
  }
  #light-toggle {
    color: var(--sb-nav);
  }
  #light-toggle:hover {
    color: var(--sb-crimson);
  }

  /* The theme page header is replaced by the custom CV topbar below */
  .post .post-header {
    display: none;
  }

  /* CV layout */
  .custom-cv {
    max-width: 100%;
    margin-top: 0;
    line-height: 1.55;
  }

  .custom-cv .cv-topbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    margin: 0 0 1.25rem;
  }

  .custom-cv .cv-title {
    font-size: 2.6rem;
    font-weight: 700;
    line-height: 1.1;
    letter-spacing: -0.02em;
    margin: 0;
    color: var(--sb-heading) !important;
  }

  .custom-cv .cv-pdf-btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    padding: 0.5rem 1.05rem;
    border: 1px solid var(--sb-crimson);
    border-radius: 6px;
    background: transparent;
    color: var(--sb-crimson) !important;
    font-size: 0.92rem;
    font-weight: 600;
    line-height: 1.3;
    text-decoration: none !important;
    white-space: nowrap;
    transition:
      background-color 0.15s ease,
      color 0.15s ease;
  }

  .custom-cv .cv-pdf-btn:hover {
    background: var(--sb-crimson);
    color: var(--sb-on-crimson) !important;
  }

  .custom-cv .cv-contact-card {
    border: 1px solid var(--sb-border);
    border-radius: 8px;
    background: var(--sb-card);
    padding: 1rem 1.25rem;
    margin: 0 0 2rem;
  }

  .custom-cv .cv-contact-name {
    font-size: 1.06rem;
    font-weight: 700;
    color: var(--sb-heading);
    margin: 0 0 0.3rem;
  }

  .custom-cv .cv-contact-line {
    font-size: 0.9rem;
    color: var(--sb-crimson);
    line-height: 1.55;
  }

  .custom-cv .cv-contact-line a {
    color: var(--sb-crimson) !important;
    text-decoration: none;
  }

  .custom-cv .cv-contact-line a:hover {
    text-decoration: underline;
  }

  .custom-cv .cv-sep {
    color: var(--sb-crimson);
    margin: 0 0.3rem;
    opacity: 0.65;
  }

  .custom-cv .cv-section {
    margin: 0 0 2.25rem;
  }

  .custom-cv .cv-section-title {
    font-size: 1.55rem;
    font-weight: 700;
    letter-spacing: -0.01em;
    color: var(--sb-heading);
    margin: 0 0 1rem;
    padding-bottom: 0.5rem;
    border-bottom: 1px solid var(--sb-border);
  }

  /* Timeline entries */
  .custom-cv .cv-entry {
    display: grid;
    grid-template-columns: 186px 28px 1fr;
    align-items: stretch;
    padding-bottom: 1.7rem;
  }

  .custom-cv .cv-entry:last-child {
    padding-bottom: 0.4rem;
  }

  .custom-cv .cv-when {
    display: flex;
    flex-direction: column;
    gap: 3px;
    padding-top: 2px;
  }

  .custom-cv .cv-date {
    font-family: var(--sb-mono);
    font-size: 0.8rem;
    color: var(--sb-muted);
    white-space: nowrap;
    letter-spacing: -0.01em;
  }

  .custom-cv .cv-loc {
    font-size: 0.82rem;
    color: var(--sb-faint);
  }

  .custom-cv .cv-axis {
    position: relative;
  }

  .custom-cv .cv-axis::before {
    content: '';
    position: absolute;
    left: 50%;
    top: 0;
    bottom: 0;
    width: 1.5px;
    transform: translateX(-50%);
    background: var(--sb-border);
  }

  .custom-cv .cv-entry:first-child .cv-axis::before {
    top: 10px;
  }

  .custom-cv .cv-entry:last-child .cv-axis::before {
    top: 0;
    bottom: auto;
    height: 10px;
  }

  .custom-cv .cv-dot {
    position: absolute;
    left: 50%;
    top: 5px;
    width: 10px;
    height: 10px;
    margin-left: -5px;
    border-radius: 50%;
    background: var(--sb-crimson);
    z-index: 1;
  }

  .custom-cv .cv-role {
    font-size: 1.06rem; /* match .cv-contact-name (Seong-Joon Park) */
    font-weight: 700;
    color: var(--sb-heading);
    margin: 0 0 0.15rem;
    line-height: 1.3;
  }

  .custom-cv .cv-org {
    font-size: 0.94rem;
    font-weight: 700;
    color: var(--sb-crimson);
    margin: 0 0 0.15rem;
  }

  .custom-cv .cv-sub {
    font-size: 0.88rem;
    font-style: italic;
    color: var(--sb-muted);
    margin: 0;
    line-height: 1.5;
  }

  .custom-cv .cv-list {
    margin: 0.4rem 0 0;
    padding-left: 1.1rem;
    list-style: disc;
    font-size: 0.9rem;
    color: var(--sb-body);
  }

  .custom-cv .cv-list li {
    margin: 0 0 0.15rem;
    color: var(--sb-body);
  }

  .custom-cv .cv-list li::marker {
    color: var(--sb-faint);
  }

  /* Simple rows (awards, projects) */
  .custom-cv .cv-row {
    display: grid;
    grid-template-columns: 214px 1fr;
    align-items: baseline;
    padding: 0 0 0.7rem;
  }

  .custom-cv .cv-row:last-child {
    padding-bottom: 0;
  }

  .custom-cv .cv-row-title {
    display: block;
    font-size: 0.95rem;
    color: var(--sb-body);
    line-height: 1.5;
  }

  .custom-cv .cv-row-title strong {
    font-weight: 600;
    color: var(--sb-heading);
  }

  .custom-cv .cv-row-desc {
    display: block;
    font-size: 0.86rem;
    color: var(--sb-muted);
    margin-top: 1px;
    line-height: 1.5;
  }

  /* Bullet lists */
  .custom-cv .cv-bullets {
    margin: 0;
    padding-left: 1.15rem;
    list-style: disc;
    font-size: 0.95rem;
    color: var(--sb-body);
  }

  .custom-cv .cv-bullets li {
    margin-bottom: 0.3rem;
    color: var(--sb-body);
  }

  .custom-cv .cv-bullets li::marker {
    color: var(--sb-crimson);
  }

  .custom-cv .cv-skill-row {
    font-size: 0.95rem;
    color: var(--sb-body);
    margin-bottom: 0.45rem;
  }

  .custom-cv .cv-skill-row:last-child {
    margin-bottom: 0;
  }

  .custom-cv .cv-skill-row strong {
    color: var(--sb-heading);
    font-weight: 600;
  }

  .custom-cv .cv-skill-row i {
    width: 1.3rem;
    color: var(--sb-crimson);
  }

  @media (max-width: 640px) {
    .custom-cv .cv-entry {
      grid-template-columns: 1fr;
    }
    .custom-cv .cv-axis {
      display: none;
    }
    .custom-cv .cv-when {
      flex-direction: row;
      flex-wrap: wrap;
      gap: 0.6rem;
      padding-bottom: 0.35rem;
    }
    .custom-cv .cv-row {
      grid-template-columns: 1fr;
    }
    .custom-cv .cv-row .cv-date {
      padding-bottom: 0.15rem;
    }
  }
</style>

<div class="custom-cv">
  <div class="cv-topbar">
    <h1 class="cv-title">CV</h1>
    <a
      class="cv-pdf-btn"
      href="https://drive.google.com/file/d/1X02Kn2AJfZz0_TBMM3gO-v56t5Jogeee/view?usp=sharing"
      target="_blank"
      rel="noopener noreferrer"
    >
      Download PDF
    </a>
  </div>

  <!-- Contact -->
  <div class="cv-contact-card">
    <div class="cv-contact-name">Seong-Joon Park <span class="cv-sep">·</span> Postdoctoral Associate</div>
    <div class="cv-contact-line">
      AI Innovation Institute (AI3), Stony Brook University <span class="cv-sep">·</span>
      <a href="mailto:seong-joon.park@stonybrook.edu">seong-joon.park@stonybrook.edu</a>
      <span class="cv-sep">·</span>
      <a href="mailto:joonpark2247@gmail.com">joonpark2247@gmail.com</a>
    </div>
  </div>

  <!-- Experience -->
  <section class="cv-section">
    <h2 class="cv-section-title">Experience</h2>

    <div class="cv-entry">
      <div class="cv-when">
        <span class="cv-date">Dec. 2026 – Present</span>
        <span class="cv-loc">Stony Brook, NY, USA</span>
      </div>
      <div class="cv-axis" aria-hidden="true"><span class="cv-dot"></span></div>
      <div class="cv-body">
        <div class="cv-role">Postdoctoral Associate</div>
        <div class="cv-org">Stony Brook University</div>
        <div class="cv-sub">AI Innovation Institute (AI3), mentored by Prof. Lav R. Varshney</div>
        <ul class="cv-list">
          <li>Research on neural network-based decoders for quantum error correction (QEC).</li>
        </ul>
      </div>
    </div>

    <div class="cv-entry">
      <div class="cv-when">
        <span class="cv-date">Mar. 2025 – Dec. 2026</span>
        <span class="cv-loc">South Korea</span>
      </div>
      <div class="cv-axis" aria-hidden="true"><span class="cv-dot"></span></div>
      <div class="cv-body">
        <div class="cv-role">Staff Engineer</div>
        <div class="cv-org">Samsung Electronics Co., Ltd.</div>
        <div class="cv-sub">NAND Flash Controller Team, Memory Division, Device Solutions</div>
        <ul class="cv-list">
          <li>Developed and optimized transformer-based forward error correction algorithms for NAND flash memory controllers.</li>
        </ul>
      </div>
    </div>

    <div class="cv-entry">
      <div class="cv-when">
        <span class="cv-date">Mar. 2024 – Feb. 2025</span>
        <span class="cv-loc">Pohang, South Korea</span>
      </div>
      <div class="cv-axis" aria-hidden="true"><span class="cv-dot"></span></div>
      <div class="cv-body">
        <div class="cv-role">Postdoctoral Researcher</div>
        <div class="cv-org">Pohang University of Science and Technology (POSTECH)</div>
        <div class="cv-sub">Institute of Artificial Intelligence, mentored by Prof. Yongjune Kim</div>
        <ul class="cv-list">
          <li>Designed error-correcting codes for wireless communication and high-density, high-performance solid-state drives.</li>
        </ul>
      </div>
    </div>
  </section>

  <!-- Education -->
  <section class="cv-section">
    <h2 class="cv-section-title">Education</h2>

    <div class="cv-entry">
      <div class="cv-when">
        <span class="cv-date">Mar. 2019 – Feb. 2024</span>
        <span class="cv-loc">Seoul, South Korea</span>
      </div>
      <div class="cv-axis" aria-hidden="true"><span class="cv-dot"></span></div>
      <div class="cv-body">
        <div class="cv-role">Ph.D. in Electrical and Computer Engineering</div>
        <div class="cv-org">Seoul National University</div>
        <div class="cv-sub">Supervisor: Prof. Jong-Seon No</div>
      </div>
    </div>

    <div class="cv-entry">
      <div class="cv-when">
        <span class="cv-date">Mar. 2014 – Feb. 2019</span>
        <span class="cv-loc">Seoul, South Korea</span>
      </div>
      <div class="cv-axis" aria-hidden="true"><span class="cv-dot"></span></div>
      <div class="cv-body">
        <div class="cv-role">B.S. in Electronic Engineering (with honors)</div>
        <div class="cv-org">Sogang University</div>
      </div>
    </div>
  </section>

  <!-- Honors and Awards -->
  <section class="cv-section">
    <h2 class="cv-section-title">Honors and Awards</h2>
    <div class="cv-row">
      <span class="cv-date">Apr. 2024</span>
      <span class="cv-row-title">Best Paper Award, 34th Joint Conference on Communications and Information (JCCI)</span>
    </div>
    <div class="cv-row">
      <span class="cv-date">Mar. 2024 – Feb. 2025</span>
      <span class="cv-row-title">BK21 Postdoctoral Fellowship, National Research Foundation of Korea</span>
    </div>
    <div class="cv-row">
      <span class="cv-date">Feb. 2024</span>
      <span class="cv-row-title">Silver Prize, 30th HumanTech Paper Award, Samsung Electronics ($10,000)</span>
    </div>
    <div class="cv-row">
      <span class="cv-date">Nov. 2023</span>
      <span class="cv-row-title">Excellence Award, 15th ICT Thesis Contest Grand Prize ($3,000)</span>
    </div>
    <div class="cv-row">
      <span class="cv-date">Sep. 2021 – Feb. 2024</span>
      <span class="cv-row-title">Ph.D. Scholarship, Samsung Electronics</span>
    </div>
  </section>

  <!-- Research Interests -->
  <section class="cv-section">
    <h2 class="cv-section-title">Research Interests</h2>
    <ul class="cv-bullets">
      <li>AI/ML-based decoders for error-correcting codes</li>
      <li>Quantum error correction and quantum information theory</li>
      <li>Channel coding for wireless communication and memory systems</li>
    </ul>
  </section>

  <!-- Peer Review -->
  <section class="cv-section">
    <h2 class="cv-section-title">Peer Review</h2>
    <ul class="cv-bullets">
      <li>Scientific Reports</li>
      <li>IEEE Communications Magazine</li>
      <li>IEEE Transactions on Cognitive Communications and Networking</li>
      <li>IEEE International Symposium on Information Theory (ISIT)</li>
      <li>IEEE Communications Letters</li>
      <li>Conference on Neural Information Processing Systems (NeurIPS 2026)</li>
      <li>International Conference on Learning Representations (ICLR 2027)</li>
    </ul>
  </section>

  <!-- Research Projects -->
  <section class="cv-section">
    <h2 class="cv-section-title">Research Projects</h2>

    <div class="cv-row">
      <span class="cv-date">Feb. 2024 – Feb. 2025</span>
      <span>
        <span class="cv-row-title"><strong>Advanced Channel Coding and Channel Estimation Technologies</strong></span>
        <span class="cv-row-desc d-block">Wireless communication evolution project funded by the National Research Foundation of Korea.</span>
      </span>
    </div>
    <div class="cv-row">
      <span class="cv-date">Feb. 2024 – Feb. 2025</span>
      <span>
        <span class="cv-row-title"><strong>Channel Coding and Learning-Based Resource Optimization</strong></span>
        <span class="cv-row-desc d-block">High-density and high-performance SSD project with Samsung Electronics.</span>
      </span>
    </div>
    <div class="cv-row">
      <span class="cv-date">Jun. 2022 – Feb. 2024</span>
      <span>
        <span class="cv-row-title"><strong>High-Performance and High-Reliability DNA Memory</strong></span>
        <span class="cv-row-desc d-block">Software and hardware development through the Pioneer Research Center Program.</span>
      </span>
    </div>
    <div class="cv-row">
      <span class="cv-date">Jun. 2021 – Feb. 2024</span>
      <span>
        <span class="cv-row-title"><strong>Chip Interconnect Solutions</strong></span>
        <span class="cv-row-desc d-block">Research project with Samsung Electronics.</span>
      </span>
    </div>
    <div class="cv-row">
      <span class="cv-date">Sep. 2020 – Feb. 2024</span>
      <span>
        <span class="cv-row-title"><strong>Channel Coding for High-Density SSD</strong></span>
        <span class="cv-row-desc d-block">Research project with Samsung Electronics.</span>
      </span>
    </div>
    <div class="cv-row">
      <span class="cv-date">Sep. 2019 – Nov. 2022</span>
      <span>
        <span class="cv-row-title"><strong>Error Control Coding for DNA Storage</strong></span>
        <span class="cv-row-desc d-block">Samsung Research Funding &amp; Incubation Center.</span>
      </span>
    </div>
  </section>

  <!-- Skills -->
  <section class="cv-section">
    <h2 class="cv-section-title">Skills</h2>
    <div class="cv-skill-row">
      <i class="fa-solid fa-code"></i>
      <strong>Programming:</strong> Python, PyTorch, TensorFlow, CUDA, MATLAB, C++
    </div>
    <div class="cv-skill-row">
      <i class="fa-solid fa-flask"></i>
      <strong>Research:</strong> Coding theory, information theory, channel coding, forward error correction, quantum error correction, quantum information theory, machine learning
    </div>
  </section>
</div>
