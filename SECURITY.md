# Security policy

## Supported versions

This repository contains a design and synthetic scenarios. There is no supported software release, hosted assessment service or production incident channel. The controls in the [architecture](docs/architecture.md) and [verification plan](docs/verification.md) describe proposed behavior.

## Choose the reporting route

| Concern | Where to take it | What to include |
| --- | --- | --- |
| A fictional example leads to the wrong decision | [Open a public issue](https://github.com/Pavankumarhaveli/zero-day-business-impact/issues/new) | The section, invented input, expected decision and consequence. See [contributing](CONTRIBUTING.md). |
| A disclosure could expose someone’s data, a credential or a sensitive control weakness | Use **Report a vulnerability** in the repository’s [security area](https://github.com/Pavankumarhaveli/zero-day-business-impact/security) if available. | A non-sensitive summary, affected revision and how to contact you privately. Keep private evidence out of the report. |
| A real service is disrupted or an organization may be compromised | Use the affected organization’s authorized incident channel. | Follow its reporting procedures. The project maintainer cannot receive or manage organizational incidents. |

If private reporting is unavailable, open an issue that asks only for a private contact method. Do not identify the sensitive file, system or affected party in that request. GitHub explains [how private reporting works](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/report-privately).

## If sensitive data has already been posted

1. Stop sharing the material. If a credential is exposed, have the issuer revoke or rotate it immediately. Do not wait for a repository response.
2. Notify the responsible security team and reach the maintainer privately. Identify the location and time without copying the material again.
3. Coordinate removal and review other copies, including commit history, attachments, forks and caches. Deleting a file in a later commit cannot recall a prior download. See [GitHub’s sensitive data guidance](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository).

## Public examples

Create inputs from scratch. Keep real inventories, SBOMs, supplier replies, incident reports, customer data, screenshots, reviewer records and credentials out of commits, issues, discussions, pull requests and logs. A renamed host can still reveal a deployment through package versions, locations or timestamps.

Before publishing, inspect the actual diff, attachments and history. Ignore rules are a convenience for local work. They do not sanitize tracked files or previous commits.
