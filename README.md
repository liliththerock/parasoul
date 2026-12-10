# Parasoul — parasoul.cv

AI companion matching + Soul CV. Single-page static site, no login, no uploads, all matching runs in the browser.

Live idea: `parasoul.cv`

## Files

- `index.html` — the whole site (exported from Muse)

## Deploy to Cloudflare Pages

1. In Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git
2. Select this repository (`liliththerock/parasoul`), branch `main`
3. Framework preset: **None** / static. Build command: *(none)*. Build output directory: `/` (root)
4. Deploy. You get `https://parasoul.pages.dev`
5. Custom domain: Pages → Custom domains → Set up a custom domain → enter `parasoul.cv` → Continue → Activate
6. At your domain registrar (ola.cv), point `parasoul.cv` to Cloudflare:
   - If Cloudflare asks for CNAME: add a CNAME record for `@` / `parasoul.cv` pointing to `parasoul.pages.dev` (or follow the exact record Cloudflare shows on the custom-domain screen)
   - Or transfer / change nameservers to Cloudflare's nameservers if you move DNS to Cloudflare
7. Wait for DNS to propagate, then check `https://parasoul.cv`

## Local preview

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```
