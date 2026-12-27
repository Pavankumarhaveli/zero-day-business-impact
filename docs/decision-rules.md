# Decision rules for exposure and follow-up

A defensible conclusion names the advisory, the service or component, the period and the evidence available when the decision was made. This document defines the proposed lab policy. It is open for domain review.

[Evidence](#admit-evidence-by-claim) · [Applicability](#evaluate-the-advisory) · [Business impact](#report-business-impact-separately) · [Priority](#work-and-escalation) · [Closure](#verify-closure-by-purpose)

## Define the question

| Question | Required decision |
| --- | --- |
| Does a copy meet the advisory conditions? | Evaluate the exact product, release and required settings at a common time. |
| Does that copy matter to a service? | Verify its role in a business function, including live, scheduled, recovery and outsourced paths. |
| Was service delivery disrupted? | Examine operational records for the period and report observed scope and uncertainty. |
| Can the action close? | Identify the original trigger, authorized verifier and evidence of disposition. |

Only the first two questions receive technical verdicts. A malformed request, contradictory policy, invalid time or unidentifiable requested scope is rejected without a verdict. A credible signal from an authorized source can still enter the incident record. Preserve suspected and confirmed events separately.

### Target time and knowledge cutoff

**Target** means the time being assessed. **Cutoff** means the latest evidence the reviewer may use. A fact is available at the later of receipt and required approval. It must be available by the cutoff and valid and sufficiently fresh at the target.

- **Original view.** Pin the original cutoff, inputs, policy and rule revisions.
- **Reconstruction.** Keep the target and identify the later cutoff and revision choices. Save a separate result. Preserve previously issued decisions and live deadlines.
- **Current view.** Recheck deployment, route membership, authority, evidence expiry and applicable controls.

Use UTC at whole-second precision. Intervals include the start and exclude the end. Split at each relevant change. A single observation proves a point unless continuity is independently established. A late record can cover an earlier interval only if it explicitly attests to that interval.

## Admit evidence by claim

1. **Establish scope independently.** Reconcile service membership against an approved register. Show new or unlinked workloads separately. A scanning feed cannot establish its own completeness.
2. **Bind the subject.** Match the copy to the platform artifact and running generation. Keep supplier statements tied to the issuer, product, account, region, operating model and time they cover.
3. **Check authority and lineage.** Apply the approved source policy to each fact. Two systems repeating one observation have a single origin. A material conflict at the highest eligible authority leaves that predicate unknown.
4. **Handle revisions explicitly.** Supersession applies only to the named facts and period. Revoking a correction requires reconsidering eligible originals. Expiry removes a claim’s support and cannot revive an earlier state whose validity ended.
5. **Retain the reasoning.** Record the decisive observations, rejected alternatives, missing facts, scope limits, expiry and next proof. For a changed advisory, review earlier exclusions and nonmatches as well as known positives.

An unapproved advisory revision cannot activate a rule. If its proposed scope undermines a prior exclusion, withhold that exclusion where the evidence is uncertain pending review.

## Evaluate the advisory

An advisory can contain several alternative branches. A branch has one or more required conditions. Evaluate those conditions for the same copy during the same interval. Missing Boolean values remain unknown.

| Within one branch | Result |
| --- | --- |
| Any required condition is proven false | **E · Excluded in scope.** A missing setting does not matter if the release is definitively outside this branch. |
| Every required condition is proven true | **A · Affected.** Keep the evidence for each prerequisite. |
| No condition is proven false and at least one is unknown | **U · Unresolved.** Name the missing or disputed fact. |

Across branches or copies, any A establishes a positive. Otherwise an unresolved relevant alternative or a coverage gap gives U. E requires every alternative to be excluded. A fully covered deployment can exclude a component by verified absence only when the relevant layers, nested contents and runtime additions have all been accounted for.

**Versions.** The lab’s numeric comparator uses exactly three nonnegative integer components without leading zeros. For example, 4.8.10 follows 4.8.4. An approved vendor backport applies only to the exact ecosystem, distribution, release, architecture, raw package version and advisory revision. Unsupported comparison formats remain unresolved. A corrected operating-system package cannot clear another copy embedded in an application.

### From copies to services

| Use by this function | Copy A | Copy U | Copy E |
| --- | --- | --- | --- |
| Confirmed | A | U | E |
| Possible or unknown | U | U | E |
| Explicitly excluded | E | E | E |

Read a cell as the result for **one path**. Consider all paths before deciding the service.

- One confirmed affected path makes the service affected. A recovery route counts when its relevant use is verified, even if it currently carries no traffic.
- Without a confirmed positive, unresolved paths or missing coverage prevent service-wide exclusion.
- Exclusion requires a nonempty, independently established service population with every relevant path excluded. Empty membership yields U. A component-only inquiry produces no service verdict.

For a period, one confirmed affected segment establishes exposure at some time. Otherwise any material gap leaves the period unresolved. Exclusion requires continuous coverage. Retain the exact affected and unresolved segments. Combine overlapping affected intervals once per service. Two routes affected for 30 minutes each with 20 minutes of overlap give 40 distinct affected minutes. That number cannot establish downtime.

## Report business impact separately

Report criticality and the dependency at risk alongside observed access, misuse, availability, customer consequences, investigation and recovery. Each observed claim needs an authorized source, time, unit and scope. Use unknown when evidence is absent. Separate planned capacity, possible disruption and measured effects.

| Measure | Numerator | Denominator |
| --- | --- | --- |
| Deployment classification | Unique listed deployments with A or E | All listed deployments in the declared assessment |
| Service classification | Services with A or E | All services in scope |
| Population completeness | Services with independently verified complete membership | All services in scope |
| Correction progress | Original affected members independently corrected or retired | Frozen original affected set |

Count a shared deployment once globally. Record orphans, potential members and failed imports separately. If the active population is unknown or the denominator is zero, present that rate as unavailable. Coverage of the listed deployments can still be reported with its narrower label.

A **partial** assessment has a required gap. It can contain a confirmed positive. A **complete** assessment has resolved its required technical questions. Incident work and corrective actions may still be open in either case.

## Work and escalation

The following values are proposed exercise parameters. They govern acknowledgement and first review. A remediation deadline, service cutoff and statutory reporting clock each require separate authority.

| Priority | First applicable trigger | Acknowledge within | First review within |
| --- | --- | --- | --- |
| P0 | Credible compromise, customer harm, material outage or an affected critical live or recovery path | 15 minutes | 60 minutes |
| P1 | Other affected service, unresolved critical function or expired control on a critical unresolved case | 60 minutes | 4 hours |
| P2 | Other unresolved or follow-up work | 4 hours | 24 hours |

**Start and ownership.** Use the first logged receipt of the qualifying live signal for that action. Preserve the actual event time separately. If the owner is missing, keep the assignment explicitly open and route to duty cover. A missing duty route requires escalation as an operational failure. Intake investigates a workload with no verified service link as P2, then reassesses its priority when a link is established.

**Group or split.** Combine missing facts only when the decision, subject, occurrence, purpose, accountable team, priority and deadlines match. Keep each fact visible. A partial reply preserves the task and its clock. Close it when the last required proof is accepted. A declared material outage requires separate investigation and recovery duties. Retain any existing investigation and its original clock. Backup activation alone triggers neither duty.

**Due times.** Reassignment and retries cannot extend a deadline. A priority increase keeps the earlier of the existing due time and the new trigger plus its interval. The due second is timely. One second later record a miss and escalate once per action, obligation and due instant. Preserve a late acknowledgement and any prior breach. Two missed obligations can belong to one overdue action.

**Order.** Sort active work by priority, earliest outstanding due time, original receipt and stable action ID. Also show overdue items together. Record the next review explicitly. Leave an unspecified fix deadline unset. Replay cannot send, backdate or duplicate work.

## Verify closure by purpose

| Decision | Authority and evidence |
| --- | --- |
| Technical correction | An independent verifier confirms the corrected running copy and retest, or the retirement of the original. Keep the retirement check on the original correction when telemetry disappears. Verify the replacement’s identity before requesting settings. Reopen on recurrence. |
| Temporary mitigation | The control owner records the operative condition, evidence and expiry. Reassess on change or expiry. Keep the underlying correction open. |
| Risk exception | The authorized risk owner records the scope, reason and expiry. The technical verdict, history and clocks remain intact. Review the exception at expiry. |
| Service recovery | Incident command accepts successful end-to-end operation with relevant reconciliation. Activation alone cannot prove recovery. |
| Investigation | Incident command records a separate disposition. Technical correction and service recovery cannot erase earlier events. |

[Worked assessment](../examples/instant-payments.md) · [Architecture](architecture.md) · [Verification](verification.md)
