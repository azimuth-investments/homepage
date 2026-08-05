# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Static marketing site for Azimuth Investments, built with Jekyll and deployed on Netlify. There is no JS framework or bundler — pages are Jekyll templates (Liquid + HTML), styled by a single hand-written CSS file, plus one Netlify serverless function for the contact form.

## Commands

```bash
bundle install       # install Jekyll (gem, ~> 4.3) and webrick
bundle exec jekyll serve   # local dev server with live reload (default: http://localhost:4000)
bundle exec jekyll build   # production build -> _site/
```

There are no JS tests, linters, or a package.json — the only "build" is the Jekyll build. Netlify runs `jekyll build` per `netlify.toml`, publishing `_site/` and exposing `netlify/functions` as serverless functions.

To test the Netlify function locally, use the Netlify CLI (`netlify dev`) if installed; it is not vendored into this repo.

## Architecture

**Collections-driven case studies.** Case studies are a Jekyll collection (`_case_studies/*.md`, configured in `_config.yml`) with `output: true` and `permalink: /case-studies/:slug/`. Each file is frontmatter (`title`, `description`, `category`, `date`) + Markdown body, and automatically renders through `_layouts/case-study.html` via the `defaults` block in `_config.yml` — new case studies need no per-file layout declaration. Both the homepage (`index.html`) and the case studies index (`case-studies/index.html`) loop over `site.case_studies` to render preview cards; the homepage only shows a "View all" link when there are more than 3.

**Layouts and includes.** `_layouts/default.html` is the outer HTML shell (fonts, `main.css`, nav, footer, the scroll-reveal `IntersectionObserver`, and the contact form's AJAX submit script). `_layouts/case-study.html` wraps `default` and adds the case-study header/article chrome. `_includes/nav.html`, `_includes/footer.html`, and `_includes/contact-cta.html` are shared partials — `contact-cta.html` is the actual `<form name="contact">` and is included at the bottom of both the homepage and case-study layout (via `{% include contact-cta.html %}`), so it appears on every page that needs a CTA.

**Contact form — dual-write flow.** The form in `_includes/contact-cta.html` uses `data-netlify="true"` with a honeypot field, but submission is intercepted by JS in `_layouts/default.html` and sent via `fetch` to two places in parallel: (1) `/` (root), so Netlify Forms captures the submission and can trigger its own email notifications, and (2) `/.netlify/functions/notion-contact`, which writes the same submission into a Notion database. Both endpoints must be POSTed to for the form to fully work — don't remove either fetch call without checking the other's purpose. See `README.md` for the required Netlify environment variables (`NOTION_TOKEN`, `NOTION_DATABASE_ID`) and the Notion property mapping.

**Netlify function property mapping.** `netlify/functions/notion-contact.js` maps form field names to Notion database column names via `NOTION_PROPERTY_MAP` at the top of the file — these are case-sensitive and must match the Notion database's actual column names. If the "Service" column in Notion is ever changed from a Select to a Rich text type, the `select: { name: service }` block in this file must change to `rich_text: [{ text: { content: service } }]` (there's a TODO comment marking the spot). The function has no npm dependencies — it uses Node's built-in `https` module directly.

**Styling.** All styles live in `assets/css/main.css` (a single file, no preprocessor/build step) using CSS custom properties defined in `:root` (`--ink`, `--clay`, `--slate`, `--sand`, `--cream`, `--gold`, etc.) for the color palette. Scroll-reveal animations are driven by adding a `.reveal` (and `.reveal-delay-N`) class in HTML, toggled to `.visible` by the `IntersectionObserver` in `default.html`.

**Excluded from Jekyll build.** `_config.yml`'s `exclude` list keeps `Gemfile`, `Gemfile.lock`, `README.md`, `netlify/`, and `node_modules` out of `_site/`.
