# agent-handoff

**One Markdown file that carries context across AI-agent sessions — and the agent keeps it updated itself. No app, no dependencies.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Works with: AGENTS.md · Claude Code · Cursor](https://img.shields.io/badge/works%20with-AGENTS.md%20·%20Claude%20Code%20·%20Cursor-555.svg)](#works-with)
· [🇷🇺 Русская версия](README.ru.md)

---

Every new agent session starts cold: you re-explain the project, where you stopped, what you'd decided. **agent-handoff** fixes that with a single file — `HANDOFF.md` — that the agent reads when you return and updates when you leave. You teach it a few trigger phrases once; it does the rest.

That's the whole idea. The rest of this README is optional reading.

## Start in one minute

Install the triggers once — after that everything runs on phrases. (Until then the agent doesn't know *"do a handoff"* or *"continue"* — they're just words; installing is what teaches them.)

**With the prompt (easiest).** Open [`setup-prompt.md`](setup-prompt.md), copy the prompt, paste it to a file-based agent (Claude Code, Cursor, …). It writes the triggers into your rules file and, if you want, creates your first `HANDOFF.md`.

**Or by hand:**
1. Paste [`snippets/rules.snippet.md`](snippets/rules.snippet.md) into your `AGENTS.md` / `CLAUDE.md` / Cursor rules — this is what teaches the agent the triggers.
2. Copy [`templates/HANDOFF.md`](templates/HANDOFF.md) → `HANDOFF.md` at your repo root (or ask the agent to create it).

After that, just work. At the end of a session say *"do a handoff"* — the agent records the state from what you did, no form to fill in. Next morning *"continue \<project>"* and it's back in context. Real example: [`examples/taskflow/HANDOFF.md`](examples/taskflow/HANDOFF.md).

## How it works

| You say | The agent does |
|---|---|
| *"continue taskflow"* | reads `HANDOFF.md`, picks up from the first open question |
| *"do a handoff"* / *"wrap up for tomorrow"* | rewrites the snapshot + open questions to where things stand |
| *(end of a resumed session)* | updates the handoff on its own, no reminder |
| *(everything resolved)* | offers to close it |
| *"what's in progress?"* | lists every unfinished project — if you keep several |

**One project?** One file at your root — done. **Several in one folder?** Add a root index ([`templates/HANDOFF.root.md`](templates/HANDOFF.root.md)) and one `HANDOFF.md` per project; *"what's in progress?"* then lists them all. Full details (triggers, update rules, hygiene) — [handoff-protocol.md](handoff-protocol.md).

## Works with

Any agent that reads a project rules file — paste the snippet into:

- **AGENTS.md** — the [cross-tool standard](https://agents.md/) (Cursor, Codex, Copilot, Windsurf, Zed …). Best place to start.
- **CLAUDE.md** — Claude Code. **`.cursor/rules/`** — Cursor.

Needs a **file-based agent** — one that reads and writes `HANDOFF.md` (Claude Code, Cursor, Cline, Windsurf, Aider …). A plain web chat (ChatGPT.com, Claude.ai) doesn't fit: it can't read the file back next session, which is the whole point.

> Honest status: *designed for* any rules-reading agent, *verified on* Claude Code. Tried it elsewhere? A one-line note in Issues helps — see [CONTRIBUTING](CONTRIBUTING.md).

## How it compares

The closest thing is [**Memory Bank**](https://docs.cline.bot/prompting/cline-memory-bank) (Cline/Cursor) — six files the agent reads at the start of *every* task to hold full project docs. agent-handoff is lighter and does a smaller job:

| | Memory Bank | agent-handoff |
|---|---|---|
| Files | 6 per project | **1** (+ optional index) |
| Read | all, every task | on resume |
| Job | full living project docs | "where was I / what's next" |
| Upkeep | "update memory bank" by hand | the agent updates it itself |

Use Memory Bank for deep always-loaded docs; use this for a light resume layer the agent maintains. They coexist fine.

## Privacy

`HANDOFF.md` is committed to git, so it travels with the repo. **Don't put secrets in it** — keys, tokens, passwords, personal data. Reference where a secret lives (`STRIPE_KEY in .env`), never the value. Sensitive project? Git-ignore the file (see [`.gitignore`](.gitignore)).

## FAQ

**Does it need Claude Code?** No — anything that reads a rules file. AGENTS.md makes it portable across tools.

**Isn't this agent "memory"?** Memory is about *you* (your preferences). A handoff is about *one project's state*, lives in your repo, and you can edit it. Different jobs.

**Won't the file rot?** By hand, yes — that's why the agent maintains it, and replaces the snapshot each time instead of appending.

## License

MIT — see [LICENSE](LICENSE). Built by [Pavel Yunusov](https://t.me/Pavel_Yunusov_blog) out of a working setup. If it saves you a re-explanation, a ⭐ is appreciated.
