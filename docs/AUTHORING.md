# Authoring

How to add content to the site. GitHub Pages builds it with Jekyll automatically on every push to `main`.

## Running locally
Requires Ruby. From the repo root:

```sh
gem install jekyll
jekyll serve
```

The site is served at http://localhost:4000 and rebuilds when files change.

## Writing
To publish a post, add a Markdown file to `_posts/` named `YYYY-MM-DD-title.md`:

```markdown
---
layout: post
title: My post title
---
Post content in Markdown.
```

It will appear on `/writing/` automatically. Shared page structure lives in `_layouts/`, and the navbar is in `_includes/nav.html`.

## Projects
Each project is a Markdown file in `_projects/` and gets its own page at `/projects/<file-name>/`. Home lists them automatically, sorted by `order`:

```markdown
---
title: Project name
type: Short label, e.g. Video Game
dates: 2022 — 2023           # years only; spaced em dash for ranges, unspaced for ongoing (e.g. 2024—)
order: 4
summary: One-line description shown on Home.
github: https://github.com/...   # optional
website: https://...             # optional
tags: [Python, Docker]
---
Longer write-up shown on the project's page.
```
