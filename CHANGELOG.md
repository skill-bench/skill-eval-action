# Changelog

## v1.3.2

- PR comment: a failed post or update now logs a `::warning::` with the `gh api` error instead of reporting success; the step still passes, so fork PRs with a read-only token are not failed (#9)
- Upgrade ruff to 0.17.7 and fix its new default-rule findings, no behavior change (#8)
- Docs: README examples use `actions/checkout` v7, contributor docs match the CI ruff pin and the release process (#7)

## v1.3.1

- Bump the pinned claude CLI (`@anthropic-ai/claude-code`) from 2.1.185 to 2.1.346 (#4)
- Bump `actions/setup-node` to v7.2.0, `actions/setup-python` to v7.1.0 and `actions/upload-artifact` to v7.0.2, SHA-pinned (#4)
- Fix the Dependabot config (invalid `cooldown` keys kept it from running) and add the `npm` ecosystem so the claude CLI pin is updated too (#5)

## v1.3.0

- Add `allowed-tools` and `permission-mode` inputs to grant scoped tool permissions to the skill under test, forwarded to `claude --allowedTools` / `--permission-mode`. Fixes skills that diagnose by running read-only commands failing because every tool call was auto-denied (#2)
- Support per-case `allowed_tools` (string or list) and `permission_mode` overrides in eval YAML, validated before any API calls
- Install the claude CLI from a committed lockfile (`package.json` + `package-lock.json`, `npm ci`) instead of an ad-hoc global install, pinning transitive dependencies

## v1.1.0

- Auto-fix YAML plain scalars containing `: ` (colon-space) — no more parse errors for natural-language criteria
- Support `grading.rubric` eval format with `id`, `description`, `weight`, `pass_if` fields (normalized to flat criteria)
- Validate all eval cases (required fields, types) before making any API calls
- Support `.yml` extension alongside `.yaml` for eval files
- Add `scripts/test_validation.py` for local testing without API calls

## v1.0.0

- Initial release
- Discover and execute eval YAML test cases via `claude -p`
- Grade responses against criteria via separate `claude -p` call
- Post results as PR comment (upsert with HTML marker)
- Upload interactive eval-viewer HTML as artifact
- Configurable pass threshold with step failure
- GitHub Actions step summary with results table
