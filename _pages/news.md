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
</style>

{% include news.liquid %}
