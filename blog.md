---
layout: default
title: Lab Journal
permalink: /blog/
description: CTF writeups, application security research, and engineering experiments.
---

<div class="eyebrow">FIELD NOTES / TECHNICAL JOURNAL</div>

<h1>Lab Journal</h1>

<p class="lede">
  CTF writeups, security investigations, web application testing,
  and engineering experiments. These notes focus on methodology,
  technical evidence, and lessons learned.
</p>

<!-- =====================================
     RESEARCH CATEGORIES
====================================== -->

<section class="section-block">

  <h2 class="section-heading">Research Categories</h2>

  <div class="component-grid">

    <article class="ui-card">
      <span class="ui-label">01 / CTF</span>
      <h3>CTF Investigations</h3>
      <p>
        TryHackMe challenges, Advent of Cyber,
        practical labs, and technical walkthroughs.
      </p>
    </article>

    <article class="ui-card">
      <span class="ui-label">02 / APPLICATION SECURITY</span>
      <h3>Web Security</h3>
      <p>
        Web application security, API testing,
        OWASP vulnerability classes, and authorized research.
      </p>
    </article>

    <article class="ui-card">
      <span class="ui-label">03 / ENGINEERING</span>
      <h3>Engineering Notes</h3>
      <p>
        Full-stack development, debugging,
        backend experiments, and security-focused implementation.
      </p>
    </article>

  </div>

</section>

<!-- =====================================
     CTF WRITEUPS
====================================== -->

<section class="section-block">

  <h2 class="section-heading">CTF Writeups</h2>

  <p class="section-description">
    Hands-on challenge investigations documenting
    methodology, technical evidence, findings, and lessons learned.
  </p>

  <div class="component-grid">

    {% assign writeups = site.data.writeups %}

    {% if writeups and writeups.size > 0 %}

      {% for writeup in writeups %}
        {% assign writeup_url = writeup.file | default: writeup.url %}
        {% assign writeup_category = writeup.category | default: "CTF / WRITEUP" %}

        <article class="ui-card">

          <span class="ui-label">
            {{ writeup_category }}
          </span>

          <h3>{{ writeup.title }}</h3>

          <p>{{ writeup.description }}</p>

          <a class="ui-link"
             href="{{ writeup_url | relative_url }}">
            Read Writeup →
          </a>

        </article>

      {% endfor %}

    {% else %}

      <p class="muted">
        No CTF writeups have been added yet.
      </p>

    {% endif %}

  </div>

</section>


<!-- =====================================
     RESEARCH APPROACH
====================================== -->

<section class="section-block">

  <h2 class="section-heading">Research Approach</h2>

  <div class="ui-callout">
    Every investigation should be supported by reproducible
    evidence, a clear methodology, verified conclusions,
    and practical remediation wherever applicable.
  </div>

</section>
