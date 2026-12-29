---
layout: page
permalink: /publications/
title: Publications
description:
nav: true
nav_order: 2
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

  /* Section headings */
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

  /* Category filter tabs */
  .post .pub-tabs {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin: 0.25rem 0 0.9rem;
  }
  .post .pub-tab {
    appearance: none;
    -webkit-appearance: none;
    background: var(--sb-card);
    border: 1px solid var(--sb-border);
    border-radius: 6px;
    padding: 6px 14px;
    font-family: inherit;
    font-size: 0.86rem;
    font-weight: 500;
    line-height: 1.4;
    color: var(--sb-body);
    cursor: pointer;
    transition:
      border-color 0.15s ease,
      color 0.15s ease,
      background-color 0.15s ease;
  }
  .post .pub-tab:hover {
    border-color: var(--sb-crimson);
    color: var(--sb-crimson);
  }
  .post .pub-tab.is-active {
    background: var(--sb-crimson);
    border-color: var(--sb-crimson);
    color: var(--sb-on-crimson);
    font-weight: 600;
  }
  .post .pub-tab:focus-visible {
    outline: 2px solid var(--sb-crimson);
    outline-offset: 2px;
  }
</style>

<div class="publications">
  <div class="pub-tabs" role="tablist" aria-label="Filter publications by category">
    <button type="button" class="pub-tab is-active" data-filter="all" role="tab" aria-selected="true">All</button>
    <button type="button" class="pub-tab" data-filter="preprint" role="tab" aria-selected="false">Preprint</button>
    <button type="button" class="pub-tab" data-filter="journal" role="tab" aria-selected="false">Journal</button>
    <button type="button" class="pub-tab" data-filter="conference" role="tab" aria-selected="false">Conference</button>
  </div>

  {% bibliography --query @* %}
</div>

<script>
  document.addEventListener('DOMContentLoaded', function () {
    var lists = document.querySelectorAll('.publications ol.bibliography');

    function matches(filter, cls) {
      if (filter === 'all') return true;
      if (filter === 'preprint') return cls.indexOf('publication-unpublished') !== -1;
      if (filter === 'journal') return cls.indexOf('publication-article') !== -1;
      if (filter === 'conference') {
        return cls.indexOf('publication-inproceedings') !== -1 || cls.indexOf('publication-incollection') !== -1;
      }
      return true;
    }

    function applyFilter(filter) {
      document.querySelectorAll('.pub-tab').forEach(function (tab) {
        var active = tab.getAttribute('data-filter') === filter;
        tab.classList.toggle('is-active', active);
        tab.setAttribute('aria-selected', active ? 'true' : 'false');
      });

      lists.forEach(function (list) {
        var visible = 0;
        var lastVisible = null;
        list.querySelectorAll(':scope > li').forEach(function (li) {
          var row = li.querySelector('.row');
          var cls = row ? row.className : '';
          var show = matches(filter, cls);
          li.style.display = show ? '' : 'none';
          li.classList.remove('first-visible', 'last-visible');
          if (show) {
            if (visible === 0) li.classList.add('first-visible');
            lastVisible = li;
            visible += 1;
          }
        });
        if (lastVisible) lastVisible.classList.add('last-visible');
        list.style.display = visible ? '' : 'none';
        var heading = list.previousElementSibling;
        if (heading && heading.classList.contains('bibliography')) {
          heading.style.display = visible ? '' : 'none';
        }
      });
    }

    // Rename the default "HTML" link label to "Paper"
    document.querySelectorAll('.publications .links a').forEach(function (link) {
      var label = link.textContent.trim();
      if (label === 'HTML' || label === 'Papers') {
        link.textContent = 'Paper';
      }
    });

    // Hide empty periodical lines (and the bare arXiv year line on preprints)
    document.querySelectorAll('.publications .periodical').forEach(function (periodical) {
      var text = periodical.textContent.trim();
      var isUnpublished = periodical.closest('.publication-unpublished');
      if (!text || (isUnpublished && /^\d{4}$/.test(text))) {
        periodical.style.display = 'none';
      }
    });

    document.querySelectorAll('.pub-tab').forEach(function (tab) {
      tab.addEventListener('click', function () {
        applyFilter(tab.getAttribute('data-filter'));
      });
    });
  });
</script>
