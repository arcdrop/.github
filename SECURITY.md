# Security Policy

Arcdrop is built as a local-first execution authority: your source code, credentials, and private signing keys stay on your own machine, and `arcdrop.app` serves static pages under `connect-src 'none'`.

## Reporting a Vulnerability

Please **do not** open public GitHub issues for security vulnerabilities.

Email **[security@arcdrop.app](mailto:security@arcdrop.app)** with:
- Affected package, command, or URL (and version / commit hash)
- Minimal reproducible steps or proof-of-concept payload
- Expected vs. actual verdict or security boundary impact

You can also inspect our RFC 9116 policy at `https://arcdrop.app/.well-known/security.txt`.

## Response SLAs

| Milestone | Commitment |
|---|---|
| Initial acknowledgment | Within **3 business days** |
| Triage & confirmation | Within **10 business days** |
| Coordinated public disclosure | **90 calendar days** (or earlier by mutual agreement once patched) |

## Independent Security Assessment & Bounty Readiness

- An independent third-party penetration test is scheduled for **Q1 2027**.
- A public red-team & bug bounty program will launch following completion of the Q1 2027 independent test.
- Every shipped release tarball includes a CycloneDX 1.6 SBOM and detached Ed25519 release signature verifiable offline via `arcdrop verify-self`.

## Cryptographic Verification

All Arcdrop proof envelopes and decision records use explicit algorithm tagging (`"alg": "ed25519"` in v1.0.0) and can be verified completely offline with OpenSSL 3 without contacting any Arcdrop server.
