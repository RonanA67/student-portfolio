---
layout: default
title: "Ronan Alo’s Portfolio | Projects"
wide_content: true
permalink: /projects/
---

<div class="gallery-container">
<div class="project-gallery">
    {% for project in site.projects %}
      <div class="gallery-item">
        <a href="{{ project.url | relative_url }}">
          {% if project.thumbnail %}
            <img class="gallery-thumbnail" src="{{ project.thumbnail | relative_url }}" alt="" />
          {% elsif project.image %}
            <img src="{{ project.image | relative_url }}" alt="{{ project.title }}" />
          {% elsif project.icon %}
            <span class="gallery-icon" aria-hidden="true"><i class="bi {{ project.icon }}"></i></span>
          {% endif %}
          <p>{{ project.title}}</p>
        </a>
      </div>
    {% endfor %}
</div>
</div>
