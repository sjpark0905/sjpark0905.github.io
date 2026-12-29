---
layout: page
title: News
permalink: /news/
nav: true
nav_order: 3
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
  .post .post-header .post-description {
    color: var(--sb-muted);
    font-size: 0.95rem;
    margin: 0 0 1rem;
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
    width: 110px !important;
    padding: 0.55rem 0 !important;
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
    padding: 0.55rem 0 !important;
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
  .post .news table tr {
    border-bottom: 1px solid var(--sb-hairline);
  }
  .post .news table tr:last-child {
    border-bottom: none;
  }
</style>

{% include news.liquid %}
