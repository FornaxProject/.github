# Security Policy

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities across `FornaxProject` repositories (sandbox escapes, privilege escalation, SSRF, IDOR, or token leakage).

Report vulnerabilities privately via GitHub Security Advisories on the affected repository:
- **`agy-tg`:** [FornaxProject/agy-tg/security/advisories/new](https://github.com/FornaxProject/agy-tg/security/advisories/new)

We aim to acknowledge reports within **48 hours** and coordinate disclosure once a fix is verified.

## Security Principles

- **Fail-Closed Access Control:** Unrecognized users cannot interact with agent sessions; guests are restricted to private DM and kernel-isolated namespaces.
- **Secret Hygiene:** Bot tokens, OAuth codes, and invite tokens are redacted from logs and never committed to Git.
- **Verifiable Supply Chain:** Every tagged release ships with `SHA256SUMS.txt`, keyless Sigstore Cosign `.bundle` signatures, SPDX SBOMs, and GitHub SLSA Build Provenance attestations.
