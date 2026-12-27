# What would make a supplier’s “fixed” claim sufficient?

**Decision at 11:00 UTC · Card authorization · Fictional hosted service**

The supplier has released a corrected build. The customer needs to know whether that build serves every authorization request for its account, including traffic routed during maintenance.

A product release notice and a deployment record answer different questions. The distinction matters even when the supplier is entirely correct.

## Define the question before reading the claim

The exercise covers account **C7** in region **East**. Card authorization is critical. The service owner confirms two configured paths for this account, Blue for normal operation and Green for maintenance. Both use the Gate component for authorization. The provider operates both. The customer has no direct host access.

Bulletin **K-4** applies to the fictional Gate component in release **14.1**. Domain review accepts **14.2** as corrected for this specific product and platform. This exercise uses an exact release comparison. No setting or other prerequisite is involved.

| Evidence at 11:00 | What it proves | What it leaves open |
| --- | --- | --- |
| V4 · Authenticated product statement | The supplier identifies 14.2 as fixed for K-4. | Whether the rollout reached both pools. |
| D7 · Supplier support response | The supplier says the customer upgrade is complete and refers to V4. | No pool identities, effective times or independent rollout evidence. A copied reference adds no corroboration. |
| A1 · Accepted independent deployment review | The reviewer ties all active Blue instances serving C7 in East to 14.2 for the assessment period. | Green is outside this review. |
| S7 · Service owner’s routing record | Blue and Green are the complete set of routes for C7, including maintenance. | No evidence of Green’s active release. |

**Decision.** Blue is excluded for K-4. Green is unresolved. The service is unresolved even though its route list is complete. Open one urgent evidence request (P1) for Supplier Assurance at 11:00. Acknowledgement is due by 12:00 and first review by 15:00 under the lab policy. Local release engineering has no deployment to inspect.

## Ask for evidence that can change the answer

> Please confirm which releases could serve account C7 in East through Green at 11:00 UTC, including any workers finishing earlier traffic. Identify the coverage period, any exceptions and the evidence used to verify the rollout. If deployment records cannot be shared, please identify the scope and date of an independent assessment that covers this route.

The reviewer must be authorized for this account and fact. A technical record could be reviewed in place. The exercise does not require the supplier to release other customers’ records or disclose infrastructure identifiers publicly.

## Evaluate three possible replies

Start each variant at 11:00. A1 and S7 remain valid through 11:20, when one of the replies below arrives. Where a review is accepted, it covers all relevant instances and establishes continuity from 11:00 through the current assessment. The live response and the reconstruction are recorded separately.

| Reply | Current decision | Work that follows |
| --- | --- | --- |
| A dashboard repeats D7 without another source. | Green and the service remain unresolved. | Keep the original request and both deadlines. |
| An authorized independent review covers every Green instance and confirms 14.2. | Both routes are excluded for K-4 in the verified period. | Close the evidence request. Reassess on a route, release or validity change. |
| The review verifies one running 14.1 worker on the configured Green path for C7. | The service has an affected path. Blue remains excluded. | Close the proof request. Open an immediate correction (P0) with the accountable supplier service lead at 11:20, due for acknowledgement at 11:35 and review at 12:20. |

None of these replies establishes how many requests were processed by Green or whether a transaction failed. The original 11:00 decision remains intact. If no acceptable evidence can be obtained, record the residual uncertainty for the authorized risk owner. An exception can govern continued use while the technical result stays unresolved.

[How supplier evidence is scoped](../docs/design-basis.md) · [Decision rules](../docs/decision-rules.md) · [Project overview](../README.md)
