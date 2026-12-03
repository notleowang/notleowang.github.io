# Changelog

All notable changes to this website will be documented here.

Not following any standard format. This is more for just keeping a personal record of the changes I made.

## 12-01-2026
### Added
- Software Engineer role at Improving, contracted to AWS.
- Graduation date (04/2024) to Education.
- Meta description and social preview tags.
- Navbar shared across pages, and a Writing page for future blog posts (site now uses Jekyll layouts).
- Light/dark mode toggle (Flexoki light theme), remembered per visitor and defaulting to the system setting.

### Changed
- Switched colour scheme to the Flexoki dark palette with a magenta accent.
- Replaced bracketed text links and expand toggles with outlined buttons.
- Removed "Open for work" and job-search wording; tightened About copy.
- Moved Hobbies to a new About page (linked in the navbar) and removed the hidden About draft from Home.
- Updated Stack to match the tools on my GitHub profile.
- Added office location and work arrangement to each Experience entry, and matched the Education location style.
- On mobile, Education and Experience dates sit above each entry.
- Removed the divider line under the navbar.
- Date ranges use an en dash (–) instead of a hyphen.
- Experience entries are separated by whitespace instead of divider lines.
- Unified spacing on a 4px scale (4/8/16/24/32/64px) with one job per size, replacing ad-hoc values and Bootstrap spacing utilities.
- Education and Experience use a two-column layout on desktop: dates on the left, details on the right.
- Added a "How I work" section to the About page (placeholder for now).
- Moved the GitHub/LinkedIn/Resume buttons closer to the header, matching the name-to-intro spacing.
- Entry dates are muted, and the client line uses the same small detail style as the location line.
- Lighter type: 300 for body text, 500 for titles, 400 for small and muted text; header name at 400. Dropped the unused 600 weight.
- Smaller outlined buttons (12px), matching the Expand toggles.
- Five-size type scale (40/28/18/14/12px); intro lines now match body text, and page titles no longer rely on Bootstrap's heading sizes.
- Hid the intro lines under the header name (commented out for now).
- Projects are a compact list on Home, separated by thin rules; each links to its own page (built from `_projects/`).
- Projects page at /projects/, linked in the navbar (navbar text is slightly smaller on phones so it stays on one line).
- Experience entries show how many months each role lasted under the dates (the current role updates automatically).
- Rewrote the About page text: Motivation and How I work sections, and Hobbies is now "Outside of work".
- Added a short greeting under the About heading.
- Added a "How I work" Writing post (placeholder) and linked it from the About page; links inside About paragraphs are underlined.
- Writing list puts the date first, then the title in regular weight, both left-aligned; no divider lines.
- Clearer underlines on text links (grey, turning accent-coloured on hover), shared by About, Writing, and posts.
- Dates use an em dash: spaced in ranges (06/2023 — 09/2023), and unspaced after the start date for ongoing items (2024—) instead of PRESENT/MAINTAINING.
- Home is now a minimal landing page with no title, just an intro and social links listed as "GitHub: @notleowang"; the resume-style content (Education, Experience, Projects, Stack, contact) and the name/role header moved to /cv/.
- Navbar order: About, Work, Thoughts, CV.
- Renamed Writing to Thoughts; the page and posts now live under /thoughts/.
- Renamed Projects to Work (now at /work/, with project pages under /work/<name>/). It has two sections: Open source and Personal projects. Open source entries are project pages too (`open_source: true`), each describing the project with a contribution tracker (one line per change, linking to its pull request). When the changes feed larger pull requests, each one is drawn as a branch graph leading up to it (valkey.io shows #737 and #723).
- Project pages show just the dates under the title; dropped the `type` field.
- Added tags to the Improving role.
- Consolidated font sizes into a rem-based type scale; enlarged hobby text and contact email.
- Shortened the contact line to "Get in touch."
- Browser tab titles use a centre dot (·) separator; Home tab title is now just "Leo Wang".
- Widened the content column on desktop to 666px to match a comfortable reading width.
- Merged duplicate desktop/mobile markup into a single responsive layout.
- Project and hobby toggles are now keyboard-accessible buttons.
- Trimmed font weights loaded from Google Fonts.
- Posts have a "← Thoughts" link back to the Thoughts list, like project pages link back to Work.
- About's "Outside of work" section lists hobbies with a small square thumbnail beside each description, instead of expandable rows.
- Links that open in a new tab show a small SVG arrow like stephango.com (announced to screen readers), consistent in body text and buttons; company names and project titles in lists are underlined like other text links.
- New post: "Too many interests".

### Fixed
- Pages no longer shift sideways when switching between long and short pages (reserved scrollbar space).
- Typos and broken `target="_blanks"` link attributes.

## 09-08-2025
### Added
- Anime hobby.

### Fixed
- Behaviour on mobile devices.

## 09-06-2025
### Changed
- Fresh website design.
- File structure.

## 12-03-2024
### Added
- leo-drinks-coffee links.

## 11-19-2024
### Changed
- Updated website style.

## 06-24-2024
### Added
- Added AniMatch project.

### Changed
- Removed US Visa stuff.

## 06-23-2024
### Fixed
- Fixed viewport responsiveness for better mobile experience.

## 06-22-2024
### Added
- Added Hiking to hobbies.
- Added a sentence for interest to relocate.

### Changed
- Updated README.md to include Acknowledgements.
- Increased gutter size for Experience section.
- Made Ultimate Frisbee description clearer.
- Changed column size for UBC logo and cropped image.

## 06-21-2024
 - Published website.