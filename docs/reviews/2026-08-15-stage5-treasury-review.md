# Stage 5 review — EUR receivable LLM analysis & validation · Treasury sign-off

Ethan — you are one of very few people in this cohort whose validation caught an error in **your own workbook**, and that is the single most valuable thing that can come out of this exercise:

> *"Sensitivity precision — workbook error, fixed. The earlier workbook rounded `S_T` to three decimals before calculating unhedged and put proceeds. At the 0% row, that transformed 1.1535 into 1.154 and overstated the unhedged value by $2,250."*

The point of handing your spec to a stranger is not to catch the stranger out. It is to find the places where your own model is quietly wrong, and a 0% sensitivity row that does not tie back to `S0_in` is a real defect — it means the entire grid was anchored half a pip off. You found it, you diagnosed it (rounding applied to the value rather than the display), you fixed it, and you wrote the v2 rule that prevents it: *"do not round intermediate FX rates; use formatting only."* That is the whole loop, executed properly.

| Criterion | Score |
|---|---|
| LLM execution & comparison | 25 / 25 |
| Hand verification | 25 / 25 |
| Recommendation & executive voice | 25 / 25 |
| Spec retrospective | 17 / 17 |
| Repo polish | 6.4 / 8 |
| **Total** | **99 / 100** |

**What you did well — and why it matters**

- **You caught the LLM being internally inconsistent, not just wrong.** *"The response showed approximately EUR 4,400,994 for `MM_BORROW`. The workbook and hand calculation produce EUR 4,401,516.08. The LLM nevertheless reported the correct final money-market proceeds."* A wrong intermediate with a right answer is far more dangerous than a wrong answer, because nothing downstream flags it. And your proposed control is exactly right: require `MM_BORROW × (1 + R_FC × T_DAYS/360) = FC_AMT`. That is a real reconciliation check, and it is the kind of thing that belongs in every spec.
- **You separated "wrote the formula" from "applied the formula."** On the put at −5%: *"It stated the `MAX(S_T, K_PUT)` formula but did not apply the strike floor in its depreciated-EUR table."* That distinction — the model can recite the contract and still not honor it — is the core lesson of this stage, and your v2 fix (one worked below-strike example, plus an explicit statement that the floor applies *before* the premium is deducted) targets it precisely.
- **Your numbers all tie.** I recomputed independently: `MM_BORROW` = 4,500,000 / 1.022375 = **4,401,516.08** ✓; `MM_USD_NOW` = **$5,077,148.80** ✓; `MM_PROCEEDS` = × 1.04037444 = **$5,282,135.86** ✓. The $35.86 gap against the forward is exactly what a four-decimal `F0_in` produces ✓. And the CIP-implied forward, 1.1535 × 1.04037444 / 1.022375 = **1.173803**, rounds to your 1.1738 ✓.
- **Your put breakeven is correct.** `(5,282,100 + 90,000) / 4,500,000` = **1.19380** ✓ — your "$1.1938 per EUR," and 3.49% above spot, correctly placed *"between the model's +3% and +4% scenarios"* rather than rounded to a scenario that does not exist.
- **You refused to treat the CIP forward as tradeable — twice, and with teeth.** *"The model's $1.1738 forward is CIP-implied rather than a live dealer price, so it is the decision benchmark—not a quote to accept without verification"*, and then in §D: obtain a dealer quote, **document the bid/ask spread**, confirm counterparty credit and settlement terms, and *"revisit the recommendation if the executable rate, credit charge, or basis materially changes."* That is not a caveat, it is an execution protocol. Best version of this point in the cohort.

**The one substantive correction — you compound the money market but not the premium**

Your validation contains both halves of the same principle, and only one of them is applied.

§3B compounds the USD leg forward, correctly, because the cash lands at settlement:

```
MM_PROCEEDS = MM_USD_NOW × (1 + R_USD × T_DAYS/360) = $5,282,135.86
```

§3C then does this:

```
PUT_PROCEEDS_NET = $5,190,750 − $90,000 = $5,100,750
```

The $90,000 premium is paid **today**. The $5,190,750 arrives in **358 days**. Subtracting one from the other nets a present-value cash flow against a future-value cash flow — the exact thing your money-market calculation exists to avoid. Carried forward at the same `R_USD` you already use:

```
FV_PREM = 90,000 × (1 + 0.0406 × 358/360) = 90,000 × 1.04037444 = $93,633.70
Put floor (like-for-like) = 5,190,750 − 93,634 = $5,097,116
Breakeven vs. forward     = (5,282,100 + 93,634) / 4,500,000 = 1.194607  → 3.56% above spot
```

So the floor is $3,634 lower and the breakeven sits about 8 bp higher than the memo states. Neither changes your recommendation — the forward still wins on a cash-flow-certainty mandate, and it wins by slightly more. But it is worth fixing because you are the person in this cohort least likely to make this mistake on purpose: you demonstrably know the principle, you applied it forty lines earlier, and it simply did not carry across to the option leg. Consistency of valuation date is the kind of thing that is invisible at this notional and career-defining at a real one.

**One smaller framing point — the $91,350 is carry, not gain**

§B: *"It removes uncertainty from the dollar proceeds and is $91,350 above the USD value at the spot reference rate used in the model."*

Arithmetically right (5,282,100 − 5,190,750 ✓), but those are dollars at two different dates, and the difference is the USD-EUR interest differential rather than something the forward earns. Your own money-market hedge is the proof — it reaches the same $5.282 million by borrowing, converting, and investing, with no forward involved at all. You never lean on the $91,350 in the recommendation, so nothing downstream breaks; it is worth restating as *"the forward rate sits above spot by the interest differential, which is why the money-market replication reaches the same number"* so it cannot be read as a benefit of hedging.

**Repo polish — 1.6 points, one item**

`LICENSE` is the only open box; description, per-directory READMEs, public status and commit history are all there. Add an MIT license at the repo root and this stage is a 100.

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
