# Agent instructions

## GitHub Actions supply-chain policy

- Every action referenced by a workflow under `.github/workflows/` MUST use a
  full 40-character commit SHA, for example:
  `uses: actions/checkout@<40-character-sha> # v5`.
- Floating tags and branch references such as `@main`, `@master`, `@v4`, and
  `@latest` are forbidden.
- Keep a trailing version comment (for example `# v5`) so the pinned commit is
  auditable without replacing the immutable SHA.
- When adding or upgrading an action, resolve the release tag to its full
  commit SHA from the action's canonical GitHub repository and review the
  referenced release before editing the workflow.
- Before opening a pull request, scan all workflow files for `uses:` entries
  and verify that each reference matches `@[0-9a-f]{40}`.
- The `Validate GitHub Action pins` workflow is a merge gate; do not weaken or
  bypass it to accommodate an unpinned action.
