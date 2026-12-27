# Security and responsible reporting

This public repository contains proposed assessment rules and synthetic banking exercises. It has no supported software release, hosted service or operational incident desk.

## Where to report a concern

| Situation | Reporting route |
| --- | --- |
| A fictional example produces a misleading decision | [Open an issue](https://github.com/Pavankumarhaveli/zero-day-business-impact/issues/new) with invented inputs, the relevant rule and the consequence. The [contribution guide](CONTRIBUTING.md) describes a useful report. |
| A repository file or change may expose sensitive material | Check the repository’s [security area](https://github.com/Pavankumarhaveli/zero-day-business-impact/security) for **Report a vulnerability**. If available, give the affected revision and a minimal private description. |
| A real customer, service or organization may be affected | Contact the affected organization through its authorized incident or disclosure process. Keep operational evidence out of this project. |

If private reporting is unavailable, request a private contact method in an issue without describing the sensitive concern. GitHub documents [the reporting options](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/report-privately). Avoid attaching sensitive evidence even to an initial private report.

## If something sensitive has already been shared

1. Stop further distribution. For an exposed credential, arrange immediate revocation or rotation with the issuer.
2. Notify the responsible security team and contact the repository maintainer privately. Identify the location and approximate time without repeating the material.
3. Coordinate cleanup across history, attachments, caches and forks. Deleting a file from the current branch cannot recall previous copies. See [GitHub’s guidance on sensitive data](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository).

## Boundaries for public contributions

Build examples from scratch. Replacing names in a genuine export can still leave identifying versions, timestamps and service relationships.

- Keep host and tenant identifiers, live inventories, internal SBOMs, credentials, customer records, transaction references, supplier correspondence and review records out of public files.
- Apply the same standard to attachments, screenshots, issue comments, pull requests, commit messages and logs.
- For public incident research, cite the original publication and state its limitations. Keep illustrative walkthroughs separate from documented events.
- Inspect the complete proposed change and its history before publication. Ignore rules cannot sanitize data already tracked by Git.

## Proposed controls for a future implementation

The [architecture](docs/architecture.md) calls for offline assessment, authorization on each view and export, separation of supplier accounts, safe handling of untrusted text, restricted local paths and isolation of optional model outputs. It grants no privilege to change production systems.

The [verification plan](docs/verification.md#additional-checks) describes how those controls would be challenged. Their effectiveness has yet to be demonstrated.
