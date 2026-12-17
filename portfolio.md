
---
layout: single
title: "Engineering Portfolio"
permalink: /portfolio/
classes: wide
---

<div class="portfolio-toolbar">
  <button class="portfolio-download-btn"
          onclick="window.print()">
    Save Portfolio as PDF
  </button>
</div>

<div class="portfolio-document" id="portfolio-document">

  <!-- PAGE 1: ABOUT ME -->

  <section class="portfolio-sheet portfolio-about">

    <div class="portfolio-kicker">
      ENGINEERING & RESEARCH PORTFOLIO
    </div>

    <div class="portfolio-about-layout">

      <div class="portfolio-about-text">

        <h1>About me.</h1>

        <h2>Lance Nicholls</h2>

        <p>
          Mechanical Engineer | Johns Hopkins University
        </p>

        <p>
          I am a mechanical engineering graduate student
          at Johns Hopkins University specializing in
          biomechanics, with interests in mechanical
          research and development, wearable technology,
          sports engineering, and innovative product design.
        </p>

        <p>
          My experience spans medical device development,
          experimental biomechanics, consumer product
          innovation, mechanical design, and prototyping.
          As a collegiate distance runner, I am particularly
          interested in engineering solutions that improve
          human performance, health, and everyday life.
        </p>

        <p>
          <strong>Education</strong><br>
          M.S. Mechanical Engineering — May 2027<br>
          B.S. Mechanical Engineering — May 2026<br>
          Minors in Applied Mathematics & Statistics
          and Psychology
        </p>

        <p>
          lancenicholls.com<br>
          lnicho22@jhu.edu
        </p>

      </div>

      <div class="portfolio-about-photo">

        <img
          src="{{ '/assets/images/IMG_2270.JPG' | relative_url }}"
          alt="Lance Nicholls">

      </div>

    </div>

    <div class="portfolio-footer">
      <span>LANCE NICHOLLS</span>
      <span>01 / 07</span>
    </div>

  </section>

  <!-- PAGES 2–7: ENGINEERING PROJECTS -->

  {% assign project_order = "Spine Model Force System|Under Armour|Patellofemoral Research|Screw Removal Tool|Screw Loading Module|Stirling Engine" | split: "|" %}

  {% for project_name in project_order %}

    {% assign page_number = forloop.index | plus: 1 %}

    <section class="portfolio-sheet portfolio-project">

      <div class="portfolio-kicker">
        {% if project_name == "Patellofemoral Research" %}
          BIOMECHANICS RESEARCH
        {% else %}
          ENGINEERING PROJECT
        {% endif %}
      </div>

      {% if project_name == "Patellofemoral Research" %}

        <div id="portfolio-research-content"></div>

      {% else %}

        {% assign project_found = false %}
        {% assign search_name = project_name | downcase %}

        {% for project in site.projects %}

          {% assign project_title = project.title | downcase %}

          {% if project_title contains search_name %}

            <h1>{{ project.title }}</h1>

            <div class="portfolio-project-content">
              {{ project.content | markdownify }}
            </div>

            {% assign project_found = true %}
            {% break %}

          {% endif %}

        {% endfor %}

        {% unless project_found %}
          <p>Project not found: {{ project_name }}</p>
        {% endunless %}

      {% endif %}

      <div class="portfolio-footer">
        <span>LANCE NICHOLLS</span>
        <span>0{{ page_number }} / 07</span>
      </div>

    </section>

  {% endfor %}

</div>

<script>
document.addEventListener("DOMContentLoaded", async function () {

  const target = document.getElementById(
    "portfolio-research-content"
  );

  const button = document.querySelector(
    ".portfolio-download-btn"
  );

  button.disabled = true;

  try {

    const response = await fetch(
      "{{ '/research/' | relative_url }}"
    );

    if (!response.ok) {
      throw new Error("Research page could not be loaded.");
    }

    const html = await response.text();

    const parser = new DOMParser();

    const researchPage = parser.parseFromString(
      html, "text/html"
    );

    const cards = Array.from(
      researchPage.querySelectorAll(".publication-card")
    );

    const biomechanicsCard = cards.find(card =>
      card.textContent.toLowerCase().includes(
        "patellofemoral"
      )
    );

    if (biomechanicsCard) {

      target.innerHTML = biomechanicsCard.outerHTML;

    } else {

      throw new Error("Biomechanics research card not found.");

    }

    await Promise.all(
      Array.from(
        document.querySelectorAll(".portfolio-document img")
      ).map(img => {
        img.loading = "eager";
        return img.decode().catch(() => {});
      })
    );

    if (document.fonts) {
      await document.fonts.ready;
    }

    button.disabled = false;

  } catch (error) {

    target.textContent = error.message;

    button.textContent = "Portfolio could not be loaded";

    console.error(error);

  }

});
</script>
