# Zero-Day Business Impact Engine

A proposed offline assessment framework for tracing a newly disclosed vulnerability from a software component to the business services that depend on it.

**Design review · No executable release.** The repository contains proposed decision rules, worked banking examples and a verification plan. All example inputs are synthetic. The acceptance checks have yet to run.

[Architecture](docs/architecture.md) · [Decision rules](docs/decision-rules.md) · [Banking scenarios](#banking-scenarios) · [Verification](docs/verification.md)

## The problem

A scanner finds a package. A release team says the upgrade is complete. A supplier says its product is unaffected. Each statement may be accurate for a different build, account or point in time.

A security team still has to tell the service owner **which paths are affected, which can be excluded, and where the evidence runs out**. For example, a release can be complete while an older worker finishes requests. Whether those requests still cross the affected code path changes the decision.

## What a decision should contain

| Question | Proposed output |
| --- | --- |
| Where does the advisory apply? | The specific copy, deployed release, operating conditions, service path and time interval. |
| What is the business consequence? | The critical function at risk, its dependencies and any independently observed disruption or customer impact. |
| What is still uncertain? | The missing or conflicting fact, the reason it matters and the evidence that would settle it. |
| Who acts next? | An accountable team or explicit ownership gap, priority, acknowledgement and review times, and closure criteria. |
| Can the decision be defended later? | The original evidence and rule revisions alongside any later reconstruction. |

## How it works

```mermaid
flowchart TD
    A["Reviewed disclosure"] --> D["Evaluate each deployed copy"]
    B["Inventory and build evidence"] --> C["Verify identity and runtime conditions"]
    C --> D
    D --> F["Assess service paths"]
    E["Service map and supplier scope"] --> F
    F --> H["Service brief and accountable work"]
    G["Credible incident signals"] --> H
    G --> I["Independent incident response"]
```

Start with an approved advisory or a local bulletin before a CVE identifier is available. The design combines Tenable-style inventory and software bills of materials (SBOMs) with deployment records, runtime settings, CMDB service maps and supplier statements such as VEX. The [input guide](docs/architecture.md#inputs-and-authority) explains what each source can establish.

One confirmed affected path makes the service **affected**. A service is **excluded** only when every relevant path is accounted for and ruled out for the stated period. Otherwise the result is **unresolved**. An affected path alone establishes neither exploitation nor a failed transaction.

Project inventories and service maps identify candidates. The assessment asks which version actually supported a function at the time in question. [Compare the approach with existing tools and published banking incidents](docs/design-basis.md).

## Banking scenarios

Each exercise isolates a different decision. Start with the first for a complete walkthrough.

| Service | Decision under review |
| --- | --- |
| [Instant payments](examples/instant-payments.md) | Can Operations close a finding while an older worker drains transactions? |
| [Internet and mobile banking](examples/banking-scenarios.md#internet-and-mobile-banking) | Does a shared identity platform expose both channels to the same issue? |
| [Managed file transfer](examples/supplier-review.md) | What does a supplier’s patch establish about earlier access to customer files? |
| [Card authorization](examples/banking-scenarios.md#card-authorization) | Does a regional assurance statement cover the route used during maintenance? |
| [Core banking recovery](examples/banking-scenarios.md#core-banking-recovery) | Can a restored ledger clear its backlog before the posting cutoff? |
| [Shared cloud infrastructure](examples/banking-scenarios.md#shared-cloud-infrastructure) | How should one affected component be counted across several services? |

## Operating modes and safeguards

**Core** would assess local evidence, generate the service brief and maintain the work list without network access or a model. **Optional AI/ML assistance** could draft a cited evidence request after the Core decision is recorded. A reviewer would check its sources. A useful draft, a misleading suggestion and an unavailable model must all leave the same decision, deadlines and work queue intact.

The design separates access to evidence from authority to accept risk, verify a fix or declare recovery. It grants no remediation or external messaging privileges. [Security and reporting](SECURITY.md) covers the public repository.

## Project status

The first proposed milestone is an offline replay across two services. A reviewer should be able to change one fact, explain the changed result and recover the earlier decision. Direct integrations, assisted features and software distribution require separate evaluation.

[Inspect the verification plan](docs/verification.md) · [Propose a counterexample](CONTRIBUTING.md)
