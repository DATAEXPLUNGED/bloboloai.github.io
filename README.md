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

The included `index.html` can be served directly by GitHub Pages from the `main` branch.

This is currently a local rule-based demo, not a hosted generative AI model. API keys should not be placed in the website source; use a protected server or serverless endpoint for live model access.
