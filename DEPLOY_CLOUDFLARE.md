# Deploy HridoyBarta on Cloudflare (like KothayPorBo)

Target: https://hridoybarta.asifaman-jihad10.workers.dev/  (Worker name: hridoybarta, account subdomain asifaman-jihad10.workers.dev)
GitHub repo Asif-Aman-Jihad/hridoybarta stays code source only; publishing is Cloudflare.

## Option A — dashboard, connect Git (same as KothayPorBo, auto-deploy on push)
1. Cloudflare dashboard (signed in) -> Workers & Pages -> Create -> Workers -> Import a repository / Connect to Git.
2. Select Asif-Aman-Jihad/hridoybarta, branch main.
3. Worker name: hridoybarta. Build command: empty/none. Deploy command: npx wrangler deploy (uses wrangler.toml in repo root, static assets = repo root, .assetsignore hides md/screenshots/demo).
4. Deploy. Verify https://hridoybarta.asifaman-jihad10.workers.dev/ returns 200, title দৈনিক হৃদয়বার্তা, /robots.txt /sitemap.xml /og-image.jpg /favicon.svg 200, security headers present.
5. Optional: disable GitHub Pages afterwards (repo Settings > Pages > None) so only Cloudflare publishes.

## Option B — wrangler CLI
cd ~/workspace/hridoybarta && npx wrangler login && npx wrangler deploy

## Login magic link
Supabase project hygcysekianbfpvcprrc -> Authentication -> URL Configuration -> add Redirect URL:
https://hridoybarta.asifaman-jihad10.workers.dev/  and https://hridoybarta.asifaman-jihad10.workers.dev/**
Keep existing kothayporbo.dev URLs. Do not change Site URL.
