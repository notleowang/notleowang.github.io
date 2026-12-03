# Authoring

How to add content to the site. GitHub Pages builds it with Jekyll automatically on every push to `main`.

## Running locally
Requires Ruby. From the repo root:

```sh
gem install jekyll
jekyll serve
```

The site is served at http://localhost:4000 and rebuilds when files change.

## Thoughts
To publish a post, add a Markdown file to `_posts/` named `YYYY-MM-DD-title.md`:

```markdown
---
layout: post
title: My post title
---
Post content in Markdown.
```

It will appear on `/thoughts/` automatically. Shared page structure lives in `_layouts/`, and the navbar is in `_includes/nav.html`.

## Projects
Each project is a Markdown file in `_projects/` and gets its own page at `/work/<file-name>/`. The Work page and CV list them automatically, sorted by `order`:

```markdown
---
title: Project name
dates: 2022 — 2023           # years only; spaced em dash for ranges, unspaced for ongoing (e.g. 2024—)
order: 4
summary: One-line description shown in project lists.
github: https://github.com/...   # optional
website: https://...             # optional
tags: [Python, Docker]
---
Longer write-up shown on the project's page.
```

### Open source
Open source work uses the same files: add `open_source: true` to the front matter and it's listed under Open source on `/work/` instead of Personal projects (and left off the CV). Use `summary` and the page body to describe the project itself, and list what I did under `contributions` (newest first). Each one is a one-line `description` plus an optional `url`, shown on the page with the pull request number as the link (prefixed with the owner, like `danielfrankcom#6`, when it's in a different repo from `github`).

If the contributions merge into larger pull requests, list those under `targets` instead (newest first), each with its own `contributions`. Each target is drawn as a branch graph with the pull request at the top; one with no contributions yet shows "No contributions yet."

```yaml
targets:
  - title: Add site search with Pagefind
    url: https://github.com/owner/repo/pull/723
    status: In review           # optional, e.g. Draft, Merged
    branch: site-search         # optional, shown on the line
    base: main                  # optional, shown as "#723 → main"
    note: "builds on #700"      # optional, shown after the base (quote it if it has a #)
    contributions:
      - description: One line on the change
        url: https://github.com/owner/repo/pull/6
``` Open source pages don't use `tags`. `order` sorts each list separately.
