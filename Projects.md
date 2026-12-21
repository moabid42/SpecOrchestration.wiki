# Set up a project

## Create a Go project

Choose an unused path whose parent exists outside a Git working tree. From the toolkit checkout, use a sibling directory.

```sh
spor bootstrap ../demo --profile go --dry-run
spor bootstrap ../demo --profile go
spor verify ../demo
cd ../demo
NAME=Ada go run .
```

The app prints `Hello, Ada!`. An empty name prints `Hello, world!`. Inspect the changes with `git status --short`. Bootstrap initializes a local Git repository, registers the intended stack before writing the application, and checks the resolved inventory afterwards.

The generated project includes a Go module, a greeting package with tests, a verification script, Codex instructions, hooks and CI templates. A clean checkout can run `sh scripts/verify.sh` independently of the installed CLI.

## Adopt an existing repository

Start at the Git root of a trusted checkout. Review existing edits and hooks first. Keep a backup of local configuration.

```sh
git status --short --branch
spor install --scope project --dry-run
spor install --scope project
spor standards discover
spor standards check --offline
git status --short
spor verify .
```

Inspect the generated files before committing. Verification needs a reviewed `scripts/verify.sh` or a Go module. A pre-existing hook or custom hooks path can block installation. Preserve team settings and reconcile the conflict explicitly.

## Add a Go foundation to a managed repository

**Requires 0.2.1.** Use `scaffold` at a Git root with Spor installed when you want Go tooling and verification without the sample app. Check `spor --help` for the command first. Preview with your chosen module name.

```sh
spor scaffold . --module example.org/invoices --dry-run
```

Inspect the proposed files. A differing target stops setup. To proceed, repeat the same command without `--dry-run` and run `spor verify .`. Keep a clean baseline so you can remove newly added files and restore the previous registry if needed.

## Codex integration

Restart Codex after installing. The adapter manages a marked block in `AGENTS.md` or the existing `AGENTS.override.md`, installs [project skills](https://github.com/moabid42/SpecOrchestration/blob/main/docs/skills.md) under `.agents/skills/` and writes `.engineering/workflow.md`. New clones need `spor install --scope project` to activate local hooks.

To see how a skill uses the CLI, run `spor skills explain spor-implement` and follow the [execution walkthrough](https://github.com/moabid42/SpecOrchestration/wiki/Architecture).

For an unlisted stack, provide reviewed decisions and a POSIX verification script. The [custom adapter guide](https://github.com/moabid42/SpecOrchestration/blob/main/docs/standards.md#new-technologies) explains the minimal setup and its limits.

[Resolve a task](https://github.com/moabid42/SpecOrchestration/wiki/Task-context) · [Wiki home](https://github.com/moabid42/SpecOrchestration/wiki/Home)
