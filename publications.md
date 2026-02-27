---
layout: default
title: Publications
permalink: /publications/
---

<h1 class="section-heading">Publications</h1>

<p class="team-group-label">Refereed Journal</p>
<ul class="pub-list">
  {% for pub in site.data.publications.journal %}
  <li class="pub-item">
    <div class="pub-title">{{ pub.title }}</div>
    <div class="pub-authors">{{ pub.authors | markdownify | remove: '<p>' | remove: '</p>' | strip }}</div>
    <div><span class="pub-venue">{{ pub.venue }}</span> &middot; <span class="pub-year">{{ pub.year }}</span></div>
  </li>
  {% endfor %}
</ul>

<p class="team-group-label" style="margin-top: 2.5rem;">Refereed Conference Paper</p>
<ul class="pub-list">
  {% for pub in site.data.publications.conference %}
  <li class="pub-item">
    <div class="pub-title">{{ pub.title }}</div>
    <div class="pub-authors">{{ pub.authors | markdownify | remove: '<p>' | remove: '</p>' | strip }}</div>
    <div><span class="pub-venue">{{ pub.venue }}</span> &middot; <span class="pub-year">{{ pub.year }}</span></div>
  </li>
  {% endfor %}
</ul>
