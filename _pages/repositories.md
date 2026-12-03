---
layout: page
permalink: /repositories/
title: repositories
description: Code behind my projects. Cards link to GitHub.
nav: true
nav_order: 5
---

{% for user in site.data.repositories.github_users %}
<p class="repo-profile-link">
  <a href="https://github.com/{{ user }}" target="_blank" rel="noopener"><i class="fa-brands fa-github" aria-hidden="true"></i> github.com/{{ user }}</a>
</p>
{% endfor %}

{% for group in site.data.repositories.repo_groups %}

## {{ group.title }}

<div class="repo-grid">
  {% for item in group.repos %}
    {% include repository/repo_card.liquid item=item %}
  {% endfor %}
</div>
{% endfor %}
