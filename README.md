# Zero-Day Business Impact Engine

**Can we rule out exposure for a critical service, including its recovery path?**

A supplier says its hosted product is unaffected. The primary payroll processor runs a corrected version. The recovery worker runs a different build, and nobody has verified its active settings. Which conclusion can the service owner defend?

[Follow the payroll case](examples/payroll.md) · [Architecture](docs/architecture.md) · [Decision rules](docs/decision-rules.md) · [Verification plan](docs/verification.md)

> **Design preview · Synthetic data only.** This repository contains a proposed offline assessment method and worked examples. The rules are under review. There is no runnable engine or measured test result yet.

## One change that matters

At 08:07, an operator verifies that the recovery worker has archive import enabled. Only that fact changes.

| Question | At 08:00 | At 08:07 |
| --- | --- | --- |
| Primary payroll processor | Excluded by version | Excluded by version |
| Recovery worker | Effective setting unknown | Affected |
| Payroll service | Unresolved | Affected through recovery |
| Next action | Operations verifies the setting | Operations starts urgent correction |
| Independent notices service | Excluded by version | Excluded by version |
| Payment failures or customer harm | No evidence supplied | No evidence supplied |

The recovery path changes the technical decision. Declaring an outage would require separate evidence. The [worked case](examples/payroll.md) shows what happens when a temporary mitigation expires.

## What the design asks of the evidence

- **Identify the running copy.** Match a software bill of materials (SBOM) to a specific deployed artifact. Keep host inventory, bundled libraries and observed worker settings separate.
- **Check the supplier's scope.** Compare the affected product, release, account, region, operating model and validity window with the supplier's statement.
- **Explain the business decision.** Trace the copy to a business function. Show which paths were assessed, what remains unknown, who owns the next action and when it is due.
- **Preserve what was known.** Keep the original assessment when late evidence changes a reconstruction. Count shared exposures once and report service coverage separately.

## Two operating modes

**Core** is designed to assess local evidence without a network, model, provider key or external service. Every required decision and action belongs here.

**Assisted** is optional. A model could draft an evidence request with citations after Core has published a decision. A wrong answer, a timeout or a disconnected provider must leave the decision and work queue unchanged.

## Review the design

| If you want to… | Start here |
| --- | --- |
| Trace a supplier claim to an operational decision | [Payroll evidence and action ledger](examples/payroll.md) |
| Review the inputs, architecture and trust boundaries | [Architecture and evidence contracts](docs/architecture.md) |
| Challenge an exclusion or a deadline | [Decision rules and lab policy](docs/decision-rules.md) |
| Check how the design could fail | [Verification plan](docs/verification.md) |
| Propose a counterexample safely | [Contributing](CONTRIBUTING.md) and [security guidance](SECURITY.md) |

The first implementation milestone is a repeatable offline assessment of three deployments across two services. It must preserve earlier evidence, show incomplete coverage and reproduce the same decisions after a rebuild. Connectors, AI assistance and distribution are separate milestones.
