---
layout: about
title: About
permalink: /
subtitle: Postdoctoral Associate at Stony Brook University

profile:
  align: right
  image: profile.png
  image_circular: false
  more_info: >
    <p>Stony Brook, NY, USA</p>

selected_papers: true
social: false

announcements:
  enabled: true
  scrollable: false
  limit: 5

latest_posts:
  enabled: false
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

  /* Page header */
  .post .post-header .post-title {
    font-size: 2.75rem;
    font-weight: 700;
    line-height: 1.15;
    letter-spacing: -0.02em;
    color: var(--sb-heading);
    margin: 0 0 0.35rem;
  }
  .post .post-header .post-title span {
    color: inherit !important;
  }
  .post .post-header .desc {
    font-size: 1.05rem;
    font-weight: 400;
    color: var(--sb-muted);
    margin: 0 0 1.2rem;
  }
  .post .post-header .post-description {
    color: var(--sb-muted);
    font-size: 0.95rem;
    margin: 0 0 1rem;
  }

  /* Section headings on About / News */
  .post > article > h2 {
    font-size: 1.55rem;
    font-weight: 700;
    letter-spacing: -0.01em;
    color: var(--sb-heading);
    margin: 1.5rem 0 0.8rem;
  }
  .post > article > h2 a {
    color: inherit !important;
    text-decoration: none;
  }
  .post > article > h2 a:hover {
    color: var(--sb-crimson) !important;
  }

  /* News list */
  .post .news {
    border-bottom: 1px solid var(--sb-hairline);
  }
  .post .news .table-responsive {
    overflow: visible !important;
    max-height: none !important;
  }
  .post .news table {
    width: 100%;
    margin: 0;
    border-collapse: collapse;
  }
  .post .news table th {
    width: 100px !important;
    padding: 0.42rem 0 !important;
    vertical-align: top;
    border: 0 !important;
    text-align: left;
    font-family: var(--sb-mono);
    font-size: 0.8rem;
    font-weight: 700;
    color: var(--sb-crimson) !important;
    white-space: nowrap;
  }
  .post .news table td {
    padding: 0.42rem 0 !important;
    vertical-align: top;
    border: 0 !important;
    font-size: 1rem;
    line-height: 1.55;
    color: var(--sb-body);
  }
  .post .news table td strong {
    color: var(--sb-heading);
    font-weight: 600;
  }
  .post .news table tr:first-child th,
  .post .news table tr:first-child td {
    padding-top: 0.2rem !important;
  }
  .post .news table tr:last-child th,
  .post .news table tr:last-child td {
    padding-bottom: 0.85rem !important;
  }

  /* Publications */
  .post .publications {
    margin-top: 0;
  }
  .post .publications h2.bibliography {
    color: var(--sb-heading) !important;
    font-size: 1.45rem;
    font-weight: 700;
    text-align: left;
    border-top: none !important;
    padding-top: 0 !important;
    margin: 1.9rem 0 0.8rem !important;
  }
  .post .publications ol.bibliography {
    list-style: none;
    margin: 0 !important;
    padding: 0 !important;
    border: 1px solid var(--sb-border);
    border-radius: 8px;
    background: var(--sb-card);
    overflow: hidden;
  }
  .post .publications ol.bibliography > li {
    margin: 0 !important;
    padding: 0.85rem 1.15rem 0.8rem;
    border-top: 1px solid var(--sb-hairline);
  }
  .post .publications ol.bibliography > li:first-child,
  .post .publications ol.bibliography > li.first-visible {
    border-top: none;
  }
  .post .publications ol.bibliography .row {
    display: block;
    margin: 0;
  }
  .post .publications ol.bibliography .row > [class*='col-'] {
    width: 100%;
    max-width: 100%;
    flex: none;
    padding: 0;
  }
  .post .publications ol.bibliography .title {
    font-size: 1.02rem;
    font-weight: 700 !important;
    line-height: 1.35;
    color: var(--sb-heading);
  }
  .post .publications .author {
    font-size: 0.89rem;
    color: var(--sb-muted);
    line-height: 1.5;
    margin-top: 2px;
  }
  .post .publications .author > em {
    font-style: normal !important;
    border-bottom: none !important;
    color: inherit;
  }
  .post .publications .author a {
    color: inherit !important;
    border-bottom: none !important;
  }
  .post .publications .periodical {
    font-size: 0.87rem;
    color: var(--sb-muted);
    line-height: 1.5;
  }
  .post .publications .periodical em {
    font-style: italic;
    color: inherit !important;
  }
  .post .publications .publication-award {
    font-size: 0.84rem;
    font-weight: 500;
    color: var(--sb-crimson);
    margin-top: 2px;
  }
  .post .publications .publication-award-item {
    display: block;
    color: var(--sb-crimson);
  }
  .post .publications .publication-award-item + .publication-award-item {
    margin-top: 2px;
  }
  .post .publications .publication-award i,
  .post .publications .publication-award-item span {
    color: var(--sb-crimson);
  }
  .post .publications .publication-award i {
    margin-right: 0.35rem;
  }
  .post .publications .links {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    margin-top: 7px;
  }
  .post .publications .links a.btn {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    height: 22px;
    line-height: 1;
    padding: 0 8px !important;
    margin: 0 !important;
    border: 1px solid var(--sb-crimson) !important;
    border-radius: 4px;
    background: transparent;
    color: var(--sb-crimson) !important;
    font-size: 0.78rem !important;
    font-weight: 500;
    transition:
      background-color 0.15s ease,
      color 0.15s ease;
  }
  .post .publications .links a.btn:hover {
    background: var(--sb-crimson);
    color: var(--sb-on-crimson) !important;
  }

  /* About page */
  #navbar .navbar-brand.social {
    display: none !important;
  }
  .post .profile.float-right {
    width: 196px;
    margin-left: 44px;
    margin-top: -66px;
  }
  .post .profile figure {
    margin: 0;
  }
  .post .profile img {
    display: block;
    width: 100%;
    height: auto;
    aspect-ratio: 1 / 1;
    object-fit: cover;
    object-position: center top;
    border: 1px solid var(--sb-border);
    border-radius: 8px;
    box-shadow: none !important;
  }
  .post .profile .more-info {
    margin: 8px 0 0;
    font-family: inherit;
    font-size: 0.84rem;
    color: var(--sb-muted);
    text-align: center;
  }

  .post .about-introduction {
    font-size: 1.02rem;
    line-height: 1.66;
    color: var(--sb-body);
    /* Keep the whole intro in the text column beside the 196px photo (+44px gap) */
    padding-right: 240px;
  }
  .post .about-introduction p {
    margin: 0 0 1.05rem;
    color: var(--sb-body);
  }
  .post .about-introduction .about-interests {
    margin: 0 0 0.5rem;
  }
  .post .about-introduction a {
    color: inherit !important;
    text-decoration: none;
  }
  .post .about-introduction a:hover {
    color: var(--sb-crimson) !important;
    text-decoration: underline;
  }
  .post .about-introduction .about-emails {
    font-size: 0.9rem;
    margin: 0 0 1.35rem;
  }
  .post .about-introduction .about-emails a {
    color: var(--sb-crimson) !important;
    font-weight: 600;
  }
  .post .about-introduction .about-emails .sep {
    color: var(--sb-faint);
    margin: 0 6px;
  }
  .post .about-introduction .about-links {
    display: flex;
    flex-wrap: wrap;
    gap: 2rem;
    margin: 0.3rem 0 0;
    padding-top: 0.55rem;
    border-top: 1px solid var(--sb-hairline);
    font-size: 0.92rem;
  }
  .post .about-introduction .about-links a {
    color: var(--sb-crimson) !important;
    font-weight: 600;
  }

  @media (max-width: 700px) {
    .post .profile.float-right {
      float: none !important;
      width: 160px;
      margin: 0 auto 1rem;
    }
    .post .about-introduction {
      padding-right: 0;
    }
    .post .profile .more-info {
      text-align: center;
    }
  }
</style>

<div class="about-introduction">
  <p class="about-emails">
    <a href="mailto:seong-joon.park@stonybrook.edu">seong-joon.park@stonybrook.edu</a>
    <span class="sep">|</span>
    <a href="mailto:joonpark2247@gmail.com">joonpark2247@gmail.com</a>
  </p>

  <p>
    I am a Postdoctoral Associate in the AI Innovation Institute (AI3) at
    <a href="https://www.stonybrook.edu/" target="_blank" rel="noopener">Stony Brook University</a>,
    mentored by Prof.
    <a href="https://ai.stonybrook.edu/people/faculty/lav-r-varshney" target="_blank" rel="noopener">Lav R. Varshney</a>.
    Previously, I was a Staff Engineer at Samsung Electronics and a Postdoctoral
    Researcher at POSTECH, and received my Ph.D. from Seoul National University.
  </p>

  <p class="about-interests">
    My research interests include quantum and classical error correction, coding
    and information theory, and AI-driven decoding.
  </p>

  <p class="about-links">
    <a href="https://scholar.google.com/citations?user=P2lWEwQAAAAJ" target="_blank" rel="noopener">Google Scholar</a>
    <a href="https://www.linkedin.com/in/seongjoonpark" target="_blank" rel="noopener">LinkedIn</a>
    <a href="{{ '/cv/' | relative_url }}">CV</a>
  </p>
</div>

<script>
  document.addEventListener('DOMContentLoaded', function () {
    document.querySelectorAll('.publications .links a').forEach(function (link) {
      var label = link.textContent.trim();
      if (label === 'HTML' || label === 'Papers') {
        link.textContent = 'Paper';
      }
    });
    document.querySelectorAll('.publications .periodical').forEach(function (periodical) {
      if (!periodical.textContent.trim()) {
        periodical.style.display = 'none';
      }
    });
    document.querySelectorAll('.post h2 a').forEach(function (link) {
      var label = link.textContent.trim().toLowerCase();
      if (label === 'news') {
        link.textContent = 'News';
      } else if (label === 'selected publications') {
        link.textContent = 'Selected Publications';
      }
    });
  });
</script>
