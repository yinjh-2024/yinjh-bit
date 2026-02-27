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
