# SpecOrchestration

Spor gives a developer or coding agent the rules for the file and task at hand. A local command selects the guidance. The agent decides how to use it, and the project's own checks verify the work.

[Install Spor](https://github.com/moabid42/SpecOrchestration/wiki/Installation) on macOS or Linux. These examples use the 0.2 command syntax. Run `spor --version` to check your build.

| I want to… | Start here |
| --- | --- |
| Understand what runs, what gets saved and when Spor goes online | [Architecture and execution](https://github.com/moabid42/SpecOrchestration/wiki/Architecture) |
| Run a working Go example | [Create a project](https://github.com/moabid42/SpecOrchestration/wiki/Projects#create-a-go-project) |
| Use Spor in an existing codebase | [Adopt a repository](https://github.com/moabid42/SpecOrchestration/wiki/Projects#adopt-an-existing-repository) |
| Find out why a rule appeared or went missing | [Read a context trace](https://github.com/moabid42/SpecOrchestration/wiki/Task-context) |
| Add a rule or undo a change | [Manage standards](https://github.com/moabid42/SpecOrchestration/wiki/Standards) |
| Diagnose a failed check or update | [Verification and recovery](https://github.com/moabid42/SpecOrchestration/wiki/Verification) |

## Try a read-only lookup

From the toolkit checkout, ask which rules apply when explaining a CLI test.

```sh
spor context --action explain --path src/context_test.go --tag cli --explain
```

Look for CLI parsing, Go formatting and Go testing guidance, followed by one explanation checklist. Remove `--tag cli` and run it again. The parsing guide drops out because its trigger needs both `go` and `cli`.

[Source code](https://github.com/moabid42/SpecOrchestration) · [Change history](https://github.com/moabid42/SpecOrchestration/blob/main/CHANGELOG.md) · [Local verification record](https://github.com/moabid42/SpecOrchestration/blob/main/docs/verification.md)
