# Zero-Day Business Impact Engine

When a vulnerability is disclosed, which services need action, what can be ruled out, and who owes the next piece of evidence? This project proposes an offline assessment that follows a software finding from the deployed copy to the business function that depends on it.

**Status · Design review.** The worked examples use fictional data. There is no executable release, live integration or measured performance result.

## A payroll deadline changes the decision

At 08:18, Operations disables archive import on the payroll recovery worker. That removes a condition required by the advisory. It also disables the function the backup needs to process payroll.

| Question at 08:18 UTC | Decision the evidence supports |
| --- | --- |
| Does the advisory apply now? | Excluded on both known payroll paths. The recovery setting is verified only until 09:00. |
| Is the underlying issue closed? | No. The affected build remains deployed. Operations owns the correction. |
| Can the business rely on the backup? | Readiness is unproven. A full rerun would need to start by 08:30 to meet the fictional 09:15 cutoff. |
| Have customers missed payments? | Unknown. No transaction or reconciliation evidence has been supplied. |

The technical review is due at **09:07**, which is **37 minutes after** the latest modeled start. The service owner needs a continuity decision while the security team still has time on its clock.

**[Read the decision brief and calculation](examples/payroll-brief.md)** · [Check the evidence](examples/payroll.md) · [Challenge a supplier’s assurance](examples/supplier-review.md)

## Where this fits

Assessment starts with a reviewed disclosure, including a local bulletin before a CVE identifier is available. The assessment asks whether its conditions hold for a specific service. Discovery of a new vulnerability, confirmation of exploitation and decisions to switch systems remain outside scope.

An inventory can identify a candidate package. A software bill of materials (SBOM) can describe a build. A supplier can explain its product assessment. To defend a service decision, a reviewer also needs the running build, effective settings, coverage of live and recovery paths, and the limits of each assertion.

The proposed offline **Core** would produce the decision, open questions and work list without a model. An optional AI assistant could draft a request for missing evidence and cite its sources. Whether the assistant is helpful, wrong or offline, the decision and deadlines must stay the same.

## Review the design

| Reader | Question | Start with |
| --- | --- | --- |
| CISO | Which critical function needs a decision, and what harm is known? | [Service brief](examples/payroll-brief.md) |
| Senior manager | How much decision time remains if throughput drops? | [Cutoff calculation](examples/payroll-brief.md#the-decision-window) |
| Program manager | Which owner owes evidence, and what closes each action? | [Work ledger](examples/payroll.md#work-ledger) |
| Domain owner | When can an exclusion be defended or withdrawn? | [Decision rules](docs/decision-rules.md) |
| Technical architect | What happens when inventory, identity or publication fails? | [Architecture](docs/architecture.md) |
| Independent reviewer | Which assumptions come from existing tools, and how could this design fail? | [Research and scope](docs/design-basis.md) · [Verification plan](docs/verification.md) |

The first engineering milestone would replay one disclosure across three deployments and two services. It must reproduce an earlier decision, incorporate a late observation without rewriting history and show how a missing service path can invalidate an exclusion.

[Propose a counterexample](CONTRIBUTING.md) · [Report a sensitive concern](SECURITY.md)
