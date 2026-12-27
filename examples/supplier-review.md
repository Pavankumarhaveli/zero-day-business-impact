# Managed file transfer after a supplier reports a fix

A bank sends statement files through a provider. The provider says it has patched its platform. The incident lead needs two decisions. **Which routes are exposed now? What do we know about earlier access to customer files?**

This fictional exercise uses one critical managed transfer service, one customer account and two provider-operated routes. All times are UTC on a single day. No supplier or incident described here is real.

## Define what the supplier has asserted

Local bulletin **MFT-6** covers release 7.1.0 of the fictional ParcelLink service. The domain owner accepts release 7.2.0 as corrected for the stated platform. The customer’s service owner verifies that the normal and contingency routes are the complete set for account K8 in region West.

At 10:00 Supplier Assurance receives an authenticated statement that the provider has deployed 7.2.0. Its attached rollout record names only the normal route. The customer cannot inspect the provider’s hosts.

| Evidence | What it supports | Remaining question |
| --- | --- | --- |
| Product advisory | Release 7.2.0 addresses the stated condition. | Which release served K8 and when? |
| Independent deployment review accepted at 10:00 | All normal-route instances for K8 run 7.2.0. | Which instances can serve the contingency route? |
| Supplier support ticket quoting the rollout record | The provider repeats its assurance. | The ticket adds no independent coverage of contingency. |

**At 10:00 the normal route is excluded and the contingency route is unresolved.** The service remains unresolved. Open a P1 evidence request with Supplier Assurance. Acknowledgement is due at 11:00 and review at 14:00. A local server team cannot verify a provider-operated instance.

## Request the evidence that could change the decision

> For account K8 in West, please identify the versions and deployment times for every instance eligible to handle contingency transfers, including workers draining older sessions. State the coverage interval, omitted pools and independent verification available. Please separate current rollout evidence from your review of earlier access, including the period before verified coverage began.

A scoped review in the provider’s environment may supply the evidence. The customer does not need the infrastructure details of other tenants. The reviewer must be authorized to attest to the relevant facts.

## Keep the investigation separate

At 10:05 incident duty first receives and accepts verified evidence of an unauthorized read of a file for K8 at 09:42. No evidence links the read to this advisory. The file’s contents, onward disclosure and customer consequences have not yet been established.

| UTC | Incoming fact | Applicability decision | Work that remains |
| --- | --- | --- | --- |
| 10:05 | The analyst records the access event. | Still unresolved for the contingency route. | Open a P0 investigation. Keep the P1. |
| 10:12 | Incident duty acknowledges the event. | Unchanged. | The 10:20 acknowledgement deadline was met. First review remains due at 11:05. |
| 10:20 | An independent review confirms 7.2.0 on all contingency instances from 10:00 through the current assessment. Normal-route coverage is still valid. | Current service excluded for MFT-6. | Close the P1. The P0 stays open. |

The original 10:00 conclusion remains in the record. The exact installation time is unknown. A reconstruction using the later evidence can exclude both routes at 10:00. That evidence starts **18 minutes after the read**. Applicability at 09:42 remains unresolved.

## What would permit closure?

- **Supplier Assurance** retains the deployment evidence, its period and any exclusions. A change of region, account, route or release requires a fresh review.
- **Incident command** needs the authorized access timeline, file scope and disposition of the investigation. File access alone does not establish the technique used, the number of people affected or financial loss.
- **The business and privacy owners** reconcile transfer records to the file’s contents and affected population. They determine what action or notification is required under the applicable process.

**Counterexample.** Replace the 10:20 review with a screenshot repeating the original ticket. Contingency remains unresolved. Both the original P1 and the independent P0 remain open with their original deadlines.

[Published incident context](../docs/design-basis.md#what-public-incident-records-show) · [Decision rules](../docs/decision-rules.md) · [Project overview](../README.md)
