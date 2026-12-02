## Portfolio
Personal website to introduce myself.

![HTML][HTML-Badge]
![CSS][CSS-Badge]
![Bootstrap][Bootstrap-Badge]
![Sass][Sass-Badge]

## Writing
The site is built by GitHub Pages with Jekyll. To publish a post, add a Markdown file to `_posts/` named `YYYY-MM-DD-title.md`:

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

## Acknowledgements
- [ImgShields](https://shields.io/) for the badges.
- [SVGRepo](https://www.svgrepo.com/vectors/hiking/) and [Bootstrap Icons](https://icons.getbootstrap.com/) for icons.

[HTML-Badge]: https://img.shields.io/badge/HTML-0f0f0f?style=for-the-badge&logo=Html5
[CSS-Badge]: https://img.shields.io/badge/CSS-0f0f0f?style=for-the-badge&logo=css&logoColor=1572B6
[Bootstrap-Badge]: https://img.shields.io/badge/Bootstrap-0f0f0f?style=for-the-badge&logo=bootstrap&logoColor=7952B3
[Sass-Badge]: https://img.shields.io/badge/Sass-0f0f0f?style=for-the-badge&logo=sass&logoColor=CC6699
<!---
## Portfolio
### About the Project
This repository contains the code for my portfolio website. The website is being hosted directly from this github repository with [Github Pages](https://pages.github.com/).

### Built With
[![Nodejs][Node-Badge]][Node-URL]
[![Vite][Vite-Badge]][Vite-URL]
[![React][React-Badge]][React-URL]
[![Tailwind][Tailwind-Badge]][Tailwind-URL]

[Node-Badge]: https://img.shields.io/badge/Node.js-0f0f0f?style=for-the-badge&logo=Node.js&logoColor=339933
[Node-URL]: https://nodejs.org/en
[Vite-Badge]: https://img.shields.io/badge/Vite-0f0f0f?style=for-the-badge&logo=Vite&logoColor=646CFF
[Vite-URL]: https://vitejs.dev/
[React-Badge]: https://img.shields.io/badge/React-0f0f0f?style=for-the-badge&logo=React&logoColor=61DAFB
[React-URL]: https://react.dev/
[Tailwind-Badge]: https://img.shields.io/badge/Tailwind-0f0f0f?style=for-the-badge&logo=Tailwind-CSS&logoColor=06B6D4
[Tailwind-URL]: https://tailwindcss.com/
[XD-Badge]: https://img.shields.io/badge/Adobe%20XD-0f0f0f?style=for-the-badge&logo=Adobe%20XD&logoColor=%23FF61F6
[XD-URL]: https://www.adobe.com/ca/
[AI-Badge]: https://img.shields.io/badge/Adobe%20Illustrator-0f0f0f?style=for-the-badge&logo=Adobe%20Illustrator&logoColor=FF9A00
[AI-URL]: https://www.adobe.com/ca/

## Getting Started
Follow these instructions if you wish to run the website locally.

### Prerequisites
1. Check if you have `npm` installed.
```sh
npm --version
```
2. If you do not have `npm` installed, you can get the latest release from [Node.js](https://nodejs.org/en).
### Installation

## Acknowledgements
- [ImgShields](https://shields.io/) for the badges.
--->
