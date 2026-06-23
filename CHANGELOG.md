# Changelog

All notable changes to this project are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/); versions follow [SemVer](https://semver.org/).

## [0.1.0] — 2026-06-23

Initial release.

### Added
- Handoff protocol in English ([handoff-protocol.md](handoff-protocol.md)) and Russian ([handoff-protocol.ru.md](handoff-protocol.ru.md)).
- Single-project and multi-project modes.
- Trigger-driven behaviour: resume menu, auto-update at end of a resumed session, auto-suggest archiving.
- Templates: `templates/HANDOFF.md` (per project) and `templates/HANDOFF.root.md` (multi-project index).
- Filled-in example: [`examples/taskflow/`](examples/taskflow/HANDOFF.md).
- Rules snippet for `AGENTS.md` / `CLAUDE.md` / Cursor: [`snippets/rules.snippet.md`](snippets/rules.snippet.md).
- One-paste setup prompt ([setup-prompt.md](setup-prompt.md) / [RU](setup-prompt.ru.md)) — self-contained onboarding the agent runs for you, no manual file copying.
