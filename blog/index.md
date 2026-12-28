---
title: News
nav:
  order: 4
  tooltip: Lab news and updates
permalink: /news/
---

# {% include icon.html icon="fa-solid fa-newspaper" %}News

Latest news and updates from the BioMind Lab.

{% include section.html %}

{% include search-box.html %}

{% include tags.html tags=site.tags %}

{% include search-info.html %}

{% include list.html data="posts" component="post-excerpt" %}
