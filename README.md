# Blobolo AI

A static AI-style chat website for GitHub Pages.

## Features

- Responsive chat interface with light and dark modes
- Basic and 8th-grade math calculations
- 8th-grade ELA and science explanations
- Word problem solving with steps
- Built-in translations for common words
- Helldivers 2 and Jujutsu Kaisen lore summaries
- Typo and misspelling normalization
- No backend or API key required

## Run locally

```bash
python3 -m http.server 4173
```

Open `http://localhost:4173/`.

## GitHub Pages

The site deploys automatically to GitHub Pages whenever changes are pushed to `main`. For the first deployment, open **Settings → Pages** in the GitHub repository and set the build source to **GitHub Actions**. The deployment workflow is in `.github/workflows/pages.yml`.

After the first successful workflow run, the site is available at `https://dataexplunged.github.io/bloboloai.github.io/`. GitHub Pages remains available independently of the local development server.

This is currently a local rule-based demo, not a hosted generative AI model. API keys should not be placed in the website source; use a protected server or serverless endpoint for live model access.
