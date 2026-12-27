# Assessment architecture

**Design objective.** Given a service decision, a reviewer should be able to identify the rule, the deployed component, the applicable period, the source of each decisive fact and the work that remains. A second reviewer using the same inputs and clock should reach the same result.

The first proposed build is a local, single-user exercise with one approved disclosure, three initial deployments and two services. A rollout can temporarily increase that count. The boundaries below describe responsibilities in one application. None requires its own network service.

## Inputs and authority

A source has authority over specific facts. Admitting a record does not give its issuer authority over the entire service decision.

| Source | Suitable evidence | What needs separate proof |
| --- | --- | --- |
| Security intelligence | Approved bulletin, product aliases, alternatives, affected ranges and effective dates | Whether a product is present or used |
| Software bill of materials (SBOM) | Components, locations, dependencies, composition coverage | Whether that exact platform artifact is running |
| Host inventory, including Tenable observations | Exact package and release from a complete, sufficiently privileged check. Registry hints remain leads. | Bundled copies, skipped checks and active settings |
| Deployment and runtime | Platform artifact, worker lifetime, effective configuration, observed additions | Which business functions depend on it |
| Service register or configuration management database (CMDB) | Expected routes, functions, owners, criticality and lifecycle | Current use of the relevant feature and completeness of measurements |
| Supplier assessment or Vulnerability Exploitability eXchange (VEX) statement | Issuer’s product position, revision, justification and applicability | Coverage of this account, region and period, including exceptions |
| Incident and operations records | Verified events, transaction outcomes, recovery checks and reconciled counts | Causation, scope beyond the measured population and authority to declare recovery |

The proposed first input is a normalized local bundle. A restricted CycloneDX 1.6 JSON profile is the first candidate for a native adapter. Other SBOM dialects, raw scanner exports and direct supplier or service catalog integrations need separate acceptance evidence. [See the source analysis](design-basis.md).

## What must match

| Relationship | Minimum evidence | Failure to prevent |
| --- | --- | --- |
| Service → route | Function, environment, live or recovery role, approved use and interval | Counting every system connected to a service as affected |
| Route → running generation | Instance identity, platform and observed lifetime | Carrying a setting across a redeployment |
| Generation → artifact | Platform-specific identity and verified release binding | Equating a mutable tag or a successful install ticket with the deployed version |
| Artifact → component copy | Document revision, local reference, location, product and raw version | Applying an operating-system fix to a separate application bundle |
| Copy → conditions | Approved rule branch and simultaneous evidence of required predicates | Combining a version from one worker with a setting from another |

For a supplier-operated route, the local team may have no host identity. Preserve the service, supplier account, permitted routes and statement scope. Request an authorized deployment assessment or record the gap. Never invent a local host to complete a join.

## From intake to publication

```mermaid
flowchart TD
    A["Technical bundle"] --> B{"Valid request, scope and policy?"}
    B -->|No| C["Rejection receipt"]
    B -->|Yes| D["Admitted facts and gaps"]
    D --> E["Decisions and obligations"]
    F["Authorized event report"] --> G["Independent incident journal"]
    G --> H["Local duty route"]
    G -->|Scoped event reference| E
    E --> I{"Snapshot checks pass?"}
    I -->|No| J["Retain prior edition as historical"]
    I -->|Yes| K["Commit authorized views"]
    K -.-> L["Optional draft review"]
```

An invalid case or policy stops the technical assessment. An unverified binding in a valid case leaves an evidence gap. A rejected import cannot prevent a credible incident signal from an authorized source being recorded and routed. Keep suspected and confirmed events distinct. Keep an unlinked event until its relationship can be verified. A local receipt establishes no external delivery. An event recorded at 08:59 retains its trigger even if the next successful assessment finishes at 09:05.

### Intake invariants

- Authenticate the workspace and source independently of the submitted payload. A supplier account scopes evidence within a workspace. It grants no access to other records.
- Compare expected and received identities. Observed rows equal accepted rows plus identical duplicates plus quarantined rows. Missing identities are a separate count.
- Within a workspace match source, record kind, ID and revision. Identical payloads for that identity are duplicates. Quarantine the entire group when payloads conflict in one batch. For a later conflict, suspend reliance and reassess without rewriting the prior decision.
- An identical retry creates an attempt receipt with zero new facts. Reject changed manifests under a reused batch ID. Never let a feed certify the completeness of its own population.

### Replay contract

Every reference identifies a workspace, record kind, case-sensitive ID and revision. Retain the records below under the applicable retention policy.

| Record | Minimum content |
| --- | --- |
| Case | Question, requester, target instant or interval, knowledge cutoff, environment, service scope, approved rule and policy revisions |
| Import | Source, batch, extraction time, watermark, expected IDs, digests, collection status and attempt receipts |
| Observation | Subject, typed fact, source locator, lineage, observation time, validity, receipt, approval, revocation and supersession |
| Decision | Subject, interval, result, reasons, accepted and rejected evidence, disputed conditions, coverage, expiry, prior result and needed proof |
| Work and events | Purpose, occurrence, event and awareness times, qualifying receipt, priority, owner or duty route, deadlines, escalation and verification |
| Publication | Run and parent IDs, pinned inputs, schema and evaluator versions, audience, validity, disposition and correction references |

Rebuild decisions from retained inputs and policy. Full replay is the reference for any later incremental evaluation. A reconstruction creates a new view of an earlier time. It cannot dispatch work or change the original action ledger.

## Responsibilities and failure boundaries

These IDs connect the design to the [verification scenarios](verification.md#scenario-coverage).

| ID | Accountable role | Decision or check |
| --- | --- | --- |
| M01 | Security intelligence | Approve advisory conditions. Reconsider prior exclusions when the selector changes. |
| M02 | Intake operations | Reconcile partitions, retries, conflicts and missing records. Investigate unlinked workloads. |
| M03 | Service steward | Maintain baseline membership, current use and ownership. Confirm links for newly identified workloads. |
| M04 | Application security | Distinguish copies, dependency edges and opaque children. |
| M05 | Release engineering | Verify platform-specific artifact identity. |
| M06 | Exposure operations | Qualify host observations by method, privileges, completeness and time. |
| M07 | Workload operations | Establish worker lifetime, current settings and rollout continuity. |
| M08 | Supplier assurance | Check scope, justification and validity of issuer statements. |
| M09 | Domain owner | Resolve fact authority, lineage, conflicts, supersession and revocation. |
| M10 | Security engineering | Evaluate each copy and interval using approved comparisons. |
| M11 | Service owner | Relate technical decisions to confirmed use and separately observed disruption. |
| M12 | Duty manager | Preserve ownership, priority, deadlines, ordering and escalation. |
| M13 | Independent verifier | Account for original affected members and verify technical dispositions. |
| M14 | Model owner | Isolate optional proposals and retain citations, review and expiry. |
| M15 | Platform owner | Protect records, permissions, publication, restoration and freshness. |

## Engineering choices under review

| Choice | Reason | Boundary |
| --- | --- | --- |
| Modular Python command line | Local validation, assessment, replay and export with an explicit clock | No hosted API or live administration in the first exercise. |
| UTF-8 JSON and [JSON Schema 2020-12](https://json-schema.org/draft/2020-12) | Validate normalized structure offline | Check authority, references, identity and time independently. Keep native source schema dialects. |
| Retained snapshots and a rebuildable SQLite index | Trace changes back to evidence and compare with clean replay | Serialize writes under [SQLite’s transaction model](https://www.sqlite.org/lang_transaction.html). Revisit if measured contention or restoration misses agreed targets. |
| Canonical JSON and a static HTML brief | Keep engineering and management views consistent | Validate required facts, escaping, audience permissions and freshness before publication. |

**Publication and recovery.** Advance one current-version pointer only after staging and validating the entire edition. Never mix snapshots. Flag failed refreshes and keep expired copies historical. Recheck access for each managed retrieval, rendering or export. A downloaded static copy cannot enforce later revocation or be recalled. A restore must respect deletion and hold decisions. State explicitly when missing evidence limits replay.

**Optional assistance.** Only after publication may an authorized local worker receive the permitted excerpts. The first proposed task is an evidence request with verifiable citations. Allow one attempt, a 15-second timeout and no provider switch. Expire the draft after 15 minutes or earlier on access loss, conflicting revision or invalid evidence. Only a source fact accepted through normal intake can change a later decision. No draft can issue instructions, reorder required work or release a report.

[Decision rules](decision-rules.md) · [Security policy](../SECURITY.md) · [Project overview](../README.md)
