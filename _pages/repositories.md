---
layout: page
permalink: /repositories/
title: repositories
description: Selected open source projects.
nav: true
nav_order: 4
---

<div class="row row-cols-1 row-cols-md-2">
  {% for repo in site.data.repositories.github_repos %}
    {% include repository/repo_card.liquid repo=repo %}
  {% endfor %}
</div>

More on [my GitHub profile](https://github.com/renatocastro33).
