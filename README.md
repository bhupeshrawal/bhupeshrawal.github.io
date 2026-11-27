# Bcloud Rclone — OAuth information pages

1. Create a **public** GitHub repository named `<your-github-username>.github.io`.
2. Upload `index.html` and `privacy.html` to the repository root.
3. Open **Settings → Pages**.
4. Choose **Deploy from a branch**, branch `main`, folder `/(root)`, then Save.
5. Wait for deployment and test both pages.

Expected URLs:
- `https://<your-github-username>.github.io/`
- `https://<your-github-username>.github.io/privacy.html`

Never upload OAuth client secrets, refresh tokens, `rclone.conf`, server hostnames/IPs, account emails, backup logs, or private folder names.

Publishing these pages does not itself prove Google domain ownership or guarantee Google will accept the hostname in OAuth Branding. Confirm that separately before changing the OAuth app's publishing status.
