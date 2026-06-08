# CV Screener

> AI-powered candidate screening that ranks CVs against a job description, with full justification for every score.

A single-page, zero-backend tool for screening multiple CVs against a single job description using Anthropic's Claude. Upload a JD, drop in a stack of CVs (PDF, DOCX, TXT), and get back ranked, evidence-based assessments — Shortlist / Maybe / Reject, with per-dimension scores and direct CV quotes supporting each one.

**[→ Try the live demo](https://ad-shaikh.github.io/CV_Screener/)** &nbsp;·&nbsp; No API key needed to view sample results.

## Screenshot

<!-- Drop a screenshot at docs/screenshot.png and uncomment the line below -->
<!-- ![CV Screener](docs/screenshot.png) -->

_Add a screenshot here once you've taken one — it dramatically increases click-through from GitHub._

## Features

- **Multi-CV upload** — Drag and drop up to 30 CVs at once
- **Real text extraction** — PDF.js for PDFs, mammoth.js for DOCX, native for TXT
- **Five-dimension scoring** — Technical skills, experience, learning orientation, ownership, education
- **Configurable weights** — Adjust how much each dimension contributes
- **Evidence-based justifications** — Every score is backed by direct CV quotes
- **Bias controls** — Optional name/demographic stripping before scoring
- **Decision routing** — Auto-buckets into Shortlist / Maybe / Reject with configurable thresholds
- **Export** — CSV or JSON for handoff to ATS or downstream tools
- **Demo mode** — Try the full output interface with sample results, no API key required
- **Privacy-first** — Runs entirely client-side. No backend, no storage, no logging. Your API key stays in your browser.

## Quick start

### Option 1: Use the hosted version

Visit **[ad-shaikh.github.io/CV_Screener](https://ad-shaikh.github.io/CV_Screener/)** and click "View demo results" to see the output, or paste your Anthropic API key to run a real screening.

### Option 2: Run locally

```bash
git clone https://github.com/ad-shaikh/CV_Screener.git
cd CV_Screener
# Just open index.html in your browser — no build step needed
```

### Option 3: Deploy your own copy

1. Fork this repo
2. Go to **Settings → Pages**
3. Set **Source** to `main` branch, root directory
4. Visit `https://<your-username>.github.io/CV_Screener/`

Single static file, no build pipeline, no dependencies to install.

## Usage

1. **Get an Anthropic API key** at [console.anthropic.com](https://console.anthropic.com). New accounts include free credit.
2. Open the app and paste your key into the "API credentials" field.
3. Fill in the job description: title, required skills, nice-to-haves, minimum experience.
4. Drop your CVs into the upload zone.
5. Click **Run screening**.
6. Review ranked results, expand each card for full justifications, and export.

To explore without running anything, click **View demo results** on the Screen tab — it loads five sample candidates so you can see the full output interface.

## How it works

```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐    ┌──────────────┐
│  CV file    │───▶│   Extract    │───▶│   Claude    │───▶│  Structured  │
│  (PDF/DOCX) │    │   text       │    │   API       │    │  JSON result │
└─────────────┘    └──────────────┘    └─────────────┘    └──────────────┘
                                              │
                                              ▼
                                       ┌──────────────┐
                                       │  JD + rubric │
                                       │  + weights   │
                                       └──────────────┘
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
- [Anthropic Messages API](https://docs.anthropic.com/) for evaluation
- [Instrument Serif](https://fonts.google.com/specimen/Instrument+Serif) and [IBM Plex Sans](https://fonts.google.com/specimen/IBM+Plex+Sans) for typography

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

## Roadmap

Ideas for future versions — contributions welcome:

- [ ] OCR fallback for image-based PDFs (Tesseract.js)
- [ ] Multi-language CV support
- [ ] Custom rubric templates per role
- [ ] Side-by-side candidate comparison view
- [ ] Bias audit dashboard (score distribution by inferred demographics)
- [ ] BambooHR / Greenhouse / Lever integration

## Contributing

PRs welcome. For larger changes, open an issue first to discuss.

## License

MIT. See [LICENSE](LICENSE) for details.

## Author

Built by [Adnan Shaikh](https://github.com/ad-shaikh). Originally inspired by a recruitment workflow design exercise, then generalised and rebuilt as an open tool.

If you find this useful, a ⭐ on the repo goes a long way.