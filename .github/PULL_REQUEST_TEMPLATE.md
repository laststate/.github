# Pull Request

## Summary

<!-- What changed and why. Link issue. -->

Closes #

## Type

- [ ] Bug fix
- [ ] Feature
- [ ] Docs
- [ ] CI / security hardening
- [ ] Chore

## Security checklist

- [ ] No secrets, tokens, keys, `.env`, or `.pem` added.
- [ ] No secrets in logs / CI output; nothing printed sensitive.
- [ ] Third-party GitHub Actions pinned to full commit SHA (not `@master`/`@v1`).
- [ ] `permissions` minimal (`read-all` top, least per job); `persist-credentials: false`.
- [ ] No `pull_request_target` on untrusted code; untrusted input quoted; no `curl | sh`.
- [ ] `.github/dependabot.yml` keeps `github-actions` updated.
- [ ] Tests added/updated; CI green; not weakened. SBOM/attestation where released.
- [ ] No known vulnerabilities introduced; `actions/dependency-review-action` passes.

## Vulnerability?

If this relates to a security vulnerability, **stop** and report privately via
`security@laststate.io` / GitHub Private Vulnerability Reporting. See `SECURITY.md`.
