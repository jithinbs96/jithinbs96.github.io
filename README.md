# Jithin Bhuvanesh Sini — Cybersecurity Portfolio

Single-file static portfolio site built for GitHub Pages (zero JS dependencies, Monsoon Refined design, interactive detection engineering demos).

## Files in this bundle
- `index.html` — Complete portfolio page (renamed from `portfolio-step1.html` for GitHub Pages).
- `.nojekyll` — Tells GitHub Pages to serve the site directly without Jekyll.
- `robots.txt` — Allows search engine indexing.
- `_headers` — HTTP security headers (CSP, HSTS, `nosniff`, `Referrer-Policy`). **Note:** GitHub Pages ignores `_headers`; deploy this exact zip to **Cloudflare Pages** (recommended) or put Cloudflare in front of GitHub Pages so those headers are enforced.

## Deploy to GitHub Pages (3 steps)
1. Upload these files to the root of your repository (for example, `jithinbs96.github.io`).
2. In GitHub: **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `/ (root)` → Save**.
3. Wait 1–2 minutes and open `https://jithinbs96.github.io/`.

## Final 2 edits before sharing publicly
1. **Add your portrait photo:** Open `index.html`, find `var PHOTO='',RESUME_URL='';`, and set `PHOTO='./portrait.jpg'` (upload `portrait.jpg` next to `index.html`).
2. **Add your resume PDF:** Upload `resume.pdf` next to `index.html` and set `RESUME_URL='./resume.pdf'` — both *"Download my resume"* buttons will appear automatically.

## Optional SEO tags (once live)
Add inside `<head>` of `index.html` with your live URL:
```html
<link rel="canonical" href="https://jithinbs96.github.io/">
<meta property="og:url" content="https://jithinbs96.github.io/">
<meta property="og:image" content="https://jithinbs96.github.io/og-image.png">
```
