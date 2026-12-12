# FHC Scope

FHC Scope v2.4.1 (demo) by MedPie: commercial intelligence for functional neurosurgery, delivered as a single self-contained HTML file.

## Run locally

Open `FHC_Scope_v2_4_1_demo_full.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/FHC_Scope_v2_4_1_demo_full.html
```

## Login

The app opens on a login / sign-up screen (sign up: first name, last name, email, mobile number, password).
Accounts are stored in the browser's localStorage with salted SHA-256 password hashes, so they exist only in the
browser where they were created. This is a demo gate, not real security.
