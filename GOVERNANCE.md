# Governance

## Scope

This document defines the governance model for the ZChat repository (Camfrog Windows automation, standalone GUI/CLI executables, unified Windows client, FastAPI/PostgreSQL control server, and zWorkforce integration boundaries).

## Roles

- **Maintainers**: review changes, protect quality/security, manage releases, and maintain repository controls. The repository owner is `cvsz` (GitHub handle); no individual maintainer names are invented here.
- **Contributors**: propose focused changes through issues and pull requests and follow `CONTRIBUTING.md`.
- **Security contacts**: receive vulnerability reports through the private path defined in `SECURITY.md`.
- **Repository administrators**: maintain branch/ruleset, Actions, security-feature, and emergency-access settings. Administration requires an authenticated GitHub identity with Administration permission.

## Change control

Normal changes flow through pull requests with required checks and review. Before opening or updating a pull request:

1. Keep changes focused and reviewable.
2. Add or update tests for behavior changes.
3. Run the repository's formatting, linting, test, build, and security checks (`make ci`).
4. Update documentation and `CHANGELOG.md` when relevant.
5. Run `make validate-template` when the change affects template structure or documentation.

Required checks must pass on the exact PR head. Do not merge from an older green commit after the PR head changes.

Repository-administration changes require an authenticated admin identity and read-back verification:

```bash
python3 scripts/github_admin.py --repo OWNER/REPOSITORY --branch DEFAULT_BRANCH \
  --required-check "EXACT_CHECK_NAME" --verify
```

Configuration intent alone is not evidence.

## Branch naming

Use concise prefixes such as `feat/`, `fix/`, `docs/`, `chore/`, `refactor/`, `test/`, or `security/`.

## Commit guidance

Prefer Conventional Commits, for example:

- `feat: add project scaffolding`
- `fix: handle empty configuration`
- `security: harden token validation`
- `docs: update deployment guide`

## Pull requests

Pull requests must state scope, tests, security impact, compatibility/migration impact, documentation impact, deployment impact, and rollback. Do not bypass quality or security checks to make a pull request green.

## Security

Do not report exploitable vulnerabilities in public issues. Follow `SECURITY.md`.

Never commit credentials, tokens, private keys, production secrets, sensitive personal data, or realistic sample secrets.

## Evidence and readiness

Governance approval, accepted risk, and production readiness are separate concepts. Accepted risk never converts an unverified readiness gate into `VERIFIED`.

Use the canonical evidence states in `ZEAZ-INTRODUCTION.md`:
- `VERIFIED`: direct, current, environment-appropriate evidence fully supports the claim.
- `PARTIALLY VERIFIED`: direct evidence supports only a proper subset of the claim.
- `UNVERIFIED`: sufficient direct evidence has not been obtained.
- `BLOCKED`: verification cannot be completed because a concrete external prerequisite prevents it.
- `NOT APPLICABLE`: the claim or gate does not apply; record the reason.

A green CI run alone is never sufficient to claim application production readiness.

## Emergency changes

Emergency changes should use the smallest reversible scope, record the reason and operator, preserve security controls where possible, and be reviewed afterward. Do not normalize routine bypass of required checks or protected-branch controls.

## Conflicts of interest

Reviewers should disclose material conflicts and avoid sole approval when independent review is reasonably available.

## Amendments

Governance changes are made by pull request and should explain reason, impact, migration expectations, validation, and rollback.
