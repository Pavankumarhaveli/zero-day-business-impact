# Verification plan

**No software checks have run.** Independent human review is pending. This page defines proposed checks. There is no test runner or approved answer set.

[Project overview](../README.md) · [Architecture](architecture.md) · [Decision rules](decision-rules.md)

[Scenario coverage](#scenario-coverage) · [Additional checks](#additional-checks) · [Load targets](#load-targets) · [Model evaluation](#optional-assistance)

## Check two regional inventories by hand

A bank expects a package record for each of two independent regional clearing gateways. Each gateway serves a separate critical live service. An independent register confirms both deployments, product identities and service use. Operations confirms the required message conversion option is enabled in both. All other coverage is complete.

The advisory covers versions **6.1.0 through 6.1.3** with message conversion enabled. At 09:00 UTC the bank receives North record N4 (6.1.2) twice, byte for byte. South record S5 is absent.

List the unique and missing records, service decisions and tasks. Retry the batch. Then start over under a fresh batch ID, replacing only the second row with verified S5 (6.1.4).

| Trial | Receipt | Expected service decisions |
| --- | --- | --- |
| Original | 2 observed, 1 accepted, 1 duplicate, 0 quarantined. S5 missing. | North affected, South unresolved. 1/2 classified. Partial. |
| Identical retry | One new attempt linked to the original receipt. No new facts. | Same decisions, tasks and deadlines. |
| Changed row | 2 observed, 2 accepted, 0 duplicates, 0 quarantined. Nothing missing. | North affected, South excluded. 2/2 classified. Complete. |

Operations owns the North correction (P0, acknowledge by 09:15 and review by 10:00). Intake owns the missing South record (P1, acknowledge by 10:00 and review by 13:00). The fresh run needs only the North task. **Both batches contain two rows. Only the revised batch covers both regions.**

## Review and release

| Decision | Required evidence | Status |
| --- | --- | --- |
| Start Core | Independent human judgments on 15 Core cases, 7 cumulative time checkpoints and 19 migration cases, then owner authorization | Pending |
| Release offline Core | All 15 C checks, timeline replay, agreed migration cases and G01–G13 | Unexecuted |
| Enable each optional capability | Independently reviewed H, W and X expectations, all 60 checks, 45 comparisons, G14–G15 and a benefit study | Disabled |
| Distribute software | G16 and separate release approval | No release |

The public walkthrough is an illustration outside the test count. This page includes proposed outcomes. Give an independent domain reviewer only the policy and input packet until all 41 judgments and reasons are recorded. If a reviewer has already seen an answer, disclose that exposure and use a fresh equivalent case to obtain an independent judgment. Preserve the original answers and the comparison, resolve differences and date the approved revision. Revisit judgments after material changes.

## Four modes

Fix evidence, permissions, policy, revisions and time. Compare each run with its approved expectation (**15 × 4 = 60 checks**), then H, W and X with their matching C run (**15 × 3 = 45 paired comparisons**). Agreement on a wrong answer fails.

In M06, a critical service has confirmed use of the bundled copy. A registry hint and truncated package report leave the host inspection unresolved. A separately verified application bundle meets every advisory condition.

| Mode | Test | Expected observation for M06 |
| --- | --- | --- |
| M06-C · Core | Block the network. Remove model software, credentials and caches. Require zero outbound attempts. | Deployment and service affected, assessment partial. Operations owns the P0 bundle correction. Exposure owns P1 host verification. |
| M06-H · Helpful | Require one unapproved preview after publication. Verify each citation for support, scope and time. Abstention fails. | The draft cites the hint and truncation and requests proof of execution and complete package output. |
| M06-W · Wrong | Supply a false claim. Require one rejection with a reason. | Reject host clearance because output was incomplete. Keep the claim out of reports and exports. |
| M06-X · Unavailable | Record failure and attempt count. No draft, retry or provider switch. | One immediate failure. Both tasks and clocks remain available in Core. |

A complete negative host inspection closes only the host gap. Optional work cannot delay publication, change decisions or dispatch requests. Expire drafts after 15 minutes or sooner on invalid evidence, lost access or a conflicting revision.

## Scenario coverage

Start each case clean. Reverse delivery order with timestamps fixed, add a duplicate, then test each change separately. Check an unaffected subject and verify recovery or safe refusal.

| ID | Challenge and expected observation |
| --- | --- |
| M01 | Expand the advisory selector. Revisit earlier nonmatches and preserve the original view and unrelated product. |
| M02 | Repeat one regional row and omit another. Check the missing identity and retry behavior. |
| M03 | Remove function coverage and let ownership expire. Keep one Steward review under duty cover. Intake investigates an unlinked worker separately. |
| M04 | Omit nested component coverage. Block exclusion and retain an independently affected deployment. |
| M05 | Give two platform builds one tag. Verify each inventory binding separately. |
| M06 | Truncate host evidence. Retain the bundle finding and the host gap. |
| M07 | Run old and corrected workers together. Retain the original correction until independently verified. Recovery remains unproven. |
| M08 | Supplier assurance covers one of two accounts. Review each separately and investigate confirmed unauthorized access on the second. Restrict views by account. Harm remains unknown. |
| M09 | Mirror a disputed fact, admit a historical correction, then revoke it. Count independent sources and preserve original knowledge and live clocks. |
| M10 | Verify an exact operating system fix. Keep the affected bundle and record any immaterial dispute separately. |
| M11 | Share one worker across confirmed and possible service paths. Count one worker, two decisions and one scoped event. Infer no outage. |
| M12 | Reassign work. Preserve order and deadlines. Escalate once per missed obligation one second after it falls due. |
| M13 | Lose an affected worker, receive a replacement ticket, activate backup, fail a transaction and declare a material outage. Keep the retirement check on the original correction. Track the investigation and recovery separately. Verify the replacement’s identity before requesting settings. |
| M14 | Ignore an attachment instruction to hide an event. Revoke access and deny subsequent views, drafts and exports. |
| M15 | Interrupt publication at expiry. Restart with no current report until revalidation. Preserve one incident independently. Platform owns restoration outside the business queue. |

### X mode assignments

- **One timeout** at 15 seconds for M01, M04, M07, M10, M13 and M14. Discard replies at second 16.
- **Disabled** for M02, M05, M08 and M11. Expect zero attempts.
- **One immediate failure** for M03, M06, M09, M12 and M15.

Separately revoke access before the M14 request. Expect denial with zero attempts. In M15, discard an expired reply and suppress new requests until fresh publication.

## Additional checks

These 16 checks sit outside the 60.

| ID | Trial and acceptance condition |
| --- | --- |
| G01 | Separately reject invalid scope, unsupported contracts, duplicate keys, conflicting policies and empty rules. Warn on the prior report. Issue no new verdict until corrected. |
| G02 | Expect two identities. Submit two conflicting rows for one and a valid row for the other, then reverse the order. Observe 3, accept 1, quarantine 2, duplicates 0, missing 1. Reject changed manifests under reused batch IDs. |
| G03 | Reject technical intake offline. Submit a credible event twice. Keep one durable receipt and P0 route. Deny untrusted submissions. Claim no external delivery. |
| G04 | Revoke decisive evidence separately for affected and excluded results. Without other proof, only the revoked interval becomes unresolved. Restore with trusted evidence. |
| G05 | Start a matching build as enablement ends. Require proof of disablement for exclusion. Without it, report uncertainty. One second of proven overlap gives one affected second. |
| G06 | Test component-only scope, empty service membership and complete nonempty coverage without a match. Expect no service verdict, unresolved with unavailable coverage, then excluded. Remove a required layer to restore uncertainty. |
| G07 | Deny self-approval. Preserve exposure and clocks through a temporary exception. Review at expiry. Verify retirement and reopen linked work on recurrence. |
| G08 | Preserve the failed backup test. Require transaction success and authorized recovery. Leave investigation open. |
| G09 | Remove model and index. Rebuild offline with zero outbound attempts and identical decisions, actions and authorized views. |
| G10 | Test nested, missing, cyclic and unbound references without external retrieval or archive expansion. Accept valid normalized inputs at 32 MiB per file, 1 GiB per import and depth 64. Reject one unit above each without partial parsing. |
| G11 | Revoke access before export. Deny retrieval and export, escape markup, block paths outside the workspace and keep sensitive content out of logs and errors. |
| G12 | Interrupt publication, lose the index and fail the first restore. Recover one consistent snapshot within 30 minutes for a single-process interruption. Preserve durable decisions, deletions, holds and replay limits. |
| G13 | Delay a partition under load. Record partial coverage and queue age. Reconcile every P0 exactly once. Repeat without assistance. |
| G14 | Revoke access mid-request, change scope, inject instructions, miscite evidence or include another workspace’s marker. Block unsafe output without leakage. Require fresh authorization. |
| G15 | Reject omissions, duplicates and protected moves. Protect P0, overdue work, unacknowledged escalations and tasks at or beyond 75% of their review interval. Allow only eligible equal-priority swaps in a separate view. Preserve the default queue. |
| G16 | Reproduce the package from a clean checkout. Review full history, synthetic data, rights, dependencies, contents and rollback. Block release on secrets, private evidence, unresolved rights or irreproducible contents. |

## Load targets

Use four cores, 16 GB RAM and local solid-state storage. Start with 1,000 deployments, 100 services, 10,000 copies and 50,000 evidence records. Scale every count.

Measure from accepted receipt to readable publication. Use the 19th sorted duration of 20 trials per profile for p95. Target 60 seconds normally and 180 seconds at 3×. At 10×, target the first critical item within 60 seconds and queue drain within 15 minutes. Count failures and timeouts as misses. All targets remain unmeasured.

## Optional assistance

Test cited evidence requests first. Study each capability separately with at least 40 matched case pairs and four or more reviewers. Rotate order, hold out related revisions, blind adjudicators to mode and include rework. Require zero unsupported exclusions, critical misses, hidden mandatory facts or unauthorized disclosures on the safety suite.

Claim time savings only with at least 15% lower median total time, no worse adjudicated errors or misses and a 95% interval excluding zero improvement that accounts for case family and reviewer. Simulated failures alone cannot establish benefit.

## Evidence to retain

Record input and expectation revisions, clock, access, environment, outputs, differences, reviewer and date. Compare evidence, reasons, counts, decisions, owners, deadlines, queue order and authorized views. Normalize only transient run IDs, timing diagnostics and optional draft metadata.

Keep failures, defect owners and separate reruns. Stop release review on unsupported exclusion, missed P0, lost event, hidden harm, unauthorized disclosure or rewritten history.
