# Resolve task context

Run one command per component and action. Give a file path for mixed-language directories. Repeat the command when the task or affected paths change.

```sh
spor context --task "write regression test" --path src/context_test.go --explain
spor context --task "edit README wording" --path README.md --show-excluded
spor context --task "commit staged work" --path . --explain
```

The Go test example selects Go and testing guidance. The documentation example lists excluded metadata without loading unrelated guide bodies. Commit mode summarizes staged changes and selects the commit checklist. Inspect the full patch with `git diff --cached`.

## Read the trace

| Option | What to look for |
| --- | --- |
| `--explain` | Rule IDs, matched triggers, sources and estimated guidance size |
| `--show-excluded` | IDs and conditions that did not match |
| `--budget 300` | A smaller soft target for the selected guidance |

Estimates use four bytes per token and exclude the host's own prompt. If the total exceeds the budget, split the task and retain binding requirements. A trigger such as `python.tests` requires both Python and testing evidence.

## Resume work

Check Git status and recent history against the project's checkpoint. Keep the objective, decisions, changed paths and pending checks concise. Re-resolve the current task before editing. The [workflow](https://github.com/moabid42/SpecOrchestration/blob/v0.1.0/.engineering/workflow.md) describes the test, implementation, review and commit loop.

[Manage standards](https://github.com/moabid42/SpecOrchestration/wiki/Standards) · [Wiki home](https://github.com/moabid42/SpecOrchestration/wiki/Home)
