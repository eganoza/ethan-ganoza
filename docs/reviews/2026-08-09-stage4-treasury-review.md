# Stage 4 review — EUR receivable market data & population · Treasury sign-off

Ethan — you ran the lab and reported what it said. Forward proceeds $5,282,100, money-market proceeds $5,282,136, a $36 difference traced to rounding `F0_in` to four decimals. Three numbers. Most of the cohort wrote that their workbook and the lab "should agree" because both implement the same formulas — a prediction, not a check. You produced figures that could have disagreed. That is what a cross-check is.

| Criterion | Score |
|---|---|
| Data quality & provenance | 50 / 50 |
| Model resolves cleanly | 32.3 / 33 |
| Lab cross-check | 8.5 / 17 *(instructor-adjusted — see below)* |
| **Total** | **99.5 / 100** |

**A note on the grade.** The lab cross-check detector scored this 8.5/17 as "not documented." It is documented — you have a dedicated `## FX Hedging Lab reconciliation` section with the three figures above. I verified it by hand and restored the 8.5 points.

**What you did well — and why it matters**

- **Every input is a live hyperlink to the exact series.** Not "ECB" but the ECB EXR daily feed with the date range in the query string; not "FRED" but DGS1 with the observation date called out separately from the retrieval date. An auditor can re-pull your numbers without guessing which series you meant. That is what provenance is for.
- **You separated observation date from retrieval date.** `R_USD` observed 2026-08-06, retrieved 2026-08-07. Financial data has two timestamps and conflating them is how stale numbers get treated as fresh.
- **You disclosed the weakness in your own euro leg.** "I used it as the EUR reference-rate proxy because I did not use a matched euro-area one-year government series." That sentence costs you nothing and tells the reader precisely where the model is soft. Compare it to writing "ECB rate" and hoping nobody checks the tenor.
- **`T_DAYS = 358`, computed, not assumed.** You dated it from 2026-08-07 to the 2027-07-31 settlement rather than defaulting to 365 like most of the cohort. Small thing; it means you were reading the contract rather than the template.
- **Your Stage 4 limitation paragraph is correctly scoped.** "The forward is a theoretical CIP rate, not an executable dealer quote. A live dealer forward could differ because of bid/ask spread, credit, and cross-currency basis." That is the right list, and you committed to carrying it into the Stage 5 recommendation.

**The one real gap — your euro leg is tenor-mismatched, and you know it**

`R_FC = 2.25%` is the ECB **deposit facility rate**, which is an *overnight* policy rate. Your horizon is 358 days. `R_USD` is a one-year Treasury yield, correctly matched. So your carry calculation differences a one-year rate against an overnight rate, and the whole CIP-implied forward — 1.1738, which then drives every forward and money-market number in the workbook — inherits that mismatch.

You disclosed it honestly, which is why it did not cost you points on provenance. But disclosure is not a fix, and it is worth knowing how much it moves: the euro-area one-year yield and the deposit facility rate can easily sit 30–50bp apart. At a one-year tenor, a 25bp error in `R_FC` shifts the CIP forward by roughly 0.0028 — about **$12,600 on EUR 4.5M**. That is real money attached to a single sourcing decision.

The fix is the ECB Data Portal's euro-area one-year spot yield curve series (`YC/B.U2.EUR.4F.G_N_C.SV_C_YM.SR_1Y`), which is free, public, and tenor-matched. Swapping it in would make both legs consistent and would move your forward, your parity residual, and your $36 reconciliation gap — all in ways you could then explain.

**To push it further**

- **Your 86% formula ratio is the 0.7-point gap in "model resolves cleanly."** Find the hardcoded cells. If they are axis labels or index columns, say so and the point is defensible; if any are calculation outputs, that is a live defect.

**Next — Stage 5**

Hand the workbook and your Stage 2 spec to an LLM, get its analysis, then break it. Recompute at least three outputs by hand with explicit arithmetic — forward proceeds, the put floor, and the crossover spot where the put overtakes the forward. Write the recommendation in a CFO's voice framed on risk tolerance, and let the spec retrospective say plainly what did not survive live data. The `R_FC` tenor choice is your first candidate.

— Treasury

---

### How to work this review — professional workflow

Treat this PR the way an analyst treats feedback from Treasury — a review is a proposal to engage with, not a checklist to rubber-stamp:

1. **Read it yourself first.** Understand each point and form your own view before changing anything. Disagreeing *with a documented reason* is a legitimate, senior response.
2. **Stress-test it with an LLM (pushback pass).** Paste this review and your spec into your AI assistant and ask it to (a) explain anything you're unsure of more deeply, and (b) argue the *other side* — where might the reviewer be wrong, and what would you give up by making each change. You're building judgment, not just executing edits.
3. **Decide, then draft the changes with the LLM.** For the points you accept, have the AI help implement them — you specify exactly what and why. Your spec is the prompt; precise in, correct out.
4. **Verify — non-negotiable.** Re-run your own checks (`scripts/recalc.py`, the parity tie-out, sensitivity continuity, no error cells) and confirm the numbers before you commit. An AI will hand you a confident wrong edit; verification is what makes the result *yours*.
5. **Close the loop on the PR.** Reply in the thread with what you changed, what you pushed back on and why, then commit and push. Writing down the reasoning is exactly how this works on a real team.

*This is the same human-in-the-loop discipline the whole project is built on: the LLM drafts, you edit and verify, and you own the result.*
