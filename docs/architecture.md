# Architecture for a time-specific service assessment

**Design under review.** A service owner should be able to select one conclusion and follow it back to a service path, a running release, a specific copy and the observations that were admissible at the time. An incident responder also needs a usable event record when that technical assessment fails.

The proposed first deployment is a single-user, offline exercise. One reviewed bulletin and a normalized evidence bundle cover three deployments across two services. No hosted endpoint, raw scanner connection, automated remediation or model is required.

[Evidence links](#what-joins-to-what) · [Responsibilities](#where-responsibility-changes) · [Records](#records-required-for-replay) · [Design choices](#engineering-choices-and-their-limits)

## Two independent paths

```mermaid
flowchart TD
    A["Advisory and scope"] --> C["Validate technical intake"]
    B["Build, host and runtime evidence"] --> C
    C -->|Valid| D["Resolve copies and time intervals"]
    C -->|Invalid| E["Record rejection"]
    D --> F["Assess service paths"]
    F --> G["Record decisions and work"]
    H["Authorized incident"] --> I["Durable event journal"]
    I --> J["Local duty route"]
    I -->|When linked| G
    G --> K["Verify and commit snapshot"]
    K --> L["Authorized brief and export"]
    K -.->|Permitted excerpts| M["Optional draft for review"]
```

A rejected technical assessment produces a diagnostic with no new technical verdict. A verified event still receives a durable receipt and a duty route. If the event cannot be linked, retain it for review. A local receipt proves neither external delivery nor a causal link to the advisory.

For example, if a required package feed fails at 08:58 and a verified access event arrives at 08:59, the incident team still owns an 08:59 signal. A successful technical rerun at 09:05 cannot move that trigger forward.

The snapshot records the event references visible at the cutoff. A later event cannot silently change an already issued report. The duty route remains independent of report publication and the optional worker.

## What joins to what

A service name or product name is too weak to join the evidence. The [payroll example](../examples/payroll.md) uses this chain.

| Relationship | Example | Check before trusting the relationship |
| --- | --- | --- |
| Service → function → deployment generation | Payroll → recovery import → R4 | The steward confirms this use and the set of other eligible routes. |
| Running generation → artifact | R4 → r19 | A runtime observation identifies the platform-specific artifact during the relevant interval. A mutable tag is insufficient. |
| Artifact → document revision → copy | r19 → B-R → lib9 | Release evidence binds that document to the artifact. The component reference is local to its document. Retain location and raw version. |
| Copy → required condition | Courier 2.6.1 on R4 → archive import enabled | The setting applies to R4 and overlaps its serving lifetime. An inherited default cannot prove this. |
| Service decision → action | Payroll affected at 08:07 → W2 | The work record identifies the qualifying receipt, owner, deadlines and evidence required for closure. |

An identical package can occur in an operating system and an application bundle. Preserve both locations. A single worker can support multiple services. Count it once globally, then evaluate each service relationship. Keep supplier-operated routes in the same service map without inventing a local worker or an artifact the customer cannot observe.

## Where responsibility changes

The module IDs correspond to the [verification scenarios](verification.md#scenario-coverage). They describe responsibilities inside one proposed application. They do not imply fifteen services to deploy.

| ID and owner | Receives → produces | What must survive failure |
| --- | --- | --- |
| M01 · Security intelligence | Reviewed disclosure → versioned conditions, aliases and affected scope | Changes must reconsider earlier nonmatches and exclusions. |
| M02 · Intake operations | Delivery manifest and source rows → receipt, accepted records and quarantined rows | Missing identities remain visible even when row totals match. |
| M03 · Service steward | Independent service register and observed use → expected population, current members and orphans | A missing scan cannot retire a worker or appoint an owner. |
| M04 · Application security | Software bill of materials (SBOM) → located copies, dependency and containment edges, coverage | Keep unresolved child references. Never inherit completeness from a parent. |
| M05 · Release engineering | Platform observations and build records → verified or disputed identity | One tag can resolve to multiple platform builds. |
| M06 · Exposure operations | Host observations and collection health → packages, leads and check gaps | Keep missing privileges, skipped checks and truncation visible. |
| M07 · Workload operations | Worker lifetime, settings and change records → time-bounded runtime facts | Replacement breaks continuity unless separately established. |
| M08 · Supplier assurance | Product assessment and operating scope → scoped position and requests | Preserve the original claim, uncovered accounts and contradictions. |
| M09 · Domain owner | Candidate facts and policy → eligible evidence, conflicts and rejection reasons | Mirror feeds share an origin. Revoked claims remain traceable. |
| M10 · Security engineering | Conditions and eligible facts → decision per copy and interval | Unsupported comparisons stay unresolved. |
| M11 · Service owner | Decisions, use and incident links → exposure, observed impact and coverage | A missing route prevents broad exclusion. An event survives a technical correction. |
| M12 · Duty manager | Live triggers and roster → ordered work, deadlines and escalation | Duty cover preserves a missing assignment and its original clock. |
| M13 · Independent verifier | Original affected set, retirement, retest and recovery records → separate dispositions | No closure from an installation ticket, disappeared worker or expired mitigation. |
| M14 · Model owner | Permitted snapshot excerpts → optional cited draft | No authority over decisions, policies, work or publication. |
| M15 · Platform owner | Run outputs and permissions → durable, authorized publication | Preserve the last committed edition and indicate failed refresh or expiry. |

## Records required for replay

Every record carries a workspace, type, stable identifier, revision, source and receiver timestamp. References pin a revision. Case-sensitive identifiers stay distinct. A supplier account scopes an assertion inside a workspace. It does not grant the viewer access to another account.

| Record | Information that must travel with it |
| --- | --- |
| Case and policy | Question, requester, environment, scope revision, target instant or interval, knowledge cutoff, rule revision, authority, validity, freshness limits and duty roster. |
| Import receipt | Source, batch and attempt IDs, extraction time, expected partitions and row identities, observed counts, digests, dispositions and gaps. |
| Evidence | Subject and claim, typed value, observation time, validity, source locator, lineage, receipt and approval, supersession, revocation and coverage. |
| Decision | Subject, interval, branch results, decisive and rejected evidence, reason, outstanding proof, prior result, scope and expiry. |
| Event and action | Separate event, awareness and receipt times, type, scope, work purpose, owner or duty route, deadlines, acknowledgement, escalation, status and verification. |
| Published snapshot | Case, run and parent references, source manifest, input digests, rule, scope, policy, schema and evaluator revisions, audience, disposition and validity. |

**Intake invariant.** Observed rows equal accepted rows plus identical duplicates plus quarantined rows. Count missing expected identities separately. Conflicting rows for the same identity and revision in one delivery are quarantined together. An identical retry creates an attempt receipt and no new facts. Reuse of a batch ID with a changed manifest fails admission.

## Engineering choices and their limits

| Proposed choice | Reason | Condition for reconsideration |
| --- | --- | --- |
| Modular Python command line with an explicit clock | A reviewer can reproduce a local case without network or model access. | A hosted service would need separate identity, concurrency and isolation tests. |
| UTF-8 JSON and [JSON Schema 2020-12](https://json-schema.org/draft/2020-12) for normalized records | Validate shape offline, then check references, time and authority. Source documents keep their own schema dialect. | Reject unsupported semantics. A migration requires replay against both revisions. |
| Retained evidence and a rebuildable SQLite index | Full replay provides a reference for any later optimization. A single coordinator serializes writes under [SQLite’s transaction model](https://www.sqlite.org/lang_transaction.html). | Consider another store if measured contention or restoration time exceeds the agreed budget. |
| Canonical JSON and a static HTML brief | One decision can support several authorized views. Compare displayed facts with the underlying record. | Withhold publication if totals, references, audience restrictions or deadlines differ. |

First inputs would be normalized local facts. A restricted CycloneDX 1.6 adapter is planned separately. No raw Tenable, VEX, service catalog or supplier API integration is available.

## Failure, replay and assistance

1. **Stage privately.** Validate identity, totals, cross-references and permitted output before advancing one committed snapshot pointer. A failed write can leave an older historical copy visible with its freshness warning. It cannot mix two editions.
2. **Rebuild from retained inputs.** Preserve prior decisions, corrections and access records. If a source was lawfully removed, disclose the replay limit. A restore must respect deletions and holds.
3. **Recheck access.** Apply workspace, account, purpose and field permissions on each view or export. Record denials without revealing restricted content. Previously downloaded copies cannot be recalled by changing a permission.
4. **Isolate optional work.** After publication, an authorized worker could draft a cited proof request. The lab allows one attempt, a 15-second timeout and no fallback provider. Discard a proposal after 15 minutes or earlier on withdrawal, access loss or invalidation. A reviewer must verify the original source. Only an accepted source fact may enter a new assessment.

[Evidence sources](design-basis.md) · [Decision rules](decision-rules.md) · [Security policy](../SECURITY.md)
