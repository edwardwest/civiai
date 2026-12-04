# civiai.org

Static rebuild of the CiviAI marketing site (originally built in Webflow by Applied Alchemy).

- `index.html` — landing page (original Webflow markup, CSS and interaction runtime, all self-hosted)
- `terms-of-service.html`, `privacy-policy.html` — legal pages, served at `/terms-of-service` and `/privacy-policy`
- `assets/` — CSS, JS, images and Figtree fonts (no third-party requests)
- `vercel.json` — clean URLs and long-lived caching for `/assets`

No build step. Preview locally with `npx serve .`; deploy on Vercel with the "Other" framework preset and no build command.

The "Sign in" button links to `/ask-civi/`, the CiviAI application, which is a separate backend service and is not part of this repository.
