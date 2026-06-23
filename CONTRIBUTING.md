# Contributing

This is a small, opinionated protocol — contributions that keep it small are the most welcome.

Especially useful:

- **Adapters for more agents.** A short "how to wire it into X" (with the exact file path / rules location) for an agent not yet covered — Aider, Continue, Zed, Amp, etc.
- **Translations.** The protocol and README exist in EN and RU; more languages welcome as `*.<lang>.md`.
- **Real-world reports.** Tried it with a tool other than Claude Code? Open an issue saying what worked and what didn't — compatibility is currently *designed for* many agents but *verified on* Claude Code.

Please avoid:

- Turning this into an app, CLI, or dependency. The whole point is "just Markdown."
- Growing the core file set. If a project needs deep per-project documentation, that's what [Memory Bank](https://docs.cline.bot/prompting/cline-memory-bank) is for — see the README's comparison.

Open an issue before a large change so we can keep the scope tight. Small fixes — straight to a PR.
