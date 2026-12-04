# Governance

Last State is an early-stage open-source project. This document describes
current governance honestly; it is not a claim of formal bodies that don't
exist. Org-wide policy lives in this `.github` repository.

## Roles

- **Maintainers:** have merge rights; own review; respond to security reports;
  listed via `CODEOWNERS`. `CODEOWNERS` routes review but does not itself grant
  GitHub permissions; org admins assign access.
- **Contributors:** anyone who opens issues/PRs. No special access required.
- **Org owners / admins:** hold `admin:org`; enable org-wide security toggles,
  rulesets, 2FA, secret scanning; cannot be replaced by repo files. See
  `docs/HUMAN-CHECKLIST.md`.
- **Security contact:** `security@laststate.io`.

## Decision making

- Day-to-day: lazy consensus among maintainers; PR review + `CODEOWNERS`.
- Breaking changes / protocol (LEP) changes: discussion + maintainer approval;
  honestly note in changelog. Versioning per repo.
- Security: security reports take priority; coordinated disclosure per
  `SECURITY.md`.
- Org policy: org admins + maintainers; changes to this `.github` repo via PR.

## `CODEOWNERS`

`.github/CODEOWNERS` defines review routing. Owners must be real users/teams
with write access. No fabricated teams. Org admins should create
`@laststate/maintainers` / `@laststate/security` teams if desired and update
`CODEOWNERS`. Until then, `* @TheusHen` is used (public member) — verify.

## Branch protection / rulesets

Required reviews + status checks + signed commits are enforced at the org
**ruleset** layer where possible; repo files alone cannot. See human checklist.

## License

See `LICENSE`. The `.github` repo itself is CC-BY-4.0; individual repos carry
their own license.
