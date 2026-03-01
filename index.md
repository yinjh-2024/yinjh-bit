---
layout: default
title: About
---

<div class="home-hero">
  <div class="hero-slides">

    <div class="hero-slide active" style="background: linear-gradient(135deg, #8B3A14 0%, #5a2008 50%, #1A6B35 100%);">
      <div class="hero-slide-inner">
        <p class="hero-welcome">Welcome to</p>
        <h1 class="hero-title">Yin Research Lab</h1>
        <p class="hero-tagline">Autonomous · Intelligent · Reliable</p>
        <a href="{{ '/research/' | relative_url }}" class="hero-btn">Explore Our Research &rarr;</a>
      </div>
    </div>

    <div class="hero-slide" style="background: linear-gradient(135deg, #1A6B35 0%, #0f4020 50%, #8B3A14 100%);">
      <div class="hero-slide-inner">
        <p class="hero-label">Research Area</p>
        <h2 class="hero-slide-title">Autonomous Ground Vehicles</h2>
        <p class="hero-slide-desc">Reliability-based path planning and control for off-road autonomous vehicles operating under uncertain terrain conditions.</p>
        <a href="{{ '/research/' | relative_url }}" class="hero-btn">Learn More &rarr;</a>
      </div>
    </div>

    <div class="hero-slide" style="background: linear-gradient(135deg, #5a2008 0%, #8B3A14 50%, #2d5a1e 100%);">
      <div class="hero-slide-inner">
        <p class="hero-label">Research Area</p>
        <h2 class="hero-slide-title">Intelligent Transportation Systems</h2>
        <p class="hero-slide-desc">Vehicle platooning, lane change decision-making, and cooperative control at autonomous intersections.</p>
        <a href="{{ '/research/' | relative_url }}" class="hero-btn">Learn More &rarr;</a>
      </div>
    </div>

    <div class="hero-slide" style="background: linear-gradient(135deg, #0f4020 0%, #1A6B35 50%, #6b2a0f 100%);">
      <div class="hero-slide-inner">
        <p class="hero-label">Research Area</p>
        <h2 class="hero-slide-title">Uncertainty Quantification</h2>
        <p class="hero-slide-desc">Machine learning methods for high-dimensional reliability analysis and surrogate modeling in engineering design.</p>
        <a href="{{ '/research/' | relative_url }}" class="hero-btn">Learn More &rarr;</a>
      </div>
    </div>

  </div>

  <div class="hero-dots">
    <button class="hero-dot active" data-slide="0" aria-label="Slide 1"></button>
    <button class="hero-dot" data-slide="1" aria-label="Slide 2"></button>
    <button class="hero-dot" data-slide="2" aria-label="Slide 3"></button>
    <button class="hero-dot" data-slide="3" aria-label="Slide 4"></button>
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
      {% for item in site.data.news limit:5 %}
      <div class="news-item">
        <span class="news-date">{{ item.date }}</span>
        <span>{{ item.text }}</span>
      </div>
      {% endfor %}
      {% if site.data.news.size > 5 %}
      <p class="news-archive-link"><a href="{{ '/news/' | relative_url }}">View all news &rarr;</a></p>
      {% endif %}
    </div>

  </div>
</div>
