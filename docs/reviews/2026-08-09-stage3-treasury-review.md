# Stage 3 review — EUR receivable build & audit · Treasury sign-off

Ethan — you rebuilt. Your scope note opens by saying this audit "replaces the earlier Stage 3 note," because the previous workbook followed an older spec: `F0_in = 1.1194`, a loose proceeds-based parity control, and a call shown as receivable proceeds. Throwing away work that was already submitted and rebuilding against the corrected specification is the expensive, correct choice, and almost nobody makes it.

| Criterion | Score |
|---|---|
| Contract compliance | 49.2 / 50 |
| Structure & presentation | 25 / 25 |
| Audit note | 12.5 / 25 *(instructor-adjusted — see below)* |
| **Total** | **99 / 100** |

**A note on the grade.** The audit-note scanner counts findings by matching bulleted or numbered lists and returned zero for your note, scoring the criterion 12.5/25. Your eight checks are rows in a markdown table — a format the counter cannot see at all. I read it by hand and restored the full 12.5 points.

**What you did well — and why it matters**

- **You fixed the parity control itself, not just its output.** Moving from a "loose proceeds-based" check to a *rate-based* one with a declared tolerance (`CHECK_TOLERANCE = 0.0001 USD/EUR`) is a real improvement in kind. Comparing rates rather than dollar proceeds makes the tolerance scale-free — it means the same thing whether the notional is €4.5M or €450M. Your reported difference of `0.0000285929` against that band is a control that could genuinely have failed.
- **You corrected the call's economic role.** The earlier build showed the EUR call as receivable proceeds; the rebuild labels it "a payable-only reference and excluded from the receivable sensitivity chart." A EUR call does nothing for a EUR receivable's downside — putting it in the comparison invites a reader to treat it as a hedge candidate. Recognizing that mid-project and excising it is genuine analytical judgment.
- **Your `ISFORMULA` disclosure is exactly the right instinct.** You noted the rendering engine does not evaluate `ISFORMULA`, so those cells display `VERIFY IN EXCEL` rather than a result, then confirmed by direct inspection that the referenced cells contain formulas. Reporting "my tool could not verify this, so here is how I verified it instead" is what an auditor owes the reader. Most students would have quietly reported PASS.
- **Every table row carries evidence, not a verdict.** `FORW_PROCEEDS = $5,049,000`, `MM_PROCEEDS = $5,048,871`, `difference = $129, attributable to forward-rate rounding`. A reader can check each one.

**To push it further (real-desk nuance)**

- **Prove the $129, don't just attribute it.** You call it forward-rate rounding. Test it: your `F_implied` and `F0_in` differ by 0.0000285929, and 4,500,000 × 0.0000285929 ≈ $129. That is an exact match, and saying so converts a plausible explanation into a demonstrated one. It is one extra line and it is the difference between an assertion and a proof.
- **Eight PASSes and no defects found in the rebuilt workbook.** That is defensible here — you had *already* found the defects and rebuilt to remove them, which is why this note reads clean. But state that explicitly, because a reader who sees only this note sees eight green lights and no evidence you looked hard.
- **Your 86% formula ratio cost the 0.8 points in contract compliance.** Worth finding the hardcoded cells; usually they are axis labels or index columns, in which case they are fine and you can say so. If any are calculation outputs, that is a real gap.

**Next — Stage 4**

Already in and reviewed separately. Your lab reconciliation there is one of the few in the cohort that reports actual figures rather than asserting agreement.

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
