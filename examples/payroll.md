# Can the payroll team close the advisory?

**At 08:00, keep the case open.** The supplier's statement covers its hosted service. The recovery worker is operated locally, and its effective setting is missing. At 08:07 a verified observation makes that worker the reason to act.

This is a fictional tabletop exercise. All values below are proposed expectations, with times in UTC on one day. No software was executed.

## Read the evidence

Bulletin **F-17** concerns the fictional Courier library. A copy qualifies only if its numeric version is at least 2.6.0 and below 2.6.3 **and** archive import is enabled. The product and version comparison are approved in this exercise. There are no alternate branches.

| Record | What it establishes | Limit |
| --- | --- | --- |
| Scope S1 | Payroll is critical. Primary P and recovery R both use the import function. Notices uses N. A steward confirms both populations are complete. | Each worker has a separate deployment identity. |
| Release B1 | Verified platform bindings and complete bills of materials show P at 2.6.3, R at 2.6.1 and N at 2.6.10. These are the only copies. | The bills of materials describe contents. They do not establish effective settings. |
| Inventory H1 | A host inventory entry on R mentions Courier. | The record supplies no runtime configuration. It cannot settle the missing condition. |
| Supplier V1 | For the hosted edition in the stated region, the supplier reports archive import disabled. | R is locally operated. The statement cannot exclude R even though the product name matches. |
| Operations O1 | At 08:07 Operations verifies archive import enabled on the running recovery worker R from that instant. | There is no claim about the preceding seven minutes. |

For this exercise, S1 and B1 remain valid throughout. All three workers keep their identities. New evidence is accepted when received unless a later cutoff is stated. No incident or customer impact observations are supplied.

## Follow the decisions

| Time | One change | Primary P | Recovery R | Payroll | Notices |
| --- | --- | --- | --- | --- | --- |
| 08:00 | S1, B1, H1 and V1 available | Excluded | Unresolved | Unresolved | Excluded |
| 08:07 | O1 confirms the required setting | Excluded | Affected | Affected | Excluded |
| 08:18 | O1 ends at 08:18. A verified disable covers [08:18, 09:00) | Excluded | Excluded | Excluded | Excluded |
| 09:00 | Disable evidence expires without a fresh observation | Excluded | Unresolved | Unresolved | Excluded |

At 08:07 **3 of 3** workers are classified, **1 of 3** is affected and **1 of 2** services has a confirmed affected path. These counts measure different things. At 09:00 the expired setting leaves **2 of 3** workers classified. The previous enabled observation has been superseded. It cannot be reused as the current value.

## Follow the work

Operations owns the recovery worker. The [lab policy](../docs/decision-rules.md) uses separate acknowledgement and first-review deadlines. Neither is a fix deadline.

| Action | Opened | Acknowledge by | Review by | What happened |
| --- | --- | --- | --- | --- |
| P1 · Obtain the missing setting | 08:00 | 09:00 | 12:00 | Closed by O1 at 08:07. |
| P0 · Correct the affected worker | 08:07 | 08:22 | 09:07 | Acknowledged at 08:12. The temporary disable does not prove correction or retirement. |
| P1 · Recheck the expired setting | 09:00 | 10:00 | 13:00 | New occurrence. The P0 keeps its original review time. |

At 09:00 there are **two open actions** and **zero missed obligations**. If nobody records the P0 review, the first breach occurs at 09:07:01. Payroll availability, customer harm and misuse remain unknown.

## Try to disprove it

1. **Change only the supplier statement.** Extend its wording to all editions, with no independent evidence of R's setting. The 08:00 gap remains. A supplier position and a verified runtime observation serve different purposes.
2. **Change only the cutoff.** At 08:30, accept historical evidence that R was enabled from 08:03 until 08:07. A reconstruction of 08:05 now shows exposure. The original 08:05 view remains unresolved. The P0 still begins at 08:07.
3. **Change only the population.** In a separate variant at 08:20, withdraw the assurance that all Payroll workers were listed. Each named worker is still excluded. Payroll becomes unresolved, and Notices stays excluded.

[Back to the project](../README.md) · [Review the decision rules](../docs/decision-rules.md)
