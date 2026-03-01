---
layout: default
title: Publications
permalink: /publications/
---

<h2 class="section-heading">Refereed Journal Papers</h2>
<ul class="pub-list">
  {% for pub in site.data.publications.journal %}
  <li class="pub-item">
    <div class="pub-title">{% if pub.url %}<a href="{{ pub.url }}" target="_blank" rel="noopener">{{ pub.title }}</a>{% else %}{{ pub.title }}{% endif %}</div>
    <div class="pub-authors">{{ pub.authors | markdownify | remove: '<p>' | remove: '</p>' | strip }}</div>
    <div><span class="pub-venue">{{ pub.venue }}</span> &middot; <span class="pub-year">{{ pub.year }}</span></div>
  </li>
  {% endfor %}
</ul>

<h2 class="section-heading" style="margin-top: 3rem;">Refereed Conference Papers</h2>
<ul class="pub-list">
  {% for pub in site.data.publications.conference %}
  <li class="pub-item">
    <div class="pub-title">{% if pub.url %}<a href="{{ pub.url }}" target="_blank" rel="noopener">{{ pub.title }}</a>{% else %}{{ pub.title }}{% endif %}</div>
    <div class="pub-authors">{{ pub.authors | markdownify | remove: '<p>' | remove: '</p>' | strip }}</div>
    <div><span class="pub-venue">{{ pub.venue }}</span> &middot; <span class="pub-year">{{ pub.year }}</span></div>
  </li>
  {% endfor %}
</ul>

<h2 class="section-heading" style="margin-top: 3rem;">Thesis</h2>
<ul class="pub-list">
  {% for pub in site.data.publications.thesis %}
  <li class="pub-item">
    <div class="pub-title">{{ pub.title }}</div>
    <div class="pub-authors">{{ pub.authors | markdownify | remove: '<p>' | remove: '</p>' | strip }}</div>
    <div><span class="pub-venue">{{ pub.venue }}</span>{% if pub.year %} &middot; <span class="pub-year">{{ pub.year }}</span>{% endif %}</div>
  </li>
  {% endfor %}
</ul>

<h2 class="section-heading" style="margin-top: 3rem;">Selected Oral Presentations</h2>
<ul class="pub-list">
  {% for talk in site.data.publications.talks %}
  <li class="pub-item">
    <div class="pub-title">{{ talk.title }}</div>
    <div><span class="pub-venue">{{ talk.venue }}</span> &middot; <span class="pub-year">{{ talk.location }}</span> &middot; <span class="pub-year">{{ talk.year }}</span></div>
  </li>
  {% endfor %}
</ul>

<h2 class="section-heading" style="margin-top: 3rem;">Preprint</h2>
<ul class="pub-list">
  {% for pub in site.data.publications.preprint %}
  <li class="pub-item">
    <div class="pub-title">{{ pub.title }}</div>
    <div class="pub-authors">{{ pub.authors | markdownify | remove: '<p>' | remove: '</p>' | strip }}</div>
    {% if pub.venue %}<div><span class="pub-venue">{{ pub.venue }}</span></div>{% endif %}
  </li>
  {% endfor %}
</ul>
