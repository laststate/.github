# HUMAN CHECKLIST — actions only an org admin / human can do

Repo-side files in this `.github` repo cannot perform these. They are **not**
claimed as done. Nothing here is pushed; work is on local branch
`security-max`. No fabricated data. `Maintained` cannot be forced; N/A honest.

## Token scope

- [ ] **`read:org` → `admin:org`.** Current `gh` token has `read:org` / public
      read but **not** org admin; `gh api orgs/laststate` worked for public
      fields, but org toggles below require `admin:org`. Re-auth with
      `gh auth refresh -h github.com -s admin:org` (and `read:org`). **No token
      is printed; keep tokens silent.** Org-level changes require human org
      owner. `read:org→admin` is a human scope upgrade, not a repo file.

## Org access & people

- [ ] **Org 2FA required.** Org Settings → Security → "Require two-factor
      authentication for all members". Recovery codes for owners. No member
      can be added without 2FA.
- [ ] **Org membership & teams.** Review members; create real teams. `CODEOWNERS`
      uses `@TheusHen` (public member, verified); add `@laststate/maintainers`
      and `@laststate/security` teams and grant write access, then update
      `CODEOWNERS`. Don't leave fabricated teams. (`@laststate` org alone is
      not a valid CODEOWNERS owner.)
- [ ] **Least privilege.** Default repo permission for members = read; no
      "admin for all"; review org owners; review org-level `GITHUB_TOKEN`
      default permissions (read-only); disable "Allow GitHub Actions to create
      and approve pull requests" unless needed.

## Branch protection / rulesets

- [ ] **Org rulesets.** Org Settings → Rules → Rulesets targeting `~ALL`
      (or default branch + release branches). Enforce:
  - require a pull request before merging; ≥1 approving review;
  - **dismiss stale approvals on new commits**; **require review from
    `CODEOWNERS`**;
  - require **status checks** to pass (incl. `Scorecard`, `CodeQL`,
    `Dependency review`, CI); require branch up-to-date;
  - require **signed commits** where policy allows; require linear history;
  - **block force-pushes**; **restrict deletions**; require conversation
    resolution; **no bypass** for admins (or documented break-glass).
- [ ] **Org required workflows.** Add pinned workflows from
      `workflow-templates/` / `.github/workflows/` as org **required workflows**
      so every repo runs Scorecard + CodeQL + Dependency review + SBOM/SLSA.
      (Repo files alone don't auto-apply to other repos; org admin.)
- [ ] `Branch-Protection`, `Code-Review`, `Maintained`, `Signed-Releases`,
      `CI-Tests`, `Contributors`, `CII-Best-Practices`, `Webhook`, `SBOM`
      (repo-state) require GitHub repo/org state + activity, not just files.

## Secret scanning & push protection

- [ ] **Org secret scanning ON** for all repos + `.github`. 
- [ ] **Org push protection ON** (block pushes containing secrets). Don't
      bypass; if bypass needed, audit. Patterns + custom patterns for
      Last State tokens.
- [ ] **Secret scanning non-provider patterns** + **validity checks** if
      available. No secrets in repo/history/logs; rotate any leaked secret.
- [ ] `GITHUB_TOKEN` minimal; no PATs in repo; OIDC (`id-token: write`) for
      cloud; no `persist-credentials`. `Dangerous-Workflow` safe.

## security@ / laststate.io DNS

- [ ] **MX for `security@laststate.io`.** `laststate.io` DNS: MX records to a
      working mail provider; SPF/DKIM/DMARC; verify `security@laststate.io`
      receives. `security.txt` `Contact: mailto:security@laststate.io`.
      `security@laststate.io` is required; do not assume `conduct@` /
      `hello@` exist. (Human DNS; can't verify offline.)
- [ ] **Serve `security.txt`.** For public site, serve RFC 9116 at
      `https://laststate.io/.well-known/security.txt`; set `Canonical`
      accordingly. `.github` repo commits it but GitHub `.github` repo isn't
      `laststate.io`. `Expires` refresh yearly. `Policy` URL valid.
- [ ] **Verify `laststate.io` domain** + `https://github.com/laststate` org
      link; no fabricated domains.

## OpenSSF Best Practices

- [ ] **bestpractices.dev org submit.** Register Last State org + projects on
      `https://www.bestpractices.dev` (OpenSSF Best Practices / CII). Submit
      "Passing" answers; badge. `CII-Best-Practices` Scorecard check needs a
      real badge ID from bestpractices.dev; **cannot** be satisfied by a
      dropped file. No fabricated badge. Human org submit.

## Scorecard publishing & honesty

- [ ] Optionally set `publish_results: true` + `id-token: write` + org setup to
      publish to Scorecard API; currently `publish_results: false`. Local
      `scorecard --local` loop used here; no push.
- [ ] **`Maintained` cannot be forced.** Requires recent commits/activity in
      the last 90 days, not archived, responsive. Keep repos active; don't
      archive. Honest N/A, not claimed. 
- [ ] N/A honesty: `Fuzzing` (no code in `.github`), `Packaging` (no package
      published by this repo), `Contributors`, `SBOM`, `Webhook`, `CI-Tests`,
      etc. as applicable; not counted as pass. No fabricated scores.
- [ ] **Signed releases / SLSA.** Sign releases; `actions/attest-*`; verify
      `Signed-Releases`. Org + release process. 
- [ ] **Vulnerability disclosure + Security Advisories.** Enable GitHub
      Security Advisories per repo; respond; publish. 

## FUNDING

- [ ] **GitHub Sponsors.** Enable GitHub Sponsors for `laststate`, verify
      payout; `.github/FUNDING.yml` (`github: [laststate]`) doesn't create
      account. No fabricated funding channel. 

## profile / org defaults

- [ ] Confirm org-wide defaults pick up `SECURITY.md`, `CODE_OF_CONDUCT.md`,
      `CONTRIBUTING.md`, `SUPPORT.md`, `.github/FUNDING.yml`, `CODEOWNERS`,
      `PULL_REQUEST_TEMPLATE`, `ISSUE_TEMPLATE`, `workflow-templates`. 
- [ ] `profile/README.md` accurate; no secrets. 

## Nothing pushed

- [ ] Nothing pushed. Work on local `security-max`. No `git push`, no PR, no
      org-admin. Review diff before any push. `SECURITY-REPORT.md` /
      `SECURITY-REPORT.json` generated locally. 

## What helps ALL repos vs gated (summary)

**Helps all repos (org `.github`, repo-side):** org-wide `SECURITY.md`;
`CODE_OF_CONDUCT`; `CONTRIBUTING`; `SUPPORT`; `security.txt`; pinned
`workflow-templates` (Scorecard, CodeQL, permissions, SBOM/SLSA, dependency
review); `templates/` (`dependabot.yml`, `SECURITY.md`, `CODEOWNERS`,
`FUNDING.yml`, `security.txt`); `CODEOWNERS`; `FUNDING`; `profile/README`;
org policy docs. **Gated (human/org-admin / repo-state / activity):** items
above. See `SECURITY-REPORT.md`.
