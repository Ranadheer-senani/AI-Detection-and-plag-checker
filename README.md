# AI Detection & Plagiarism Checker

A single-file, browser-based tool that estimates whether text looks AI-generated and checks it for overlap with reference documents — **without uploading your text anywhere**.

**Live:** https://ranadheer-senani.github.io/AI-Detection-and-plag-checker/

![Screenshot](assets/screenshot.jpg)

## Features

- **AI detection (heuristics)** — 10 weighted writing-style signals: sentence-length variance (burstiness), length uniformity, formulaic phrases, transition density, lexical diversity (MATTR), contractions, repeated sentence openers, word length, punctuation variety and paragraph uniformity. Every signal is shown with its contribution.
- **On-device classifier (optional)** — a RoBERTa detector (`onnx-community/roberta-base-openai-detector-ONNX`) executed locally with Transformers.js and WebAssembly. Weights download once (~120 MB) and are cached by the browser; inference runs offline.
- **Plagiarism check** — paste any number of reference documents. 5-word shingle matching reports word-level coverage, per-document overlap, highlighted copied passages and sentence-level fuzzy matches.
- **Web phrase check** — extracts distinctive phrases and opens quoted searches (Google / Bing / DuckDuckGo), or checks them automatically against a **SearXNG instance you host**.
- **Minimal UI**, dark and light themes, no accounts, no analytics, no build step.

## Quick start

Just open `index.html` in a browser. That is the whole app.

Or serve it locally:

```bash
# from the repository folder
python3 -m http.server 8000
# then open http://localhost:8000
```

Serving over `localhost` gives the optional model and SearXNG features a normal browser origin.

## GitHub Pages

This repository is already published with GitHub Pages from the **`gh-pages`** branch:

**https://ranadheer-senani.github.io/AI-Detection-and-plag-checker/**

`index.html`, `.nojekyll` and `assets/` sit at the root of `gh-pages`, so the site is served as-is.

### Updating the site

`gh-pages` mirrors `main`. After pushing changes to `main`, publish them with:

```bash
git push origin main:gh-pages
```

Alternatively, point Pages at `main` once: **Settings → Pages → Source → Deploy from a branch → `main` / `(root)`**. Then every push to `main` deploys automatically.

### Fresh deploy (new repository)

1. Push the repository to GitHub.
2. Open **Settings → Pages**.
3. Set **Source** to `Deploy from a branch`.
4. Choose branch **`main`** and folder **`/ (root)`**, then click **Save**.
5. Wait for the deployment (usually under a minute). The site will be at:

   ```
   https://<your-username>.github.io/AI-Detection-and-plag-checker/
   ```

`index.html` is served automatically, and `.nojekyll` keeps GitHub from running Jekyll over the files.

### Optional: deploy with Actions instead

Create `.github/workflows/pages.yml`:

```yaml
name: Deploy to GitHub Pages
on:
  push:
    branches: [main]
permissions:
  contents: read
  pages: write
  id-token: write
concurrency:
  group: pages
  cancel-in-progress: true
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with:
          path: .
      - id: deployment
        uses: actions/deploy-pages@v4
```

Then set **Settings → Pages → Source** to **GitHub Actions**.

## How the AI score works

Each heuristic produces a 0–100 % "machine-like" value. The values are combined with fixed weights (formulaic phrases 18 %, burstiness 16 %, uniformity 14 %, lexical diversity 12 %, transitions 10 %, and smaller weights for the rest). Signals that need more text — lexical diversity and paragraph uniformity — are down-weighted or skipped for short samples.

The optional model scores the text in ~900-character chunks and averages the per-chunk probability, weighted by chunk length.

## Privacy

- Documents live in memory only. They are never written to disk by the page and disappear when the tab closes.
- Settings (theme, SearXNG URL, label mapping) are stored in `localStorage`.
- Network requests happen only when you click **Download & load model** (Hugging Face CDN), a search link, or **Check phrases** (your SearXNG URL).
- The heuristic and reference checks work fully offline.

## Limitations

- AI detection is probabilistic. Style-based detectors produce false positives (formal, academic, translated writing) and false negatives (edited AI text). **Never use a score as sole evidence of authorship.**
- Plagiarism matching only covers the references you paste. It finds shared word sequences; paraphrasing with changed vocabulary will not be caught.
- The web check sends the quoted phrase to the search engine you choose. Use a self-hosted SearXNG instance for sensitive text.
- The classifier outputs `Fake` (AI-generated) and `Real` (human-written); the UI treats `Fake` as the AI probability. Models that expose only `LABEL_0` / `LABEL_1` fall back to `LABEL_0` = AI, with a **Swap labels** button if that is reversed.

## Tech

Plain HTML, CSS and JavaScript in one file. Optional model powered by [Transformers.js](https://github.com/huggingface/transformers.js) and ONNX Runtime WebAssembly.

## License

MIT — see [LICENSE](LICENSE).
