# Manage standards

Run discovery when a framework, runtime, configuration or contract changes. Use the offline check before committing.

```sh
spor standards discover
spor standards check --offline
spor standards show --why go
spor standards refresh --dry-run
```

The last two commands inspect the rationale for the Go rule and preview source updates. For other stacks, use an ID from a [context trace](https://github.com/moabid42/SpecOrchestration/wiki/Task-context#read-the-trace).

The [architecture guide](https://github.com/moabid42/SpecOrchestration/wiki/Architecture#what-can-change-on-disk) explains when a lookup can write files or fetch a document.

## Where the records live

| Under `.engineering/standards/` | Purpose |
| --- | --- |
| `stack.yaml` | Component paths, triggers and versions |
| `index.yaml` | Routing and coverage status |
| `guides/` | Short summaries loaded on demand |
| `sources.lock` | Evidence, review dates and hashes |
| `overrides.yaml` and `rules/` | Explicit policy and versioned wording |
| `history.json` | Applied policy changes and inverse edits |

Pending research means a compatible reference still needs review. Pending requirements block verification. An agent can research a new technology and record an approved reference in a trusted library. The CLI fetches only configured URLs. See the [source review procedure](https://github.com/moabid42/SpecOrchestration/blob/main/docs/standards.md).

## Change a rule during a task

In Codex, invoke `$update-standard` or say “Remember this for this repo.” To preview and apply a project requirement directly, run the following in the [disposable Go example](https://github.com/moabid42/SpecOrchestration/wiki/Projects#create-a-go-project).

```sh
spor standards diff project require --when tests --id whitespace "Exercise a whitespace-only name."
spor standards apply project require --when tests --id whitespace "Exercise a whitespace-only name."
spor context --action test --path internal/greeting/greeting_test.go --explain
spor standards history project
```

Check the matching test and rerun `spor verify .`. Text rules guide the agent. To enforce a specific file's presence, a project can explicitly approve a check such as `--check exists:docs/decision.md`.

To undo the requirement, inspect the history first. Substitute its change ID for `CHANGE_ID` in `spor standards revert project --confirm CHANGE_ID`. Re-run context to verify the result. A conflicting later edit stops the inverse change.

[Task context](https://github.com/moabid42/SpecOrchestration/wiki/Task-context) · [Wiki home](https://github.com/moabid42/SpecOrchestration/wiki/Home)
