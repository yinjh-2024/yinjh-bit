---
layout: default
title: About
---

<div class="about-grid">
  <div class="profile-photo">Photo</div>
  <div class="about-bio">
    <h2>Prof. [Your Name]</h2>
    <p class="title">Associate Professor &middot; Department of Aerospace Engineering &middot; [University Name]</p>
    <p>
      Lorem ipsum dolor sit amet, consectetur adipiscing elit. Our research focuses on
      [research area], with applications in [application domain]. We aim to [mission statement].
    </p>
    <p>Previously at [Previous Institution]. Ph.D. from [University], [Year].</p>
    <a href="{{ '/assets/cv.pdf' | relative_url }}" class="btn">Download CV</a>
  </div>
</div>

<div class="news-block">
  <h3>Recent News</h3>
  {% for item in site.data.news %}
  <div class="news-item">
    <span class="news-date">{{ item.date }}</span>
    <span>{{ item.text }}</span>
  </div>
  {% endfor %}
</div>
