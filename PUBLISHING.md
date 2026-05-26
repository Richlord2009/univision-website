# Publishing the UniVision Website

This folder contains the finished landing page for the UniVision site:
- `index.html`
- `style.css`
- `assets/images/logo.svg`
- `assets/images/campus-photo.svg`

## Preview locally
1. Open `index.html` in your browser.
2. Verify the page loads and the logo + photo appear.

## Publish to the web
Google Sites does not support directly uploading raw HTML/CSS files.

### Option 1: Host elsewhere and embed in Google Sites
1. Host the `New website` folder on a web host such as GitHub Pages, Netlify, or a similar static hosting service.
2. Copy the public URL for `index.html`.
3. In Google Sites, choose `Insert` → `Embed` → `By URL`.
4. Paste the hosted page URL to display it inside your Google Site.

### Option 2: Recreate the design in Google Sites
1. Create a new Google Site.
2. Use sections and layouts that match this page:
   - a hero section
   - a campus image section
   - feature cards
   - testimonials
   - contact form
3. Use `Embed` blocks for custom content if needed.

## Quick hosting recommendation
If you want the page online fast, use GitHub Pages:
1. Create a GitHub repository.
2. Copy the `New website` folder into the repo.
3. Enable GitHub Pages from the repo settings using the `main` branch and `/root` or `/docs` folder.
4. Visit the published URL and use that URL in Google Sites if you want to embed it.

If you want, I can also help you package this folder as a deployable ZIP archive or prepare a GitHub Pages deployment file structure.
