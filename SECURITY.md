# Security Policy

NEXORA Cyber AI is a **defensive** security platform. Security issues in the platform itself are taken seriously.

## Reporting a vulnerability

Please **do not open a public issue**. Report privately through GitHub's *Security → Report a vulnerability* (private advisory) for this repository. Include affected version/commit, reproduction steps and impact. We aim to acknowledge reports within 3 working days and to agree on a disclosure timeline with you.

## Scope

In scope: authentication/authorisation bypass, cross-organisation data access, injection, SSRF, unsafe file handling (e.g. parser crashes that lead to code execution, path traversal), secret leakage, CSRF/XSS in the frontend.

Out of scope: findings that require a compromised administrator account, missing hardening on self-hosted deployments that contradict `docs/security-model.md`, and denial of service by uploading files within configured limits.

## Acceptable use

The project intentionally contains **no** exploitation, credential theft, persistence, stealth or offensive automation features, and contributions adding them will be declined. Vulnerability data may only be imported for systems you own or are authorised to assess; the platform records that attestation in the audit log.

## Supported versions

Only the latest release on `main` receives security fixes.
