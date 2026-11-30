---
layout: page
title: projects
permalink: /projects/
description: From satellite imagery to pharmacy networks, I applied AI across industries.
nav: false
nav_order: 9
---

<!-- pages/projects.md — projects grouped into chapters (tabs), newest first.
     Chapters live in _data/project_tree.yml; a project joins one with `branch: <key>`. -->
{%- assign n = 0 -%}
<div class="projects project-tabs">
  <div class="ptabs" role="tablist" aria-label="Project chapters">
    {%- for branch in site.data.project_tree %}
    {%- assign branch_projects = site.projects | where: "branch", branch.key -%}
    {%- assign branch_size = branch_projects.size | plus: branch.extras.size %}
    <button class="ptab" type="button" role="tab" id="tab-{{ branch.key }}" aria-controls="panel-{{ branch.key }}" aria-selected="{% if forloop.first %}true{% else %}false{% endif %}" {% unless forloop.first %}tabindex="-1"{% endunless %} data-key="{{ branch.key }}">
      <span class="ptab-years">{{ branch.years }}</span>
      <span class="ptab-title">{{ branch.title }}</span>
      <span class="ptab-org">{{ branch.org }} <b>{{ branch_size }}</b></span>
    </button>
    {%- endfor %}
  </div>

  {%- for branch in site.data.project_tree %}
  {%- assign branch_projects = site.projects | where: "branch", branch.key | sort: "importance" %}
  <section class="ptab-panel" role="tabpanel" id="panel-{{ branch.key }}" aria-labelledby="tab-{{ branch.key }}" {% unless forloop.first %}hidden{% endunless %}>
    {%- if branch.summary %}<p class="ptab-summary">{{ branch.summary }}</p>{% endif %}
    <ol class="project-index">
      {%- assign n = 0 -%}
      {%- for project in branch_projects -%}
        {%- assign n = n | plus: 1 -%}
        {% include project_row.html p=project index=n %}
      {%- endfor -%}
      {%- for extra in branch.extras -%}
        {%- assign n = n | plus: 1 -%}
        {% include project_row.html p=extra index=n extra=true %}
      {%- endfor %}
    </ol>
  </section>
  {%- endfor %}
</div>

<script>
  (function () {
    var tabs = Array.prototype.slice.call(document.querySelectorAll('.ptab'));
    if (!tabs.length) return;
    function show(tab, focus) {
      tabs.forEach(function (t) {
        var on = t === tab;
        t.setAttribute('aria-selected', on ? 'true' : 'false');
        t.setAttribute('tabindex', on ? '0' : '-1');
        document.getElementById(t.getAttribute('aria-controls')).hidden = !on;
      });
      if (focus) tab.focus();
      if (history.replaceState) history.replaceState(null, '', '#' + tab.dataset.key);
    }
    tabs.forEach(function (t, i) {
      t.addEventListener('click', function () { show(t); });
      t.addEventListener('keydown', function (e) {
        var k = e.key, j = null;
        if (k === 'ArrowRight') j = (i + 1) % tabs.length;
        if (k === 'ArrowLeft') j = (i - 1 + tabs.length) % tabs.length;
        if (k === 'Home') j = 0;
        if (k === 'End') j = tabs.length - 1;
        if (j !== null) { e.preventDefault(); show(tabs[j], true); }
      });
    });
    var start = tabs.filter(function (t) { return '#' + t.dataset.key === location.hash; })[0];
    if (start) show(start);
  })();
</script>
