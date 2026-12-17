---
layout: default
title: Lab Journal
permalink: /blog
---

<div class="eyebrow">FIELD NOTES / TECHNICAL JOURNAL</div>
<h1>Lab journal</h1>
<p class="lede">CTF writeups, security investigations, digital forensics, and engineering experiments. These notes focus on the process and evidence behind each result.</p>

<h2>Research categories</h2>
<div class="grid">
  <section class="card"><h3>CTF investigations</h3><p>TryHackMe and Advent of Cyber challenges.</p></section>
  <section class="card"><h3>Digital forensics</h3><p>Windows memory analysis, process investigation, and network artefacts.</p></section>
  <section class="card"><h3>Web security</h3><p>Application and API vulnerability testing in authorized environments.</p></section>
  <section class="card"><h3>Engineering notes</h3><p>Development experiments, debugging, and security-focused implementation.</p></section>
</div>

<h2>Recent entries</h2>
<div class="post-list">
  {% for post in site.posts %}
    <article class="post-item">
      <div><a href="{{ post.url | relative_url }}"><strong>{{ post.title }}</strong></a><div class="muted">{{ post.excerpt | strip_html | truncate: 150 }}</div></div>
      <span class="meta">{{ post.date | date: "%d %b %Y" }}</span>
    </article>
  {% else %}
    <p class="muted">No journal entries have been published yet. Add your verified writeups as Markdown files in <code>_posts/</code>.</p>
  {% endfor %}
</div>
<h2>CTF Writeups</h2>

<div class="component-grid">

  {% for writeup in site.data.writeups %}

    <article class="ui-card">

      <span class="ui-label">{{ writeup.category }}</span>

      <h3>{{ writeup.title }}</h3>

      <p>{{ writeup.description }}</p>

      <a class="ui-link"
         href="{{ writeup.file | relative_url }}">
        Read Writeup →
      </a>

    </article>

  {% endfor %}

</div>
