# required-workflows

Workflows that a GitHub enterprise ruleset requires on other repositories. They
run in the target repository's context, so the target repos need no copy of them.

This repository is **public** on purpose: GitHub only lets a repository require a
workflow from a repository that is at least as visible, and some of the target
repositories are public. Keep it free of secrets and internal details.

| Workflow | Trigger | Purpose |
|---|---|---|
| `required-pr-title` | PR opened/synchronize/reopened, merge queue | Requires a [Conventional Commits](https://www.conventionalcommits.org/) type in the PR title (`type(scope)!: subject`). Warns when the title has no Jira key or `NOTASK` (set `REQUIRE_TICKET` to `"true"` to enforce it). Exempts Renovate, Dependabot and GitHub Actions PRs, and `[release]` titles. |

## Fixing a failed title check

Rulesets don't start a new run when a PR title is edited. Fix the title, then
click **Re-run jobs** on the failed check: it reads the current title from the API.

## Changing a workflow

Changes here affect every targeted repository at once. Keep the rules lenient
enough for all of them, and leave repository-specific rules (allowed scopes,
required tickets) to each repository's own linter.

The ruleset pins each workflow to a commit SHA. After merging a change, update
the ruleset to the new SHA.
