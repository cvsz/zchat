# Security Policy

## Reporting a vulnerability

Do not disclose exploitable vulnerabilities in public issues, pull requests, discussions, commit messages, logs, or generated evidence bundles.

Use GitHub private vulnerability reporting/security advisories when enabled, or contact the repository maintainer through GitHub.

Include affected versions/commits, reproduction details, impact, prerequisites, and suggested remediation when available.

## Supported versions

This repository is a Windows desktop automation toolset (Camfrog feature apps) plus a local ZChat Control Server. There are no public network services to support; the control server binds to loopback only and is not a production deployment. All credential material must be supplied by the operator locally and never committed.

## Repository security baseline

- `.env` and `.env.enc` are gitignored and never committed. `.env.example` contains safe placeholder names only.
- CI runs `pip-audit` on `requirements-dev.txt` on every push and PR.
- CodeQL and dependency-review workflows run on every push and PR.
- Dependabot is configured for GitHub Actions and Python dependencies.
- Actions permissions follow least privilege; fork PRs cannot access secrets or write tokens.
- Baseline GitHub Actions are pinned to immutable SHAs.
- Secret scanning/push protection should be enabled on the repository where available.

## Credential handling

Never commit Camfrog credentials, session cookies, API keys, machine identifiers, live chat contents, or realistic secrets. The on-disk `.env` is operator-supplied and gitignored. Real credentials must be rotated if they were ever present in a tracked file.

Realistic sample secrets must not appear in documentation, comments, or test fixtures.

## Fail-closed behavior

Security-sensitive paths (Windows foreground/background status submission, emergency stop, Authenticode signing, account/profile changes, clipboard/keyboard/mouse/desktop-focus) must fail closed when configuration is incomplete or verification cannot be completed. A status field update is not a nickname or profile flair update; external success requires a verified provider-specific adapter and observed external state.

## Incident handling

Security incidents affecting the ZChat control plane or Windows automation should preserve evidence and use the smallest safe containment action consistent with the incident-response plan. Do not force-kill arbitrary or unverified processes; F3/F4 worker lifecycle must use validated configuration paths and supervised stop/start.
