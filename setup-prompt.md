<!-- 🇷🇺 Русская версия: setup-prompt.ru.md -->

# One-paste setup

Paste the prompt below into a coding agent that can **read and write your project files** — Claude Code, Cursor, Cline, Windsurf, Aider, and the like.

> A plain web chat (ChatGPT.com, Claude.ai) **won't work**: it can't write the file, and can't read it back in your next session — which is the whole point. Handoff needs a file-based agent.

The prompt does two things: it **teaches your agent the triggers** (the part that always matters), and — only if you want — creates your first `HANDOFF.md`. It's self-contained: the templates are inside it, so the agent doesn't need to fetch anything.

> **Why a prompt, not just "do a handoff"?** Because without setup the agent doesn't know that phrase yet — the prompt is what installs it (writes the triggers into your rules file). *After* setup, the sharpest first handoff comes from real work: at the end of a session say **"do a handoff"** and the agent records the state from what you did — not from a questionnaire.
>
> If your agent can fetch from git/web, it can pull the full templates from this repo instead of the inline ones.

---

```
You are setting up "agent-handoff" for me — a tiny system that lets you carry context
across our sessions through one Markdown file (HANDOFF.md) you keep updated, so I never
re-explain a project to a fresh session.

STEP 1 — the important one.
Ask me which file you read for project rules (AGENTS.md, CLAUDE.md, .cursor/rules/, or a
path). Append the TRIGGERS block at the bottom to it. From now on you know how to keep a
handoff. This step alone is enough — everything after it is optional.

STEP 2 — ask whether I want to create my first HANDOFF.md NOW or LATER:

  • LATER → tell me: "Any time, at the end of a real working session, just say
    'do a handoff' and I'll write it from what we actually did — nothing to recall now."
    Then stop. We're done.

  • NOW → ask me these one at a time, and wait:
      a. Which project? Use the folder/repo we're in. If it doesn't exist yet, just name
         it — you can point me at the folder later.
      b. One project, or several living in one folder?
      c. Where are we right now — what's done, what's the next open question? A line or
         two. If I don't remember well, say so and create a minimal file we fill in as we
         work.
         (Tip: these questions are just a cold-start fallback. Now that the triggers are
         installed, the sharpest handoffs write themselves — I work as usual, then say
         "do a handoff" at the end and you capture the real state.)
    Then create HANDOFF.md from the TEMPLATE — at the repo root for one project, or one
    per folder plus a short root index for several.

Finally: show me what you created, and the exact phrase to resume next time
("continue <project>").

Rules:
  • NEVER put secrets — API keys, tokens, passwords, personal data — in HANDOFF.md.
    Reference where a secret lives ("KEY in .env"), never the value.
  • Keep HANDOFF.md to STATE: where I am, what's next, what's decided. Not a diary, not docs.
  • When you update it, REPLACE the snapshot — don't pile new ones on top.

----- TEMPLATE: HANDOFF.md -----
# Handoff <project>

## Snapshot — <date>
<where things stand — replaced each session>

## Open questions / what's next
1. <question or task> → <where the answer goes>

## Locked in last session
- <file> — <what changed>

## Decisions NOT to reopen
- <decision> — <why>

## Where to find context
| File | What's inside |
|---|---|

----- TRIGGERS (append to your rules file) -----
## Handoff — context across sessions
HANDOFF.md holds project STATE: snapshot, open questions, decisions, where to look.
- "continue X" / "what's in progress" → read HANDOFF.md (or the root index if several
  projects), resume from the first open question. This arms auto-update.
- "do a handoff" / "wrap up for tomorrow" → rewrite HANDOFF.md to current state.
- End of a resumed session → auto-update HANDOFF.md and say "Updated HANDOFF.md."
  Replace the snapshot; never wipe my hand-written notes.
- All open questions resolved → ask "close this handoff?"
- Never put secrets in HANDOFF.md.
```

---

That's it. Next time, just say *"continue \<project>"* and your agent is back in context.
