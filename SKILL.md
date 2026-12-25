---
name: documentation-generator
description: >-
  Generates a complete, publication-ready GitHub documentation suite for any
  repository or Agent Skill: English README.md (strictly English, no other
  language examples), Indonesian README.zh-ID.md, optional README.zh-<lang>.md
  translations when requested, plus LICENSE (MIT), CODE_OF_CONDUCT.md,
  CONTRIBUTING.md, and SECURITY.md so all five GitHub repository tabs appear.
  Finishes with ready-to-paste GitHub Description and Topics suggestions. Use
  when the user asks to generate, prepare, or standardize README and GitHub
  repository documentation for publishing.
---

# Documentation Generator

This skill turns any project or Agent Skill directory into a polished, publication-ready GitHub documentation suite modeled on proven open-source patterns stored directly in [`references/github-doc-patterns.md`](./references/github-doc-patterns.md).

## Bundled References & Templates

All required patterns and templates live inside this skill — no external lookup is needed:

- Style & structure guide: [github-doc-patterns.md](./references/github-doc-patterns.md)
- English README template: [readme-template.md](./resources/readme-template.md)
- Indonesian README template: [readme-zh-id-template.md](./resources/readme-zh-id-template.md)
- MIT License template: [license-mit-template.txt](./resources/license-mit-template.txt)
- Code of Conduct template: [code-of-conduct-template.md](./resources/code-of-conduct-template.md)
- Contributing guide template: [contributing-template.md](./resources/contributing-template.md)
- Security policy template: [security-template.md](./resources/security-template.md)

## Required Rules

### 1. Multi-language output rules
- **Always generate `README.md`** as the primary file in **100% English**. Do **not** include usage prompts, table cells, or examples in any other language inside `README.md` (only native language names inside the top language switcher link, such as `Bahasa Indonesia`, are allowed).
- **Always generate `README.zh-ID.md`** as the Indonesian version mirroring `README.md` faithfully.
- **If the user requests additional language(s)**, generate:
  - `README.md` (100% English)
  - `README.zh-ID.md` (Indonesian)
  - `README.zh-<lang>.md` for each additional requested language (for example, `README.zh-JA.md`, `README.zh-FR.md`, `README.zh-ES.md`)
- Update the language switcher in **every** generated README so all language variants cross-link to one another.

### 2. Installation command rule
- For **Agent Skill** repositories (containing `SKILL.md`), **always** use `npx skills add` instead of `git clone`:
  - Workspace / project install:
    ```bash
    npx skills add <username-github>/<repository>
    ```
  - Global install:
    ```bash
    npx skills add <username-github>/<repository> -g
    ```
- For non-skill repositories (apps, libraries, CLIs, services), use the project's actual documented installation command discovered in the repo — never invent commands.

### 3. Five GitHub repository tabs
Generate all five root community health files (unless an equivalent file already exists with custom content — preserve custom existing licenses/policies unless the user explicitly asks to replace them):

| GitHub tab | Filename | Bundled template |
| --- | --- | --- |
| **README** | `README.md` (+ `README.zh-ID.md`, optional `README.zh-<lang>.md`) | `resources/readme-template.md`, `resources/readme-zh-id-template.md` |
| **Code of conduct** | `CODE_OF_CONDUCT.md` | `resources/code-of-conduct-template.md` |
| **Contributing** | `CONTRIBUTING.md` | `resources/contributing-template.md` |
| **MIT license** | `LICENSE` | `resources/license-mit-template.txt` |
| **Security** | `SECURITY.md` | `resources/security-template.md` |

### 4. Grounding & safety rules
- **Inspect first, never invent.** Read the target project's actual files (`SKILL.md`, manifests, docs, source structure, assets, git remote/config) before writing.
- **Never fabricate** emails, URLs, download badges, star counts, or unverified features.
  - For contact channels in `CODE_OF_CONDUCT.md` and `SECURITY.md`, prefer GitHub Private Vulnerability Reporting and a link to the maintainer's GitHub profile unless the user explicitly supplies an email address.
  - Prefer reliable static `img.shields.io` badges before the repo is published.
- **Do not modify application code or core skill logic** when running this documentation skill.
- **Logo detection:** use the logo path provided by the user, or detect an existing asset inside the target root (e.g., `media/`, `assets/`, `public/`, `docs/assets/`). If none exists, omit the `<img>` element cleanly so no broken image link is left behind.
- **Preserve repo-root relative paths.** All paths inside `README*.md`, `CONTRIBUTING.md`, etc. must resolve relative to the target repository root.

## Workflow

1. **Inspect the target project/directory:**
   - Identify the exact target root that will be published to GitHub.
   - Read core files (`SKILL.md`, `package.json` / `Cargo.toml` / `pyproject.toml` / `go.mod`, existing `README.md`, `LICENSE`, templates, docs, and media/logo assets).
   - Detect GitHub `<username-github>` and `<repository>` from user input, git remote, or existing config (use explicit `<username-github>/<repository>` placeholders if not yet known).
   - Detect copyright holder name and year for `LICENSE` (use the current year and provided/verified author name; ask or note placeholder if unknown).
   - Note any existing community files to avoid accidentally overwriting custom licenses or policies.
   - Confirm whether the user asked for any additional languages beyond English + Indonesian.

2. **Load bundled guidance:**
   - Read [github-doc-patterns.md](./references/github-doc-patterns.md).
   - Read each needed template in `./resources/`.

3. **Draft and write the documentation suite in the target root:**
   - `README.md` (100% English — zero non-English examples or headings outside the native language switcher label).
   - `README.zh-ID.md` (Indonesian mirror of `README.md`).
   - `README.zh-<lang>.md` (for each extra language requested by the user, mirroring `README.md`).
   - `LICENSE` (MIT License from `resources/license-mit-template.txt`, unless another existing license must be preserved).
   - `CODE_OF_CONDUCT.md` (from `resources/code-of-conduct-template.md`).
   - `CONTRIBUTING.md` (adapted accurately to the project's actual checks, tests, structure, and translation files).
   - `SECURITY.md` (adapted with a realistic threat model for the project type: e.g., prompt-injection boundaries for Agent Skills/LLM tools, local file/network boundaries for CLIs, auth/data boundaries for web/API projects).

4. **Validate before replying:**
   - [ ] `README.md` is 100% English with zero non-English example prompts, headings, or body text (native language name in the language switcher only).
   - [ ] `README.zh-ID.md` exists and stays aligned with `README.md`.
   - [ ] Every extra requested language has `README.zh-<lang>.md` and is linked from every README's language switcher.
   - [ ] For Agent Skill repos, install instructions use `npx skills add <username-github>/<repository>` and `npx skills add <username-github>/<repository> -g` (not `git clone`).
   - [ ] All 5 GitHub tab files exist at the target root (`README.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `LICENSE`, `SECURITY.md`).
   - [ ] Logo path (if present) exists and resolves relative to the target root; no broken relative links or leftover unintended placeholders.
   - [ ] No fabricated email addresses, unverified claims, or source code edits.

5. **Deliver final reply with GitHub Repository Details suggestions (MANDATORY):**
   After summarizing the created/updated files and any pre-publish reminders (e.g., enabling Private Vulnerability Reporting, confirming repo slug/copyright holder), **always include**:
   - **Description suggestions** (2–3 concise copy-paste options, each well under GitHub's 350-character limit, highlighting the recommended option).
   - **Topics suggestions** (curated lowercase hyphenated tags, ≤ 20 topics total, separated into core and optional tags, accurately reflecting the project — never misleading tags).
