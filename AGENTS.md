# new-qqq-application-template

Level: Everything

## Before editing

Read [README.md](README.md), [CONTRIBUTING.md](CONTRIBUTING.md) for setup and conventions on this branch.
For vulnerability reports, follow [SECURITY.md](SECURITY.md).

## Where to work

Key files and directories include `scripts/`, `QUICK_START.md`.
Test scaffolding in a new temporary directory. Keep generated applications out of this repository.

## Checks

Run `./mvnw test` from the Maven project root.
Run `git diff --check` and report failed or skipped checks, including any missing prerequisites.

## Differences

Use the Maven wrapper in this branch so local Maven upgrades cannot change the build.
