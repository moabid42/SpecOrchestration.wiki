# Install spor from source

Use Git, a POSIX shell and Go 1.26.12 on macOS or Linux. Choose a directory outside an existing Git repository. The installer builds the checked-out source with the Go toolchain pinned in `.go-version`.

```sh
git clone --branch main https://github.com/moabid42/SpecOrchestration.git
cd SpecOrchestration
./scripts/install.sh
export PATH="$HOME/.local/bin:$PATH"
command -v spor
spor --version
spor doctor
```

Check the version and build revision against the checkout. The wiki uses 0.2.x commands. If upgrading from 0.1.x, [replace free-text tasks with actions](https://github.com/moabid42/SpecOrchestration/wiki/Task-context) and [update the project integration](https://github.com/moabid42/SpecOrchestration/wiki/Verification#update-and-uninstall).

The installer places the binary and a SHA-256 receipt in `$HOME/.local/bin`. The PATH change lasts for this shell. If another tool owns the command name, choose a separate prefix.

```sh
PREFIX="$HOME/.local/spor-tools" ./scripts/install.sh
export PATH="$HOME/.local/spor-tools/bin:$PATH"
```

Use the same prefix when upgrading or uninstalling. A missing or mismatched receipt stops replacement. Inspect the existing file before choosing another location.

## What changes on this machine?

Installing the binary leaves your shell startup files and global agent configuration alone. Activate the Codex adapter and Git hooks separately in each [project](https://github.com/moabid42/SpecOrchestration/wiki/Projects). Use `spor doctor` outside any checkout to confirm which binary and prerequisites the shell finds.

[Update or uninstall](https://github.com/moabid42/SpecOrchestration/wiki/Verification#update-and-uninstall) · [Wiki home](https://github.com/moabid42/SpecOrchestration/wiki/Home)
