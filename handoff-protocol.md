<!-- 🇷🇺 Русская версия: handoff-protocol.ru.md -->

# Handoff protocol — carrying context across agent sessions

A lightweight protocol for handing context between AI-agent sessions. It solves the "I forgot where I left off" problem: when you come back, the agent reads one Markdown file and drops straight into context — and it keeps that file up to date itself.

**In short:** one `HANDOFF.md` per project, plus a few trigger phrases your agent learns once. That's the whole system — everything below is detail for when you want it.

It is plain Markdown — no app, no database, no dependency. It works with any agent that reads a project rules file. The emerging cross-tool standard for that file is [`AGENTS.md`](https://agents.md/) (supported by Cursor, Codex, Copilot, Windsurf, Zed, Gemini and others); Claude Code uses `CLAUDE.md`. You paste the trigger block (see [`snippets/rules.snippet.md`](snippets/rules.snippet.md)) into whichever your agent reads, once. From then on the agent recognises the phrases and maintains the handoff itself.

## Two modes — pick by how many projects you have

**Single project (default).** One `HANDOFF.md` at the root of your repo. That's the whole setup. It holds where you stopped, open questions, what's decided, where to look. Most people want exactly this.

**Multiple projects in one workspace.** Add a root `HANDOFF.md` that is an *index* — one row per project — and give each project its own `<project>/HANDOFF.md`. The index answers "what can I pick up?" across everything in one read; each project file holds the detail. Use this only if you actually juggle several projects in one tree (a monorepo, or a notes vault).

Everything below works the same in both modes; the multi-project parts are marked.

> **File name.** `HANDOFF.md` by default. If your workspace is also an Obsidian vault, `_HANDOFF.md` (leading underscore) sorts it to the top of the file list — use that instead, it's purely cosmetic.

A filled-in example is in [`examples/taskflow/HANDOFF.md`](examples/taskflow/HANDOFF.md).

## Trigger phrases

The phrases below are defaults — rephrase them however you actually talk. What matters is that your rules file maps an *intent* to an *action*, so the agent reacts to meaning, not an exact string.

### 1. Resume / open the menu

*"continue taskflow" / "pick up where we left off" / "let's keep going on X"*

→ The agent reads `HANDOFF.md` (the project's, in multi-project mode), loads context, and starts from the first open question. **This arms auto-update** (below).

*(multi-project)* If you don't name a project — *"what's in progress?" / "anything unfinished?"* — the agent reads the root index and prints a **numbered** list of projects with status and date, then waits. You can answer with a number. If you name a topic that isn't listed, it asks "did you mean `X`?" rather than guessing.

### 2. Create / update a handoff

**Mode A — explicit command**, any time: *"wrap up for tomorrow" / "do a handoff" / "save status for a new chat" / "snapshot this".*

→ The agent updates `HANDOFF.md` (what's done, what's left, open questions). In multi-project mode it also updates that project's row in the root index. If the file doesn't exist yet, it creates one from the template.

**Mode B — auto-update** (no phrase needed), *only if the session began with a resume trigger (#1):*

- At the end of the session — when you sign off ("ok thanks", "that's all", "closing") or clearly switch topic ("now let's do Y") — the agent updates `HANDOFF.md` **automatically**, then says so in one line: *"Updated HANDOFF.md."*
- If the session was **not** started by a resume trigger (you just poked around), this doesn't fire — update only on an explicit Mode-A phrase.

**Auto-suggest closing.** If by end of session every open question is resolved, the agent asks — one line — *"close this handoff?"*. On "yes": single-project, it notes the project as done; multi-project, it moves the row to the index's Archive section. It never closes on its own.

## Good hygiene (the parts that make or break it)

- **Replace the snapshot, don't append.** Each session rewrites the "Snapshot" section to the current state. If snapshots pile up, the file becomes the very context bloat this is meant to prevent.
- **Auto-update edits, it doesn't bulldoze.** The agent updates the snapshot and the open-questions list; it must not silently wipe sections you wrote by hand. If you hand-edited the file, that content is intent, not noise.
- **It's for state, not a diary.** Keep it to "where am I and what's next." History belongs in git; how-to belongs in your rules file.
- **Teams:** a shared `HANDOFF.md` can cause merge conflicts if several people edit it. For shared repos, either keep it per-person (`HANDOFF.<name>.md`) or git-ignore it and treat it as personal. By default it's committed, so it travels with the repo.

## Privacy — don't put secrets in it

A handoff is committed to git by default, so it travels with the repo — and into any public mirror. **Never paste API keys, tokens, passwords, or personal data into it.** Reference where a secret lives ("`STRIPE_KEY` in `.env`"), never the value. If a project's state is sensitive, git-ignore the file (see [`.gitignore`](.gitignore)) and keep it local. This repo's example uses only a fictional project for that reason.

## Templates

### Project `HANDOFF.md`

```markdown
# Handoff <project> — entry point for a new chat

> If you're a fresh session and the user said "let's continue <project>" — read this
> file in full, then act on "Open questions / what's next".

## Snapshot — YYYY-MM-DD
[short snapshot of where things stand — REPLACE each session, don't append]

## Open questions / what's next
[concrete questions or tasks, one per line, each saying where the answer goes]

## Locked in last session
[files touched and changes made]

## Decisions NOT to reopen
[settled points that should not be re-litigated in a new chat]

## Where to find context
[table of key files]
```

### Root `HANDOFF.md` *(multi-project only)*

```markdown
| Project | What's unfinished | Details | Updated |
|---|---|---|---|
| taskflow | 4 open questions on billing, onboarding copy | [taskflow/HANDOFF.md] | 2026-06-23 |

## Archive
| Project | Outcome | Closed |
|---|---|---|
| old-thing | shipped, then deprecated | 2026-05-10 |
```

## When NOT to create a handoff

- One-off task (a note, a single answer, one small edit) — no handoff needed.
- Project finished — single-project, leave the file as a record; multi-project, move its row to the index's Archive section.

## Don't confuse it with other files

- **`AGENTS.md` / `CLAUDE.md` / `.cursor/rules/`** — the *rules* for working on a project (stack, conventions, commands). Stable, session-independent.
- **`HANDOFF.md`** — the *state* of a project at a point in time. Changes every substantive session.
- **Agent memory** (e.g. Claude Code's `memory/`) — the agent's private memory about *you* and your preferences, not about one project.

The split is the point: rules rarely change, state changes constantly, memory is about you. Keeping them apart is what stops a "context dump" from rotting.

## How it compares (prior art)

The closest neighbour is [Memory Bank](https://docs.cline.bot/prompting/cline-memory-bank) (Cline, also ported to Cursor/Roo): a set of Markdown files (`projectbrief`, `productContext`, `activeContext`, `systemPatterns`, `techContext`, `progress`) the agent reads at the start of *every* task to reconstruct full project context.

agent-handoff is deliberately lighter and aims at a different job:

| | Memory Bank | agent-handoff |
|---|---|---|
| Files | 6 per project | 1 per project (+ optional index) |
| Read | all of them, every task | on resume, when you return to a project |
| Job | full living documentation of one project | a thin "where was I / what's next" resume layer |
| Multiple projects | one bank per project | one index across all of them |
| Upkeep | "update memory bank" on command | trigger-driven: auto-update + auto-archive |

They're complementary: use Memory Bank when you want deep, always-loaded project docs; use agent-handoff when you want a cheap resume layer across several threads that the agent maintains for you.

## Why it works

- **It's just files.** Lives in your repo next to the work, versioned by git, readable by any agent and by you.
- **The agent maintains it, not you.** The triggers turn "keep notes" into a habit the agent runs — the part people never keep up by hand.
- **Right altitude.** One file deep enough to resume cold, cheap enough not to bloat. You stop re-explaining context to fresh sessions.
