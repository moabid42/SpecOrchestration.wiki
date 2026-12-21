# Architecture and execution

Imagine asking Codex to explain a Go test. Codex chooses the file and asks Spor for guidance. Spor returns Go and testing rules plus a checklist for explaining code. Codex reads the implementation and writes the answer.

You can [run the same lookup](https://github.com/moabid42/SpecOrchestration/wiki/Home#try-a-read-only-lookup) without an agent. The local Go program handles one command and exits. Installing it starts no background service and schedules no scans.

## Who does what?

```mermaid
flowchart TD
    Skill["Project skill and instructions"] -->|Guide| Agent["Codex"]
    Agent -->|Action, path and tags| CLI["spor context"]
    Shell["Developer in a shell"] -->|Same flags| CLI
    CLI -->|Scan and resolve| Reg["Registry package"]
    Files["Project files and decisions"] -->|Components and versions| Reg
    Evidence["Standards and evidence"] -->|Reviewed guidance| Reg
    Reg -->|Index and evidence| Select["Select matching rules"]
    CLI -->|Path and tags| Select
    Select --> Result["Guidance for the caller"]
    Bundle["One embedded action checklist"] --> Result
```

A **skill** is a workflow the agent follows. A **rule** is a project or personal instruction that applies when its trigger matches. A **checklist** describes the steps for one action. One skill can ask for different checklists as work moves from diagnosis to tests and documentation.

## Follow one command

```sh
spor context --action explain --path src/context_test.go --tag cli --explain --show-excluded
```

1. The [command dispatcher](https://github.com/moabid42/SpecOrchestration/blob/main/src/main.go) calls `contextCommand`. [`actionTags`](https://github.com/moabid42/SpecOrchestration/blob/main/src/actions.go) combines the requested `explain` and `cli` terms with `go` and `tests` from the filename.
2. [`Scan`](https://github.com/moabid42/SpecOrchestration/blob/main/src/registry/inventory.go) inspects the checkout for languages, versions, contracts and decisions. The [registry](https://github.com/moabid42/SpecOrchestration/wiki/Standards#where-the-records-live) pairs that inventory with reviewed evidence. This action keeps new findings in memory.
3. [`contextRequest.resolve`](https://github.com/moabid42/SpecOrchestration/blob/main/src/context.go) picks the nearest directory for each topic, then checks the trigger. In the toolkit the CLI guide lives under the `src` scope and needs both `go` and `cli`. The docs guide is excluded.
4. Spor checks the selected guide hashes, adds [matching rules](https://github.com/moabid42/SpecOrchestration/blob/main/src/rules.go) and reads the [explanation checklist](https://github.com/moabid42/SpecOrchestration/blob/main/checklists/explanation.md) from the binary. The caller receives the guidance and a [trace](https://github.com/moabid42/SpecOrchestration/wiki/Task-context#read-the-trace).

## What can change on disk?

| Event | What happens |
| --- | --- |
| Install the binary | The installer writes an executable and a checksum receipt under the chosen prefix. |
| Install in a project | Spor records ownership in `.engineering/managed.json`, adds Codex instructions, skills and a workflow, and installs two local Git hooks. |
| Ask for `explain`, `audit` or `brainstorm` context | Spor resolves guidance offline without saving discoveries. Starting with 0.2.1, `product-discovery` also works this way. |
| Ask for other context, even with `--explain` | Spor can update `.engineering/standards/` before it returns guidance. Inspect the diff if a new component appeared. |
| Run `spor standards check --offline` | Spor compares the entire saved registry to the checkout without updating it. |
| Run `spor verify .` | After the offline check passes, Spor executes the project's verification script or Go checks. Review the checkout before trusting its code. |

**Network access.** Discovery can fetch a fixed HTTPS document when a configured `SPOR_LIBRARY` entry has no snapshot. Set `SPOR_OFFLINE=1` to prevent those requests. A discovery dry run previews writes and can still fetch evidence. The setting does not control the agent, Git or tools in project scripts.

## What runs at commit time and in CI?

Git runs the installed [hooks](https://github.com/moabid42/SpecOrchestration/tree/main/templates/hooks) **before** creating the commit. They check staged whitespace, staged Go formatting and the proposed message. They leave the full test suite to verification. A fresh clone needs its own [project install](https://github.com/moabid42/SpecOrchestration/wiki/Projects#adopt-an-existing-repository).

In the toolkit, a pull request or push to `main` can start the [GitHub Actions workflow](https://github.com/moabid42/SpecOrchestration/blob/main/.github/workflows/verify.yml) when enabled. A local commit alone starts no hosted job. See [verification and recovery](https://github.com/moabid42/SpecOrchestration/wiki/Verification) for the checks and common failures.

[Why a local CLI?](https://github.com/moabid42/SpecOrchestration/blob/main/docs/adr/001-local-go-cli.md) · [Why explicit actions?](https://github.com/moabid42/SpecOrchestration/blob/main/docs/adr/002-agent-actions.md) · [Wiki home](https://github.com/moabid42/SpecOrchestration/wiki/Home)
