---
layout: default
title: About
---

<div class="home-hero">
  <div class="home-hero-content">
    <p class="hero-welcome">Welcome to</p>
    <h1 class="hero-title">Yin Research Lab</h1>
    <a href="{{ '/research/' | relative_url }}" class="hero-btn">Learn More &rarr;</a>
  </div>
</div>

<div class="page">
  <div class="container">

    <div class="about-grid">
      <div class="profile-photo"><img src="{{ '/assets/images/JianhuaYin.png' | relative_url }}" alt="Prof. Jianhua Yin"/></div>
      <div class="about-bio">
        <h2>Jianhua Yin, Ph.D.</h2>
        <p class="title">Associate Professor &middot; School of Aerospace Engineering &middot; Beijing Institute of Technology</p>
        <p>
          Prof. Jianhua Yin is an Associate Professor in the School of Aerospace Engineering at Beijing Institute of Technology (since June 2025).
          His research focuses on autonomous ground vehicles, intelligent transportation systems, uncertainty quantification, and reliability-based design optimization,
          with emphasis on machine learning methods for engineering applications.
        </p>
        <p>
          Previously, he was an Assistant Professor at the Intelligent Transportation Systems Research Center, Wuhan University of Technology (2023–2025),
          and a Postdoctoral Research Fellow at the University of Michigan (2022–2023).
          He received his Ph.D. in Mechanical Engineering from Purdue University (2022) under the supervision of Prof. Xiaoping Du,
          his M.S. in Geological Engineering from Nanjing University (2017), and his B.E. from Chang'an University (2014).
        </p>
        <a href="{{ '/assets/documents/personal_infor.pdf' | relative_url }}" class="btn">Download CV</a>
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

  </div>
</div>
