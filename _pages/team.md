---
layout: page
permalink: /team/
title: Team
description:
nav: true
nav_order: 3.5
---

{% comment %} Content lives in _data/team.yml; photos go in assets/img/team/. {% endcomment %}

<style>
  .team-intro { margin-bottom: 2rem; }
  .team-section { margin-bottom: 2.5rem; }
  .team-section h2 { font-size: 1.9rem; font-weight: 300; margin-bottom: 1.1rem; }
  .team-card {
    display: flex; gap: 1.4rem; align-items: stretch;
    margin-bottom: 1.2rem; border-radius: 4px; overflow: hidden;
    background: var(--global-card-bg-color);
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.12);
  }
  .team-photo {
    flex: 0 0 150px; width: 150px; min-height: 180px; object-fit: cover; object-position: center 20%;
    display: flex; align-items: center; justify-content: center;
    background: var(--global-theme-color); color: #fff; font-size: 2.4rem; font-weight: 300;
  }
  .team-body { padding: 1rem 1.2rem 1rem 0; min-width: 0; }
  .team-name { font-size: 1.25rem; margin: 0 0 0.2rem; }
  .team-position { color: var(--global-text-color-light); margin: 0 0 0.5rem; }
  .team-bio { font-size: 0.92rem; margin: 0 0 0.6rem; }
  .team-links a { color: var(--global-theme-color); margin-right: 0.9rem; font-size: 1rem; }
  .team-location { font-size: 0.82rem; color: var(--global-text-color-light); margin-top: 0.4rem; }
  @media (max-width: 576px) {
    .team-card { flex-direction: column; gap: 0; }
    .team-photo { flex: none; width: 100%; height: 260px; }
    .team-body { padding: 1rem; }
  }
</style>

{% if site.data.team.intro %}<p class="team-intro">{{ site.data.team.intro }}</p>{% endif %}

{% for section in site.data.team.sections %}
{% if section.members and section.members.size > 0 %}

<div class="team-section">
  <h2>{{ section.title }}</h2>
  {% for m in section.members %}
  <div class="team-card">
    {% if m.photo %}
    <img class="team-photo" src="{{ '/assets/img/team/' | append: m.photo | relative_url }}" alt="{{ m.name }}" loading="lazy">
    {% else %}
    {% assign words = m.name | split: " " %}
    <div class="team-photo" aria-hidden="true">{{ words.first | slice: 0 }}{% if words.size > 1 %}{{ words.last | slice: 0 }}{% endif %}</div>
    {% endif %}
    <div class="team-body">
      <h3 class="team-name">{% if m.website %}<a href="{{ m.website }}" target="_blank" rel="noopener">{{ m.name }}</a>{% else %}{{ m.name }}{% endif %}</h3>
      {% if m.position %}<p class="team-position">{{ m.position }}</p>{% endif %}
      {% if m.bio %}<p class="team-bio">{{ m.bio }}</p>{% endif %}
      {% if m.email or m.linkedin or m.github or m.scholar or m.website %}
      <div class="team-links">
        {% if m.email %}<a href="mailto:{{ m.email }}" title="Email"><i class="fa-solid fa-envelope"></i></a>{% endif %}
        {% if m.linkedin %}<a href="{{ m.linkedin }}" target="_blank" rel="noopener" title="LinkedIn"><i class="fa-brands fa-linkedin"></i></a>{% endif %}
        {% if m.github %}<a href="https://github.com/{{ m.github }}" target="_blank" rel="noopener" title="GitHub"><i class="fa-brands fa-github"></i></a>{% endif %}
        {% if m.scholar %}<a href="https://scholar.google.com/citations?user={{ m.scholar }}" target="_blank" rel="noopener" title="Google Scholar"><i class="ai ai-google-scholar"></i></a>{% endif %}
        {% if m.website %}<a href="{{ m.website }}" target="_blank" rel="noopener" title="Website"><i class="fa-solid fa-globe"></i></a>{% endif %}
      </div>
      {% endif %}
      {% if m.location %}<div class="team-location"><i class="fa-solid fa-thumbtack"></i> {{ m.location }}</div>{% endif %}
    </div>
  </div>
  {% endfor %}
</div>
{% endif %}
{% endfor %}
