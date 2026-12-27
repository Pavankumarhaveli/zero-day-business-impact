# Payroll evidence ledger

A supplier states that its hosted service is unaffected. The payroll operator also runs a local recovery worker. Can the operator close the finding?

**No.** The statement has the wrong deployment scope. The deciding facts are which library the local worker runs and whether archive import is enabled on that worker. Even after the setting changes, the service owner has a [separate continuity decision](payroll-brief.md).

This is a manual exercise. All products, identifiers and observations are invented. Times refer to the same UTC day. The tables are expected decisions, never execution logs.

## Scope and assumptions

Bulletin **F-17 revision 1** is approved at 07:55. It has one branch. The Courier library must be at least 2.6.0 and below 2.6.3, and archive import must be enabled on the same running copy. Compare the three version components numerically. No CVE identifier is needed for this exercise.

The service steward confirms the complete deployment list and function links in **S1** at 08:00. Payroll is critical. Its documented recovery procedure requires archive import. Notices is a separate, noncritical service and serves as the control. Confirmed use means the path is part of the service design. It says nothing about whether a batch has run.

| Deployment | Function | Running generation → platform artifact → SBOM entry | Courier | What the rule can decide without a setting |
| --- | --- | --- | --- | --- |
| P | Payroll primary | P7 → build p31 → B-P / lib1 | 2.6.3 | Excluded at the upper bound |
| R | Payroll recovery, locally operated | R4 → build r19 → B-R / lib9 | 2.6.1 | Version matches. Setting required. |
| N | Notices | N2 → build n42 → B-N / lib2 | 2.6.10 | Excluded by version |

The build labels stand for distinct verified platform artifacts. At 08:00 Release supplies the bindings and complete software bills of materials (SBOMs). Operations independently confirms the running generations and the absence of additional runtime copies. These records and S1 remain valid through 09:15 unless a variant says otherwise. The build evidence is independent of the inventory hint below.

## Evidence admitted over time

For this case, receipt and approval coincide. A stated interval has independently attested continuity and excludes its end. A record cannot be used before it arrives. At 08:07, the end of the enabled interval is still unknown.

| Time | Record and authority | Observation | Effect |
| --- | --- | --- | --- |
| 08:00 | H1 · Host inventory | Registry entry mentioning Courier on R | Retain as a lead. It supplies neither the running identity nor the feature state. |
| 08:00 | V1 · Supplier | Archive import is disabled for its hosted edition in the stated region | Keep the assertion. It does not describe the locally operated R4. |
| 08:07 | O1 · Operations | Effective archive import enabled on R4 beginning at 08:07 | The last required condition is true. Open urgent correction. |
| 08:12 | ACK1 · Operations | Correction acknowledged | Stop the acknowledgement clock only. |
| 08:18 | O2 · Operations | O1 ends at 08:18. Verified disable on R4 covers [08:18, 09:00). | Current applicability changes. The release and original correction do not. |
| 09:00 | O2 validity boundary | No replacement observation arrives | The setting becomes unknown. O1 ended and cannot reappear. |

## Reproduce the decisions

Read down the table with only facts available at each row. Use **A** for affected, **E** for excluded within scope and **U** for unresolved. A classified subject is either A or E. Population coverage asks whether the complete list of service paths is known.

| As known at | P / R / N | Payroll / Notices | Deployments classified | Services classified | Populations complete | Technical assessment |
| --- | --- | --- | --- | --- | --- | --- |
| 08:00 | E / U / E | U / E | 2/3 | 1/2 | 2/2 | Partial |
| 08:07 | E / A / E | A / E | 3/3 | 2/2 | 2/2 | Complete |
| 08:18 | E / E / E | E / E | 3/3 | 2/2 | 2/2 | Complete |
| 09:00 | E / U / E | U / E | 2/3 | 1/2 | 2/2 | Partial |

**Trace the 08:07 finding.** S1 names R4 as the recovery worker. The running identity binds it to r19. B-R identifies lib9 at 2.6.1. O1 supplies the setting for that exact generation. All required conditions overlap. One of three deployments and one of two services qualify. No evidence establishes exploitation or failed payments.

**Trace the 08:18 exclusion.** O2 makes a required condition false. P is already outside the affected range and S1 covers both paths. That supports a time-limited exclusion for Payroll. The verifier has confirmed correction or retirement for **0/1** originally affected workers. Both conclusions can be true.

## Work ledger

Operations owns all three actions in this exercise. Deadlines use the [illustrative policy](../docs/decision-rules.md#work-and-escalation). There is no assigned fix deadline.

| ID | Purpose | Opened | Acknowledge by | Review by | Disposition at 09:00 |
| --- | --- | --- | --- | --- | --- |
| W1 · P1 | Verify R4 setting | 08:00 | 09:00 | 12:00 | Closed at 08:07 by O1. No outstanding obligation. |
| W2 · P0 | Correct or verifiably retire R4 | 08:07 | 08:22 | 09:07 | Acknowledged at 08:12. Open. O2 is temporary. |
| W3 · P1 | Obtain fresh setting evidence after O2 expires | 09:00 | 10:00 | 13:00 | Open. This is a new occurrence. |

At 09:00 there are **two open technical actions and zero missed acknowledgement or review deadlines**. W2 comes first. A review at 09:07:00 is timely. If still missing at 09:07:01, it creates one missed review and one escalation. The [08:30 business checkpoint](payroll-brief.md#the-decision-window) never resets that clock.

## Challenge the conclusion

Run each variation independently against the case above.

### A missing service path

At 08:20 the steward withdraws assurance that all Payroll workers are listed. Keep all known workers and their evidence unchanged. The known deployments remain **3/3 classified**. Only **1/2 service populations** are complete. Payroll becomes U, Notices remains E and the assessment is partial. The steward receives a P1 due for acknowledgement at 09:20 and review at 12:20. W2 remains open. No extra worker is invented.

### A late observation

At 08:30 Operations accepts historical record O3 covering enabled import on R4 for [08:03, 08:07). Pin the target at 08:05.

| Knowledge cutoff | What the reviewer can use | Payroll at 08:05 |
| --- | --- | --- |
| 08:05 | S1, build records, H1 and V1 | U |
| 08:30 | The same records plus O3 covering that target | A |

The proven interval expands from 11 minutes to 15 minutes. The first three minutes after 08:00 remain unresolved. Preserve both views. W2 still starts at 08:07 and no new live action follows from the reconstruction.

### A different worker under the same name

At 08:25 R5 joins the recovery pool under R’s name. R4 is no longer observed and its retirement is unverified. Only a deployment ticket links R5 to the intended release. Neither B-R nor O2 proves what R5 runs. R5 and Payroll are U. Release receives a P1 to verify the new binding, due for acknowledgement at 09:25 and review at 12:25. Keep the retirement check on W2 until independent evidence accounts for R4. Notices remains E.

[Decision brief](payroll-brief.md) · [Supplier case](supplier-review.md) · [Verification plan](../docs/verification.md)
