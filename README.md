# saksham653.github.io

My GitHub Pages site: a short page about me that points to the full portfolio at
[saksham.sqaron.dev](https://saksham.sqaron.dev/), plus a few things that live best on GitHub. Plain HTML, no build.

## Pages

| Path | What it is |
|---|---|
| [`/`](https://saksham653.github.io/) | Who I am, my main work, my writing and every profile, with structured data (ProfilePage, Person, ImageObject) so search engines tie them to one person. |
| [`/year/`](https://saksham653.github.io/year/) | My last year on GitHub as a small city, one block a day. Hover or tab through the days, pick a month, switch to the grid, or replay the year. Links can open on a day or a month: [`/year/#2026-10-06`](https://saksham653.github.io/year/#2026-10-06), [`/year/#2026-10`](https://saksham653.github.io/year/#2026-10). |
| [`/resume.pdf`](https://saksham653.github.io/resume.pdf) | My one-page résumé. |
| `/404.html` | Shown for any address that doesn't exist, with links to the real pages. |

## Where the year comes from

`/year/` reads `assets/year.json` from my profile repo,
[Saksham653/Saksham653](https://github.com/Saksham653/Saksham653), which a GitHub Action redraws every morning from
the GraphQL contribution calendar. If that file can't be fetched, the page falls back to the copy built into it.

## Files that must stay

- `googleb1ede6921d597da5.html` proves ownership to Google Search Console.
- `9c224fb5c70db793d322386ecde1ee19.txt` is the IndexNow key, which lets Bing and others be told about new pages.
- `robots.txt` and `sitemap.xml` point crawlers at the pages and the photo; update `sitemap.xml` when a page is added.
