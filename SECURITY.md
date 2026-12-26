# Security Policy

## Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub issues.

Instead, email us privately at **[support@3ar-soft.com](mailto:support@3ar-soft.com)** with:

- A description of the vulnerability and affected platform/version
- Steps to reproduce or proof-of-concept details
- Any suggested mitigations

We acknowledge security reports promptly and coordinate fixes before public disclosure.

## Security Architecture Summary

- **Local-First Encryption:** Hosts, credentials, and SSH keys are stored locally in an **AES-256-CBC (PBKDF2)** encrypted vault.
- **Zero Vendor Cloud Requirement:** Optional cross-device sync uses *your own* storage provider (Google Drive, iCloud Drive, Dropbox, OneDrive, WebDAV, Git, or local folder) or direct encrypted LAN QR transfer — 3AR Soft never receives your plaintext credentials or SSH keys.
- **Offline-Resilient Licensing:** Pro licenses use locally verified Ed25519 `.splic` signatures.

For full privacy details, see the [ServerPulse Privacy Policy](https://3ar-soft.com/server-pulse/privacy.html).
