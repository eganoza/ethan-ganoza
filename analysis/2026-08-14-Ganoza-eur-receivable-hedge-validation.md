# Stage 5 Validation — EUR Receivable Hedge

**Author:** Ethan Ganoza
**Date:** 2026-08-14
**Scenario:** EUR 4,500,000 receivable due 2027-07-31

## 1. Independent LLM execution

I opened a fresh ChatGPT guest conversation and supplied exactly two documents: the committed [Stage 2 specification](../docs/specs/2026-07-31-Ganoza-eur-receivable-hedge-spec.md) and [Stage 4 market-data memo](../data/2026-08-07-Ganoza-market-data.md). I did not supply the workbook, its audit, prior results, or corrective prompts. The exact prompt and the full unedited response transcript are saved in [the raw-output appendix](2026-08-14-Ganoza-eur-receivable-hedge-raw-llm-output.md).

The independent response chose the forward and correctly recognized the main conventions: 358 days, ACT/360 simple interest, at-the-money option strikes, a $0.02/EUR premium, and the fact that the forward is CIP-implied rather than an executable dealer quote.

## 2. LLM-to-workbook comparison

Amounts are USD. The LLM displayed scenario figures in USD millions to four decimals, so differences of up to $50 reflect display rounding. The workbook uses full-precision `S_T` values and displays currency to whole dollars.

| Strategy / scenario | LLM result | Workbook result | Diagnosis |
|---|---:|---:|---|
| Forward, -5% / 0% / +5% | $5,282,100 each | $5,282,100 each | Match. |
| Money market, -5% / 0% / +5% | $5,282,100 each | $5,282,136 each | Economically matches; $36 is the documented four-decimal forward-rounding diagnostic. |
| Unhedged, -5% | $4,931,200 | $4,931,213 | Match after LLM display rounding. |
| Unhedged, 0% | $5,190,800 | $5,190,750 | Match after LLM display rounding. |
| Unhedged, +5% | $5,450,300 | $5,450,288 | Match after LLM display rounding. |
| Put, -5% | $4,841,200 | $5,100,750 | **LLM error.** It stated the `MAX(S_T, K_PUT)` formula but did not apply the strike floor in its depreciated-EUR table. |
| Put, 0% | $5,100,800 | $5,100,750 | Match after LLM display rounding. |
| Put, +5% | $5,360,300 | $5,360,288 | Match after LLM display rounding. |
| EUR-payable call reference, -5% | $5,021,200 | $5,021,213 | Match after LLM display rounding. |
| EUR-payable call reference, 0% | $5,280,800 | $5,280,750 | Match after LLM display rounding. |
| EUR-payable call reference, +5% | $5,280,800 | $5,280,750 | Match after LLM display rounding. |

The call results are now shown in a small, formula-driven verification block on the workbook's `Options` tab for the same three scenarios. It remains a payable-only reference and remains excluded from the receivable sensitivity chart and recommendation.

### Discrepancies and resolution

1. **Money-market borrowing step — LLM arithmetic error.** The response showed approximately EUR 4,400,994 for `MM_BORROW`. The workbook and hand calculation produce EUR 4,401,516.08. The LLM nevertheless reported the correct final money-market proceeds, so its intermediate arithmetic and final result were internally inconsistent. The workbook was correct.

2. **Put below the strike — LLM execution error.** At -5%, the response reported the unhedged USD value less the premium ($4.8412 million). That ignores the contractual put floor. Applying `MAX(1.095825, 1.1535)` yields $5,100,750 net. The workbook was correct.

3. **Sensitivity precision — workbook error, fixed.** The earlier workbook rounded `S_T` to three decimals before calculating unhedged and put proceeds. At the 0% row, that transformed 1.1535 into 1.154 and overstated the unhedged value by $2,250. I changed the sensitivity formulas to retain full precision and format the rates to three decimals only for display. The 0% row now ties exactly to `S0_in`, and the chart uses the percent-change axis for readable labels.

4. **Call scenario coverage — specification/model coverage gap, addressed.** The original call reference returned a single base-spot result, while the Stage 5 comparison calls for multiple `S_T` points. I added a three-scenario formula block that references the existing sensitivity rows. This does not change the receivable hedge analysis; it makes the payable reference auditable at the required scenarios.

## 3. Hand verification

### A. Forward proceeds

`FORW_PROCEEDS = FC_AMT × F0_in`

`= EUR 4,500,000 × 1.1738 = $5,282,100`

This agrees exactly with the workbook.

### B. Money-market hedge

`T_DAYS / 360 = 358 / 360 = 0.99444444`

`MM_BORROW = FC_AMT / (1 + R_FC × T_DAYS/360)`
`= 4,500,000 / (1 + 0.0225 × 0.99444444)`
`= EUR 4,401,516.08`

`MM_USD_NOW = MM_BORROW × S0_in`
`= 4,401,516.08 × 1.1535`
`= $5,077,148.80`

`MM_PROCEEDS = MM_USD_NOW × (1 + R_USD × T_DAYS/360)`
`= 5,077,148.80 × (1 + 0.0406 × 0.99444444)`
`= $5,282,135.86`

The money-market result is $35.86 above the $5,282,100 forward result because the forward input is rounded to four decimals. It agrees with the workbook.

### C. Put at a 5% EUR depreciation

`S_T = S0_in × (1 − 0.05) = 1.1535 × 0.95 = 1.095825`

`Put gross = FC_AMT × MAX(S_T, K_PUT)`
`= 4,500,000 × MAX(1.095825, 1.1535)`
`= $5,190,750`

`Premium = FC_AMT × PREM_PUT = 4,500,000 × 0.0200 = $90,000`

`PUT_PROCEEDS_NET = $5,190,750 − $90,000 = $5,100,750`

This agrees with the workbook and shows why the LLM's $4.8412 million figure was wrong.

## 4. Spec retrospective

The two documents were strong enough for an independent model to identify the correct inputs, methods, and recommendation. They were not strong enough to make every calculation failure-proof. The most useful finding was that the model wrote the put `MAX` formula correctly but then ignored it in the negative scenarios. That is an LLM execution failure, but a Stage 2 v2 spec should include one worked below-strike example and explicitly state that the floor applies before the premium is deducted.

The money-market result exposed a second issue. The LLM's intermediate EUR borrowing amount was wrong, even though it arrived at the correct final proceeds. A v2 spec would add expected intermediate control values or a check stating that `MM_BORROW × (1 + R_FC × T_DAYS/360)` must equal `FC_AMT`. That would make an internally inconsistent answer easier to catch.

The comparison also revealed a workbook issue rather than an LLM issue: rounding `S_T` before the proceeds calculations violated the intended relationship `S_T = S0_in × (1 + pct_change)`. The v2 spec should say, “do not round intermediate FX rates; use formatting only,” and require the 0% sensitivity row to equal `S0_in` exactly. Finally, because the call is intentionally excluded from the receivable chart, the original documents did not require a multi-scenario call-reference table. Adding that requirement would make a full all-strategy comparison easier without turning the call into a receivable hedge.

## Conclusion

After correcting the sensitivity precision issue, the workbook, hand calculations, and independent-run results reconcile except for the documented LLM errors. The forward recommendation in the accompanying [executive memo](../docs/decisions/2026-08-14-Ganoza-eur-receivable-hedge-recommendation.md) rests on the reconciled results, not on the LLM output alone.
