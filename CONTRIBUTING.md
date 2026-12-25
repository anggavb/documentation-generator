# Contributing to `documentation-generator`

Thanks for your interest in improving `documentation-generator`! Focused fixes to instructions, templates, the bundled style guide, and translations are welcome.

## Guiding principles

- **Stay domain-agnostic.** Do not hardcode project names, usernames, repository slugs, or stack-specific terms into `SKILL.md`, `references/`, or `resources/`. Use explicit placeholders such as `<username-github>`, `<repository>`, and `<project-name>`.
- **Stay self-contained.** All patterns and templates must live inside this skill. Do not add instructions that require fetching external repositories.
- **Keep the language rules.** `README.md` must remain 100% English; `README.zh-ID.md` is always generated; extra languages use `README.zh-<lang>.md`.
- **Keep the install rule.** Agent Skill repositories use `npx skills add <username-github>/<repository>` (workspace) and `npx skills add <username-github>/<repository> -g` (global).
- **Keep the safety rules.** Never instruct the agent to fabricate contacts, badges, or features, or to modify application code.
- **Keep everything in sync.** When you change a rule in `SKILL.md`, update the matching template in `resources/`, the guide in `references/github-doc-patterns.md`, and both `README.md` and `README.zh-ID.md`.

## Reporting issues

Open an issue at [GitHub Issues](https://github.com/anggavb/documentation-generator/issues) with a concise summary:

- **Output mismatch:** the agent host you used, the prompt, what was generated, what you expected, and a minimal sanitized excerpt of the target repository.
- **Template or guide suggestion:** the relevant file and section, the gap or confusion, and the proposed change.

Use one issue per underlying problem. Do not report security issues publicly — see [SECURITY.md](./SECURITY.md).

## Pull requests

Every pull request must have a human owner responsible for reviewing the complete diff and every claim, including AI-assisted edits.

Before requesting review:

- Run the skill against at least one sample repository and confirm the validation checklist in `SKILL.md` passes; state honestly what you tested and what you did not.
- Check that all relative links and asset paths (`media/Git-Quill.svg`, `./references/`, `./resources/`, `./README.zh-ID.md`) resolve.
- Remove secrets, private files, and unrelated local paths from examples.
- Keep the diff focused and easy to review.
