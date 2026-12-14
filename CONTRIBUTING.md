# Contributing

Thanks for your interest in contributing to skill-eval-action!

## Submitting a pull request

1. [Fork](https://github.com/skill-bench/skill-eval-action/fork) and clone the repository
2. Make your changes
3. Run `uvx ruff@0.15.18 check scripts/` (the version CI pins) and `zizmor action.yml` to lint
4. Push to your fork and [submit a pull request](https://github.com/skill-bench/skill-eval-action/compare)

## Guidelines

- Keep changes focused — one feature or fix per PR
- Update the README if you add or change inputs/outputs
- Pin any new action references to full commit SHAs
- Follow existing code style (Python with type hints, f-strings)

## Releasing

Releases are managed via the `release.yml` workflow:

1. Add the version's entry to `CHANGELOG.md` and merge it to `main`
2. Publish a GitHub Release: `gh release create v1.0.1 --notes-file <notes>` (a pushed tag alone does not trigger the workflow)
3. The workflow moves the `v1` major tag to the new release
4. Edit the release on GitHub and check "Publish to Marketplace"
