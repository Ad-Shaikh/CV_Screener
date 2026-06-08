# CV Screener

> AI-powered candidate screening that ranks CVs against a job description, with full justification for every score.

A single-page, zero-backend tool for screening multiple CVs against a single job description using Anthropic's Claude. Upload a JD, drop in a stack of CVs (PDF, DOCX, TXT), and get back ranked, evidence-based assessments — Shortlist / Maybe / Reject, with per-dimension scores and direct CV quotes supporting each one.

## Live demo

Open `index.html` directly in your browser, or deploy to GitHub Pages (see below).

## Features

- **Multi-CV upload** — Drag and drop up to 30 CVs at once
- **Real text extraction** — PDF.js for PDFs, mammoth.js for DOCX, native for TXT
- **Five-dimension scoring** — Technical skills, experience, learning orientation, ownership, education
- **Configurable weights** — Adjust how much each dimension contributes
- **Evidence-based justifications** — Every score is backed by direct CV quotes
- **Bias controls** — Optional name/demographic stripping before scoring
- **Decision routing** — Auto-buckets into Shortlist / Maybe / Reject with configurable thresholds
- **Export** — CSV or JSON for handoff to ATS or downstream tools
- **Privacy-first** — Runs entirely client-side. No backend, no storage, no logging. Your API key stays in your browser.

## Setup

### Option 1: Run locally

```bash
git clone https://github.com/<your-username>/cv-screener.git
cd cv-screener
# Just open index.html in your browser
```

### Option 2: Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set **Source** to `main` branch, root directory
4. Visit `https://<your-username>.github.io/cv-screener/`

That's it. Single static file, no build step.

## Usage

1. **Get an Anthropic API key** at [console.anthropic.com](https://console.anthropic.com). New accounts include free credit.
2. Open the app and paste your key into the "API credentials" field.
3. Fill in the job description: title, required skills, nice-to-haves, minimum experience.
4. Drop your CVs into the upload zone.
5. Click **Run screening**.
6. Review ranked results, expand each card for full justifications, and export.

## How it works

```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐    ┌──────────────┐
│  CV file    │───▶│   Extract    │───▶│   Claude    │───▶│  Structured  │
│  (PDF/DOCX) │    │   text       │    │   API       │    │  JSON result │
└─────────────┘    └──────────────┘    └─────────────┘    └──────────────┘
                                              │
                                              ▼
                                       ┌─────────────┐
                                       │  JD + rubric │
                                       │  + weights   │
                                       └─────────────┘
```

Each CV is paired with the job description and a structured rubric. Claude scores five dimensions on a 0–10 scale, justifies each with direct CV evidence, and returns JSON. The app validates the response, computes the weighted overall score, applies decision thresholds, and renders the ranked list.

## Scoring dimensions

| Dimension | Default weight | What it evaluates |
|-----------|---------------|-------------------|
| Technical skills | 30% | Match between CV skills and JD requirements |
| Relevant experience | 25% | Years and quality of domain-relevant work |
| Learning & curiosity | 15% | Self-directed learning, side projects, OSS contributions |
| Ownership & impact | 15% | Quantified achievements, initiative, end-to-end delivery |
| Education & certs | 15% | Degree relevance, certifications |

All weights are configurable in the Config tab.

## Configuration

The Config tab exposes:

- **Scoring weights** — Per-dimension sliders (auto-normalised)
- **Decision thresholds** — Shortlist and Reject score cutoffs
- **PII stripping** — Tells the model to ignore name, gender, age, nationality
- **Conservative scoring** — Penalises vague claims and buzzwords
- **Evidence requirement** — Forces the model to quote the CV for every score

## Tech stack

- Pure HTML, CSS, JavaScript — no framework, no build step
- [PDF.js](https://github.com/mozilla/pdf.js) for PDF text extraction
- [Mammoth.js](https://github.com/mwilliamson/mammoth.js) for DOCX extraction
- Anthropic Messages API for evaluation

## Privacy

- No backend, no database, no analytics
- Your API key is held in browser memory only (optionally in `localStorage` if you opt in)
- CV files never leave your machine except for the Claude API call
- Results live in the page until you close the tab

## Limitations & disclaimer

- **AI screening assists, humans decide.** Every shortlist and rejection should be reviewed by a person. Sample your rejection pool regularly to catch bias.
- **Browser-only PDF parsing** is best-effort. Heavily designed or image-based CVs may need OCR.
- **Cost** — At Claude Sonnet 4 rates, expect a few cents per CV. Use Haiku for cheaper bulk processing.
- **API rate limits** apply. Large batches process sequentially to stay under the limit.

## License

MIT. See [LICENSE](LICENSE) for details.

## Acknowledgements

Originally inspired by a recruitment workflow design exercise. Generalised and rebuilt as an open tool.
