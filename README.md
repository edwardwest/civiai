# civiai.org landing page

Static rebuild of the CiviAI landing page (originally built in Webflow by Applied Alchemy), hosted on Cloudflare.

- `public/index.html` — landing page (original Webflow markup, CSS and interaction runtime, all self-hosted)
- `public/assets/` — CSS, JS, images and Figtree fonts (no third-party requests)
- `public/terms-of-service.html`, `public/privacy-policy.html` — static copies of the legal pages (not routed; the app server still serves the live ones)
- `wrangler.jsonc` — Cloudflare Worker config: serves `public/` and claims only `civiai.org/` and `civiai.org/assets/*` (plus the same on `www`)

## How it fits together

civiai.org's DNS still points at the CiviAI app server. The Worker routes intercept just the landing page and its assets; everything else (`/ask-civi/`, `/api/...`, sign-in, billing, legal pages) passes through to the app server unchanged. Removing the routes restores the previous behaviour.

## Deploy

The Worker is named `civiai` in Cloudflare. Pushes to `main` deploy through Cloudflare Workers Builds (`npx wrangler deploy`). No build step. Preview locally with `npx wrangler dev` or `npx serve public`.
