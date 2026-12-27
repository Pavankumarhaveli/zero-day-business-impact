# Where the assessment fits among existing tools and standards

The case for this design depends on one test. **Can a reviewer reconstruct why a specific service was considered affected, excluded or unresolved at a particular time, and identify the evidence that would change that conclusion?**

A team that can already do this from its existing records may need only a review procedure. A separate engine would have to earn its place by improving consistency, reducing time to a defensible decision or preventing a measurable error. None of those benefits has been demonstrated here.

## What existing systems already answer

These sources describe capabilities a team may already have. No integrations have been built or evaluated here.

| Starting point | Evidence a reviewer can use | Follow-up for the service owner |
| --- | --- | --- |
| [Tenable Nessus plugin 20811](https://www.tenable.com/plugins/nessus/20811) | This credentialed Windows check enumerates possible installations using registry entries. | Which running instance, if any, uses that release? Was the required inspection complete? The limitation is specific to this check. |
| [Syft](https://github.com/anchore/syft) and [Grype](https://oss.anchore.com/docs/guides/vulnerability/database/) | An inventory of an image or filesystem and matches against a particular vulnerability database. | Was this artifact deployed? Did the database cover the disclosure at the cutoff? A later database may produce a different result. |
| [Dependency-Track impact analysis](https://docs.dependencytrack.org/usage/impact-analysis/) and [private vulnerabilities](https://docs.dependencytrack.org/datasources/private-vuln-repo/) | Projects using a component, matching vulnerability records and internal advisories with affected version ranges. | Which project revisions still serve the function? An older recovery deployment can matter after the current release changes. |
| [ServiceNow Vulnerability Response service mapping](https://www.servicenow.com/docs/r/security-management/vulnerability-response/service-mapping-vr.html) | Relationships between vulnerable items, configuration items and business services. | When was the mapping refreshed? Does it cover the relevant function and all routes that can serve it? |

Pre-CVE identifiers, component search and service mapping all have precedents. The proposed unit of review is a **service path during a defined period**. The [payroll ledger](../examples/payroll.md) shows exactly which additional facts change a decision. There is no claim that another platform cannot represent them.

## Two standards that change the evidence test

### What does a missing dependency entry mean?

The [CycloneDX 1.6 JSON reference](https://cyclonedx.org/docs/1.6/json/) treats the dependency graph and composition coverage separately. A component missing from the graph can have unknown dependencies. A component explicitly listed with no direct dependencies supplies a narrower assertion. A composition describes the completeness of the specified relationships.

**Project rule.** Resolve component references inside their own document revision. Obtain evidence for the relevant layers, platform and runtime additions before excluding a copy by absence. A document identifier alone cannot identify the deployed build. The initial adapter proposal is deliberately narrower than full CycloneDX support.

### What does a supplier’s assessment cover?

Vulnerability Exploitability eXchange (VEX) lets a supplier communicate its assessment of a vulnerability in a product. The [OpenVEX specification](https://github.com/openvex/spec/blob/main/OPENVEX-SPEC.md) associates statements with products and vulnerabilities. Its `not_affected` status needs a justification or impact statement. A statement about one product can be valid while the version in use remains unknown.

**Project rule.** Retain the original issuer, product, status, reason and time. Evaluate account, region, operating model, coverage, authority and expiry as additional local evidence. These are assessment requirements for the exercise. They are not all mandatory fields in OpenVEX. See the [hosted service challenge](../examples/supplier-review.md).

## Why the continuity decision belongs beside the technical result

| Source | What it contributes | Design consequence | What still needs independent evidence |
| --- | --- | --- | --- |
| [Basel Committee, Operational resilience, ORR 20.19–20.28](https://www.bis.org/committees/bcbs/basel-consolidated-guidelines/module/orr/20) | Testing disruption scenarios and mapping dependencies of critical operations | Include fallback, third parties and the people who can authorize decisions. | Whether the dependency map is complete and the recovery path works under stress. |
| [EU Digital Operational Resilience Act (DORA), Articles 8 and 11](https://eur-lex.europa.eu/eli/reg/2022/2554/oj/eng/pdf#page=32) | Identification of functions, supporting assets and third-party dependencies, alongside continuity planning and business impact analysis | Show scope, key dependencies and the consequence of a control that removes a required capability. | The institution’s own impact analysis, continuity tests and control ownership. |
| [DORA, Articles 17–19](https://eur-lex.europa.eu/eli/reg/2022/2554/oj/eng/pdf#page=40) | Incident handling, classification and reporting are distinct responsibilities. | Record confirmed events and observed effects independently of software applicability. | Classification, materiality, reportability, deadlines and submissions belong with the authorized institution. |
| [UK Financial Conduct Authority, operational resilience observations](https://www.fca.org.uk/firms/operational-resilience/insights-observations) | A restored system can still leave processing outstanding. The regulator distinguishes time to recover from the wider impact on service users. | Include backlog processing and reconciliation when estimating the latest feasible start. | Actual throughput, constraints, acceptable disruption and customer outcomes. |

The UK observations are a comparative example. The sources do not prescribe this project’s verdicts, priority bands or clock values. A completed assessment would provide evidence for review. It would not establish legal compliance.

## How to challenge the value proposition

Give reviewers the same synthetic disclosure, evidence revisions, permissions and clock. Compare their existing process with the proposed method. Count the following against independently reviewed answers.

- **Unsupported exclusions** per exclusion issued. Track unresolved answers on decidable cases separately so that refusing every decision cannot look successful.
- **Missed urgent duties** per required urgent duty. Count a missed investigation even when the service verdict is correct.
- **Time to a defensible decision**, including evidence requests, correction and rework. Record how many decisions arrive after the business checkpoint.
- **Reproducibility**, including whether another reviewer can recover the original conclusion after a correction arrives.

Report raw counts, missing data and failed trials. Where the existing process is equally reliable and faster, retain it. Optional model assistance has its own [evaluation criteria](verification.md#optional-assistance).

[Architecture](architecture.md) · [Decision rules](decision-rules.md) · [Project overview](../README.md)
