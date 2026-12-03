---
title: valkey.io
dates: 2026—
order: 1
open_source: true
summary: The website for Valkey, an open source, high-performance key-value datastore backed by the Linux Foundation.
website: https://valkey.io/
github: https://github.com/valkey-io/valkey-io.github.io
# The pull requests my contributions merge into, newest first. Each is drawn as a branch
# graph with its contributions (newest first) as dots. "url" on a contribution is optional.
targets:
  - title: Add cross-site search
    url: https://github.com/valkey-io/valkey-io.github.io/pull/737
    status: Draft
    base: main
    note: "builds on #723"
  - title: Add site search with Pagefind
    url: https://github.com/valkey-io/valkey-io.github.io/pull/723
    status: In review
    branch: site-search
    base: main
    contributions:
      - description: Sent searches to Google Tag Manager for search analytics
        url: https://github.com/danielfrankcom/valkey-io.github.io/pull/6
      - description: Added a search page that can be linked to with ?q=
        url: https://github.com/danielfrankcom/valkey-io.github.io/pull/5
      - description: Made the search button easier to spot and boosted topic pages in results
        url: https://github.com/danielfrankcom/valkey-io.github.io/pull/4
      - description: Stopped closing search from scrolling the page back to the top
        url: https://github.com/danielfrankcom/valkey-io.github.io/pull/3
      - description: Fixed a duplicate close button in the search modal on mobile
        url: https://github.com/danielfrankcom/valkey-io.github.io/pull/1
---
[valkey.io](https://valkey.io/){:target="_blank" rel="noopener"} is the home of the Valkey project: its documentation, command reference, blog, and downloads. 

Primarily, my contributions include adding search capabailities to the website. Eventually, the plan is to add 
"cross-site" search that will allow indexing three additional resources under the Valkey umbrella.