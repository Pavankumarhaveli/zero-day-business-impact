# Architecture and evidence contracts

**Proposed design.** Start with one local workspace, an approved advisory, a synthetic evidence bundle, three deployments and two services. The first useful result is a decision a service owner can trace back to a specific worker, observation and time.

## Two independent ways in

```mermaid
flowchart TD
    A["Advisory and approved rules"] --> E["Assess a copy at a time"]
    B["SBOM and host observations"] --> D["Bind to a running worker"]
    C["Deployment and settings"] --> D
    D --> E
    E --> G["Assess service paths"]
    F["Service scope and use"] --> G
    G --> I["Record decisions and actions"]
    J["Verified event"] --> K["Separate incident journal"]
    K --> L["Route to incident duty"]
    K --> I
    I --> M["Publish one authorized snapshot"]
    M --> N["Core report and work queue"]
    M -.-> O["Optional cited draft"]
    O --> P["Human source review"]
```

A failed software import cannot block a credible incident. The incident team needs a durable record and a duty route even when no service match exists. A later link can put two observations in the same report. Timing alone cannot establish causation.

Only independently verified facts can enter a subsequent run through normal intake. A draft has no path to the decision store, workflow dispatch or policy configuration.

## What each source can prove

| Source | Required binding | Evidence limit |
| --- | --- | --- |
| Advisory | Local bulletin ID or vulnerability ID, revision, product selectors, alternative branches, applicability window and review authority | A pending change can trigger review. Only an approved revision can govern the assessment. |
| Software bill of materials (SBOM) | Document revision, local component reference, location and verified platform artifact | Dependency, containment and runtime use are separate relationships. Unknown child coverage blocks an absence claim. |
| Host inventory | Package and release, location, platform, worker lifetime, check execution, collection privileges, truncation and timestamp | A Tenable-style registry entry is a lead. Missing or truncated output cannot establish absence. |
| Deployment and runtime | Platform-specific artifact identity, active process generation, effective settings and observed interval | A mutable tag, desired version or installation ticket cannot identify every running copy. |
| Supplier statement or VEX | Issuer, product, release, customer account, region, justification, revision and expiry | A Vulnerability Exploitability eXchange (VEX) assertion records the issuer's position. Check the hosted and locally operated scopes separately. |
| Business scope | Independently maintained service membership, criticality, use, owner, fallback role, completeness and review expiry | A feed cannot attest to the completeness of its own population. A service link may describe possible use only. |
| Incident observation | Authorized source, event time, receipt time, service or unlinked reference, event type and supporting record | An incident can stand alone. A software match cannot establish customer harm, outage or unauthorized access. |

The first build would consume normalized local records. A limited CycloneDX 1.6 JSON profile is the first planned SBOM adapter. Raw scanner exports, direct supplier integrations, other SBOM dialects and live service catalogs each need separate tests. No source adapter is available today.

## Responsibility by module

The verification plan uses the same module IDs. Owners below are roles in a fictional exercise.

| ID | Accountable role | Responsibility and failure behavior |
| --- | --- | --- |
| M01 | Security intelligence | Version the rule and list the decisions a revision could change, including earlier exclusions. |
| M02 | Intake operations | Validate deliveries by expected identity. Preserve receipts, duplicates, quarantined rows and missing partitions. |
| M03 | Service steward | Maintain the original population alongside current members, unlinked workloads and disputed ownership. |
| M04 | Application security | Preserve separate copies and typed relationships. Report opaque children and unresolved references. |
| M05 | Release engineering | Bind contents to the exact artifact and platform. Return ambiguity when a tag resolves to multiple builds. |
| M06 | Exposure operations | Separate verified packages, inventory hints and gaps in collection. |
| M07 | Workload operations | Track actual worker lifetimes and effective settings through changes, fallback and parallel rollouts. |
| M08 | Supplier assurance | Record supplier scope, justification, conflicts and expiry. Request the missing account-specific evidence. |
| M09 | Domain owner | Admit evidence per fact, authority, lineage, time, revocation and supersession. Keep unresolved conflicts visible. |
| M10 | Security engineering | Evaluate each copy and interval. Record decisive conditions, missing facts and scope limits. |
| M11 | Service owner | Aggregate proven paths by function. Keep incidents, availability, observed harm and recovery separate. |
| M12 | Duty manager | Own the ordered queue, acknowledgement, review and escalation. Preserve the clock on reassignment. |
| M13 | Independent verifier | Verify correction or retirement against the original population. Require distinct evidence for recovery. |
| M14 | Model owner | Isolate optional proposals. Check authorization, citations, expiry and human review. |
| M15 | Platform owner | Protect workspace boundaries, durable records, publication, recovery and current status. |

## Minimum records

Every reference pins a workspace, record kind, case-sensitive identifier and positive revision. Whole-second UTC timestamps use an explicit Z suffix. An unavailable Boolean stays unknown.

| Record | Minimum content | Check |
| --- | --- | --- |
| Case | Question, target instant or interval, knowledge cutoff, workspace, scope, policy, advisory and requesting role | A replay pins all original revisions. A reconstruction gets a new run ID. |
| Import | Source and batch ID, expected partitions and row identities, extraction point, digest and attempt receipt | Observed rows equal accepted rows plus identical duplicates plus quarantined rows. Missing identities are reported separately. |
| Evidence | Subject, predicate, value, raw locator, lineage, issuer, observation, validity, receipt, approval, expiry and supersession | The same source mirrored by another system still has one lineage. |
| Decision | Subject, interval, A/E/U outcome, reasons, supporting and rejected references, gaps, expiry, prior decision and next proof | A reviewer can follow each service result to the exact copy and evidence. |
| Action | Subject, purpose, occurrence, owner or unassigned state, fallback, priority, start, deadlines, acknowledgements, escalation and closure proof | Completeness of the technical assessment and completion of work are independent. |
| Snapshot | Run ID, revisions, input digests, parent, disposition, audience and validity limit | Every authorized report and export agrees with the same committed decision. |

## Operating boundaries

- **Core.** A modular Python command line would validate UTF-8 JSON locally, apply versioned schemas and semantic checks, then replay the full case using an explicit clock. Immutable input records would support a rebuildable SQLite index. A local HTML brief and canonical JSON would present the same decision.
- **Safe publication.** Stage the full report, validate all references, totals and access rules, then advance one current-version pointer. After a failed refresh, show the older copy as historical. Keep incident routing available independently.
- **Optional assistance.** Use only permitted excerpts from an authorized, current snapshot. A draft may request missing proof with source citations. Limit the lab worker to one attempt and 15 seconds. Discard stale replies. Expire drafts after 15 minutes or earlier on access loss, evidence change or invalidation. Never send a request automatically.
- **Recovery.** Rebuild from permitted retained inputs and compare decisions, clocks and rendered views. If a required source is unavailable, explain the replay limit. A stale export cannot establish current status.

[Decision rules](decision-rules.md) · [Verification plan](verification.md) · [Project overview](../README.md)
