# Gray Home Décor — Quotation Estimator (Passcode v4)

Adds a passcode gate to:
- **Main Product Prices** tab — detects by `data-tab="other"` or label text containing “Main Product”.
- **Edit Prices (Owner Panel)** — blocks until passcode.

**Default passcode:** `gray2025`  
Change it via **Edit Prices → Passcode → Save to Browser**.

Extras:
- Always **locks on first load** for v4 (ignores old unlock flags).
- **Lock Prices** button (top‑right) appears when unlocked.
- Shortcut **Ctrl/⌘ + Shift + P** toggles lock/unlock.

> Client-side convenience. For true access control/revocation, pair with Cloudflare Access.

## Publish on GitHub Pages
1) Create a repo, upload these files.
2) **Settings → Pages**: Branch `main`, Folder `/ (root)`.
3) Open the live URL and test the passcode.
