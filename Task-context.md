# Resolve task context

From the toolkit checkout, use `--action` in place of the `--task` flag removed in 0.2.0. Run one command per component and action. Give a file path for mixed-language directories. Repeat the command when the task or affected paths change.

```sh
spor context --action test --path src/context_test.go --explain
spor context --action docs --path README.md --show-excluded
spor context --action commit --path . --explain
```

The Go test example selects Go and testing guidance. The documentation example lists excluded metadata without loading unrelated guide bodies. Commit mode summarizes staged changes and selects the commit checklist. Inspect the full patch with `git diff --cached`.

These commands can persist newly discovered standards. For an offline, read-only example, [trace the explanation action](https://github.com/moabid42/SpecOrchestration/wiki/Architecture#follow-one-command). Adding `--explain` alone only changes output.

## Read the trace

| Option | What to look for |
| --- | --- |
| `--explain` | Rule IDs, matched triggers, sources and estimated guidance size |
| `--show-excluded` | IDs and conditions that did not match |
| `--budget 300` | A smaller soft target for the selected guidance |

Estimates use four bytes per token and exclude the host's own prompt. If the total exceeds the budget, split the task and retain binding requirements. A trigger such as `python.tests` requires both Python and testing evidence.

If a guide is missing, compare the reported scope with the target path. The closest directory wins for each discovered topic before Spor tests the trigger. A narrower rule with an unmet trigger hides its parent. Supply missing terms with repeated `--tag` flags, for example `--tag server --tag pagination`.

## Resume work

Check Git status and recent history against the project's checkpoint. Keep the objective, decisions, changed paths and pending checks concise. Re-resolve the current task before editing. The [workflow](https://github.com/moabid42/SpecOrchestration/blob/main/.engineering/workflow.md) describes the test, implementation, review and commit loop.

[Manage standards](https://github.com/moabid42/SpecOrchestration/wiki/Standards) · [Wiki home](https://github.com/moabid42/SpecOrchestration/wiki/Home)
