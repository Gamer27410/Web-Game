# Security Policy

Battle Arena is an experimental project, not a production-ready service. Player registration uses display names rather than authenticated accounts, and game state is stored in memory. Use fictional names when testing. Do not expose a development instance to the public internet without an appropriate security review.

## Reporting vulnerabilities

If GitHub private vulnerability reporting is enabled, use the repository's Security tab. Otherwise, open a public issue requesting a private contact method without including exploit details, credentials or personal data. Include affected versions, a description, and reproducible steps in your private report.

Do not test against deployments without permission. There is currently no guaranteed response SLA or formal security support commitment.

## Areas for improvement

Input and message validation, authorization of room actions, rate limiting, abuse prevention, session handling and safe rendering of user-provided data are priorities for future development.
