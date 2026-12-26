# Contributing a counterexample

The most useful contribution is a small fictional case that could change a decision. Read the [decision rules](docs/decision-rules.md) and [data handling guidance](SECURITY.md) first.

## A useful proposal

1. Name one decision and its matching [verification scenario](docs/verification.md).
2. Describe the starting evidence, its scope and when it was available. Give each fictional source a short identifier.
3. Change one fact. Explain the expected effect on the service, next action, owner and clock.
4. Identify a second result that should stay unchanged. Show how valid evidence could resolve the gap.
5. State what you observed separately from what you expect. For a paper exercise, mark execution as pending.

For example, replace a recovery worker while keeping the same service name. Would an observation about the earlier worker still be eligible? Give enough evidence to distinguish the two lifetimes.

## Review standard

Keep proposals small enough to compare with the original rule. Explain how to reverse a change and list the decisions that need another review. Changes to policy, authority or expected results require a separate reviewer. A passing comparison to an incorrect expectation is still a failure.

Use only synthetic inputs. Keep private review answers, logs and generated data outside Git. A concrete design review can proceed before a runnable package exists.
