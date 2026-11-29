---
layout: page
permalink: /team/
title: Team
description:
nav: true
nav_order: 3.5
---

{% comment %} Member data lives in _data/team.yml; photos go in assets/img/team/. {% endcomment %}

<style>
  .team-section { margin: 0.5rem 0 2rem; }
  .team-section h2 { font-size: 1.35rem; margin-bottom: 1rem; }
  .team-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 1rem; }
  .team-card {
    display: flex; gap: 0.9rem; align-items: flex-start;
    padding: 0.9rem; border: 1px solid var(--global-divider-color);
    border-radius: 10px; background: var(--global-card-bg-color);
  }
  .team-avatar {
    flex: 0 0 72px; width: 72px; height: 72px; border-radius: 50%;
    object-fit: cover; display: flex; align-items: center; justify-content: center;
    background: var(--global-theme-color); color: #fff; font-weight: 600; font-size: 1.4rem;
  }
  .team-info { min-width: 0; }
  .team-name { font-weight: 600; font-size: 1.05rem; margin: 0; }
  .team-meta { color: var(--global-text-color-light); font-size: 0.88rem; margin: 0.1rem 0 0.35rem; }
  .team-text { font-size: 0.9rem; margin: 0.15rem 0; }
  .team-links { margin-top: 0.35rem; font-size: 1rem; }
  .team-links a { margin-right: 0.6rem; color: var(--global-text-color-light); }
  .team-links a:hover { color: var(--global-theme-color); }
</style>

{% for group in (1..2) %}
{% if group == 1 %}{% assign members = site.data.team.current %}{% assign heading = "Current Members" %}
{% else %}{% assign members = site.data.team.alumni %}{% assign heading = "Alumni" %}{% endif %}
{% if members and members.size > 0 %}

<div class="team-section">
  <h2>{{ heading }}</h2>
  <div class="team-grid">
    {% for m in members %}
    <div class="team-card">
      {% if m.photo %}
      <img class="team-avatar" src="{{ '/assets/img/team/' | append: m.photo | relative_url }}" alt="{{ m.name }}" loading="lazy">
      {% else %}
      {% assign words = m.name | split: " " %}
      <div class="team-avatar" aria-hidden="true">{{ words.first | slice: 0 }}{% if words.size > 1 %}{{ words.last | slice: 0 }}{% endif %}</div>
      {% endif %}
      <div class="team-info">
        <p class="team-name">{% if m.website %}<a href="{{ m.website }}" target="_blank" rel="noopener">{{ m.name }}</a>{% else %}{{ m.name }}{% endif %}</p>
        <p class="team-meta">{{ m.role }}{% if m.role and m.years %} · {% endif %}{{ m.years }}</p>
        {% if m.research %}<p class="team-text"><strong>Research:</strong> {{ m.research }}</p>{% endif %}
        {% if m.next %}<p class="team-text"><strong>Next:</strong> {{ m.next }}</p>{% endif %}
        {% if m.note %}<p class="team-text">{{ m.note }}</p>{% endif %}
        {% if m.github or m.linkedin or m.email %}
        <div class="team-links">
          {% if m.email %}<a href="mailto:{{ m.email }}" title="Email"><i class="fa-solid fa-envelope"></i></a>{% endif %}
          {% if m.github %}<a href="https://github.com/{{ m.github }}" target="_blank" rel="noopener" title="GitHub"><i class="fa-brands fa-github"></i></a>{% endif %}
          {% if m.linkedin %}<a href="{{ m.linkedin }}" target="_blank" rel="noopener" title="LinkedIn"><i class="fa-brands fa-linkedin"></i></a>{% endif %}
        </div>
        {% endif %}
      </div>
    </div>
    {% endfor %}
  </div>
</div>
{% endif %}
{% endfor %}
