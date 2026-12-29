---
layout: page
title: Research
permalink: /research/
nav: true
nav_order: 2
---

{% assign entries = site.research | sort: "title" %}
{% if entries.size > 0 %}
<ul class="portfolio-entries">
  {% for entry in entries %}
    <li>
      <h2><a href="{{ entry.url | relative_url }}">{{ entry.title | escape }}</a></h2>
      {% if entry.description %}<p>{{ entry.description | escape }}</p>{% endif %}
    </li>
  {% endfor %}
</ul>
{% else %}
<p>Research entries will appear here when there is work cleared for public sharing.</p>
{% endif %}
