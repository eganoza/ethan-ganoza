# Ethan Ganoza — Finance & MIS Portfolio

I am an undergraduate student at the University of Hawaiʻi at Mānoa's Shidler College of Business, studying Finance and Management Information Systems. My work focuses on international financial management, FX risk, financial modeling, and practical uses of AI in analysis.

## Featured project: EUR receivable hedge analysis

For FIN 321, I analyzed how to hedge a EUR 4.5 million receivable due 2027-07-31. The project progresses from business framing to a formula-driven workbook, live market-data population, independent LLM validation, and a CFO recommendation.

| Stage | Deliverable |
|---|---|
| 1 — Exposure framing | [EUR receivable framing memo](docs/decisions/2026-07-31-Ganoza-eur-receivable-hedge-framing.md) |
| 2 — Model specification | [Named-range model specification](docs/specs/2026-07-31-Ganoza-eur-receivable-hedge-spec.md) |
| 3 — Build and audit | [Workbook](models/builds/2026-07-31-Ganoza-eur-receivable-hedge-model.xlsx) · [build audit](analysis/2026-07-31-Ganoza-build-audit.md) |
| 4 — Market data and population | [Market-data memo](data/2026-08-07-Ganoza-market-data.md) |
| 5 — Validation and recommendation | [Independent LLM validation](analysis/2026-08-14-Ganoza-eur-receivable-hedge-validation.md) · [CFO recommendation memo](docs/decisions/2026-08-14-Ganoza-eur-receivable-hedge-recommendation.md) |

The Stage 5 recommendation is to use a full-notional EUR forward after confirming a live dealer quote and counterparty terms. The workbook uses a CIP-implied rate for analysis, not as an executable quote.

## Repository guide

- [`docs/`](docs/README.md) — framing, specifications, and decision memos
- [`models/`](models/README.md) — the formula-driven Excel model
- [`data/`](data/README.md) — market-data provenance and population record
- [`analysis/`](analysis/README.md) — audits, validation, and independent LLM output
- [`prompt-log.md`](prompt-log.md) — AI-assisted work record and human review steps
