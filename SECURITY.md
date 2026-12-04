# Security Policy

## Reporting a Vulnerability

If you discover a security issue in Venium, its runtime loader, or its official SDKs, please open a private security advisory on GitHub or contact the Venium maintainers directly rather than posting exploit details publicly.

## Release Integrity

- Official Venium builds ship with stripped debug directories (`DebugDir = 0`), zero RWX sections, and deterministic SHA-256 manifests.
- Always verify release metadata against `https://venium-protector.github.io/version.json`.
