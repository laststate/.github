# Last State Organization Security Policy

This is the organization-level security policy for `github.com/laststate`. The
short, human-facing summary is `SECURITY.md` at the repo root (org-wide
default). This document expands it for maintainers and org admins. It is honest
about what is and is not enforced automatically: many controls require org
admin scope, which is listed in `docs/HUMAN-CHECKLIST.md`, not assumed here.

## 1. Reporting and coordinated disclosure

- Private reports only: `security@laststate.io` or GitHub Private Vulnerability
  Reporting. Never public issues/PRs.
- Coordinated disclosure; reasonable time to fix; credit unless anonymous; no
  bug bounty.
- Security advisories are published per-repo via GitHub Security Advisories
  once a fix is available.

## 2. Supported versions and patching

- Patch latest stable + `main`; pre-release best-effort; EOL not patched.
- Security fixes are prioritized over features. No "Maintained" score can be
  forced by a repo file; an org must keep activity and not archive repos. This
  is inherently partly `Maintained` check + org behavior, not a dropped file.

## 3. Secrets and access

- No secrets in source, history, logs, commits, issues, or CI output. No tokens
  in workflows; use `GITHUB_TOKEN` with minimal `permissions`. Prefer OIDC
  (`id-token: write`) over long-lived cloud secrets.
- Org-level **secret scanning** and **push protection** must be enabled org-wide
  (see human checklist; requires org admin; cannot be set by a repo file).
- Access is least privilege. CI uses minimal `permissions`. `CODEOWNERS`
  routes review. Org membership and team ownership are reviewed periodically.
- `gh` token scope `read:org` is **not** sufficient for org admin; org-level
  toggles need `admin:org`. Required scope upgrade is a human action.

## 4. CI/CD hardening (repo-side defaults provided here)

Default pinned workflows in `.github/workflows/` and org starter workflows in
`workflow-templates/`:

- `ossf/scorecard-action` pinned by full commit SHA; `permissions: read-all`
  top-level + least-privilege job permissions; `persist-credentials: false`.
- CodeQL pinned by full commit SHA; `permissions` minimal.
- SBOM (SPDX/CycloneDX) generated; `actions/attest-sbom`;
  `actions/attest-build-provenance` for SLSA build provenance; pinned.
- Dependabot for `github-actions` (and package ecosystems per repo);
  `.github/dependabot.yml`.
- `actions/dependency-review-action` pinned; fail on high/critical.
- No `pull_request_target` running untrusted code; no untrusted input in `run:`
  without quoting; no `curl | sh`.
- Branch protection / org **rulesets** require reviews + status checks +
  signed commits where possible (human checklist; org admin).

## 5. Org-wide defaults provided by this `.github` repo

Community health files placed here become org-wide defaults for repos lacking
their own:

- `SECURITY.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SUPPORT.md`
- `.github/FUNDING.yml`, `.github/CODEOWNERS`, `.github/PULL_REQUEST_TEMPLATE.md`
- `.github/ISSUE_TEMPLATE/`
- `workflow-templates/` org starter workflows
- `templates/` copy-paste templates (`dependabot.yml`, `SECURITY.md`,
  `CODEOWNERS`, `FUNDING.yml`, `security.txt`, …)

## 6. security.txt

RFC 9116 `security.txt` and `.well-known/security.txt`. `Contact:
mailto:security@laststate.io`, `Policy`, `Expires`, `Preferred-Languages`. For
this `.github` repo it is committed; for the public website `laststate.io` it
must be served at `https://laststate.io/.well-known/security.txt` (human; DNS/
site). `security@laststate.io` requires working MX on `laststate.io` (human).

## 7. Best Practices and badges

- OpenSSF Best Practices (`bestpractices.dev`) "Passing" org submission is a
  human action; cannot be satisfied by a dropped file. See human checklist.
- OpenSSF Scorecard: run `scorecard --local`. Repo-side checks are satisfied
  here; repo-host checks (`Branch-Protection`, `Code-Review`, `Contributors`,
  `Maintained`, `Signed-Releases`, `CI-Tests`, `CII-Best-Practices`, `Webhook`,
  `SBOM` where applicable) require GitHub repo state and/or org admin; see
  human checklist. `Maintained` cannot be forced. N/A is reported honestly,
  not as a pass.

## 8. Vulnerability scanning

- CodeQL SAST; Dependabot; `actions/dependency-review-action`; SBOM +
  attestations. `Vulnerabilities` check: no known open vulnerabilities.
- Container/IaC scanning recommended per repo (e.g. Trivy/Grype) where relevant.

## 9. FUNDING

`.github/FUNDING.yml` enables org funding display. Actual GitHub Sponsors
enablement is a human/org action; this file alone does not create a sponsor
account. No funding channel is fabricated; verify before publishing.

## 10. profile

`profile/README.md` is the public org profile; it links to security policy.
Keep it free of secrets and accurate.

## Honest N/A

Some Scorecard checks cannot be satisfied by repo-side files in this
no-code `.github` org repo or without org admin / repo activity:
`Fuzzing` (no code to fuzz), `Packaging` (no package published),
`Contributors`, `Maintained`, `Code-Review`, `Branch-Protection`,
`Signed-Releases`, `CI-Tests`, `CII-Best-Practices`, `SBOM`, `Webhook`. These
are reported honestly as N/A / not applicable or as gated human actions, never
claimed as satisfied.
