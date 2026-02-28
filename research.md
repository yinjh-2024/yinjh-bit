---
layout: default
title: Research
permalink: /research/
---

<h1 class="section-heading">Research</h1>

<div class="cards">
  {% for project in site.data.research %}
  <div class="card">
    <div class="card-img">
      {% if project.image and project.image != "" %}
        <img src="{{ project.image | relative_url }}" alt="{{ project.title }}"/>
      {% else %}
        Image Placeholder
      {% endif %}
    </div>
    <h4>{{ project.title }}</h4>
    <p>{{ project.description }}</p>
  </div>
  {% endfor %}
</div>

<p class="team-group-label" style="margin-top: 2.5rem;">Funding</p>
<ul class="pub-list">
  {% for grant in site.data.funding %}
  <li class="pub-item">
    <div class="pub-title">{{ grant.title }}</div>
    <div>
      <span class="pub-venue">{{ grant.agency }}</span> &middot;
      <span class="pub-year">{{ grant.role }}</span> &middot;
      <span class="pub-year">{{ grant.amount }}</span>
    </div>
  </li>
  {% endfor %}
</ul>
