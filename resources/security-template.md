# Security Policy

## Supported versions

Security fixes and guidance updates apply to the latest release or revision on the default branch of `<project-name>`.

## Security boundary

<Describe accurately what this project executes, reads, writes, or exposes — for example, for a docs-only Agent Skill note that it ships no executables, scripts, hooks, or network clients.>

### Threat model and responsibilities

- **Untrusted input:** <Specify untrusted inputs — e.g., user-supplied documents, prompt injection, uploaded files, network payloads — and state how the project/agent must treat them as data rather than executable instructions.>
- **Allowed effects & boundaries:** <State what side effects are permitted and which actions/accesses are outside scope.>
- **Data exposure:** Never commit credentials, tokens, private specs, or sensitive personal data to issues or pull requests.

## Reporting a vulnerability

**Please do not report security vulnerabilities through public GitHub issues, discussions, or pull requests.**

Use **Report a vulnerability** in the repository's **Security** tab as the preferred private channel. If private vulnerability reporting is not enabled yet, contact the maintainer privately using the contact details on their [GitHub profile](https://github.com/<username-github>).

When reporting, include:

- The affected file(s), version, or commit
- A clear description of the security boundary violation or vulnerability
- Minimal sanitized reproduction steps
- Potential impact and any suggested mitigation

Remove secrets, private data, and unrelated local paths from logs or examples. The maintainer will review the report, assess scope, and coordinate remediation and disclosure timing with you.
