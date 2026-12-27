# Payroll decision brief

**08:18 UTC · Fictional service exercise · Bulletin F-17, revision 1**

**Can Payroll rely on the recovery route to finish by 09:15?**

**The Payroll service owner should seek a tested alternative now.** The current recovery procedure needs archive import, which Operations just disabled. Keep the technical correction open. If Operations and the continuity lead cannot demonstrate a route that can finish by 09:15, escalate under the service’s continuity plan. This brief authorizes no switch or configuration change.

## The decision window

Assume a full rerun of 2,400 instructions, three sequential steps, no queue, no retries and no safety margin. These are planning inputs for this exercise. They say nothing about how many payments have actually failed.

| Step | Assumption | Latest feasible slot |
| --- | --- | --- |
| Prepare and validate the recovery environment | 15 minutes | 08:30–08:45 |
| Import the batch | 2,400 instructions at 120 per minute | 08:45–09:05 |
| Reconcile and confirm completion | 10 minutes | 09:05–09:15 |

The sequence needs **45 minutes**. Counting back from 09:15 gives **08:30**, twelve minutes from this assessment. At 100 instructions per minute the import needs 24 minutes, moving the latest start to **08:26**. That leaves eight minutes for the decision. Neither estimate includes time for an approval delay.

At the baseline rate of 120 per minute, import must begin by 08:45. Evidence says the function is disabled until 09:00. Even if import could begin immediately at 09:00, completion would move to **09:30**, fifteen minutes late. Expiry of the evidence does not tell us that the function becomes available then.

## What is established

| Decision | Evidence and consequence |
| --- | --- |
| Current technical applicability | Primary P runs a release outside the affected range. Recovery R still has the affected version, but its required feature is disabled. F-17 is excluded at 08:18 under the documented scope. |
| Earlier exposure | The recovery path met the rule from 08:07 up to 08:18. Its presence on a critical path required urgent correction even without evidence of live traffic. |
| Operational readiness | The designated recovery procedure depends on archive import. No alternative has been demonstrated. A clean technical result cannot establish readiness. |
| Observed impact | Primary availability, actual backlog, failed or duplicate transactions, misuse and customer harm are unknown. The time calculation is conditional. |

## What would change the recommendation

| Accountable role | Evidence requested | Decision it could support |
| --- | --- | --- |
| Payroll service owner and continuity lead | A permitted route with a timed end-to-end rehearsal, reconciled instruction count and totals, duplicate controls and enough time left to complete | Accept or reject reliance on that route before its latest feasible start. |
| Operations and independent verifier | Corrected build bound to R, evidence the old worker stopped serving, and a fresh assessment of the relevant setting and paths | Close the technical correction if the verifier confirms the original exposure has been addressed. |
| Payments operations | Submission, acceptance and settlement records for the same batch and period, including exceptions and outstanding items | Identify late, missing or duplicate items and distinguish them from successfully processed instructions. |

**Next checkpoints.** Decide on continuity before the applicable start time. Ask Operations to obtain fresh evidence before the 09:00 expiry. These are recommendations for the service team. The first review of the urgent correction (P0) remains due at 09:07. The cutoff calculation is a planning exercise outside the technical work queue.

[Inspect the evidence ledger](payroll.md) · [Read the policy](../docs/decision-rules.md) · [Project overview](../README.md)
