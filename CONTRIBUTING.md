# Contributing to Battle Arena

Thank you for considering a contribution. Battle Arena is an early-stage Uzbek-language multiplayer learning project.

## Getting started

1. Fork and clone the repository.
2. Use a supported Node.js release (Node.js 24 LTS recommended).
3. Run `npm ci` and `npm start`.
4. Open http://localhost:3000 in two browser tabs, using fictional player names.
5. Create a branch for your change.

## Useful contributions

- Math question quality and difficulty options.
- Accessibility, responsive layout and localization.
- WebSocket validation, room lifecycle and disconnect handling.
- Documentation and reproducible tests.

## Before opening a pull request

Run `npm test`. Manually check the lobby, room creation/joining, ready countdown, both game modes and disconnect behavior for any affected features. Describe what changed, why, and what was actually tested. Keep changes focused and do not include credentials or real student data.

Report bugs through [GitHub Issues](https://github.com/Gamer27410/Web-Game/issues). See [SECURITY.md](SECURITY.md) for vulnerabilities. Contributions are subject to the repository license.
