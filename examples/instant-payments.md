# Instant payments during a rolling upgrade

**Decision at 09:05 UTC. Keep the correction open.** The new worker is taking traffic, but the previous worker is still processing transfers under the affected conditions. The service owner needs proof that the old worker has left the route.

This fictional tabletop exercise follows one advisory through a deployment change. Use the [decision rules](../docs/decision-rules.md) to check each row. No scanner or application was run.

## Starting evidence

The security team approves local bulletin **B-42, revision 1** at 09:00. It applies to the fictional MessageFrame library from 4.8.0 inclusive to 4.8.4 exclusive when extended message validation is enabled. This is the only applicable branch.

The service steward’s register **MAP-1** identifies two active processing pools for critical Instant Payments. A separate noncritical Statements service is the control. The steward verifies the listed deployments and their use of the relevant function. Operations observes their running generations. Release Engineering checks platform artifacts against the corresponding software bills of materials and flags missing links.

| Worker at 09:00 | Available evidence | Initial conclusion |
| --- | --- | --- |
| N7 · Payments north | Build n17, inventory BN17, MessageFrame 4.8.2. Operations observation ON7 confirms validation enabled. | Affected. The copy and setting match on a serving worker. |
| S2 · Payments south | Running build s12. The release tag points to an inventory showing 4.8.4, but the link to s12 is unverified. | Unresolved. The tag alone cannot identify the deployed contents. |
| T9 · Statements | Build t31, inventory BT31, only copy 4.8.10. | Excluded. Numeric version 4.8.10 is later than 4.8.4. |

For this exercise all relevant layers are covered for verified builds. No additional runtime copies are present. All stated observations have continuity until the named change or the exercise ends at 09:20. Receipt and acceptance coincide unless stated otherwise.

## Reconstruct the decision

Every row uses only evidence available by that time. The worker count includes Statements. A classified worker has a supported affected or excluded result.

| UTC | New evidence | Workers classified | Instant Payments | Assessment |
| --- | --- | --- | --- | --- |
| 09:00 | MAP-1 and the records above | 2/3 | Affected through N7 | Partial |
| 09:05 | Register MAP-2 adds N8, verified on 4.8.4. N7 is still processing requests. | 3/4 | Affected through N7 | Partial |
| 09:08 | Release record RS12 binds the inventory to s12 for the period beginning at 09:00. | 4/4 | Affected through N7 | Complete |
| 09:12 | An independent verifier confirms N7 has drained and retired. The steward confirms only N8 and S2 remain on the two routes. | 3/3 | Excluded for the current scope | Complete |
| 09:15 | The steward withdraws assurance that every payments route appears in the register. Worker facts stay unchanged. | 3/3 listed | Unresolved | Partial |

Statements remains excluded throughout. At 09:15 all **three listed workers** are classified, but only **one of two services** has an assured population. There is no evidence of an additional worker serving at 09:15. The missing fact is whether the list is complete.

## Who acts and when

The [lab priorities](../docs/decision-rules.md#work-and-escalation) define acknowledgement and first-review deadlines. They set no remediation deadline.

| Action | Owner | Opened | Acknowledge by | Review by | Disposition |
| --- | --- | --- | --- | --- | --- |
| P0 · Correct or retire N7 | Payments Operations | 09:00 | 09:15 | 10:00 | Acknowledged 09:03. Independently verified retirement at 09:12. |
| P1 · Bind inventory to s12 | Release Engineering | 09:00 | 10:00 | 13:00 | Closed by RS12 at 09:08. |
| P1 · Reconcile the route list | Service steward | 09:15 | 10:15 | 13:15 | Open. Obtain an independently checked list of all eligible routes. |

At 09:15 one action is open and no obligation is overdue. The original affected set has **1/1** workers accounted for. The new scope gap does not undo verified retirement.

## What should the service owner report?

> We confirmed an affected payments path from 09:00 until 09:12. The affected worker has been retired. Both currently listed payment workers are outside the advisory range. We cannot exclude the service as a whole until the steward confirms route coverage. No transaction failure, unauthorized access or customer loss has been established.

The 12 minutes measure technical applicability. Measuring actual impact would require the relevant transaction records, including accepted, rejected, delayed and duplicate instructions, reconciled to the same period.

## Two ways to challenge the result

**Change the knowledge cutoff.** For the target 09:05, the original view classifies 3/4 workers. A reconstruction using RS12 at 09:08 classifies 4/4. Both views retain the N7 finding. Preserve the initial report and the actual time at which the evidence request closed.

**Remove the retirement proof.** If N7 merely disappears from telemetry at 09:12, its last confirmed interval ends. Current use becomes unresolved. Keep the original P0 open and retain the retirement check on it. The corrected N8 cannot establish what happened to N7.

[Supplier assessment](supplier-review.md) · [Other banking scenarios](banking-scenarios.md) · [Project overview](../README.md)
