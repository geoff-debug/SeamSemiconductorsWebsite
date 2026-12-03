# SEAM Semiconductors website

Static site served by a Cloudflare Worker (static assets), deployed automatically from GitHub `main`.

- `wrangler.jsonc` – Cloudflare Worker config (serves this folder as static files; unknown URLs show `404.html`)
- `.assetsignore` – files that are not published
- `_redirects` – add old-URL → new-URL 301 redirects here when needed

## Go-live checklist
1. Push this folder to a new GitHub repo.
2. Cloudflare → Workers & Pages → Create → Import a repository → pick the repo → Deploy.
3. Worker → Settings → Domains & Routes → add custom domains `seamsemiconductors.com` and `www.seamsemiconductors.com`.
4. seamsemiconductors.com zone → Rules → Redirect Rules: `www.seamsemiconductors.com/*` → `https://seamsemiconductors.com/${1}` (301).
