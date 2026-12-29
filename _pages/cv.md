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

  .custom-cv {
    max-width: 100%;
    margin-top: 0.5rem;
    line-height: 1.55;
  }

  .custom-cv .cv-pdf-bar {
    display: flex;
    justify-content: flex-end;
    margin-bottom: 1.25rem;
  }

  .custom-cv .cv-pdf-btn {
    display: inline-flex;
    align-items: center;
    gap: 0.4rem;
    padding: 0.4rem 0.85rem;
    border-radius: 6px;
    border: 1px solid var(--global-theme-color);
    color: var(--global-theme-color) !important;
    font-size: 0.9rem;
    font-weight: 500;
    text-decoration: none !important;
    transition: background-color 0.15s ease, color 0.15s ease;
  }

  .custom-cv .cv-pdf-btn:hover {
    background-color: var(--global-theme-color);
    color: #fff !important;
  }

  .custom-cv .cv-section {
    margin-bottom: 2rem;
    padding: 1.25rem 1.4rem;
    border: 1px solid var(--global-divider-color, rgba(128, 128, 128, 0.22));
    border-radius: 10px;
    background: var(--global-card-bg-color, transparent);
  }

  .custom-cv .cv-section-title {
    margin: 0 0 1rem 0;
    padding-bottom: 0.45rem;
    border-bottom: 1px solid var(--global-divider-color, rgba(128, 128, 128, 0.22));
    font-size: 1.25rem;
    font-weight: 600;
    letter-spacing: -0.01em;
  }

  .custom-cv .cv-contact-grid {
    display: grid;
    grid-template-columns: 150px 1fr;
    row-gap: 0.45rem;
    column-gap: 1rem;
    font-size: 0.95rem;
  }

  .custom-cv .cv-contact-label {
    font-weight: 600;
    opacity: 0.85;
  }

  .custom-cv .cv-entry {
    display: grid;
    grid-template-columns: 165px 1fr;
    column-gap: 1.25rem;
    padding: 0.85rem 0;
    border-bottom: 1px dashed var(--global-divider-color, rgba(128, 128, 128, 0.2));
  }

  .custom-cv .cv-entry:first-of-type {
    padding-top: 0.2rem;
  }

  .custom-cv .cv-entry:last-of-type {
    border-bottom: none;
    padding-bottom: 0.1rem;
  }

  .custom-cv .cv-meta {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    gap: 0.35rem;
  }

  .custom-cv .cv-date {
    display: inline-block;
    padding: 0.22rem 0.6rem;
    border-radius: 6px;
    background-color: var(--global-theme-color);
    color: #fff;
    font-size: 0.78rem;
    font-weight: 600;
    white-space: nowrap;
    letter-spacing: 0.01em;
  }

  .custom-cv .cv-loc {
    font-size: 0.82rem;
    opacity: 0.78;
    display: inline-flex;
    align-items: center;
    gap: 0.3rem;
  }

  .custom-cv .cv-loc i {
    color: var(--global-theme-color);
    font-size: 0.78rem;
  }

  .custom-cv .cv-role {
    font-size: 1rem;
    font-weight: 600;
    margin: 0 0 0.15rem 0;
  }

  .custom-cv .cv-org {
    font-size: 0.94rem;
    font-weight: 500;
    margin: 0 0 0.1rem 0;
  }

  .custom-cv .cv-sub {
    font-size: 0.88rem;
    font-style: italic;
    opacity: 0.82;
    margin: 0 0 0.35rem 0;
  }

  .custom-cv .cv-list {
    margin: 0.35rem 0 0 0;
    padding-left: 1.15rem;
    list-style: disc;
    font-size: 0.92rem;
  }

  .custom-cv .cv-list li {
    margin-bottom: 0.22rem;
  }

  .custom-cv .cv-simple-list {
    margin: 0;
    padding-left: 1.15rem;
    list-style: disc;
    font-size: 0.94rem;
  }

  .custom-cv .cv-simple-list li {
    margin-bottom: 0.3rem;
  }

  .custom-cv .cv-skill-row {
    font-size: 0.94rem;
    margin-bottom: 0.45rem;
  }

  .custom-cv .cv-skill-row:last-child {
    margin-bottom: 0;
  }

  .custom-cv .cv-skill-row i {
    width: 1.25rem;
    color: var(--global-theme-color);
  }

  @media (max-width: 640px) {
    .custom-cv .cv-entry,
    .custom-cv .cv-contact-grid {
      grid-template-columns: 1fr;
      row-gap: 0.4rem;
    }

    .custom-cv .cv-meta {
      flex-direction: row;
      flex-wrap: wrap;
      align-items: center;
      gap: 0.5rem;
    }
  }
</style>

<div class="custom-cv">
  <div class="cv-pdf-bar">
    <a class="cv-pdf-btn" href="https://drive.google.com/file/d/1X02Kn2AJfZz0_TBMM3gO-v56t5Jogeee/view?usp=sharing" target="_blank" rel="noopener noreferrer">
      <i class="fa-solid fa-file-pdf"></i> Download PDF
    </a>
  </div>

  <!-- Contact -->
  <section class="cv-section">
    <h2 class="cv-section-title">Contact</h2>
    <div class="cv-contact-grid">
      <div class="cv-contact-label">Name</div>
      <div>Seong-Joon Park</div>
      <div class="cv-contact-label">Position</div>
      <div>Postdoctoral Research Associate</div>
      <div class="cv-contact-label">Affiliation</div>
      <div>AI Innovation Institute (AI3), Stony Brook University</div>
      <div class="cv-contact-label">Location</div>
      <div>Stony Brook, NY, USA</div>
      <div class="cv-contact-label">Email</div>
      <div>
        <a href="mailto:seong-joon.park@stonybrook.edu">seong-joon.park@stonybrook.edu</a>
        &nbsp;|&nbsp;
        <a href="mailto:joonpark2247@gmail.com">joonpark2247@gmail.com</a>
      </div>
    </div>
  </section>

  <!-- Research Interests -->
  <section class="cv-section">
    <h2 class="cv-section-title">Research Interests</h2>
    <ul class="cv-simple-list">
      <li>AI/ML-based decoders for error-correcting codes</li>
      <li>Quantum error correction and quantum information theory</li>
      <li>Channel coding for wireless communication and memory systems</li>
    </ul>
  </section>

  <!-- Education -->
  <section class="cv-section">
    <h2 class="cv-section-title">Education</h2>

    <div class="cv-entry">
      <div class="cv-meta">
        <span class="cv-date">Mar. 2019 – Feb. 2024</span>
        <span class="cv-loc"><i class="fa-solid fa-location-dot"></i> Seoul, South Korea</span>
      </div>
      <div>
        <div class="cv-role">Ph.D. in Electrical and Computer Engineering</div>
        <div class="cv-org">Seoul National University</div>
        <ul class="cv-list">
          <li>Supervisor: Prof. Jong-Seon No</li>
        </ul>
      </div>
    </div>

    <div class="cv-entry">
      <div class="cv-meta">
        <span class="cv-date">Sep. 2020</span>
        <span class="cv-loc"><i class="fa-solid fa-location-dot"></i> Seoul, South Korea</span>
      </div>
      <div>
        <div class="cv-role">M.S. in Electrical and Computer Engineering</div>
        <div class="cv-org">Seoul National University</div>
      </div>
    </div>

    <div class="cv-entry">
      <div class="cv-meta">
        <span class="cv-date">Mar. 2014 – Feb. 2019</span>
        <span class="cv-loc"><i class="fa-solid fa-location-dot"></i> Seoul, South Korea</span>
      </div>
      <div>
        <div class="cv-role">B.S. in Electronic Engineering (with honors)</div>
        <div class="cv-org">Sogang University</div>
      </div>
    </div>
  </section>

  <!-- Experience -->
  <section class="cv-section">
    <h2 class="cv-section-title">Experience</h2>

    <div class="cv-entry">
      <div class="cv-meta">
        <span class="cv-date">Dec. 2026 – Present</span>
        <span class="cv-loc"><i class="fa-solid fa-location-dot"></i> Stony Brook, NY, USA</span>
      </div>
      <div>
        <div class="cv-role">Postdoctoral Research Associate</div>
        <div class="cv-org">Stony Brook University</div>
        <div class="cv-sub">AI Innovation Institute (AI3), mentored by Prof. Lav R. Varshney</div>
        <ul class="cv-list">
          <li>Research on neural network-based decoders for quantum error correction (QEC).</li>
        </ul>
      </div>
    </div>

    <div class="cv-entry">
      <div class="cv-meta">
        <span class="cv-date">Mar. 2025 – Dec. 2026</span>
        <span class="cv-loc"><i class="fa-solid fa-location-dot"></i> South Korea</span>
      </div>
      <div>
        <div class="cv-role">Staff Engineer</div>
        <div class="cv-org">Samsung Electronics Co., Ltd.</div>
        <div class="cv-sub">NAND Flash Controller Team, Memory Division, Device Solutions</div>
        <ul class="cv-list">
          <li>Developed and optimized transformer-based forward error correction algorithms for NAND flash memory controllers.</li>
        </ul>
      </div>
    </div>

    <div class="cv-entry">
      <div class="cv-meta">
        <span class="cv-date">Mar. 2024 – Feb. 2025</span>
        <span class="cv-loc"><i class="fa-solid fa-location-dot"></i> Pohang, South Korea</span>
      </div>
      <div>
        <div class="cv-role">Postdoctoral Research Associate</div>
        <div class="cv-org">Pohang University of Science and Technology (POSTECH)</div>
        <div class="cv-sub">Institute of Artificial Intelligence, mentored by Prof. Yongjune Kim</div>
        <ul class="cv-list">
          <li>Designed error-correcting codes for wireless communication and high-density, high-performance solid-state drives.</li>
        </ul>
      </div>
    </div>
  </section>

  <!-- Awards & Honors -->
  <section class="cv-section">
    <h2 class="cv-section-title">Honors and Awards</h2>

    <div class="cv-entry">
      <div class="cv-meta">
        <span class="cv-date">Apr. 2024</span>
      </div>
      <div>
        <div class="cv-role">Best Paper Award</div>
        <div class="cv-org">34th Joint Conference on Communications and Information (JCCI)</div>
      </div>
    </div>

    <div class="cv-entry">
      <div class="cv-meta">
        <span class="cv-date">Mar. 2024 – Feb. 2025</span>
      </div>
      <div>
        <div class="cv-role">BK21 Postdoctoral Fellowship</div>
        <div class="cv-org">National Research Foundation of Korea</div>
      </div>
    </div>

    <div class="cv-entry">
      <div class="cv-meta">
        <span class="cv-date">Feb. 2024</span>
      </div>
      <div>
        <div class="cv-role">Silver Prize</div>
        <div class="cv-org">30th HumanTech Paper Award, Samsung Electronics ($10,000)</div>
      </div>
    </div>

    <div class="cv-entry">
      <div class="cv-meta">
        <span class="cv-date">Nov. 2023</span>
      </div>
      <div>
        <div class="cv-role">Excellence Award</div>
        <div class="cv-org">15th ICT Thesis Contest Grand Prize ($3,000)</div>
      </div>
    </div>

    <div class="cv-entry">
      <div class="cv-meta">
        <span class="cv-date">Sep. 2021 – Feb. 2024</span>
      </div>
      <div>
        <div class="cv-role">Ph.D. Scholarship</div>
        <div class="cv-org">Samsung Electronics</div>
      </div>
    </div>
  </section>

  <!-- Peer Review -->
  <section class="cv-section">
    <h2 class="cv-section-title">Peer Review</h2>
    <ul class="cv-simple-list">
      <li>Scientific Reports</li>
      <li>IEEE Communications Magazine</li>
      <li>IEEE Transactions on Cognitive Communications and Networking</li>
      <li>IEEE International Symposium on Information Theory (ISIT)</li>
      <li>IEEE Communications Letters</li>
      <li>Conference on Neural Information Processing Systems (NeurIPS 2026)</li>
      <li>International Conference on Learning Representations (ICLR 2027)</li>
    </ul>
  </section>

  <!-- Projects -->
  <section class="cv-section">
    <h2 class="cv-section-title">Research Projects</h2>

    <div class="cv-entry">
      <div class="cv-meta">
        <span class="cv-date">Feb. 2024 – Feb. 2025</span>
      </div>
      <div>
        <div class="cv-role">Advanced Channel Coding and Channel Estimation Technologies</div>
        <div class="cv-sub">Wireless communication evolution project funded by the National Research Foundation of Korea.</div>
      </div>
    </div>

    <div class="cv-entry">
      <div class="cv-meta">
        <span class="cv-date">Feb. 2024 – Feb. 2025</span>
      </div>
      <div>
        <div class="cv-role">Channel Coding and Learning-Based Resource Optimization</div>
        <div class="cv-sub">High-density and high-performance SSD project with Samsung Electronics.</div>
      </div>
    </div>

    <div class="cv-entry">
      <div class="cv-meta">
        <span class="cv-date">Jun. 2022 – Feb. 2024</span>
      </div>
      <div>
        <div class="cv-role">High-Performance and High-Reliability DNA Memory</div>
        <div class="cv-sub">Software and hardware development through the Pioneer Research Center Program.</div>
      </div>
    </div>

    <div class="cv-entry">
      <div class="cv-meta">
        <span class="cv-date">Jun. 2021 – Feb. 2024</span>
      </div>
      <div>
        <div class="cv-role">Chip Interconnect Solutions</div>
        <div class="cv-sub">Research project with Samsung Electronics.</div>
      </div>
    </div>

    <div class="cv-entry">
      <div class="cv-meta">
        <span class="cv-date">Sep. 2020 – Feb. 2024</span>
      </div>
      <div>
        <div class="cv-role">Channel Coding for High-Density SSD</div>
        <div class="cv-sub">Research project with Samsung Electronics.</div>
      </div>
    </div>

    <div class="cv-entry">
      <div class="cv-meta">
        <span class="cv-date">Sep. 2019 – Nov. 2022</span>
      </div>
      <div>
        <div class="cv-role">Error Control Coding for DNA Storage</div>
        <div class="cv-sub">Samsung Research Funding &amp; Incubation Center.</div>
      </div>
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
