# Contributing to the design

The most useful contribution is a small, reproducible case where two reviewers could reasonably reach different conclusions. A proposed rule, a source correction or a clearer explanation is also welcome.

**Use synthetic data only.** For a concern involving sensitive material, read the [security policy](SECURITY.md) before opening an issue.

## Submit a decision case

[Open an issue](https://github.com/Pavankumarhaveli/zero-day-business-impact/issues/new) with a title that names the decision at risk. For example, **One infrastructure change is counted as three independent fixes**.

Include enough information for another reviewer to reconstruct the case without access to your systems.

| Detail | What to provide |
| --- | --- |
| Decision | Affected function, precise question and the role authorized to answer it |
| Starting evidence | Fictional source IDs, copy or account, deployment generation, scope and relevant times |
| One change | A single new observation, withdrawal, correction, expiry or change of authority |
| Expected effect | Technical verdict, business uncertainty, counts, action owner, priority and deadlines |
| Control | One worker, service or earlier decision that must stay unchanged |
| Recovery | The proof that resolves the uncertainty or reverses the conclusion |

For example, two services use the same gateway. A third service is listed in the catalog but its route is unverified. Add evidence for only that third link. Explain whether the number of affected services changes, whether the platform team has another deployment to correct, and what remains unknown about customer impact.

## Review a proposal

1. Identify the relevant [decision rule](docs/decision-rules.md) and [verification scenario](docs/verification.md#scenario-coverage). Record any disagreement about authority or scope.
2. Check the evidence at the stated cutoff. Do the source, generation, account and effective period match? Recalculate counts and deadlines independently.
3. Follow the consequences into the work list. A new technical result might leave an existing investigation or recovery duty open.
4. Cite primary sources for statements about a tool, standard or published incident. Distinguish the documented fact from the local policy proposed here.
5. Check every affected link, table and example. Mark any unexecuted check as pending.

## What approval means

The maintainer reviews repository changes. Policy and authority changes require a separate reviewer and an account of which prior decisions need reassessment. Retain the original interpretation, the challenge, the resolution and the accepted revision in the appropriate review record.

A documentation merge cannot certify test results, grant independent domain approval or authorize deployment. No software setup is required to review the current examples.

[Project overview](README.md) · [Evidence sources](docs/design-basis.md)
