---
layout: default
title: News Archive
permalink: /news/
---

<h1 class="section-heading">News Archive</h1>

<ul class="pub-list">
  {% for item in site.data.news %}
  <li class="news-item">
    <span class="news-date">{{ item.date }}</span>
    <span>{{ item.text }}</span>
  </li>
  {% endfor %}
</ul>

<p style="margin-top:2rem"><a href="{{ '/' | relative_url }}" style="color:var(--blue)">&larr; Back to home</a></p>
