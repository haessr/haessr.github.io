---
layout: default
title: "About"
permalink: /about/
---

<div class="about-container">
  <section class="landing">
    <h1 class="landing-title">Haess Romani</h1>
    <p class="landing-subtitle" id="rotating-subtitle">
      I build things with intention. Mostly with Rails. Always with care.
    </p>
    <p class="landing-tagline">
      Living in Spain 🇪🇸 | Open to remote opportunities worldwide.
    </p>
    <div class="landing-links">
      <a href="https://www.linkedin.com/in/haessr" target="_blank" class="button">LinkedIn</a>
      <a href="https://github.com/haessr" target="_blank" class="button">GitHub</a>
      <a href="https://x.com/haessr" target="_blank" class="button">X</a>
      <a href="https://www.youtube.com/@haessbuilds" target="_blank" class="button">YouTube</a>
      <div class="dropdown">
      <button type="button" class="button" tabindex="0" aria-haspopup="true">Download CV ▾</button>
      <div class="dropdown-options">
        <a href="https://drive.google.com/uc?export=download&id=1LD9Ozwb3xhGbOJq9AitEscMHgINIa8Rn">English 🇬🇧</a>
        <a href="https://drive.google.com/uc?export=download&id=1HVwXTL1PvkUyoqC8hxqqNCWApodUg6ZX">Español 🇪🇸</a>
        <!-- <a href="https://drive.google.com/uc?export=download&id=FRENCH_FILE_ID">Français 🇫🇷</a> -->
      </div>
    </div>
    </div>
  </section>

  <section class="projects-grid">
    {% for project in site.data.projects %}
    {% unless project.hidden %}
      <div class="project-card">
        <span class="status-badge status-{{ project.status | downcase }}">{{ project.status }}</span>
        <h2 class="project-title">{{ project.title }}</h2>
        <p class="project-tagline">"{{ project.tagline }}"</p>
        <details class="project-description">
          <summary>View Description</summary>
          <p>{{ project.description }}</p>
        </details>
        <div class="tech-stack">
          {% for tech in project.tech %}
            <img src="https://cdn.simpleicons.org/{{ tech }}/000000" alt="{{ tech | capitalize }}">
          {% endfor %}
        </div>
        <div class="project-links">
          {% if project.url %}
            <a href="{{ project.url }}" class="project-link" target="_blank">🌐 View Live</a>
          {% endif %}
          {% if project.github %}
            <a href="{{ project.github }}" class="project-link" target="_blank">GitHub →</a>
          {% endif %}
        </div>
        <!-- <span class="type-badge type-{{ project.type | downcase }}">{{ project.type }}</span> -->
      </div>
      {% endunless %}
    {% endfor %}
  </section>
</div>

<!-- <script>
  const phrases = [
    "I build things with intention. Mostly with Rails. Always with care.",
    "Engineering with clarity — product thinking included."
  ];

  let index = 0;
  const subtitleEl = document.getElementById("rotating-subtitle");

  setInterval(() => {
    index = (index + 1) % phrases.length;
    subtitleEl.textContent = phrases[index];
  }, 4000);
</script> -->

<!-- <script>
  document.querySelectorAll('.status-badge').forEach(badge => {
    const deg = (Math.random() - 0.5) * 4; // -2 to +2 degrees
    badge.style.transform = `rotate(${deg}deg)`;
  });
</script> -->
