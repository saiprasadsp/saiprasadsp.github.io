# DUALTRACE — Engineering / Security / Research

A Jekyll-based portfolio presenting full-stack development experience alongside application security learning, CTF investigations, and responsible vulnerability research.

## Local preview

Requirements: Ruby, Bundler, and Jekyll.

```bash
bundle install
bundle exec jekyll serve
```

Open `http://127.0.0.1:4000`.

## Before publishing

1. Update `_config.yml` with your exact profile links and contact email.
2. Replace the generic GitHub project link on the homepage with the StackSherpa repository URL.
3. Add your real full-stack project repositories and verified project details.
4. Preserve existing CTF writeups and command-reference content when merging this theme into your current repository.
5. Review every security writeup for program disclosure restrictions and sensitive data.
6. Test mobile navigation and GitHub Pages deployment.

## Design

- Graphite / deep navy foundation
- Teal engineering accent
- Amber research accent
- Space Grotesk and DM Mono typography
- Responsive cards and navigation

## Suggested repository structure

```text
_layouts/default.html
assets/css/dualtrace.css
assets/js/main.js
index.md
About.md
engineering.md
research.md
blog.md
```

This starter is designed to be merged into an existing Jekyll site. It does not include or replace your existing CTF writeups or command reference.
