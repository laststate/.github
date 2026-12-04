# Security Report — `laststate/.github` org repo

- **Generated:** 2026-12-03 (local run; nothing pushed)
- **Repo:** `github.com/laststate/.github`, `main`, local branch `security-max`
- **Workspace:** `C:\Users\USER\AppData\Local\Temp\opencode\security-scorecard\work\dotgithub`
- **Tool:** OpenSSF Scorecard `v5.7.0`, `scorecard --local`
- **Authority:** local only. **No push, no PR, no org-admin.** No token printed. No fabricated data.
- **Machine-readable:** `SECURITY-REPORT.json`; raw scorecard `after.json`/`loop.json`
  (local, not in repo). Repo outputs committed locally only on `security-max`.

## Executive summary

This is a **no-code org `.github` repository** (`profile/README`, `assets`,
`LICENSE`, plus org-wide security files). Repo-side OpenSSF Scorecard controls
were missing at baseline and have been added, **pinned**, and verified with
`scorecard --local`. Org-admin / repo-host / activity controls **cannot** be
satisfied by repo files and are reported honestly as **gated**, not claimed.

- **Given baseline note:** `score=2.8` (your note). Not independently reproduced
  here: that likely is the **full remote** Scorecard including repo-host checks
  (`Branch-Protection`, `Code-Review`, `Contributors`, `Maintained`,
  `Signed-Releases`, `CI-Tests`, `CII-Best-Practices`, `SBOM`, `Webhook`, …)
  and org-level state; no org-admin and no `GITHUB_TOKEN` org scope used.
- **Local `scorecard --local` baseline (scorecard v5.7.0, Windows):** **4.3**
  file-based checks before changes. (On Windows, stock scorecard v5.7.0
  `localdir` returns `\` paths and misses `.github/workflows`; a **local,
  unpushed** scorecard build with `filepath.ToSlash` was used to measure
  accurately. No scoring logic changed. See Methodology.)
- **Local `scorecard --local` after changes:** **9.2**. Re-run loop stable.
- **Remaining non-10:** `Fuzzing` 0 (no code to fuzz; honest N/A-ish),
  `License` 9 (`CC-BY-4.0` content license; existing `LICENSE` unchanged;
  not OSI-software), `Packaging` -1/N/A (no package published; honest).
- **`Maintained` cannot be forced.** Requires recent activity, not archived,
  responsive. Not a dropped file. Honest N/A; see `docs/HUMAN-CHECKLIST.md`.
- **Gated human/org-admin items** (2FA, org rulesets, secret scanning + push
  protection org toggle, `read:org→admin`, bestpractices.dev org submit,
  MX `security@laststate.io`, `security.txt` served, GitHub Sponsors/FUNDING,
  published Scorecard, required workflows, signed releases, `Maintained`, …)
  are **not** claimed. See `docs/HUMAN-CHECKLIST.md`.

## Scorecard `--local` results (after, loop-stable)

| Score | Check | Reason |
|------:|-------|--------|
| 10 | Binary-Artifacts | no binaries found in the repo |
| 10 | Dangerous-Workflow | no dangerous workflow patterns detected |
| 10 | Dependency-Update-Tool | update tool detected (`.github/dependabot.yml`) |
| 0 | Fuzzing | project is not fuzzed (no code; honest) |
| 9 | License | license file detected (`CC-BY-4.0`; unchanged) |
| -1 | Packaging | packaging workflow not detected (no package; honest N/A) |
| 10 | Pinned-Dependencies | all dependencies are pinned (full commit SHA) |
| 10 | SAST | SAST tool detected: CodeQL |
| 10 | Security-Policy | security policy file detected (`SECURITY.md`) |
| 10 | Token-Permissions | workflow tokens least privilege |
| 10 | Vulnerabilities | 0 existing vulnerabilities detected |

`--local` runs **only file-based checks**; repo-host checks are **skipped**
(hence not in table). On the full remote scanner these apply (gated):
`Branch-Protection`, `CI-Tests`, `CII-Best-Practices`, `Code-Review`,
`Contributors`, `Maintained`, `Signed-Releases`, `Webhook`, `SBOM`,
`CII-Best-Practices`, `Packaging`, `Funding` (where applicable). Not claimed.

## Methodology / honesty

- **No fabrication.** Real values only. Pinned action SHAs were fetched via
  `gh api repos/<owner>/<repo>/commits/<tag>` at run time; tags in comments.
  No invented teams (`CODEOWNERS` uses verified public member `@TheusHen`;
  `@laststate/maintainers`/`@laststate/security` in `templates/` are marked
  **verify**; org `@laststate` is not a valid CODEOWNERS owner). `FUNDING`
  does not create a sponsor account. `security@laststate.io` requires working
  MX/DNS (human). `security.txt` `Canonical`/site serving needs verification.
  No fabricated score, badge ID, or "done."
- **Scorecard `--local` loop.** Ran `scorecard --local=<repo> --format=json`,
  applied repo-side changes, re-ran until loop-stable at **9.2**. `Fuzzing`,
  `Packaging`, `License`, repo-host checks not gamed. No check disabled, no
  test weakened, no workflow `continue-on-error`, no `@master`, no unpinned
  third-party action, no `pull_request_target`, no `write-all`.
- **Windows note.** Stock scorecard v5.7.0 `localdir.listFiles` returns
  `os.PathSeparator` (`\`) but checks match `.github/workflows/` `/`. On
  Windows stock `--local` under-reports (`Dangerous-Workflow`,
  `Token-Permissions`, `Pinned-Dependencies`, `Dependency-Update-Tool`, `SAST`
  miss). A **local unpushed** scorecard copy adding `filepath.ToSlash` in
  `clients/localdir/trimPrefix` was built and used. Not part of this repo.
  On Linux/macOS stock `scorecard --local` should report the same 9.2.
- **Nothing pushed.** `git commit` on local `security-max` only for local
  Scorecard scanning; no `git push`, no PR, no org-admin. `SECURITY-REPORT.*`
  local. No token output. `read:org→admin` not assumed.

## Repo-side changes applied (this `.github` repo)

Org-wide defaults (root/`.github` in `.github` repo; used by repos lacking own):

- **Org-wide `SECURITY.md`** (root) — reporting, supported versions, disclosure,
  `security@laststate.io`, GitHub Private Vulnerability Reporting, safe harbor,
  links. Org-wide default. `templates/SECURITY.md`.
- **`CODE_OF_CONDUCT.md`**, **`CONTRIBUTING.md`**, **`SUPPORT.md`**,
  **`GOVERNANCE.md`**. Org-wide defaults.
- **`security.txt`** + **`.well-known/security.txt`** (RFC 9116): `Contact
  mailto:security@laststate.io`, `Expires`, `Policy`, `Preferred-Languages`,
  `Canonical`. `templates/security.txt`. **MX/DNS + serving gated.**
- **`.github/CODEOWNERS`** — `* @TheusHen`, security areas, no fabricated
  teams. `templates/CODEOWNERS`.
- **`.github/FUNDING.yml`** (`github: [laststate]`) + `templates/FUNDING.yml`.
  **GitHub Sponsors enablement gated.**
- **`.github/dependabot.yml`** — `github-actions`, weekly, grouped. +
  `templates/dependabot.yml`. → `Dependency-Update-Tool` 10.
- **`.github/PULL_REQUEST_TEMPLATE.md`**, **`.github/ISSUE_TEMPLATE/`** with
  `config.yml` (no blank issues; security contact link; private reporting) +
  `bug.yml`.
- **`profile/README.md`** — added org **Security** section; links `SECURITY.md`,
  `security@laststate.io`, `security.txt`, hardening, human checklist. No
  secrets. (`profile/README`.)
- **Org policy docs:** `docs/SECURITY-POLICY.md`, `docs/HUMAN-CHECKLIST.md`,
  `GOVERNANCE.md`, `docs/`. 
- **`SECURITY-REPORT.md`** + **`SECURITY-REPORT.json`**.

### Pinned default workflows — `.github/workflows` (all `uses` pinned by full commit SHA; no secrets; minimal `permissions`; `persist-credentials: false`)

- **`scorecard.yml`** — `ossf/scorecard-action@23f22cd43608bae7a1f1fa2603d7314dee9538a5`
  (v2.6.0); `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1` (v7.0.1);
  `github/codeql-action/upload-sarif@915412ff23e8b7659517e607487dbeae018f2934`
  (v4.39.5); `permissions: read-all` + job least privilege; `id-token: write`;
  `publish_results: false` (**publish gated**); `GITHUB_TOKEN` not persisted;
  token not printed. → `Token-Permissions`, `Dangerous-Workflow`,
  `Pinned-Dependencies`, SARIF.
- **`codeql.yml`** — `github/codeql-action/init|analyze@915412ff23e8b7659517e607487dbeae018f2934`
  (v4.39.5); checkout pinned; `permissions: {}` + `security-events: write`,
  `actions: read`, `contents: read`; no secrets. **No source in `.github`;
  template + org required workflow gated.** → `SAST` 10.
- **`sbom.yml`** — `anchore/sbom-action@dfcb83b97731532d72be422cbc51ee64adb6fd56`
  (v0.24.4); `actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9`
  (v7.0.2); `actions/attest-sbom@c604332985a26aa8cf1bdc465b92731239ec6b9e`
  (v4.1.0); `id-token: write`, `attestations: write`. SPDX JSON. **No artifact
  in no-code repo; template.**
- **`slsa.yml`** — `actions/attest-build-provenance@4d101475d8b20a2381f78447822ac1eab6504dd8`
  (v4.2.2); `id-token: write`, `attestations: write`. **`subject-path` must be
  real artifacts; no artifact in no-code repo; template.** Signed-releases
  gated. 
- **`dependency-review.yml`** — `actions/dependency-review-action@bbc44d14a204704ccc493733616cd1e93a0321ec`
  (v5.0.1); `fail-on-severity: high`; `contents: read`. 

### Org starter workflows — `workflow-templates/` (org-wide, pinned)

- `scorecard` (ossf/scorecard-action), `codeql`, `permissions` (read-all +
  least + `persist-credentials:false`), `sbom-slsa`, `dependency-review`, each
  `.properties.json`. **`permissions`**, **`dependabot`** (`templates/dependabot.yml`
  + `.github/dependabot.yml`), **`ossf/scorecard-action`**, **CodeQL**,
  **SBOM/SLSA**. 
- **Copy-paste templates:** `templates/dependabot.yml`, `templates/SECURITY.md`,
  `templates/CODEOWNERS`, `templates/FUNDING.yml`, `templates/security.txt`. 

## What helps ALL repos vs what is GATED

### Helps all repos (org `.github`, repo-side; no per-repo work)

**Org-wide defaults** in `laststate/.github` apply to any org repo without its
own: `SECURITY.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SUPPORT.md`,
`.github/FUNDING.yml`, `.github/CODEOWNERS`, `.github/PULL_REQUEST_TEMPLATE.md`,
`.github/ISSUE_TEMPLATE`, `workflow-templates/`. `docs/` org policy.
`templates/`. `profile/README`. `security.txt`. `.well-known/security.txt`.
**`LICENSE`** (this repo CC-BY; per-repo own license unaffected). 

**Pinned workflow templates** ready to copy / org required workflows:
Scorecard, CodeQL, permissions, dependabot, SBOM+SLSA, dependency-review. 

**Repo-side Scorecard already satisfied here:** `Security-Policy`,
`Dangerous-Workflow`, `Token-Permissions`, `Pinned-Dependencies`,
`Dependency-Update-Tool`, `SAST`, `Binary-Artifacts`, `Vulnerabilities`,
`License`. 

### GATED — human / org-admin / repo-state / activity; NOT repo-side; NOT claimed

See `docs/HUMAN-CHECKLIST.md`. Includes:

- **Org 2FA** required for all members. 
- **Org rulesets / branch protection**: require PR + approvals + `CODEOWNERS`
  review + status checks + signed commits + no force-push + no deletions + no
  bypass; default `GITHUB_TOKEN` read-only; no Actions create/approve PR. →
  `Branch-Protection`, `Code-Review`, `CI-Tests`. 
- **Org secret scanning + push protection org toggle** + custom patterns +
  validity; no secrets; rotate leaked. 
- **`read:org` → `admin:org`.** Current `read:org` insufficient; human org
  owner. Token silent. 
- **Org required workflows** from `workflow-templates`. 
- **bestpractices.dev org submit** → `CII-Best-Practices`; real badge; no
  fabricated. 
- **MX `security@laststate.io` / `laststate.io` DNS** + SPF/DKIM/DMARC + verify
  mailbox. **`security.txt` served** at `laststate.io/.well-known/security.txt`
  + `Canonical`; yearly `Expires`. `laststate.io` verify. 
- **`Maintained` cannot be forced.** Activity + not archived + responsive. 
  N/A honest. 
- **`Fuzzing`**: no code in `.github`; no fuzzing; honest. 
- **`Packaging`**: no package published; N/A. 
- **`Signed-Releases` + SLSA**: sign + attest + verify; org/release. 
- **`Contributors`**, **`Webhook`**, **`SBOM`**, **`CI-Tests`**, 
  **`CII-Best-Practices`**: repo/org state. 
- **GitHub Security Advisories + private reporting** per repo. 
- **GitHub Sponsors / FUNDING**: enable org sponsors; `.github/FUNDING.yml`
  doesn't create. 
- **`CODEOWNERS` real teams** + write access. 
- **publish Scorecard results** `publish_results:true` + `id-token` + org. 
- **Nothing pushed.** 

## `Maintained` / N/A honesty

`Maintained` cannot be forced; not claimed. `Fuzzing`, `Packaging`, repo-host
checks reported N/A/0 honestly. No check disabled, no score inflated, no
fabricated. `score=2.8` note vs local measured `4.3`→`9.2` distinguished. 

## Artifacts

- `SECURITY.md`, `docs/SECURITY-POLICY.md`, `docs/HUMAN-CHECKLIST.md`,
  `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SUPPORT.md`, `GOVERNANCE.md`
- `security.txt`, `.well-known/security.txt`
- `.github/CODEOWNERS`, `.github/FUNDING.yml`, `.github/dependabot.yml`,
  `.github/PULL_REQUEST_TEMPLATE.md`, `.github/ISSUE_TEMPLATE/`
- `.github/workflows/{scorecard,codeql,sbom,slsa,dependency-review}.yml`
- `workflow-templates/*`, `templates/*`, `profile/README.md`
- `SECURITY-REPORT.md`, `SECURITY-REPORT.json`

## Recommended next (human)

1. Review `security-max` diff; do not push unless org admin chooses. 
2. `docs/HUMAN-CHECKLIST.md`. 
3. Run stock `scorecard --local` on Linux + full `scorecard --repo=laststate/.github`
   with proper `GITHUB_TOKEN`/`admin:org` to confirm 9.2 + repo-host. 
4. Commit SHA re-verify periodically (Dependabot `github-actions`). 

No push. No fabrication. 
