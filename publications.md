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

<p class="team-group-label" style="margin-top: 2.5rem;">Thesis</p>
<ul class="pub-list">
  {% for pub in site.data.publications.thesis %}
  <li class="pub-item">
    <div class="pub-title">{{ pub.title }}</div>
    <div class="pub-authors">{{ pub.authors | markdownify | remove: '<p>' | remove: '</p>' | strip }}</div>
    <div><span class="pub-venue">{{ pub.venue }}</span>{% if pub.year %} &middot; <span class="pub-year">{{ pub.year }}</span>{% endif %}</div>
  </li>
  {% endfor %}
</ul>

<p class="team-group-label" style="margin-top: 2.5rem;">Selected Oral Presentations</p>
<ul class="pub-list">
  {% for talk in site.data.publications.talks %}
  <li class="pub-item">
    <div class="pub-title">{{ talk.title }}</div>
    <div><span class="pub-venue">{{ talk.venue }}</span> &middot; <span class="pub-year">{{ talk.location }}</span> &middot; <span class="pub-year">{{ talk.year }}</span></div>
  </li>
  {% endfor %}
</ul>

<p class="team-group-label" style="margin-top: 2.5rem;">Preprint</p>
<ul class="pub-list">
  {% for pub in site.data.publications.preprint %}
  <li class="pub-item">
    <div class="pub-title">{{ pub.title }}</div>
    <div class="pub-authors">{{ pub.authors | markdownify | remove: '<p>' | remove: '</p>' | strip }}</div>
    {% if pub.venue %}<div><span class="pub-venue">{{ pub.venue }}</span></div>{% endif %}
  </li>
  {% endfor %}
</ul>
