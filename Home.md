Welcome to the SpecOrchestration wiki!

`spor` is a local CLI for giving coding agents the engineering rules that apply to a particular change. It keeps reviewed guidance in the repository, selects it by task and path, and verifies the result with project checks.

**Start with [Installation](https://github.com/moabid42/SpecOrchestration/wiki/Installation)** for macOS or Linux. This guide covers [v0.1.0](https://github.com/moabid42/SpecOrchestration/tree/v0.1.0), the Go application profile and the Codex integration.

| I want to… | Start here |
| --- | --- |
| Run a working Go example | [Create a project](https://github.com/moabid42/SpecOrchestration/wiki/Projects#create-a-go-project) |
| Use spor in an existing codebase | [Adopt a repository](https://github.com/moabid42/SpecOrchestration/wiki/Projects#adopt-an-existing-repository) |
| See which instructions an agent gets | [Resolve task context](https://github.com/moabid42/SpecOrchestration/wiki/Task-context) |
| Add a rule or undo a change | [Manage standards](https://github.com/moabid42/SpecOrchestration/wiki/Standards) |
| Diagnose a failed check or update | [Verification and recovery](https://github.com/moabid42/SpecOrchestration/wiki/Verification) |

## Try a task

From the toolkit checkout, ask for a review of the CLI and then a README edit.

```sh
spor context --task "review CLI command handling" --path src --explain
spor context --task "edit README wording" --path README.md --explain
```

The first command selects Go formatting, command parsing and code review. The second selects documentation guidance. Both operate on the same repository.

[Source code](https://github.com/moabid42/SpecOrchestration) · [Change history](https://github.com/moabid42/SpecOrchestration/blob/v0.1.0/CHANGELOG.md) · [Local verification record](https://github.com/moabid42/SpecOrchestration/blob/v0.1.0/docs/verification.md)
