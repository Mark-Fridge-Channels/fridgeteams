# Fridge Team Landing Page

Static landing page for `fridgeteam.com` / `www.fridgeteam.com` that strongly guides visitors to the main site:

- Main site: `https://fridgechannels.com/`
- Auto redirect: 3 seconds (with visible button + link fallback)

## Deploy on GitHub Pages (no build)

1. Create a GitHub repo and commit these files to the default branch (e.g. `main`).
2. In GitHub repo settings:
   - **Settings → Pages**
   - **Build and deployment → Source**: `Deploy from a branch`
   - **Branch**: `main` / `/(root)`
3. Optional: set **Custom domain** to `www.fridgeteam.com` (recommended) and enable **Enforce HTTPS** once DNS is ready.

## DNS (apex + www)

Goal: whether users type `fridgeteam.com` or `www.fridgeteam.com`, they should reach this landing page and be guided to `https://fridgechannels.com/`.

- **Recommended**
  - GitHub Pages custom domain: `www.fridgeteam.com`
  - DNS:
    - `www` → CNAME to your GitHub Pages domain (GitHub will show the exact value)
    - apex `@` → ALIAS/ANAME to `www.fridgeteam.com` (or use your DNS provider's "flattening" option)

## Notes

- This page is **static** and does not affect your email service.
- For the best deliverability, keep `mark@fridgechannels.com` managed by your email provider (Google Workspace, Cloudflare Email Routing, etc.) and only point `A/AAAA/CNAME` records for the web host as needed.

