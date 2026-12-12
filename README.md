# FHC Scope

FHC Scope v2.4.1 (demo) by MedPie: commercial intelligence for functional neurosurgery, delivered as a single self-contained HTML file.

## Run locally

Open `public/index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000 --directory public
# then open http://localhost:8000
```

## Login

The app opens on a login / sign-up screen (sign up: first name, last name, email, mobile number, password).
Accounts are stored in the browser's localStorage with salted SHA-256 password hashes, so they exist only in the
browser where they were created. This is a demo gate, not real security.

## Deploy (Cloudflare Workers)

`wrangler.jsonc` serves the `public/` folder as static assets. Cloudflare builds run `npx wrangler deploy` on every push to `main`.
