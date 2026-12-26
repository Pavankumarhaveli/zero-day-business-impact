# Security and data handling

This repository currently contains a design and fictional exercises. There is no supported software release, hosted assessment service or monitored incident channel here.

## Keep real evidence out of public Git

Use invented products, service names, identifiers, times and observations. Do not paste or attach real inventories, SBOMs, supplier correspondence, incident records, customer data, credentials or screenshots. This applies to commits, issues, pull requests, comments and logs.

Create examples from scratch. Renaming a real host still leaves other potentially identifying details. Ignore rules only reduce accidental staging. Inspect the complete change and its history before publishing.

## Report a concern

For a logic error, share a minimal synthetic counterexample using the [contribution guide](CONTRIBUTING.md). Include the claim that would become unsafe and the single observation that changes it.

For sensitive material, use the repository's private vulnerability reporting option if it is available. Otherwise, ask the maintainer for a private contact channel without describing the sensitive detail publicly. Do not place a secret in the report. If a credential was exposed, revoke it at the issuer and follow the responsible organization's incident process.

## Proposed safety checks

- Treat evidence, embedded text and links as untrusted input. Refuse out-of-workspace paths and unsupported input sizes. Never follow an instruction in an attachment.
- Keep the offline assessment independent of networking and model software. Recheck workspace, account and field access on every view and export.
- Keep restricted values out of errors, caches, reports and drafts. Stop publication when the source, audience or revision cannot be verified.
- Require separate authorization for external communication, operational changes and release. The proposed assessment has no remediation privileges.

These are design requirements. The [verification plan](docs/verification.md) lists the evidence needed before claiming they work.
