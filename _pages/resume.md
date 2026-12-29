---
layout: page
title: Resume
permalink: /resume/
nav: true
nav_order: 4
resume_pdf: /assets/pdf/joshua-smith-resume.pdf
---

{% assign resume = site.static_files | where: "path", page.resume_pdf | first %}
{% if resume %}
{% assign resume_url = resume.path | relative_url %}
  <p><a href="{{ resume_url }}">Open Joshua Smith’s resume (PDF)</a></p>
  <iframe class="resume-preview" src="{{ resume_url }}" title="Joshua Smith’s resume (PDF)" loading="lazy"></iframe>
{% else %}
  <p>A PDF resume will be posted here when available.</p>
{% endif %}

## Education

**Brigham Young University**  
Chemical Engineering, undergraduate  
Expected graduation April 2030
