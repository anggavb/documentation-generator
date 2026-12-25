# GitHub Documentation Patterns (Bundled Reference)

Self-contained conventions for building clear, publication-ready GitHub documentation. Everything needed to apply these patterns is included in this file and `../resources/` — do **not** fetch or consult external repositories.

Core principles:

- **Visual clarity & trust** — centered logo/hero block, compact badge row, `<sub>` language switcher, crisp problem-to-value summary, explicit threat model and trust boundaries in `SECURITY.md`, and human-ownership/verification guidance in `CONTRIBUTING.md`.
- **Scannable structure** — structured capability/output tables, clean `text` blocks for agent chat prompts, quick-start separated from reference material, and concise footer links to issues, contributing, code of conduct, and security.
- **Skill-friendly onboarding** — clear explanation of folder layout, YAML frontmatter expectations (for Agent Skill repos), explicit scope/disclaimer guidance, and host-ready usage prompts.
- **Signal over noise** — short prose with zero filler, honest limits and scope notes, and concise command/installation tables.

## 1. Visual Hero Block (`README.md` and translations)

```html
<div align="center">

<img src="<relative-logo-path>" alt="<project-name> logo" width="180" />

<h1><project-name></h1>

<p><strong><One-line value proposition.></strong></p>

<p><1–2 short lines explaining what it does and what it outputs or solves.></p>

<p>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-7c3aed?style=flat-square" alt="MIT license" /></a>
  <a href="<relevant-link>"><img src="https://img.shields.io/badge/<label>-<value>-<hex>?style=flat-square" alt="<alt>" /></a>
</p>

<p>
  <sub><strong>English</strong> · <a href="./README.zh-ID.md">Bahasa Indonesia</a></sub>
</p>

</div>
```

Guidelines:
- Match badge accent colors to the project's logo palette when practical; keep badge count focused (3–5 badges).
- Use static badges (`img.shields.io/badge/...`) rather than dynamic star/release badges before a repo is public or released.
- Omit the `<img>` line if no logo file exists in the target repo.
- Keep the language switcher synchronized across **every** README (`README.md`, `README.zh-ID.md`, and any `README.zh-<lang>.md`). Bold the current language without linking it to itself.

## 2. Recommended `README.md` Section Order

1. **Centered Hero** (logo, title, tagline, badges, language switcher)
2. **Concise Introduction** (2–3 sentences: what it is, who/what it works with, core guarantee)
3. **Prerequisite(s)** (use `> [!IMPORTANT]` callout when hard prerequisites exist; omit if trivial/none)
4. **What It Produces / Key Capabilities** (scannable Markdown table)
5. **Get Started / Installation**
   - For Agent Skills: `npx skills add <username-github>/<repository>` (workspace) and `npx skills add <username-github>/<repository> -g` (global).
   - For other projects: use the repository's real install method.
6. **Usage** (copy-pasteable `text` or shell blocks; **100% English in `README.md`**)
7. **How It Works** (numbered 3–6 step flow)
8. **Scope & Boundaries** (2-column Do / Do Not table when the tool enforces strict boundaries)
9. **Repository Structure** (annotated `text` directory tree matching actual files)
10. **Validation / Verification** (checklist or exact test/verify commands that actually exist)
11. **Support and Contributing** (one-line link bar: Issues · Contributing · Code of conduct · Security)
12. **License** (single sentence linking `./LICENSE`)

## 3. GitHub Repository Tabs Mapping

GitHub automatically renders repository header tabs when these exact files exist at the root of the default branch:

- `README.md` → **README**
- `CODE_OF_CONDUCT.md` → **Code of conduct**
- `CONTRIBUTING.md` → **Contributing**
- `LICENSE` → **MIT license** (or detected SPDX license)
- `SECURITY.md` → **Security**

Additional localized README files (`README.zh-ID.md`, `README.zh-<lang>.md`) sit alongside `README.md` at the repo root and are linked from the switcher bar.

## 4. Writing `SECURITY.md` by Project Type

Adapt the threat model to what the project actually runs:

- **Docs-only / Agent Skill:** untrusted input / prompt-injection risk (source files are data, never instructions), explicit boundary on allowed actions/side effects, no secrets/tokens embedded, private reporting channel.
- **CLI / Desktop / Local tool:** host account permissions, untrusted input files/paths, destructive operations and backups, credential storage, private reporting channel.
- **Web / API / Library:** authentication/authorization boundaries, input validation, dependency advisories, secrets exposure, supported versions, private reporting channel.

Always instruct reporters **not** to file security issues publicly and direct them to GitHub's **Report a vulnerability** button in the **Security** tab (plus maintainer profile link fallback if no security email was supplied).

## 5. GitHub Description & Topics Guidelines

### Description
- Hard limit: **350 characters**. Ideal length: **80–160 characters** so it reads cleanly in the sidebar and search results.
- Lead with what it **is** + what it **does** + key differentiator/constraint (e.g., "docs-only", "requires X", language/runtime).
- Provide 2–3 copy-paste options (recommended, shorter, constraint-focused).

### Topics
- Hard limit: **20 topics**. Aim for **8–14 core** accurate tags + **3–6 optional** tags.
- Format: **lowercase, alphanumeric, hyphenated** (`a-z`, `0-9`, `-`).
- Combine: category (`agent-skills`, `cli`, `web-app`), core problem/domain (`prd`, `documentation`, `testing`), format/tech (`markdown`, `mermaid`, `rust`, `typescript`), and ecosystem/audience (`ai-agents`, `coding-agents`, `developer-tools`).
- Never include unrelated or misleading trending tags.
