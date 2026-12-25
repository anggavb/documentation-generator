<div align="center">

<img src="media/Git-Quill.svg" alt="documentation-generator logo" width="180" />

<h1>documentation-generator</h1>

<p><strong>Generate a complete, publication-ready GitHub documentation suite for any repository.</strong></p>

<p>An Agent Skill that writes a strict-English README, an Indonesian translation, optional extra languages,<br />
and every community health file GitHub needs to show all five repository tabs.</p>

<p>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-00c4b9?style=flat-square" alt="MIT license" /></a>
  <a href="./SKILL.md"><img src="https://img.shields.io/badge/format-Agent%20Skill-0097ab?style=flat-square" alt="Agent Skill" /></a>
  <a href="#what-it-produces"><img src="https://img.shields.io/badge/output-5%20GitHub%20tabs-003871?style=flat-square" alt="5 GitHub tabs" /></a>
  <a href="#scope-and-boundaries"><img src="https://img.shields.io/badge/scope-docs%20only-111111?style=flat-square" alt="Docs only" /></a>
</p>

<p>
  <sub><strong>English</strong> · <a href="./README.zh-ID.md">Bahasa Indonesia</a></sub>
</p>

</div>

---

`documentation-generator` is a domain-agnostic Agent Skill that inspects a project or Agent Skill directory and produces a polished GitHub documentation suite grounded in the repository's real files. All patterns and templates are bundled inside the skill, so it never needs to fetch external references, and it never touches application code.

## What it produces

| File | GitHub tab | Description |
| --- | --- | --- |
| `README.md` | **README** | Primary documentation in 100% English: centered hero, badges, language switcher, capabilities, install, usage, scope, structure, and validation |
| `README.zh-ID.md` | — | Faithful Indonesian mirror of `README.md`, always generated |
| `README.zh-<lang>.md` | — | Additional translations, generated only when you request extra languages; every README cross-links to every variant |
| `CODE_OF_CONDUCT.md` | **Code of conduct** | Contributor Covenant v1.4 with a private maintainer contact channel |
| `CONTRIBUTING.md` | **Contributing** | Issue and pull request guidance adapted to the project's actual checks and translation files |
| `LICENSE` | **MIT license** | Standard MIT License text (existing custom licenses are preserved unless you ask to replace them) |
| `SECURITY.md` | **Security** | Threat model tailored to the project type, plus private vulnerability reporting instructions |
| Final reply | Repository details | Ready-to-paste GitHub **Description** options and curated **Topics** |

## Get started

Install with the `skills` CLI (requires Node.js for `npx`).

### Option 1 — Project / workspace install

```bash
npx skills add anggavb/documentation-generator
```

### Option 2 — Global install

```bash
npx skills add anggavb/documentation-generator -g
```

Restart or refresh your agent session so the newly installed skill is discovered.

## Usage

Open the repository you want to document, then ask your agent in chat:

```text
Use documentation-generator to create the GitHub documentation for this repository.
```

```text
Use documentation-generator for this skill and use media/logo.svg as the logo.
```

```text
Use documentation-generator and also add a Japanese translation.
```

Files are written to the root of the target repository. The final reply always ends with GitHub Description and Topics suggestions.

## How it works

1. **Inspect** — reads the target's real files (`SKILL.md`, manifests, existing docs, assets, git remote) to detect the project type, repository slug, copyright holder, and logo.
2. **Load bundled guidance** — reads [`references/github-doc-patterns.md`](./references/github-doc-patterns.md) and the templates in [`resources/`](./resources/).
3. **Write** — generates the README set and the four community health files at the target root.
4. **Validate** — checks language rules, install commands, tab files, relative links, and the absence of fabricated details.
5. **Recommend** — replies with a summary, pre-publish reminders, and GitHub Description and Topics suggestions.

## Key rules

| Rule | Behavior |
| --- | --- |
| **Language** | `README.md` is strictly English with no examples in other languages; only native language names appear in the switcher |
| **Translations** | `README.zh-ID.md` is always created; each extra requested language becomes `README.zh-<lang>.md` |
| **Install commands** | Agent Skill repositories use `npx skills add <username-github>/<repository>` and `npx skills add <username-github>/<repository> -g`; other projects use their real documented install method |
| **Logo** | Uses the logo you provide or an existing asset in `media/`, `assets/`, `public/`, or `docs/assets/`; if none exists, the image is omitted cleanly with no broken link |
| **Existing files** | Custom licenses and policies already in the repository are preserved unless you explicitly ask to replace them |

## Scope and boundaries

| Allowed | Not allowed |
| --- | --- |
| Generating and updating README files and community health files | Modifying application code or core skill logic |
| Adapting `SECURITY.md` and `CONTRIBUTING.md` to the project's real behavior | Fabricating emails, URLs, star counts, download badges, or features |
| Using static `img.shields.io` badges that match the logo palette | Fetching or depending on external repositories for templates |
| Leaving explicit placeholders when a detail is unknown | Inventing install commands for non-skill projects |

## Repository structure

```text
documentation-generator/
├── SKILL.md                              # Core instructions, rules, workflow, and validation checklist
├── references/
│   └── github-doc-patterns.md            # Self-contained style and structure guide
├── resources/
│   ├── readme-template.md                # English README template
│   ├── readme-zh-id-template.md          # Indonesian README template
│   ├── license-mit-template.txt          # MIT License template
│   ├── code-of-conduct-template.md       # Contributor Covenant template
│   ├── contributing-template.md          # Contributing guide template
│   └── security-template.md              # Security policy template
├── media/
│   └── Git-Quill.svg                     # Project logo
├── README.md                             # English documentation (primary)
├── README.zh-ID.md                       # Indonesian documentation
├── CODE_OF_CONDUCT.md                    # Community standards
├── CONTRIBUTING.md                       # Contribution guidelines
├── SECURITY.md                           # Security policy and reporting guidance
└── LICENSE                               # MIT license
```

## Validation checklist

Before replying, the skill verifies that:

- `README.md` is 100% English, apart from native language names in the switcher.
- `README.zh-ID.md` exists and stays aligned with `README.md`.
- Every extra requested language has its own `README.zh-<lang>.md`, linked from every README.
- Agent Skill install instructions use `npx skills add`, not `git clone`.
- All five tab files exist at the target root.
- The logo path, if any, resolves relative to the target root, with no broken links or leftover placeholders.
- No fabricated contact details, unverified claims, or source code edits were introduced.

## Support and contributing

[Report a bug or suggest an improvement](https://github.com/anggavb/documentation-generator/issues) · [Contributing guide](./CONTRIBUTING.md) · [Code of conduct](./CODE_OF_CONDUCT.md) · [Security policy](./SECURITY.md)

## License

`documentation-generator` is [MIT licensed](./LICENSE).
