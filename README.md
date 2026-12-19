# NEXORA GLOBAL

**One Platform. A World of Possibilities.**

A responsive product-discovery website with a local research workspace for importing and comparing independently sourced product-market signals.

## Live site

https://hpe20k-eng.github.io/nexora-global/

## Included

- `index.html`: public-facing landing page and illustrative catalogue.
- `research.html`: Research Studio with manual product entry, CSV import/export, field validation, duplicate handling, freshness checks, market filtering and opportunity scoring.
- Research records are stored in the visitor's browser using local storage. They are not synced to a server or between devices.

## Opportunity score

The current transparent heuristic uses:
- 55% demand indicator
- 20% lower competition
- 15% commission rate (scaled to 0–100)
- 10% data quality and freshness

This score is a sorting aid only, not a sales forecast or profit guarantee. Inputs must come from reliable sources whose licences permit commercial analysis.

## Important current limitations

- Product catalogue entries on the homepage are illustrative samples.
- No live Amazon or Alibaba feeds, affiliate approvals, tracking links, backend, database, user accounts, payment processing or automated market crawler are connected.
- Do not scrape partner sites or reuse restricted product advertising content outside the relevant programme terms. In particular, do not use Amazon advertising content for cross-platform AI analysis without written permission or a licence that clearly allows it.
- Affiliate disclosures and programme-specific link rules must be implemented before public monetization.

## Publish with GitHub Pages

Repository Settings → Pages → Deploy from a branch → `main` → `/(root)`.

