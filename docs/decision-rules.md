# Decision rules and lab policy

**Draft for review.** These rules apply only to fictional exercises. Priorities and deadlines are examples. They do not define an organization's service levels or reporting obligations.

## 1. Fix the question

Identify the subject, service, environment, target time and knowledge cutoff. A target asks what was true at a time. A cutoff asks what evidence was available to the decision maker.

- **Original view.** Use the recorded inputs, cutoff and rule revisions.
- **Reconstruction.** Keep the target, change the cutoff explicitly and save a separate result.
- **Current view.** Evaluate the current target using evidence that is still valid.

A record is available only after receipt and any required approval. For intervals, include the start and exclude the end. Split the interval whenever an identity, setting, service path or authority changes. A point observation has no implied duration.

## 2. Decide which facts apply

Bind the observation to the exact copy, deployment generation and time. Check the issuer's authority for the specific claim. Preserve rejected evidence and the reason. A supplier may describe its release, while the operator can establish what is currently running.

A newer observation supersedes only the facts and intervals it explicitly covers. If the best authorized sources disagree about a required fact, leave that fact unresolved. Mirrored copies of one observation add no votes. Expiry removes proof. It cannot supply the opposite value.

For the numeric lab comparator, compare exactly three nonnegative integer components in order, with no leading zeros. For example, 2.6.10 is later than 2.6.3. Unsupported version formats remain unresolved unless an approved exact disposition covers the product, platform, package release and advisory revision. Never extend a corrected system package to a separate bundled copy.

## 3. Decide the copy, then the service

| Outcome | Required evidence |
| --- | --- |
| **A · Affected** | Every required condition of at least one branch is true for the same copy at a common time. A service also requires confirmed relevant use. |
| **E · Excluded within scope** | Every relevant alternative is ruled out. For a service, the independently established population is nonempty and all possible paths are excluded for the stated period. |
| **U · Unresolved** | A material condition, identity, path or population remains uncertain and no confirmed affected path settles the question. Record the missing proof. |

Within one branch a proven false prerequisite rules it out, even if another condition is unknown. Across alternative branches or copies, keep any proven positive. If none qualifies, unresolved alternatives prevent exclusion. An empty service population stays unresolved. A complete inventory can prove that a particular copy is absent only when it covers every relevant layer.

| Use of a copy by this service | Copy A | Copy U | Copy E |
| --- | --- | --- | --- |
| Confirmed | A | U | E |
| Possible or unknown | U | U | E |
| Explicitly excluded | E | E | E |

For an interval, a confirmed affected segment establishes exposure at some time. Report its actual bounds. Use the union of overlapping periods for one service. Never infer exposure throughout the interval from a single segment.

## 4. Report coverage and observed impact separately

**Classified deployments** count A and E over all listed deployments. **Complete service populations** count independently covered services over all in-scope services. Report the numerator, denominator, time, gaps and orphans for each. A zero denominator means unavailable. A shared worker counts once in the deployment total even when it serves multiple functions.

Reject malformed scope, conflicting policy or invalid timing without issuing a new verdict. Mark a valid assessment partial if required evidence is missing, including when a confirmed positive survives a separate gap. A complete technical assessment may still have open work.

Track unauthorized access, misuse, customer harm, availability, investigation and recovery separately. A credible incident can open work before technical applicability is known. Require end-to-end evidence and an authorized recovery decision. Only incident command can close the investigation.

## 5. Assign work and preserve clocks

| Lab priority | First applicable trigger | Acknowledge within | First review within |
| --- | --- | --- | --- |
| P0 | Credible compromise, customer harm, material outage or a confirmed affected critical live or recovery path | 15 minutes | 60 minutes |
| P1 | Other affected service, unresolved critical function or expired control on a critical unresolved case | 60 minutes | 4 hours |
| P2 | Other unresolved or follow-up work | 4 hours | 24 hours |

Use the earliest qualifying receipt for each action. Acknowledgement and review deadlines are separate from the fix deadline, which can be unset. The due second is on time. One second later, record a missed obligation and escalate once. A late acknowledgement preserves that history.

- **Group by purpose.** One evidence request may track several facts for the same decision, subject, occurrence, owner, priority and deadline. A partial reply leaves its clock unchanged. Different subjects, authorities or purposes need separate actions.
- **Keep accountability visible.** A missing owner leaves the action unassigned with a duty fallback. Reassignment cannot extend a deadline. A priority increase can tighten one. Sort by priority, next open due time, original receipt and stable action ID. Also list overdue actions separately.
- **Keep closure specific.** Proof, technical correction, investigation and recovery each require their own evidence. Preserve the original affected set until independent correction or retirement is verified. A replacement requires its own assessment. A temporary mitigation or accepted risk has an expiry and cannot close the underlying correction.
- **Preserve history.** Replaying an earlier view cannot dispatch or duplicate work, move the start of a live deadline or erase a missed obligation. A new live signal can open a new occurrence.

[Work through the payroll case](../examples/payroll.md) · [Challenge the rules](verification.md)
