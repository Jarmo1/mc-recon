# MC Recon

A one-click bookmarklet for capturing MotorCentral DMS (`app.motorcentral.co.nz`) API calls. Used internally by Sunday Drive to figure out write-endpoint shapes so we can replicate them inside Salesforce.

## How a recipient uses it

1. Go to the published page (e.g. `https://<your-username>.github.io/mc-recon/`)
2. Drag the **📡 MC Recon** button onto the bookmarks bar
3. Open MotorCentral in another tab, log in
4. Click the bookmark while on MC — a black bar appears at the top
5. Use MC normally
6. Click **Stop & Download** — a JSON file saves to Downloads
7. Send the JSON file back

## What it captures

- Every request to `motorcentral.co.nz` (fetch and XMLHttpRequest both hooked)
- URL, method, request body, response status, response body (truncated at 50KB each)
- Request headers — with the `Authorization` bearer token automatically redacted before save

## Hosting

It's a single static HTML file. Drop `index.html` on:
- GitHub Pages (this repo, settings → Pages → main → root)
- Netlify, Vercel, Cloudflare Pages — any static host
- Or just open it locally and send the file as an attachment

## Privacy notes for recipients

- Bearer tokens are stripped before save
- Only `motorcentral.co.nz` traffic is captured — other tabs/sites are ignored
- The bookmarklet runs in the MC page's context (same as any browser extension content script). Recipients can inspect the source via the **"Show the bookmarklet source"** expander on the landing page before trusting it.

## When the bookmarklet is blocked

A small minority of sites send a Content Security Policy strict enough to block bookmarklets. If clicking the bookmark on MC does nothing, the page includes fallback instructions using Chrome DevTools HAR export — same capture, just via built-in browser tools.

## License

Internal Sunday Drive tooling.
