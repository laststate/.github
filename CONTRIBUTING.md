# Contributing to Last State

Thanks for helping improve Last State. This is the org-wide default for
repositories under `github.com/laststate`; individual repositories may add a
more specific `CONTRIBUTING.md`.

## Code of Conduct

All participation is governed by `CODE_OF_CONDUCT.md`. Report concerns to
`security@laststate.io`.

## Reporting security issues

**Do not** open public issues for vulnerabilities. See `SECURITY.md`. Report
privately to `security@laststate.io` or via GitHub Private Vulnerability
Reporting.

## How to contribute

1. **Fork** and branch from `main`. Keep changes focused.
2. **Tests:** add or update tests; run the project's test suite. Evidence that
   it works on real hardware is valued for embedded changes. Don't weaken
   checks to make tests pass.
3. **Commits:** clear messages; sign commits if required by org ruleset (see
   `docs/HUMAN-CHECKLIST.md`). Conventional Commits preferred.
4. **CI must be green.** Do not disable CI, drop coverage, pin to `@master`
   for convenience, or add unpinned third-party actions. Third-party GitHub
   Actions must be pinned to a full commit SHA. Keep `permissions` minimal.
5. **No secrets.** Never commit tokens, keys, or `.env`. Push protection should
   block; don't bypass.
6. **Dependencies:** update via Dependabot; review `actions/dependency-review-action`
   results; add SBOM where released.
7. **Open a Pull Request** with a clear description, linked issue, and test
   evidence. Use `.github/PULL_REQUEST_TEMPLATE.md`. `CODEOWNERS` will route
   review.
8. **Review:** at least one review by a `CODEOWNERS` owner is expected; org
   rulesets enforce where configured.

## Security checklist for contributors

- No `pull_request_target` on untrusted code; quote untrusted input in `run:`;
  no `curl | sh`; `persist-credentials: false`; minimal `permissions`.
- Pin actions by SHA. Keep `.github/dependabot.yml` updating `github-actions`.
- Add `SECURITY.md` in your repo if org-wide default isn't sufficient.
- Report vulnerabilities privately.

## Development Certificate of Origin

By contributing you certify you have the right to submit the work under the
repository's license. Where required by org policy, use `git commit -s`
(Signed-off-by). No CLA is asserted here; human org policy may add one.

## License

Contributions are licensed under the repository's `LICENSE`. The `.github`
org profile repository itself is `CC-BY-4.0`. See `LICENSE`.
