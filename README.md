# EdgeHomes

Website for **Edgehomes Architects** — architecture, interiors and construction studio in Faridabad, Delhi NCR.

- `index.html`: the site (one HTML file). Photos live in `img/` and load lazily, to keep pages fast for Meta ad traffic.
- `privacy.html` (`/privacy`): the privacy policy URL for Meta Instant Forms.
- `thank-you.html` (`/thank-you`): the completion-screen link for Instant Forms.
- `resources/` (`/resources`): brochures, guides and PDFs for clients, with a hub page that lists them. See [`resources/README.md`](resources/README.md) to add a new one. Short link: `/grc` → GRC jaali brochure.
- Deployed on Vercel as a static site; every push to `main` redeploys.

Palette: Royal Navy `#1B2766` · Butter Cream `#F6F0DC` · Brick Red `#A93239` · Logo Gold `#C9A25A`.

## lead-api/

The WhatsApp & Instagram chatbot back end (EasySocial concierge, lead sheet, follow-ups, campaign push)
lives in [`lead-api/`](lead-api/README.md) and deploys as its own Vercel project with Root Directory
`lead-api`. The site's `vercel.json` redirects `/lead-api/*` to `/`, so none of it is served here.

## Base code — must stay on every version of the site

- **Meta Pixel** (ID `5169274919965458`) sits in `<head>` of `index.html`, directly after the viewport meta tag, exactly as supplied by Meta (base code + `PageView`, with the `<noscript>` fallback). Any redesign or rebuild of the website must keep it unchanged. A copy is kept in `website-base/meta-pixel.html`.
