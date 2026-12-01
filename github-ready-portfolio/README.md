# Aditya Thapa — Personal Portfolio

A static, single-page portfolio website built with HTML, CSS, and vanilla JavaScript.

## Project structure

```text
aditya-thapa-portfolio/
├── index.html
├── .nojekyll
└── README.md
```

## Run locally

No build tools, package manager, or framework are required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.

For a local HTTP server (recommended for browser testing), run:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Publish with GitHub Pages

1. Create a GitHub repository.
2. Upload `index.html`, `.nojekyll`, and `README.md` to the repository's **root**.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and the `/ (root)` folder, then save.
6. Wait for GitHub Pages to publish the site. The published URL will appear in the Pages settings.

## Notes

- The site is self-contained: its styles, scripts, and embedded media are stored in `index.html`.
- It uses hash-based navigation (for example, `#/about/`), so the internal pages work on GitHub Pages without server-side routing or custom rewrite rules.
- The site does not require Node.js, npm, a bundler, or a build step.
- Keep `index.html` at the repository root so GitHub Pages can use it as the homepage.
- `.nojekyll` tells GitHub Pages not to run Jekyll processing on the published files.

## Updating the site

Edit `index.html`, commit the changes, and push them to the branch configured in GitHub Pages. GitHub Pages will publish the updated static site automatically.
