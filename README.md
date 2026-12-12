# Blobolo AI

A static AI-style chat website for GitHub Pages.

## Features

- Responsive chat interface with light and dark modes
- Basic and 8th-grade math calculations
- 8th-grade ELA and science explanations
- Built-in animal knowledge, from snow leopards to animal habitats and conservation
- General knowledge about food grains, staple crops, and common foods
- Google search links for questions outside the built-in knowledge
- Optional Gemini 2.5 Flash chat using a user-provided API key
- Word problem solving with steps
- Built-in translations for common words
- Helldivers 2 and Jujutsu Kaisen lore summaries
- Typo and misspelling normalization
- Built-in answers work without a backend or API key

## Run locally

```bash
python3 -m http.server 4173
```

Open `http://localhost:4173/`.

## Terminal chat

Create a Python environment, install the Google GenAI SDK, then enter your API key at the hidden prompt and start chatting:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install google-genai
read -rsp "Gemini API key: " GEMINI_API_KEY
printf '\n'
export GEMINI_API_KEY
.venv/bin/python blobolo.py
```

The terminal chat uses the Gemini Interactions API with `gemini-3.5-flash-lite`. Type `/quit` or `/exit` to end the conversation.

## GitHub Pages

The site deploys automatically to GitHub Pages whenever changes are pushed to `main`. For the first deployment, open **Settings → Pages** in the GitHub repository and set the build source to **GitHub Actions**. The deployment workflow is in `.github/workflows/pages.yml`. If Pages is disabled, re-enable it there once; GitHub Actions may then configure and deploy it automatically.

After the first successful workflow run, the site is available at `https://dataexplunged.github.io/bloboloai.github.io/`. GitHub Pages remains available independently of the local development server.

Without a key, this is a local rule-based demo with Google search links for unanswered questions. To use Gemini, open the key setup button (✦) in the top bar and enter your Gemini API key. The key is stored in the current browser tab's session storage and sent directly to Google; it is not embedded in the site source. Do not use this on shared devices. Restrict the key to the Gemini API and your site's domain where supported. Google account quotas or billing may apply. For a public multi-user deployment, use a protected server or serverless endpoint instead of collecting keys in the browser.
