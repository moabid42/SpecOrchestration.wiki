# Verification and recovery

## Verify a trusted checkout

```sh
spor standards check --offline
spor verify .
```

The first command checks registry evidence without writing files or fetching documentation. The second runs the project's native verification entry point. On the toolkit and generated Go project, `sh scripts/verify.sh` runs the native checks directly.

| Symptom | Next step |
| --- | --- |
| Context works but verification reports a changed guide | A lookup checks selected guidance. The [offline check](https://github.com/moabid42/SpecOrchestration/wiki/Architecture#what-can-change-on-disk) validates the whole registry. Inspect the named guide and its history, then reconcile edits through project rules. |
| Unregistered component | Compare the manifest and decisions, run `spor standards discover` and inspect the registry diff. |
| Edited managed block | Compare the marked text with the last reviewed version. Move independent notes outside the markers before updating. |
| Failed formatting check | Run `gofmt -w` on the affected Go files. Review and stage the result. |
| Unexpected context | Supply a narrower path and add `--explain --show-excluded`. |
| Rejected Git subject | Use one imperative Conventional Commit line such as `fix(cli): handle missing arguments`. Omit body, trailers and final punctuation. |

The [engineering workflow](https://github.com/moabid42/SpecOrchestration/blob/main/.github/workflows/verify.yml) runs on pull requests and pushes to `main`. Check the [Actions runs](https://github.com/moabid42/SpecOrchestration/actions) for the actual status. The Verify job also checks proposed commit messages, workflow syntax, secrets and Go vulnerabilities.

## Update and uninstall

From the target repository, preview the integration update before applying it.

```sh
spor update . --dry-run
spor update .
spor skills validate
spor verify .
```

To remove the integration, run `spor uninstall --scope project --dry-run` and inspect the proposed removals. Run `spor uninstall --scope project` to proceed. Application code, project standards and CI remain in the checkout. Spor keeps the commit checker when a GitHub workflow references it.

To remove the CLI, return to the toolkit source checkout and run `./scripts/install.sh uninstall` using the original prefix. To roll back a build, check out a previously reviewed version in a clean checkout and run its installer. Verify with `spor --version` and `spor doctor`.

[Installation](https://github.com/moabid42/SpecOrchestration/wiki/Installation) · [Wiki home](https://github.com/moabid42/SpecOrchestration/wiki/Home)
