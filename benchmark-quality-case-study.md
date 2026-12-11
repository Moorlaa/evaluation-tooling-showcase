# When the verifier agrees with the wrong answer

A shipment was voided. The reference answer counted it anyway. The verifier then rejected the correct report. By the time the result reached the benchmark score, a bookkeeping error looked like a capability failure.

The dispatch example below uses invented data. It illustrates the defect I look for first in benchmark review: one bad assumption copied into several places that appear to confirm each other.

## A five-unit error that survives review

The task asks for net units by route and overall, counting shipments dispatched strictly before 12:00 UTC. Keep the highest revision of each shipment, then exclude voids and apply the cutoff. Net units are sent units minus returns. Report each qualifying route once, in any order.

| Shipment | Revision | Route | UTC time | Status | Sent | Returned |
| --- | ---: | --- | --- | --- | ---: | ---: |
| D1 | 1 | North | 11:40 | Active | 9 | 2 |
| D1 | 2 | North | 11:40 | Active | 9 | 3 |
| D2 | 1 | North | 11:50 | Active | 6 | 1 |
| D2 | 2 | North | 11:50 | Void | 6 | 1 |
| D3 | 1 | South | 11:59 | Active | 8 | 1 |
| D4 | 1 | South | 12:00 | Active | 4 | 0 |

Filter void rows first and D2’s first revision comes back into play. That adds five units to North. If the rubric copies the reference total of 18 and the verifier checks only that number, the bad report passes. Correcting the expected total to 13 still leaves the verifier blind to mistakes in the route split.

| Submitted report (North / South / total) | Total only: 18 | Total only: 13 | Route values + total |
| --- | --- | --- | --- |
| Correct, 6 / 7 / 13 | Reject | Accept | Accept |
| Correct, with South listed first | Reject | Accept | Accept |
| Voided shipment counted, 11 / 7 / 18 | Accept | Reject | Reject |
| One unit moved across routes, 5 / 8 / 13 | Reject | Accept | Reject |
| Noon shipment included, 6 / 11 / 17 | Reject | Reject | Reject |

This table covers the stated cases. The last verifier checks that each required route appears once, rejects extra routes and checks the total against both the reference and the submitted route values.

## Where I put the checks

1. **Start with the candidate’s material.** Two reviewers record the requirements, assumptions and result independently, before seeing the reference, rubric or each other’s work. For a case like this I’d ask one to reconcile the ledger by hand and the other to query the revisions by shipment. I compare the retained rows before comparing the totals. A second method is worth the time when it can fail differently. Both reviewers can still misread the same sentence, so any disagreement about the rule goes back to the source.
2. **Verify the verifier.** Once the reference is settled, try a valid alternative, a plausible wrong answer with the right total and the exact cutoff. Recompute on a fresh fixture too. One extra return on current D1 must reduce North and the total by one. Changing the superseded D2 row must leave the report alone. The first change catches a fixed answer and the second tests whether the discarded record can still affect the total. Check which assertion fired. A broken parser can make every negative test look green.
3. **Make sign-off follow the dependencies.** Settle the task contract, then the reference, then the scoring. If a valid report fails or a plausible wrong report passes, hold the task. Reopen dependent reviews after an upstream change and rerun on one frozen revision. If the issue has shipped, check other tasks that share the faulty rule. Hold the affected scores, rescore from retained evidence where possible and rerun or withdraw results where the evidence is insufficient.

An output verifier can check format, arithmetic and agreement with an independently derived reference for the cases it exercises. A matching report alone leaves the method unknown. If the task assesses the method, specify which steps must be evidenced and grade what the submission actually makes observable. One passing fixture gives weak evidence of generalisation.

## What I take into contributor calibration

In a 1:1, I ask the contributor to predict which reports should pass before we open the verifier. A disagreement gives us something concrete to work through. We trace it to the first decision that made the wrong verdict possible.

| What I see | What I ask the contributor to change |
| --- | --- |
| The prompt gives away the critical move | Keep the outcome, constraints and evidence visible. Remove the walkthrough. Have a fresh reader identify the requirements from the candidate’s material. |
| A rubric rewards the author’s exact method or output order | Tie the criterion to a stated requirement. Keep a second valid solution as a regression case. |
| The same wrong reference feeds the rubric and verifier | Fix the earliest bad assumption and rebuild the downstream evidence. Add a case where the old and corrected versions disagree. |

If a missing rule changes which reports are valid, I send the task back with the smallest example that shows the ambiguity. If the contract and reference hold, a narrow check can be repaired and retested. When a defect recurs across contributors, I add a counterexample to the shared preflight and sample the next batch for that specific error.

## Further reading

- Barr et al., [The Oracle Problem in Software Testing: A Survey](https://doi.org/10.1109/TSE.2014.2372785), on the evidence a test can use to judge correctness.
- Knight and Leveson, [An Experimental Evaluation of the Assumption of Independence in Multiversion Programming](https://doi.org/10.1109/TSE.1986.6312924), on correlated failures even when implementations are developed independently.
