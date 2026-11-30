---
layout: page
title: projects
permalink: /projects/
description: From satellite imagery to pharmacy networks, I applied AI across industries.
nav: true
nav_order: 3
display_categories: [work, fun]
horizontal: false
---

<!-- pages/projects.md — editorial numbered index -->
<div class="projects">
{%- if site.enable_project_categories and page.display_categories %}
  {%- for category in page.display_categories %}
  {%- assign categorized_projects = site.projects | where: "category", category -%}
  {%- if categorized_projects.size > 0 %}
  {%- assign sorted_projects = categorized_projects | sort: "importance" %}
  <section class="project-section">
    <h2 class="project-section-head"><span>{{ category }}</span><b>{{ sorted_projects.size }} case studies</b></h2>
    <ol class="project-index">
    {%- for project in sorted_projects -%}
      {% include project_row.html index=forloop.index %}
    {%- endfor %}
    </ol>
  </section>
  {%- endif %}
  {%- endfor %}
{%- else -%}
  {%- assign sorted_projects = site.projects | sort: "importance" -%}
  <section class="project-section">
    <ol class="project-index">
    {%- for project in sorted_projects -%}
      {% include project_row.html index=forloop.index %}
    {%- endfor %}
    </ol>
  </section>
{%- endif -%}
</div>
