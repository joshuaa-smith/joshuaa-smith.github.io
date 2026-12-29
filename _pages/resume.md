---
layout: page
title: Resume
permalink: /resume/
nav: true
nav_order: 4
resume_pdf: /assets/pdf/joshua-smith-resume.pdf
resume_preview: /assets/pdf/joshua-smith-resume-preview.webp
---

{% assign resume = site.static_files | where: "path", page.resume_pdf | first %}
{% if resume %}
{% assign resume_url = resume.path | relative_url %}
  <div>
    <p><a href="{{ resume_url }}">Open Joshua Smith’s resume (PDF)</a></p>
    {% assign preview = site.static_files | where: "path", page.resume_preview | first %}
    {% if preview %}
      <img class="resume-preview" src="{{ preview.path | relative_url }}" alt="Preview of Joshua Smith’s resume" loading="lazy">
    {% else %}
      <iframe class="resume-preview" src="{{ resume_url }}" title="Joshua Smith’s resume (PDF)" loading="lazy"></iframe>
    {% endif %}
  </div>
{% else %}
  <p>A PDF resume will be posted here when available.</p>
{% endif %}

## Education

**Brigham Young University**  
Chemical Engineering, undergraduate  
Expected graduation April 2030
