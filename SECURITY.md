# Security Policy

## Reporting a Vulnerability

Please report security issues privately through
[GitHub's private vulnerability reporting](https://github.com/haeli05/BloodView/security/advisories/new)
(Security tab -> "Report a vulnerability"). Do not open a public issue or discussion for security bugs.

Include a description of the issue, reproduction steps, and the version (`bloodview --version`).

## Scope

- Issues that allow arbitrary code execution, unintended file access, or disclosure of stored credentials (macOS Keychain entries, session cookies, or auth tokens).
- SQL injection or corruption in the local SQLite database (`store`).
- Unsafe behavior in the Pine script lexer, parser, or evaluator (`indicators`).
- TLS, WebSocket framing, or HTTP parsing issues in market data feeds (`tradingview`, `market`).

## Current Security Posture

- TradingView credentials (`sessionid`, `sessionid_sign`, `auth_token`) are stored in macOS Keychain through `ui.desktop.CredentialHost` (skipped when `BLOODVIEW_NO_KEYCHAIN=1`) and redacted in `std.Show` output.
- Local SQLite persistence uses parameterized queries (`exec_params` / `query_params`).
- Release binaries are currently built locally and ad-hoc signed; automated signed/notarized GitHub release workflows are not yet configured.
- BloodView does not attempt to bypass Cloudflare, Turnstile, or anti-bot challenges; users complete any browser checks directly.
