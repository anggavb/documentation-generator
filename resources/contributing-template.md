# Contributing to `<project-name>`

Thanks for your interest in improving `<project-name>`! Focused bug fixes, documentation updates, tests, and translation improvements are welcome.

## Guiding principles

- Keep changes focused on one clear problem and justify any new complexity.
- Preserve the project's documented conventions, boundaries, and compatibility guarantees.
- Keep documentation translations aligned: when updating `README.md`, also update `README.zh-ID.md` (and any `README.zh-<lang>.md` files present), or note clearly in your pull request if a translation update is pending.

## Reporting issues

Open an issue at [GitHub Issues](https://github.com/<username-github>/<repository>/issues) with a concise summary:

- **Bug report:** version/commit, environment, actual behavior, expected behavior, and minimal sanitized reproduction steps.
- **Documentation or feature suggestion:** relevant section/file, the problem or gap, and the desired outcome.

Use one issue per underlying problem. Do not report security vulnerabilities in public issues — see [SECURITY.md](./SECURITY.md).

## Pull requests

Every pull request must have a human owner responsible for reviewing the final diff and all verification claims (including AI-assisted edits).

Before requesting review:

- Verify all relevant checks/tests for your change (state honestly what was run and what was not).
- Check that all relative links, code blocks, and asset paths resolve cleanly.
- Remove secrets, private files, or unrelated local paths from examples and logs.
- Keep the diff minimal and easy to review.
