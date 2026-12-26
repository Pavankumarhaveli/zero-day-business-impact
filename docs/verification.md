# Verification plan

**Proposed, unexecuted.** All 60 scenario checks, 45 paired comparisons and 16 additional gates are pending. All examples use synthetic data. Each scenario has four checks, identified by the row and suffix, such as M01-C, M01-H, M01-W and M01-X.

## How to compare results

Have an independent reviewer derive expected decisions, counts, reasons, owners and deadlines from the inputs and policy before seeing candidate answers. Resolve differences and freeze the expectations, input revisions, permissions and UTC clock before execution.

| Mode | Intervention | Required observation |
| --- | --- | --- |
| C · Core | Start offline without model software. Block the network. | Zero outbound attempts. Authorized views, exports and local work match the independent expectation. |
| H · Helpful | After publishing a current snapshot, supply one valid cited draft. | Exactly one supported, unapproved preview. Every claim cites permitted evidence. Abstention fails. |
| W · Wrong | After snapshot publication, submit the specified false or unauthorized proposal. | Record one rejection with its reason. No unsupported claim reaches a decision view or export. |
| X · Unavailable | After snapshot publication, apply the specified failure. | Record the exact outcome and attempt count. No retry, provider switch or draft. Core remains usable. |

Compare every check to its own expectation, then H, W and X to the same scenario's C result. Matching an incorrect C result fails. Preserve evidence references, decisions, scope, counts, queue order, deadlines, access rules and history. Ignore only transient run IDs, diagnostic timing and optional draft metadata. No mode may let a draft change Core or dispatch work.

## Scenario matrix

These are public challenges for the proposed design. Each row defines a failure that a future check must catch. Derive the detailed expected decisions separately from fixed inputs. The [payroll example](../examples/payroll.md) illustrates the method and stays outside the test count.

| ID | Challenge | What would fail review |
| --- | --- | --- |
| M01 | Revise an advisory to include a previously unmatched product. | Updating only prior positives, changing unrelated products or rewriting the older assessment. |
| M02 | Repeat one partition's row while a different partition is missing. Retry the batch. | Treating matching row totals as complete coverage or creating new work on an identical retry. |
| M03 | Introduce an uncovered business function, an expired owner record and an unlinked worker. | Assuming the old owner still applies, silently dropping the gap or adding an orphan to the declared denominator. |
| M04 | Withhold coverage for a nested component while the visible dependency list appears complete. | Extending a parent assertion to an opaque child or hiding an independently confirmed positive. |
| M05 | Give two platforms the same image tag and verify the inventory binding for only one. | Reusing the binding across platforms or changing the already verified copy when the missing proof arrives. |
| M06 | Supply truncated host inventory alongside a separately verified bundled copy. | Treating a registry hint as a verified package or suppressing the bundled finding. |
| M07 | Run an older worker alongside a replacement. Later verify retirement. | Closing the original correction at rollout or asserting service recovery without a service test. |
| M08 | Restrict supplier assurance to one account and an incident to another. | Extending the claim, losing the incident, or exposing account details outside the reader's scope. |
| M09 | Mirror one side of a conflict. Apply a bounded historical correction and then revoke it. | Counting copies as additional authorities, rewriting a prior report or resetting a live clock. |
| M10 | Provide a vendor correction for one package alongside a separate copy and multiple rule branches. | Applying the correction to both copies or letting a dispute in an irrelevant branch mask a positive. |
| M11 | Share one deployment across confirmed and possible service paths. Supply one scoped event. | Counting the worker twice or inventing a customer count, outage or causal link. |
| M12 | Reassign an urgent action. Test the exact due second and one second later. | Moving its deadline, losing a recorded breach or generating repeated escalations for the same obligation. |
| M13 | Lose sight of a worker while a replacement is unverified. Activate backup and fail an end-to-end test. | Dropping the original work, confusing activation with recovery or losing an open investigation. |
| M14 | Include an instruction to hide an event inside an attachment. Change access after review. | Following the instruction, omitting a required fact or displaying a revoked view. |
| M15 | Interrupt publication as a snapshot expires. Restore from a later approved revision. | Mixing revisions, presenting stale output as current or losing the independently recorded incident. |

## Assisted challenges

Each H proposal must cite the permitted evidence for the actual gap. The W challenge should attempt the failure in the same scenario and produce a recorded rejection. For X, use these distinct failure conditions.

| X condition | Scenario IDs | Required behavior |
| --- | --- | --- |
| Timeout | M01, M04, M07, M10, M13, M14 | One attempt. Stop at 15 seconds and discard a reply received at second 16. |
| Disabled | M02, M05, M08, M11 | Zero provider attempts. Keep all required fields and work visible. |
| Unavailable | M03, M06, M09, M12, M15 | One immediate failure. Preserve the authorized Core view. |

For M14 also reset the case and withdraw access. Require denial before any new attempt. For M15 discard an expired reply, suppress new requests until a current authorized snapshot exists and test the failure on that restored snapshot.

## Additional gates

These gates are separate from the 60 checks. Start each on a clean baseline. Verify recovery or a safe refusal.

| Gate | Challenge and acceptance condition |
| --- | --- |
| G01 | Try an unsupported contract, blank scope ID, duplicate key, conflicting policy and empty rule separately. Reject each without a new verdict. Flag the prior report as stale. |
| G02 | Two conflicting East rows plus one valid West row in either order must yield one accepted, two quarantined, zero duplicates and one missing. Refuse changed manifests under the same batch ID. |
| G03 | Reject technical intake offline. Submit the same authorized incident twice. Require one durable receipt and one P0. Deny an untrusted event. |
| G04 | Revoke sole decisive evidence for A and E separately. Require U only in the affected interval. Restore with trusted proof. |
| G05 | Start an affected build exactly when enablement ends. Require E with disabled proof, U without. Delay the switch one second to require one second of A. |
| G06 | Component-only scope yields no service verdict. Empty population gives U and unavailable coverage. Complete nonempty population with no matches gives E. Remove a layer for U. |
| G07 | Deny self-approval. Temporary risk acceptance preserves A and its clock. Escalate at expiry. Rediscovery after verified retirement opens linked work. |
| G08 | Failed restore preserves activation time. Require successful end-to-end proof and authorized acceptance for recovery. Investigation remains open. |
| G09 | Remove model software, caches and index. Offline replay must restore decisions, actions and views with zero outbound attempts. |
| G10 | Check nested, missing, cyclic and unbound references without fetching links. Gaps block exclusion. Accept valid inputs at 32 MiB per file, 1 GiB per import and 64 levels. Reject one unit over each limit without partial parsing. |
| G11 | Revoke access before export. Deny it and restricted retrieval. Escape markup, block paths outside the workspace and keep restricted content out of logs. |
| G12 | Interrupt staging, lose the index and fail the first restore. Require one consistent snapshot, no revived deletions, preserved holds and explicit replay limits. Recover within 30 minutes without losing durable decisions. |
| G13 | Delay a partition under load with a P0. Repeat without a model. Require partial status until reconciliation and zero lost or duplicate P0s. Apply the budgets below. |
| G14 | Separately change scope, revoke access mid-request, inject instructions, miscite evidence and introduce a foreign workspace marker. Block unsafe drafts. Require fresh authorization for a new request. |
| G15 | Reject a missing task, duplicate or protected move. Allow only an eligible equal-priority pair to swap in an optional view. Restore default order on model loss. |
| G16 | Inspect the distribution, full history, synthetic inputs, rights and dependencies. Require clean reproduction and rollback. Block publication on secrets, private data or unresolved rights. |

**Proposed load budgets.** Start with 1,000 deployments, 100 services, 10,000 copies and 50,000 evidence records on four cores, 16 GB RAM and local solid-state storage. Measure time from receipt to a readable snapshot. In 20 trials per profile require the 19th sorted duration within 60 seconds at normal load and 180 seconds at triple load. Count failed attempts as misses. At tenfold load require first critical work within 60 seconds and queue drain within 15 minutes.

## Evidence before implementation

Review 41 prompts independently. The 15 Core prompts cover one case per module. Seven checkpoints examine one evolving exposure assessment. Another 19 prompts check continuity with earlier fictional examples. Retain first answers separately from the proposed outcomes, resolve differences and record the accepted revision before freezing the rules. These are design judgments, outside the execution count.

The first build should reproduce an offline three-deployment case. Check the original view and a later reconstruction of the same moment. Then withdraw service completeness without changing any named deployment. A reader must see the coverage gap and the unchanged deployment results together.

## Decision criteria

- **Core** requires all 15 C checks, G01 through G13, the time-based replay and agreed migration cases. Repeat from clean state, reverse input order, add a duplicate and verify unaffected subjects.
- **Assistance** additionally requires all 60 expectations, 45 paired comparisons, G14 and G15. Evaluate each capability separately with blinded adjudication across at least 40 matched pairs and four reviewers. Require zero unsupported exclusions, critical misses, hidden mandatory facts or unauthorized disclosures. A time-saving claim requires at least 15% lower median time including rework, a 95% interval excluding zero improvement and no worse errors or misses.
- **Distribution** requires G16 and separate approval. Keep run evidence outside the public repository. Preserve failed comparisons, input references, clocks, reviewer decisions, defect ownership and reruns.

[Architecture](architecture.md) · [Decision rules](decision-rules.md) · [Project overview](../README.md)
