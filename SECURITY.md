# Security Policy

## Supported versions

| Version | Supported |
|---------|-----------|
| Latest `main` (includes the 1.1.0 changes) | Yes |
| 1.0.0 and older | No |

Security fixes go to the `main` branch first.

## Reporting a vulnerability

Please report security problems privately, not in a public issue.

1. Open the repository's **Security** tab on GitHub.
2. Choose **Report a vulnerability** and describe the problem, the steps to reproduce it, and the version (commit) you tested.

If that button is not shown, open an ordinary issue that says only that you have a security report and asks for a private way to send it. Leave the details out of the issue.

Reports are read by the maintainer, Jason McCoy (Pre-Failure Research Group). This is a one-person project, so no fixed response time is promised. Valid reports are fixed on `main` and noted in CHANGELOG.md.

## What counts

Examples that matter here: QR content that escapes `shared.safety.safe_display()` and reaches a terminal raw, CSV export cells that a spreadsheet would run as formulas, crashes or hangs caused by a crafted image, and anything that writes outside the data folder.

## Licence

This document is licensed CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).
