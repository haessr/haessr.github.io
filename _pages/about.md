---
layout: default
title: "About"
permalink: /about/
---

<div class="about-container">
  <section class="landing">
    <h1 class="landing-title">{{ site.author.name }}</h1>
    <p class="landing-subtitle">
      I build things with intention. Mostly with Rails. Always with care.
    </p>
    <p class="landing-tagline">
      Living in Spain 🇪🇸 | Open to remote opportunities worldwide.
    </p>
    <div class="landing-links">
      {% include profile_links.html %}
      <div class="dropdown">
        <button type="button" class="button" tabindex="0" aria-haspopup="true">Download CV ▾</button>
        <div class="dropdown-options">
          <a href="{{ site.author.cv.en }}">English 🇬🇧</a>
          <a href="{{ site.author.cv.es }}">Español 🇪🇸</a>
        </div>
      </div>
    </div>
  </section>

  <section class="projects-grid">
    {% for project in site.data.projects %}
      {% unless project.hidden %}
        {% include project_card.html project=project %}
      {% endunless %}
    {% endfor %}
  </section>
</div>
