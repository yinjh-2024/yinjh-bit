---
layout: default
title: People
permalink: /people/
---

<h1 class="section-heading">Current Members</h1>

<p class="team-group-label">PhD Students</p>
<div class="team-grid">
  {% for person in site.data.people.phd %}
  <div class="team-card">
    <div class="team-photo">
      {% if person.photo and person.photo != "" %}
        <img src="{{ person.photo | relative_url }}" alt="{{ person.name }}"/>
      {% else %}
        Photo
      {% endif %}
    </div>
    <h4>{{ person.name }}</h4>
    <p>PhD Student</p>
    {% if person.coadvisor %}<span class="coadvisor-badge">w/ {{ person.coadvisor }}</span>{% endif %}
  </div>
  {% endfor %}
</div>

<hr class="team-divider"/>

<p class="team-group-label">Master's Students</p>
<div class="team-grid">
  {% for person in site.data.people.masters %}
  <div class="team-card">
    <div class="team-photo">
      {% if person.photo and person.photo != "" %}
        <img src="{{ person.photo | relative_url }}" alt="{{ person.name }}"/>
      {% else %}
        Photo
      {% endif %}
    </div>
    <h4>{{ person.name }}</h4>
    <p>Master's Student</p>
    {% if person.coadvisor %}<span class="coadvisor-badge">w/ {{ person.coadvisor }}</span>{% endif %}
  </div>
  {% endfor %}
</div>

<hr class="team-divider"/>

<p class="team-group-label">Undergraduate Students</p>
<div class="team-grid">
  {% for person in site.data.people.undergrad %}
  <div class="team-card">
    <div class="team-photo">
      {% if person.photo and person.photo != "" %}
        <img src="{{ person.photo | relative_url }}" alt="{{ person.name }}"/>
      {% else %}
        Photo
      {% endif %}
    </div>
    <h4>{{ person.name }}</h4>
    <p>Undergraduate Student</p>
  </div>
  {% endfor %}
</div>

<hr class="team-divider"/>

<p class="team-group-label">Alumni</p>
<div class="team-grid">
  {% for person in site.data.people.alumni %}
  <div class="team-card">
    <div class="team-photo">
      {% if person.photo and person.photo != "" %}
        <img src="{{ person.photo | relative_url }}" alt="{{ person.name }}"/>
      {% else %}
        Photo
      {% endif %}
    </div>
    <h4>{{ person.name }}</h4>
    <p>{{ person.degree }} &middot; Now at {{ person.now }}</p>
  </div>
  {% endfor %}
</div>

<hr class="team-divider"/>

<p class="team-group-label">Lab Life</p>
<div class="gallery-grid">
  <div class="gallery-item">Photo Placeholder</div>
  <div class="gallery-item">Photo Placeholder</div>
  <div class="gallery-item">Photo Placeholder</div>
  <div class="gallery-item">Photo Placeholder</div>
  <div class="gallery-item">Photo Placeholder</div>
  <div class="gallery-item">Photo Placeholder</div>
</div>
