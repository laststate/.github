# Security Policy

This document is the **organization-wide default** security policy for Last
State. It applies to every repository under `github.com/laststate` that does not
ship its own `SECURITY.md`. A repository may add a more specific `SECURITY.md`
in its own root or `.github/` directory; that file then takes precedence for
that repository.

We take the security of Last State and the people who use it seriously. Because
Last State preserves crash evidence, firmware identity, hardware context, and
other diagnostic data from real devices, we treat any vulnerability as a matter
of both software integrity and the safety of operational systems.

## Supported Versions

Security fixes are provided for the latest published stable release and the
current `main` branch of actively maintained repositories. Pre-release versions
(`alpha`, `beta`, `rc`, nightly) receive fixes on a best-effort basis only.
End-of-life versions are not patched. Each repository documents its own
support matrix where it differs from this default.

| Version | Supported |
| ------- | --------- |
| Latest stable release | ✅ |
| Current `main` | ✅ |
| Pre-release / nightly | ⚠️ best-effort |
| Older / end-of-life releases | ❌ |

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues,
pull requests, discussions, or social channels.**

Report suspected vulnerabilities privately via one of:

1. **Email:** `security@laststate.io`
   (plain text is fine; use the PGP key at `.well-known/security.txt` /
   `security.txt` if you need encryption).
2. **GitHub Private Vulnerability Reporting:** open a draft security advisory
   on the affected repository:
   `https://github.com/laststate/<repo>/security/advisories/new`
   (use the **Report a vulnerability** button if available).

Include as much as you can:

- affected repository, component, version, and commit;
- a clear description and impact;
- steps to reproduce or a proof-of-concept;
- any known mitigations or workarounds;
- whether you have disclosed this to anyone else, and when.

We will acknowledge receipt as soon as practical. Our goal is to confirm and
triage within 5 business days and to keep you updated while we work on a fix.
Final timelines depend on severity and complexity; nothing here is a contractual
SLA. We will coordinate a disclosure date with you and credit you by your
preferred name unless you ask to remain anonymous. Please give us a reasonable
opportunity to ship a fix before public disclosure. There is no bug bounty.

## What qualifies

In scope: vulnerabilities in Last State source code, protocol (LEP), Relay,
Trace, Latch, Probe, CI/CD, published artifacts, and the security of default
configuration. Out of scope: issues requiring physical access to a device,
already-public information, third-party services we do not control, and
findings without a plausible security impact. We will not pursue or support
legal action against good-faith research that follows this policy, does not
harm users, and gives us reasonable time to fix. See `docs/SECURITY-POLICY.md`
for the full org policy.

## Contact

- Security email: `security@laststate.io`
- Machine-readable: `security.txt` and `.well-known/security.txt`
  (RFC 9116), `Canonical` at the published location.
- General contact is separate from security reporting; use
  `security@laststate.io` for anything security-sensitive.

Maintainers must keep `security@laststate.io` working (see
`docs/HUMAN-CHECKLIST.md`: MX/DNS for `security@laststate.io` on
`laststate.io`). If email is unavailable, use GitHub Private Vulnerability
Reporting.

## Related org documents

- `CODE_OF_CONDUCT.md`
- `CONTRIBUTING.md`
- `SUPPORT.md`
- `GOVERNANCE.md`
- `docs/SECURITY-POLICY.md`
- `docs/HUMAN-CHECKLIST.md`
