---
layout: page
title: Engineering Projects
permalink: /projects/
nav: true
nav_order: 1
---

{% assign projects = site.projects | sort: "title" %}
{% if projects.size > 0 %}
<ul class="portfolio-entries">
  {% for project in projects %}
    <li>
      <h2><a href="{{ project.url | relative_url }}">{{ project.title | escape }}</a></h2>
      {% if project.description %}<p>{{ project.description | escape }}</p>{% endif %}
    </li>
  {% endfor %}
</ul>
{% else %}
<p>Project write-ups will be added as they become available.</p>
{% endif %}
