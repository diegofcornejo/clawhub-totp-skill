# Changelog

## 1.0.2 (2026-02-25)

### Changed
- QR code output switched from ASCII string to PNG image (`qr.png`) for easy sharing in chat
- Agent instructed to delete `qr.png` immediately after sending it to the user

### Security
- QR image containing the TOTP secret is ephemeral and must not persist on disk

## 1.0.0 (2026-02-25)

### Added
- TOTP verification script (`scripts/verify.js`) with window:2 (1 minute tolerance)
- Secret generation script (`scripts/generate-secret.js`) with ASCII QR code output
- Configurable service and account name via CLI args in generate script
- `npm run zip` command to package skill for distribution (SKILL.md + scripts/)
- `npm run verify` and `npm run generate` shortcuts

### Security
- verify.js outputs only `OTP_VALID` / `OTP_INVALID` with no sensitive data in stdout
- Secret and token values are never logged to prevent leakage into agent or system logs
- TOTP_SECRET read exclusively from environment variable, never hardcoded
