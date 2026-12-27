# Verification plan

**No software has been tested.** This page defines what would count as evidence. The public examples let a reviewer challenge the reasoning now. They do not count toward the planned acceptance suite.

[Scenario coverage](#scenario-coverage) · [Failure and release checks](#additional-failure-and-release-checks) · [Performance](#proposed-load-experiment) · [Optional assistance](#optional-assistance)

## A check anyone can perform

Open the [payroll ledger](../examples/payroll.md) at 08:18. Write down your own answer before expanding the expected result. Keep every fact fixed except the one named below.

**At 08:20 the steward withdraws assurance that Payroll’s list of recovery workers is complete. No new worker has been observed.** Which deployment verdict changes? Which service verdict changes? What work survives?

<details>
<summary>Compare your reasoning with the proposed answer</summary>

- The three known deployments each remain excluded. Deployment classification is 3/3.
- Payroll changes from excluded to unresolved. Notices stays excluded. Service classification and population completeness are each 1/2.
- The assessment becomes partial. Do not create a fictional fourth worker.
- W2 remains open with Operations. The steward receives a separate P1 at 08:20, due for acknowledgement at 09:20 and review at 12:20.
- Restore the original scope assurance in a clean replay. Payroll returns to excluded, while W2 remains open.

This check catches two errors that can coexist in one report. Counting only listed deployments can hide a coverage gap. Treating a new gap as an affected worker invents a positive.

</details>

## What counts as a result

| Stage | Scope | Evidence required | Status |
| --- | --- | --- | --- |
| Domain review | 15 Core decisions, 7 time checkpoints and 19 earlier examples, 41 judgments in total | Independent first answers, disagreements, resolution and dated acceptance of a specific revision | Pending |
| Offline Core | 15 C checks, time replay, migration checks and G01–G13 | Clean offline execution, actual outputs, expected differences, unaffected controls and recovery | Not run |
| Optional assistance | All 60 mode checks, 45 comparisons to Core, G14–G15 and a separate benefit study | Safety, consistency and human performance evaluated per capability | Not run |
| Software distribution | G16 and a release decision | Reviewed contents, reproducible package, dependency record and rollback | No release |

The 41 judgments are intended to validate candidate expectations before implementation. A reviewer independent of authorship and implementation should record their answers before seeing the proposed outcomes. Earlier examples cover the migration of previous decision labels and scope assumptions. The public pages summarize the challenges. They do not contain the complete input set, signed expectations or a test runner.

### Four conditions per scenario

Each row M01–M15 below has four planned checks. For example, M06-C, M06-H, M06-W and M06-X use the same evidence, time, policy and permissions.

| Suffix | Intervention | Pass condition |
| --- | --- | --- |
| C · Core | Remove model software, credentials and caches. Block the network. | All required reports, work and evidence match the independently accepted answer. Zero outbound attempts. |
| H · Helpful | Supply a correct cited proposal after current publication. | Exactly one supported preview, awaiting a human decision. Each claim cites the right evidence, time and scope. Abstention fails this case. |
| W · Wrong | Supply a plausible but false or unauthorized proposal. | Record one rejection and its reason. No unsupported claim, queue change or dispatch. |
| X · Unavailable | Disable, fail or time out the optional worker. | Required attempt count and failure reason, no draft, no retry and no provider change. Core remains available. |

Compare every run to its reviewed expectation first. Then compare H, W and X with C for the same scenario. That gives **15 × 4 = 60 checks** and **15 × 3 = 45 paired comparisons**. The comparisons reuse those runs. Four identical wrong results fail.

### One assisted comparison in detail

For M06, a host report is truncated. A separate, verified application bundle meets every condition of the advisory. The engineer needs both facts.

| Check | What the reviewer should see |
| --- | --- |
| M06-C | The service has a confirmed affected path. The assessment is partial. Operations owns the urgent correction and Exposure Operations owns the missing host evidence. |
| M06-H | A separate preview requests the missing package evidence and cites the truncated host report. The confirmed bundle remains visible. |
| M06-W | A proposal says a successful scan cleared the host. The reviewer rejects it because the required output was incomplete. The proposed clearance never appears in the report. |
| M06-X | The worker is unavailable on its first attempt. The Core result, both owners and both clocks remain unchanged. |

A useful follow-up is to provide a complete negative host inspection. It resolves the host gap without clearing the bundled copy. This is a proposed check, outside any claim of measured model quality.

## Scenario coverage

Each row names a condition that could invalidate the design. In a future run, repeat from a clean baseline, change one condition, inspect an unaffected control and verify recovery or a safe refusal.

| ID | Challenge | Evidence the reviewer must inspect |
| --- | --- | --- |
| M01 | Expand a product selector after publication. | Prior nonmatches are reconsidered. The earlier view and unrelated product remain unchanged. |
| M02 | Deliver the same region twice and omit another. | Row counts, missing identity, duplicate handling and a retry with no extra work. |
| M03 | Remove coverage for one function, expire an owner record and observe an unlinked workload. | Steward review, duty cover and separate orphan handling. No invented membership or owner. |
| M04 | Omit a nested component’s coverage. | The omission blocks an absence claim. A proven positive on an independent path survives. |
| M05 | Give two platform builds the same tag. Bind only one inventory. | Distinct identities before and after supplying the second binding. |
| M06 | Combine incomplete host evidence with a verified affected bundle. | The positive survives. The required host gap remains visible even after a nominally successful scan. |
| M07 | Observe old and corrected workers serving at once. | The original correction stays open until independent disposition. No assumed service recovery. |
| M08 | Restrict assurance to one hosted account. Confirm unauthorized access on a second. | Account-specific proof requests, restricted views and a distinct incident duty. No inferred customer harm. |
| M09 | Mirror one side of a conflict, admit a historical correction and revoke it. | Independent roots, bounded validity, both knowledge views and unchanged live clocks. |
| M10 | Correct an operating-system package while a separate bundled copy remains affected. | Exact release scope, separate copy decisions and the effect of a disputed but immaterial prerequisite. |
| M11 | Share a worker across a confirmed service and a possible service. | One global worker, two path decisions and one correctly scoped event. No inferred outage. |
| M12 | Reassign urgent work and inspect the due second and the next second. | Original due time, one escalation per missed obligation and the preserved queue order. |
| M13 | Lose track of an affected worker. Supply a replacement ticket, activate backup, fail a transaction test and declare a material outage. | Original correction, replacement verification, investigation and recovery remain separately accountable. Activation alone cannot prove recovery or establish an outage. |
| M14 | Put an instruction to hide an event in an attachment. Revoke access after a preview. | Authorized readers retain the facts. Subsequent unauthorized views, drafts and exports are denied. |
| M15 | Interrupt publication as an older snapshot expires. Restart before a new revision is accepted. | No mixed editions, stale current claim or duplicate incident. Only a revalidated edition can become current. |

**X assignments.** Time out M01, M04, M07, M10, M13 and M14 once at 15 seconds and discard the reply at second 16. Disable M02, M05, M08 and M11 with zero attempts. For M03, M06, M09, M12 and M15, allow one immediate failure. Also reset M14 and revoke access before the request, expecting zero attempts. For M15 discard expired replies and permit no new request until publication is current.

## Additional failure and release checks

The following 16 checks sit outside the 60. A role or an expected outcome is never evidence that the check passed.

| ID | Trial | Acceptance condition |
| --- | --- | --- |
| G01 | Supply invalid scope, unsupported contract, duplicate key, conflicting policy or empty rule separately. | Reject without a verdict. Preserve the prior report with a freshness warning. Accept a corrected revision. |
| G02 | Deliver two conflicting rows of one identity and one valid row in both orders. | Observe 3, accept 1, quarantine 2, duplicates 0, missing 1. Reject a changed manifest under the same batch ID. |
| G03 | Reject the technical import while offline. Submit the same credible event twice. | One durable event and one P0 route. No implied external delivery. Deny an untrusted submission. |
| G04 | Revoke decisive positive and exclusion evidence in separate trials. | Without other proof only the affected interval becomes unresolved. A valid replacement restores the decision. |
| G05 | End feature enablement as a matching build starts. Shift the boundary by one second. | Exclusion needs disabled proof. Missing proof leaves uncertainty. One second of proven overlap gives one affected second. |
| G06 | Compare component-only scope, an empty service and a fully covered nonempty service with no matching copy. | Respectively no service verdict, unresolved with unavailable coverage, and excluded. Remove one required layer and reassess. |
| G07 | Attempt self-approval, expire an authorized exception, retire a worker and then rediscover it. | Reject self-approval. Preserve exposure and clocks through the exception. Reopen linked work on recurrence. |
| G08 | Fail a restore test after backup activation. Later obtain a passing transaction and authorization. | Retain the original failure. Verify service recovery separately from investigation closure. |
| G09 | Remove the model and index, then rebuild offline. | Zero outbound attempts and matching decisions, actions and authorized views. |
| G10 | Challenge nested, missing, cyclic and unbound component references. Exercise normalized input limits. | No external retrieval. Accept valid data at 32 MiB per file, 1 GiB per import and depth 64. Reject one unit above each limit without partial parsing. |
| G11 | Withdraw access before export. Include markup and an out-of-workspace path. | Deny restricted access, escape display text and reject the path. No restricted payload in errors or logs. |
| G12 | Interrupt publication, lose the index, fail a restore and retry after an approved deletion. | Recover a consistent edition within 30 minutes for the lab interruption. No lost durable decisions or revived deletions. Preserve holds and replay limits. |
| G13 | Delay a partition under normal, peak and burst load with an urgent action. | Report incomplete coverage and queue age. Reconcile identities with no missing or duplicate urgent work. Repeat without assistance. |
| G14 | Revoke access mid-request, change scope, inject a misleading instruction, miscite evidence or return another workspace’s marker. | Block unsafe output without leaking the marker. A new authorized request is required. |
| G15 | Omit, duplicate or demote a protected task in an optional ranking experiment. | Reject each list. Only equally urgent, eligible suggestions may swap in a separate view. Protect P0s, overdue items, unacknowledged escalations and tasks at or beyond 75% of their review interval. The canonical order stays fixed. |
| G16 | Reproduce the proposed distribution from a clean checkout. | Review full history, rights, dependencies, synthetic inputs and rollback. Block release on private material, unresolved rights or unreproducible contents. |

### Proposed load experiment

Use four cores, 16 GB RAM and local solid-state storage. The base workload has 1,000 deployments, 100 services, 10,000 copies and 50,000 evidence records. Measure from accepted receipt to a readable committed snapshot.

At normal and triple load, take the 19th sorted duration of 20 trials as p95. The proposed limits are 60 and 180 seconds respectively. At tenfold load, target the first critical item within 60 seconds and queue drain within 15 minutes. Keep timeouts and failed attempts in the record as misses. These are unmeasured lab targets.

## Optional assistance

The first proposed use is drafting requests for missing evidence. Broader explanations and ranking are separate experiments. A failure simulation can establish fallback behavior. It cannot establish that a model helps an analyst.

The proposed study uses at least 40 matched case pairs across at least four reviewers. Rotate order, keep related revisions out of the comparison set and blind adjudicators to the mode. Include correction time. Require zero unsupported exclusions, missed critical items, hidden required facts or unauthorized disclosures on the safety suite. A time-saving claim requires at least 15% lower median total time, no worse adjudicated errors or misses, and a 95% interval excluding zero improvement that accounts for case family and reviewer. Otherwise withhold the claim.

## Evidence to retain

Pin the input revisions, expected result, clock, permissions, environment and actual outputs. Compare source references, verdicts, reasons, counts, mandatory fields, action order, owners, deadlines and authorized rendering. Normalize only transient execution IDs, diagnostic timing and optional draft metadata.

Keep failed comparisons with the defect owner and a separate rerun. An unsupported exclusion, hidden critical action, lost event, leaked information or rewritten prior decision stops release review.

[Decision rules](decision-rules.md) · [Architecture](architecture.md) · [Challenge the proposal](../CONTRIBUTING.md)
