# Contributing a decision case

The highest-value contribution at this stage is a small case in which the written rules support an unsafe conclusion, leave the accountable team unclear or produce two defensible answers. The project is reviewing the design before implementation.

Use invented data throughout. For anything sensitive, follow the [security policy](SECURITY.md) before opening an issue.

## Show the decision that could go wrong

[Open an issue](https://github.com/Pavankumarhaveli/zero-day-business-impact/issues/new) with a title that names the consequence. For example, **A replacement worker inherits the old worker’s exclusion**.

| Include | Example of useful detail |
| --- | --- |
| Decision and scope | Can Payroll exclude the advisory at 08:25? Which function and release are in scope? |
| Starting evidence | The recovery worker has a verified setting. Give the worker generation, validity interval, source and receipt time. |
| One change | Introduce a new generation under the same service name without a new runtime observation. |
| Expected consequence | State which result should change, which owner needs proof and which deadline survives. Explain why. |
| Unchanged control | A second service using an independent deployment should retain its previous result. |
| Resolution | Identify the observation that would settle the question and a result that would disprove your interpretation. |

A written example is enough. Label an expectation as proposed and identify an actual observation only if you have one. Link to the [decision rule](docs/decision-rules.md) or [scenario ID](docs/verification.md#scenario-coverage) that needs review. Use a source link for claims about an external format or tool.

## Review a change

1. Follow the evidence from the source to the service decision. Check that account, worker generation and time agree.
2. Compare the affected and unaffected cases. Recalculate counts and times without relying on the proposed summary.
3. Check the consequences for existing work. A changed finding may leave a correction, incident or recovery obligation open.
4. If the change affects policy, authority or an accepted expectation, identify the domain reviewer and the prior decisions that need another review. Preserve disagreements and the earlier revision.
5. Preview the Markdown and inspect linked examples. Keep scope, status and limitations consistent between the overview and the detail.

The maintainer reviews repository changes. A merged documentation change does not provide independent domain approval or authorize a release.

[Read the payroll example](examples/payroll.md) · [Review the supplier case](examples/supplier-review.md)
