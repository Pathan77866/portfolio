# Raj Mohammed Pathan — AI Content Creator Portfolio

Static portfolio website built for GitHub Pages.

## Structure

- `index.html` — Main portfolio page
- `.nojekyll` — Disables Jekyll processing on GitHub Pages
- `assets/` — Web-optimized videos and images referenced by `index.html`

## Deploy on GitHub Pages

1. Create a new public repository on GitHub (for example `portfolio`).
2. Upload everything inside this `git upload` folder (`index.html`, `.nojekyll`, `README.md`, and the `assets` folder), **or** run:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio upload"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
3. In your GitHub repository, go to **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, select `main` / `/ (root)`, and click **Save**.
