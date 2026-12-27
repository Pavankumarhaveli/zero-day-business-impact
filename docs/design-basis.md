# Design rationale and evidence sources

**The decision to test** is whether a service owner can defend an exposure conclusion at a specific time, identify the evidence that could reverse it and give the next action to someone with authority to resolve it.

Existing systems already answer substantial parts of that question. A team with reliable service mappings, deployment records and incident workflows may be able to apply the [decision rules](decision-rules.md) without another application.

## What existing tools contribute

| Source | Documented capability | Question for the assessment |
| --- | --- | --- |
| [Tenable Nessus plugin 20811](https://www.tenable.com/plugins/nessus/20811) | Uses Windows registry entries to identify possible software installations. | Does a verified running copy match this observation? This limitation is specific to the check. |
| [Syft](https://github.com/anchore/syft) and [Grype](https://oss.anchore.com/docs/guides/vulnerability/database/) | Software inventories and matching against a vulnerability database. | Which build was deployed? Was the disclosure in the database available at the decision cutoff? |
| [Dependency-Track](https://docs.dependencytrack.org/usage/impact-analysis/) and its [private vulnerability repository](https://docs.dependencytrack.org/datasources/private-vuln-repo/) | Affected projects, component lookup and internal advisories with version ranges. | Which older or fallback revisions can still serve this function? |
| [ServiceNow Vulnerability Response](https://www.servicenow.com/docs/r/security-management/vulnerability-response/service-mapping-vr.html) | Relates vulnerable items and configuration items to business services. | Is the relationship current? Does it establish relevant use and complete route coverage? |

These are documented capabilities. No live integration or competitive performance test has been conducted. A follow-up question identifies evidence to check in a particular deployment. It is not a claim that a product lacks that capability.

## What public incident records show

The following records establish why two decisions deserve separate treatment. They are independent of the fictional scenarios in this repository. They offer no evidence of adoption, testing or endorsement of this design.

### A supplier’s patch and an earlier data incident

In a [3 July 2023 filing, Item 8.01](https://www.sec.gov/Archives/edgar/data/1265131/000110465923077393/tm2320416d1_8k.htm), Hilltop Holdings reported that a vendor had notified PlainsCapital Bank on 27 June of a zero-day incident involving the vendor’s MOVEit Transfer installation. An unauthorized party likely obtained information concerning nearly all bank customers. The vendor reported patching the vulnerability. Hilltop reported no material interruption to bank operations at that time.

**Design consequence.** Keep current technical exposure, possible prior data access and observed availability as separate decisions. A patch cannot establish which files were accessed earlier. The notification date cannot be taken as the attack date. The filing does not establish that the supplier made a false assurance.

### Failover and transaction recovery

The [ECB’s post-mortem on the 27 February 2025 TARGET incident](https://www.ecb.europa.eu/press/intro/publications/pdf/ecb.miptopical251107.en.pdf#page=2) describes a storage hardware failure. Operators initially deferred failover while considering whether a suspected database issue could also affect the synchronized secondary site. During recovery, [section 4.2.1, pp. 9–10](https://www.ecb.europa.eu/press/intro/publications/pdf/ecb.miptopical251107.en.pdf#page=9) records 11,898 rejected T2 messages after queued instructions arrived before the operating schedule was adjusted.

**Design consequence.** Verify whether fallback paths share the same failure and whether transactions reconcile after service resumes. This is an operational resilience example. It supplies no evidence of a zero-day attack, permanent financial loss or a corresponding number of affected customers.

## Where evidence changes a decision

### Software composition

In the [CycloneDX 1.6 JSON reference](https://cyclonedx.org/docs/1.6/json/), omission from the dependency graph can leave dependencies unknown. An explicitly empty dependency list has a narrower meaning. Composition metadata addresses the completeness of specified relationships.

The proposed assessment keeps a component reference local to its document revision. It requires a verified relationship between document, artifact and deployed instance. To support exclusion by absence, the evidence must cover all relevant layers and runtime additions.

### Supplier scope

The [OpenVEX specification](https://github.com/openvex/spec/blob/main/OPENVEX-SPEC.md) associates product assessments with vulnerabilities. A `not_affected` statement needs a justification or an impact statement.

The lab separately checks customer account, region, operating model, authority, time and coverage. These additional checks are local policy choices. A supplier may issue a valid product statement even when the service’s deployed version remains unknown.

### Decisions and accountability

[CERT/CC’s SSVC](https://github.com/CERTCC/SSVC) illustrates how vulnerability decisions can depend on the stakeholder and the action available to them. This project separates decisions about evidence, service use, remediation, risk acceptance and recovery. The lab’s P0–P2 bands and clocks are its own proposal.

## Banking governance context

| Reference | Design question | Responsibility outside the engine |
| --- | --- | --- |
| [Basel Committee, Operational resilience, 20.19–20.28](https://www.bis.org/committees/bcbs/basel-consolidated-guidelines/module/orr/20) | Which people, systems, routes and third parties support a critical operation? | Validate the dependency map and exercise continuity arrangements. |
| [EU Digital Operational Resilience Act, Articles 8 and 11](https://eur-lex.europa.eu/eli/reg/2022/2554/oj/eng/pdf#page=32) | Can a reviewer trace a critical function to its supporting assets, providers and continuity evidence? | Maintain the institution’s inventory, risk assessment, business impact analysis and continuity plans. |
| [DORA, Articles 17–19](https://eur-lex.europa.eu/eli/reg/2022/2554/oj/eng/pdf#page=40) | Can an incident be recorded independently, with time, service scope and measured effects? | Determine classification, materiality, reporting duties, deadlines and submissions. |
| [UK Financial Conduct Authority, operational resilience observations](https://www.fca.org.uk/firms/operational-resilience/insights-observations) | How much processing and reconciliation remain after restoration? | Establish tolerances and demonstrate recovery under realistic conditions. |

These references have different jurisdictions and purposes. The UK observations provide comparative context. No lab deadline is a regulatory deadline. Neither the design nor a successful exercise would establish institutional compliance.

## When would the approach be worth adopting?

Compare the existing process and the proposed assessment on matched fictional cases. Hold evidence, access, scope, clock and rule revisions constant. Have independent reviewers judge the outcomes before comparing methods.

- Count unsupported exclusions per exclusion issued and unnecessary unresolved decisions per decidable case. Reporting both discourages indiscriminate deferral.
- Count missed urgent duties per required urgent duty, including incidents that survive a technical correction.
- Measure time to a defensible decision through correction and rework. Count decisions arriving after the relevant business checkpoint.
- Reconstruct an earlier decision after new evidence arrives. Check whether the initial conclusion, reason and work history can still be recovered.

Retain raw counts, abstentions and failed trials. Show a missing denominator as unavailable. If existing workflows perform equally well with less effort, keep those workflows. The [verification plan](verification.md) treats optional model assistance as a separate question.

[Project overview](../README.md) · [Architecture](architecture.md)
