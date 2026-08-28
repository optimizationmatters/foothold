<div align="center">

<img src="assets/logo.svg" width="72" alt="Foothold">

# Foothold

**A founder's field guide.** From raw idea to investor-ready pitch.

*One HTML file. No build step, no dependencies, no tracking, no sign-up.*

[Read it →](https://optimizationmatters.github.io/foothold/)

</div>

---

## What it is

Foothold is a free, interactive primer for first-time founders. It covers the whole path — finding a problem worth solving, testing it, sizing the market, the numbers that run a company, the pitch, how to actually incorporate, and the raise — with live calculators, a 92-term glossary, and flashcards.

Open `index.html` in a browser and it works. That's the whole install.

## Contents

| Stage | Topic |
|---|---|
| 01 | Ideation — finding a problem worth solving |
| 02 | Validation — turning beliefs into experiments |
| 03 | Market sizing — TAM/SAM/SOM, with a live napkin calculator |
| 04 | Business model — the five numbers that run every startup, with an NRR simulator |
| 05 | The pitch deck — 12 slides, with a progress tracker |
| 06 | Company setup 🇺🇸 — C-corp vs LLC vs S-corp, why VCs won't fund an LLC, Delaware, QSBS, the setup checklist |
| 07 | Fundraising — what each round exists to prove |
| — | Glossary — 92 terms, searchable and filterable, plus flashcard mode |

## Interactive features

- Market-sizing calculator (accounts × ACV → TAM/SAM/SOM with a venture-scale verdict)
- Net revenue retention simulator
- Pitch-deck builder with per-slide guidance and progress tracking
- Searchable glossary with category filters
- Flashcard mode drawing from the full glossary

## Run it

```bash
git clone https://github.com/optimizationmatters/foothold.git
cd foothold
open index.html          # or: python3 -m http.server 8000
```

Deploy by dropping the file on GitHub Pages, Netlify, Cloudflare Pages, or any static host. No build step.

## Contributing

Useful contributions, roughly in order of value:

1. **Corrections.** Especially anything legal or tax related — see the accuracy note below.
2. **New glossary terms.** Add a `['Term', 'Category', 'Definition']` entry to the `terms` array in the script block. Categories live in `CATS`. Keep definitions to two or three sentences in plain language, and explain *why the term matters*, not just what it means.
3. **Non-US coverage.** Stage 06 is US-specific and marked as such in the page. Equivalent material for the UK, EU, India, Singapore and elsewhere would make this considerably more useful — likely as sibling sections rather than edits to the existing one.
4. **Accessibility and translation.**

Please keep the single-file architecture. It is the point.

## Accuracy note

Stage 06 (Company setup) describes **United States** law as of 2026 and is written for orientation, not for filing. Section 1202 (QSBS) thresholds were revised in 2025 and are indexed for inflation going forward; state conformity varies. **Nothing here is legal, tax, or financial advice.** Verify anything you plan to act on with a licensed professional in your jurisdiction.

## Name

"Foothold" — the first secure position you climb from. Unrelated to Foothold Technology, the human-services software company.

## License

- Content (text, definitions, checklists): [**CC BY 4.0**](https://creativecommons.org/licenses/by/4.0/)
- Code (markup, styles, scripts): **MIT**
