# Nx migrations

Bundled migrations and package updates are part of the merge cost.

- **Detect:** check every updated package for `migrations.json` in its npm tarball or repository at the target tag, including all grouped packages.
- **Evaluate:** use versions from the MR/PR target and source revisions. Only entries with `version` > installed and <= target count. For `generators`, honor `requires` gates against project versions; for `packageJsonUpdates`, check whether touched packages are installed.
- **Verify:** follow the skill's migration safety rules. If a command is needed, obtain explicit user approval and use an isolated worktree. For example, `pnpm nx migrate <target> --from=<pkg>@<installed>,<pkg2>@<installed>,...` generates a plan, with one `--from` pair per updated package. It may modify files and execute third-party code. Without `--from`, Nx uses the installed version as the range start; if the target is already installed, a plain migration may miss the update range.
- **Report:** state the outcome in the package-checks line and cite evidence, including any command used. If migrations apply, give exact post-merge steps in action-required, including how to generate and run them (e.g. `pnpm nx migrate --run-migrations` when a migrations file exists). Use the report language. If verification is incomplete, including when a necessary isolated or approved check is unavailable, report it as unclear rather than claiming none apply.
