---
layout: default
title: Teaching
permalink: /teaching/
---

<h1 class="section-heading">Teaching</h1>

<ul class="course-list">
  {% for course in site.data.courses %}
  <li class="course-item">
    <span class="course-code">{{ course.code }}</span>
    <span class="course-name">{{ course.name }}</span>
    <span class="course-term">{{ course.term }}</span>
  </li>
  {% endfor %}
</ul>
