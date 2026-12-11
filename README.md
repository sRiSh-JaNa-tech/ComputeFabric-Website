# ComputeFabric Website

Official landing page and documentation site for **ComputeFabric**.

- **Live Site:** [computefabric.pages.dev](https://computefabric.pages.dev/)
- **Documentation:** [computefabric.pages.dev/docs](https://computefabric.pages.dev/docs)
- **Main Repository:** [sRiSh-JaNa-tech/ComputeFabric](https://github.com/sRiSh-JaNa-tech/ComputeFabric)

## Structure

Static HTML/CSS/JS site with zero build step (ready for direct Cloudflare Pages deployment from repository root):

- `index.html` — Landing page, install tabs, and feature overview
- `docs.html` — Full user & API documentation
- `404.html` — Custom 404 page (`noindex`)
- `styles.css`, `app.js` — Theme switcher, tabs, copy buttons, and docs search
- `robots.txt`, `sitemap.xml`, `_headers` — Search Console & Cloudflare Pages headers
- `assets/` — Brand logo and Open Graph preview image (`og-card.png`)

## Deploy (Cloudflare Pages)

```powershell
npx wrangler pages deploy . --project-name=computefabric --branch=main
```
