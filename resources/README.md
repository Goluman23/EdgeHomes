# resources/

Client-facing brochures, guides and PDFs. Live at **edgehomesarchitects.in/resources**.

```
resources/
  index.html          # the hub page: lists every resource (edit the R list at the bottom)
  files/              # PDFs and other downloads
  grc-jaali/          # one folder per web brochure: index.html + img/
```

## Add a new resource

1. **A PDF only:** put it in `files/` with a lowercase, hyphenated name, e.g. `files/edgehomes-modular-kitchen-guide.pdf`.
2. **A web brochure:** make a folder, e.g. `resources/modular-kitchen/` with `index.html` and `img/`.
   - Use absolute paths (`/resources/modular-kitchen/img/...`). The site uses clean URLs without a trailing slash, so relative `img/...` paths break.
   - Keep the Meta Pixel and GA4 snippet in `<head>` (copy from `grc-jaali/index.html`), and add an `og:image` (1200×630) so the link previews well on WhatsApp and Instagram.
3. Add one entry to the `R` list at the bottom of `resources/index.html` (newest first).
4. Optional short link for bots and captions: add a redirect in `/vercel.json`, like `/grc`.
5. Push to `main`; Vercel redeploys the site.

## Current resources

| Link | What | Short link |
|---|---|---|
| /resources/grc-jaali | GRC jaali brochure (page) | edgehomesarchitects.in/grc |
| /resources/files/edgehomes-grc-jaali-brochure.pdf | GRC jaali brochure (PDF, 8 pages) | |
| /guide/2026-cost-guide | 2026–27 home cost guide (kept at its old link, which the bots use) | |
| /studio-profile.pdf | Studio profile | |
