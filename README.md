# The Merchant's Table (Encrypted Static Build)

Static AES-256-GCM encrypted deployment bundle for **Render Static Site** (and static hosts).
Requires a valid passkey (via the unlock gate or `?passkey=...`) to decrypt and launch in-browser.

## Deploying on Render

### Option A — Blueprint (Automatic)
1. In Render Dashboard, click **New + → Blueprint**.
2. Connect `comesmee/merchants-table-public`.
3. Render automatically reads `render.yaml` (Static Site, publish path `.`, SPA rewrite `/* -> /index.html`).

### Option B — Manual Static Site
1. In Render Dashboard, click **New + → Static Site**.
2. Connect `comesmee/merchants-table-public` (branch `main`).
3. Leave **Build Command** empty and set **Publish Directory** to `.`.
4. Under **Redirects/Rewrites**, add a Rewrite rule: `/*` → `/index.html`.
