# Article structure

- Convention: one article = `/questions/<slug>/index.html`. Slug without a year.
- Template to copy: `areas/sherbrooke/index.html` (inner-page chrome: head, fonts, header, nav, footer, CTA). Current pages under `/questions/` already use that chrome.
- Index to update: `questions/index.html`, plus the home-page link to `/questions/`.
- Sitemap: `sitemap.xml`.
- `llms.txt`: absent.
- Language: `html lang="en-CA"`. The home page has `hreflang="en-CA"` pointing at itself. No `/en/` path. No language switch. No French alternate.
- No blog. No analytics or GTM on inner pages.
