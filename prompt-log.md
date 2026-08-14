# AI Prompt Log — EUR Receivable Hedge Project

This log records the AI-assisted work used in the project and the human review applied before each deliverable was committed.

## Phase 0 — Repository setup

**Prompt:** “What Terminal commands can I run on Mac to create the portfolio folders and stub README files?”

**Use:** Established the initial `docs/`, `models/`, `data/`, and `analysis/` structure. I reviewed the generated folder structure and later replaced the stub READMEs with accurate descriptions.

## Stage 2 — Model specification and human-in-the-loop correction

**Prompt:** Draft a complete named-range specification for a EUR 4.5 million receivable hedge, including forward, money-market, option, sensitivity, and validation logic.

**Draft gap found during review:** The early placeholder forward rate and proceeds-based parity tolerance did not test covered interest parity directly. The call was also initially presented too close to the receivable analysis.

**Human correction before build:** I revised the specification to use a parity-consistent `F0_in = 1.1220` placeholder, a rate-based parity check with a `0.0001 USD/EUR` tolerance, a separate forward/MM proceeds diagnostic, an unhedged sensitivity baseline, and a payable-only call reference excluded from the receivable recommendation and chart.

## Stage 3 — Workbook build and audit

**Prompt:** Build the EUR receivable hedge workbook from the committed Stage 2 specification. Use the required named ranges, formula-driven calculations, a -5% to +5% sensitivity table, validation checks, and the stated formatting convention.

**Review and correction:** The workbook was audited against the revised specification. The audit confirmed the named ranges, money-market mechanics, formula integrity, sensitivity chart, and payable-only call treatment. The completed audit is recorded in `analysis/2026-07-31-Ganoza-build-audit.md`.

## Stage 4 — Market-data population

**Prompt:** Research and document appropriate EUR/USD spot and rate inputs; populate the model only through named input cells; calculate a CIP-implied forward when no executable one-year forward quote is available; reconcile the model with the course FX Hedging Lab.

**Human review:** I reviewed the ECB EUR/USD reference rate, FRED DGS1 rate proxy, ECB deposit-facility-rate proxy, day count, CIP calculation, and lab reconciliation. The sources, timestamps, proxy rationale, and $36 rounding diagnostic are documented in `data/2026-08-07-Ganoza-market-data.md`.

## Stage 5 — Independent LLM execution and validation

**Fresh-session prompt submitted without workbook results or follow-up coaching:**

> Using only the two documents linked below, independently analyze the EUR receivable hedge. Calculate the forward, money-market hedge, EUR receivable put, EUR-payable call reference, and unhedged outcomes across appropriate settlement-rate scenarios, then recommend a strategy. State your formulas, key assumptions, and any ambiguity you had to resolve. Do not use any other project materials.
>
> 1. Stage 2 specification:
> https://github.com/eganoza/ethan-ganoza/blob/main/docs/specs/2026-07-31-Ganoza-eur-receivable-hedge-spec.md
>
> 2. Stage 4 market-data memo:
> https://github.com/eganoza/ethan-ganoza/blob/main/data/2026-08-07-Ganoza-market-data.md

**Human validation:** I compared the independent result with the workbook and recomputed the forward, all money-market steps, and a below-strike put outcome by hand. The LLM made an intermediate money-market arithmetic error and failed to apply the put `MAX` floor in depreciated-EUR scenarios. The comparison also found premature `S_T` rounding in the workbook sensitivity formulas; I fixed that calculation precision issue and documented the correction. The complete evidence and raw response are in `analysis/2026-08-14-Ganoza-eur-receivable-hedge-validation.md`.
