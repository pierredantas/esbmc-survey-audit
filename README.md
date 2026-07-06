# ESBMC Survey — PRISMA Search Audit

Reproducible evidence trail for the **Paper Selection Statistics (§2.3)** of the
ESBMC survey (submitted to ACM Computing Surveys).

Relocated from `ssvlab/ssvlab.github.io` (`papers_audit/2026-05-ESBMC-Survey/`)
to keep the reproducibility package under the author's account.

## Contents (`search_audit/`)

| File | Purpose |
|------|---------|
| `automated_search_log.md` | All API queries with exact URLs, timestamps, raw counts, publisher breakdowns |
| `PRISMA_tracking.csv` | Master spreadsheet — all counts, per-query, with full API URLs |
| `manual_search_guide.md` | Original manual guide (superseded by OpenAlex) |
| `README.md` | Method summary and confirmed counts |

Status: **COMPLETE (2026-05-21)**. Five databases queried (arXiv, DBLP, OpenAlex
direct; IEEE Xplore + ACM DL via OpenAlex publisher-stratified breakdown). Final
corpus: 110 papers after PRISMA screening. See `search_audit/README.md` for the
full count table and how to reproduce any query.
