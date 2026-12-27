# How to defend a service decision

**Draft lab policy.** Use this page to decide whether a reviewer can reproduce a conclusion from the available facts. The priorities and deadlines are exercise parameters. They have no regulatory or contractual standing.

A technical verdict answers one question about one advisory, scope and time. It does not settle whether a service is running, whether a customer was harmed, whether an exception was granted or whether a correction was verified.

[Evidence](#decide-which-evidence-can-answer-the-question) · [Service paths](#resolve-the-service-path) · [Counts](#keep-the-denominators-visible) · [Priorities](#work-and-escalation) · [Closure](#what-permits-closure)

## Fix the question and the clock

Record the service, function, environment, deployment population, rule revision, target and knowledge cutoff. A local bulletin identifier is enough if the product, conditions, period and review authority are recorded.

| View | What is fixed | What can change |
| --- | --- | --- |
| Original | Target, cutoff, inputs, policy and rule revisions | Nothing in the issued record. A replay should reproduce it. |
| Reconstruction | Earlier target | A named later cutoff, newly available evidence and explicit revision choices. Save a new result. |
| Current | The present target and cutoff | Recheck continued validity, membership, access and expiry. |

A pending advisory revision can put an earlier exclusion in doubt. Mark the affected scope for reassessment and withhold that exclusion where coverage is uncertain. Only an authorized revision can activate a new rule. A credible incident can be recorded without waiting for a rule.

An observation can describe an earlier period. Admit it only when both receipt and required approval are at or before the cutoff. Test validity and freshness at the target. An estimate of what probably happened earlier cannot fill a missing interval.

Intervals include the start and exclude the end. Split them at changes to worker identity, use, configuration, authority, expiry or revocation. A point observation carries no duration without separate continuity evidence. For example, if an enabling setting ends exactly when a relevant build starts, there is no proven overlap. Excluding that build still requires proof of its subsequent state or another decisive condition.

## Decide which evidence can answer the question

1. **Match the subject.** Check the operating scope, account, platform, release, generation, copy location and period relevant to the claim. Preserve rejected or out-of-scope statements with reasons.
2. **Check authority for this fact.** Release engineering can bind a bill of materials to a build. Workload operations can establish the running setting. The service steward confirms membership and use. A supplier position is evidence of what the issuer asserts.
3. **Trace the origin.** A scanner observation copied into a service catalog remains one observation. Two mirrors cannot outvote an independent observation. A conflict between equally authoritative eligible sources makes the disputed fact unknown.
4. **Apply corrections precisely.** Supersession removes only the covered assertions for the covered interval. Revoking a correction requires reconsidering the eligible originals. Expiration of a temporary control cannot revive an earlier state whose validity already ended.
5. **Demand evidence for absence.** Cover the relevant hosts, bundled copies, dependency layers and runtime additions. An incomplete layer can prevent exclusion while leaving an independently proven positive intact.

The lab’s numeric comparator accepts three nonnegative integer components with no leading zeros. Compare each component in order. For distribution packages, a reviewed backport applies only to the exact ecosystem, distribution, release, architecture, raw package version and advisory revision it identifies. Unsupported comparisons remain unknown. The [hosted example](../examples/supplier-review.md) uses a separate rule with exact product releases.

## Evaluate one alternative at a time

An advisory may describe several independent ways its conditions could apply. Each alternative is a branch. Evaluate required conditions for the **same copy over the same interval**.

| Evidence within one branch | Result | Example |
| --- | --- | --- |
| Any required condition is proven false | **E · Excluded in scope** | 2.6.3 falls outside F-17 even when the setting is missing. |
| All required conditions are true | **A · Affected** | 2.6.1 and enabled import on the same recovery worker. |
| Neither test settles it | **U · Unresolved** | 2.6.1 with only a default setting or a disputed observation. |

Across branches and copies, retain any A. With no A, a relevant unresolved alternative or coverage gap gives U. Use E only when every relevant alternative is excluded. A nonempty, fully covered deployment can be excluded when there is verified absence of any matching copy.

A material conflict on a prerequisite matters. A disputed setting cannot override a version already proved outside the only branch. Keep the dispute as a diagnostic.

## Resolve the service path

A path connects the copy to a function used by the service. A designated recovery route counts when its relevant use is confirmed, even while it is on standby.

| Use of this copy by the function | Affected copy | Unresolved copy | Excluded copy |
| --- | --- | --- | --- |
| Confirmed | A | U | E |
| Possible or unknown | U | U | E |
| Explicitly excluded | E | E | E |

At service level, a confirmed affected path gives A. Otherwise any unresolved or possibly missing path gives U. E requires a nonempty, independently established population and every path excluded. An empty service list proves no coverage. A valid component-only question produces no service verdict.

For a period, report the exact affected segments and unresolved gaps. One confirmed segment proves exposure at some point. Count the union of affected intervals. Two paths affected for 30 minutes each with 20 minutes of overlap give **40 minutes** for the service.

## Keep the denominators visible

| Measure | Numerator | Denominator |
| --- | --- | --- |
| Deployment classification | Unique listed deployments with A or E | All listed deployments in the assessment |
| Service classification | Services with A or E | In-scope services |
| Population completeness | Services with an independent complete membership assertion | In-scope services |
| Correction progress | Original affected members independently corrected or retired | Original affected set |

Show unknowns, newly found workers, unlinked candidates and failed imports separately. Count a shared worker once globally. If an active population cannot be established, report its coverage as unavailable. A zero denominator never yields a percentage.

A malformed request, conflicting policy or invalid scope identity is **rejected** and receives no technical verdict. A valid case with a required gap is **partial**, even when a positive is known. A **complete** assessment has resolved all required technical questions. Open work and observed service status remain separate.

## Work and escalation

Start each clock at the first logged receipt of the qualifying live signal for that purpose. Record observation time and approval time separately. Use elapsed UTC time at whole-second precision. A historical reconstruction alone has no live effects.

| First matching priority | Trigger | Acknowledge within | First review within |
| --- | --- | --- | --- |
| P0 | Credible compromise, customer harm, material outage or a confirmed affected critical live or recovery path | 15 minutes | 60 minutes |
| P1 | Other affected service, unresolved critical function or expired control on a critical unresolved case | 60 minutes | 4 hours |
| P2 | Other unresolved or follow-up work | 4 hours | 24 hours |

- **Group proof requests carefully.** Combine missing facts only if decision, subject, occurrence, purpose, team, band and deadlines match. Track each fact. Close the request when the last required fact is accepted. A partial answer retains the original due times.
- **Separate duties.** A missing worker stays on its existing correction until independent disposition. For a replacement known only by a ticket, verify its deployed identity first. Investigation and recovery require different proof even if owned by the same team.
- **Route missing ownership.** Keep the action unassigned, route to duty cover and surface the gap. A missing duty route is an operational failure. Reassignment never extends a deadline. An increase in urgency uses the earlier of the prior deadline and the new trigger plus its interval.
- **Count breaches precisely.** The due second is timely. Escalate once on the first subsequent second for each missed obligation. A later acknowledgement leaves the miss in history. Two missed obligations on one open action still count as one overdue action. Require an explicit next review time.
- **Protect the queue.** Sort by priority, earliest outstanding due time, original receipt and stable action ID. Display overdue work separately as well. An unset fix deadline stays unset. Neither a review time nor a business cutoff silently becomes a fix deadline.

## What permits closure?

| Decision | Who can settle it | Evidence required |
| --- | --- | --- |
| Technical correction | Independent verifier | Corrected running copy and retest, or verified retirement of the original. Assess replacements separately. Reopen on regression. |
| Temporary mitigation | Authorized control owner | Bounded evidence that the control works. Reassess on change or expiry. The underlying correction remains open. |
| Risk exception | Authorized risk owner | Scope, reason, decision, authority and expiry. No change to the technical facts. |
| Service recovery | Incident command with service evidence | Successful end-to-end behavior, relevant reconciliation and an authorized recovery decision. Backup activation alone is insufficient. |
| Investigation | Incident command | Recorded disposition of the event. Service recovery cannot close the investigation automatically. |

[Apply the rules to Payroll](../examples/payroll.md) · [Compare a supplier’s claim](../examples/supplier-review.md) · [Test the design](verification.md)
