# Site Previews

Private preview sites built for outreach leads — one folder per lead.

**Live example:** https://son-of-melchizedek.github.io/site-previews/reeders-landscaping/

![Reeder's Landscaping preview](assets/reeders-landscaping.png)

## What this is

Each top-level folder is a standalone preview site: a single `index.html` plus its own
`img/` folder, served from GitHub Pages at `/<folder>/`. The root of the site has no page
of its own (that is deliberate — the root returns 404 so the repo root is not a directory
listing).

## Add a preview

1. Make a folder named after the lead, e.g. `acme-plumbing/`.
2. Drop in `index.html`, any images in `img/`, and an optional `walkthrough.mp4`.
3. Commit and push to `main`. It is live at
   `https://son-of-melchizedek.github.io/site-previews/acme-plumbing/`.

## Current previews

| Folder | Lead | Live |
|---|---|---|
| `reeders-landscaping/` | Reeder's Landscaping (Tampa, FL) | [open](https://son-of-melchizedek.github.io/site-previews/reeders-landscaping/) |
