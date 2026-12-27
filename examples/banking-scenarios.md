# Banking decision exercises

Four independent exercises test how the [decision rules](../docs/decision-rules.md) behave when the same technical evidence supports different business conclusions. All facts, volumes and deadlines are fictional. Each case starts fresh.

For a full evidence trail, see [instant payments during a rolling upgrade](instant-payments.md) and [managed file transfer after a supplier fix](supplier-review.md).

## Internet and mobile banking

**Does the same sign-in service put both channels in scope?**

A bank uses a shared identity platform. An approved advisory applies to one component of its legacy token exchange. Operations confirms the affected copy and all required settings. The browser channel uses that exchange. The mobile channel is listed against the same platform in the service catalog, but its authentication flow has not been verified.

| Channel | Finding | Accountable next action |
| --- | --- | --- |
| Internet banking | Affected through the confirmed exchange. | Identity Operations owns urgent correction. |
| Mobile banking | Unresolved. Catalog membership alone does not prove use of the affected component. | The mobile service owner must establish which exchange handles sign-in, refresh and fallback. |

**What changes the result?** An approved, complete map and current runtime evidence show that every mobile path uses an independent, unaffected exchange. Mobile can now be excluded for this advisory. Internet banking stays affected. Neither finding establishes account takeover.

## Card authorization

**Does a regional assurance cover maintenance routing?**

The acquirer’s provider states that a vulnerable option is disabled for the primary region. A reviewer verifies the exact release and effective setting there. The routing agreement also permits authorization traffic to move to a second region during maintenance. The statement covers only the first region.

The primary path can be excluded for the stated period. The end-to-end service remains unresolved. **Supplier Assurance** needs evidence for the second region, customer account, active releases and maintenance window. A month without observed failover cannot establish that the route is unavailable.

**What changes the result?** If the reviewer verifies that this account’s configured maintenance path uses the affected function and all advisory conditions hold there, the service has an affected path. To quantify actual impact, Card Operations still needs routing, decline and reversal records. No decline count follows from the technical result.

## Core banking recovery

**Is the ledger ready to close the business day?**

During a declared material outage, the standby database becomes available at 16:10 UTC. A controlled posting test fails. There are 18,000 unposted entries. The fictional cutoff is 16:45. Operations estimates 900 entries per minute once processing resumes, followed by 10 minutes of reconciliation. Assume no new arrivals, retries or overlap.

| Planning question | Calculation | Result |
| --- | --- | --- |
| Time to post the backlog | 18,000 ÷ 900 | 20 minutes |
| Time including reconciliation | 20 + 10 | 30 minutes |
| Latest time posting could begin | 16:45 less 30 minutes | 16:15 |
| Time left to restore processing at 16:10 | 16:15 less 16:10 | 5 minutes |

If the rate falls to 600 per minute, the sequence takes 40 minutes. The latest start moves to 16:05, already five minutes past. These are conditional estimates. A missed cutoff cannot be reported as an observed outcome from this calculation.

**Decision.** Escalate the time constraint immediately to the ledger owner and incident commander. Keep investigation and recovery as separate duties. Require a successful posting test, matched control totals, duplicate checks and authorized acceptance before declaring recovery. The outage warrants action even while its cause is unknown.

## Shared cloud infrastructure

**How many things need fixing when several services depend on the same component?**

A platform team confirms one affected gateway deployment. Two critical services, account balances and payment initiation, use the affected request handler. A third service, transaction search, uses a separate gateway with complete evidence excluding the advisory. Each service’s route inventory is verified.

| Count | Value | Use |
| --- | --- | --- |
| Affected gateway deployments | 1 of 2 | Platform Engineering tracks the original affected deployment once. |
| Affected business services | 2 of 3 | Both service owners need an impact assessment and a service-specific check after the change. |
| Proven customer incidents | Unknown | No event or transaction evidence was supplied. |

One coordinated platform change can address the common component. Track each service’s validation separately. A passing balance inquiry says nothing about payment initiation.

**What changes the result?** Withdraw the verified payment initiation link and leave only a possible relationship. Account balances remains affected. Payment initiation becomes unresolved. Transaction search stays excluded. The count of affected gateways remains one.

[Architecture](../docs/architecture.md) · [Verification](../docs/verification.md) · [Project overview](../README.md)
