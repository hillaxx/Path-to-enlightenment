# Path of Enlightenment (Buddhism Journey Academy)

A self-contained, installable web app (PWA). All lessons, the book library, PDF viewer and audio engine live in `index.html`; no build step and no server code.

## Deploy to GitHub Pages

1. Create a new GitHub repository (e.g. `path-of-enlightenment`) and upload every file in this folder, including the hidden `.github` and `.nojekyll`.
2. Go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
3. Push to `main`. The workflow in `.github/workflows/deploy.yml` publishes the site.
4. Your app will be live at `https://<your-username>.github.io/<repo-name>/`.

## Installing on a phone
Open the live URL, then use **Add to Home Screen** (iOS Safari) or **Install app** (Android Chrome).

## Releasing updates
Replace `index.html`, bump `VERSION` in `sw.js` (e.g. `poe-v2`), commit and push.

## Notes
- User progress is stored in the browser (`localStorage`) per device and per web address. Progress saved from a local file or another URL will not appear on the new GitHub address.
- `index.html` is about 11 MB (books embedded). GitHub's limit is 100 MB per file, so this is fine.
