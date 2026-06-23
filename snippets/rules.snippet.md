<!--
Paste this block into your agent's rules file — AGENTS.md (cross-tool standard),
CLAUDE.md (Claude Code), or a file under .cursor/rules/ (Cursor).
It teaches the agent the handoff triggers and behaviour. Trim phrases you don't use;
keep the actions. Full spec: handoff-protocol.md
-->

## Handoff — context across sessions

`HANDOFF.md` (at the repo root, or `<project>/HANDOFF.md` if several projects share one workspace) holds the *state* of a project: snapshot, open questions, what's locked in, decisions not to reopen, where to find context.

Behaviour:

1. **"continue X" / "pick up where we left off"** (or, multi-project with no name, "what's in progress?")
   → Read `HANDOFF.md` (the project's), load context, start from the first open question. Multi-project with no name: read the root index, print a numbered project list, wait — don't open on a guess. This **arms auto-update** for the session.

2. **"wrap up for tomorrow" / "do a handoff" / "save status"** (explicit, any time)
   → Update `HANDOFF.md` (+ the project's row in the root index, multi-project). Create from template if missing.

3. **Auto-update** — only if the session began with trigger #1: when the user signs off or switches topic, update `HANDOFF.md` automatically, then say "Updated HANDOFF.md." (one line). Otherwise update only on an explicit phrase from #2. Edit the snapshot and open-questions; never wipe hand-written sections. Replace the snapshot each time — don't append.

4. **Auto-suggest close** — if every open question is resolved by end of session, ask "close this handoff?" (one line). Never close on your own.

Don't confuse `HANDOFF.md` (project *state*, changes often) with this rules file (project *rules*, stable) or with agent memory (about the user, not the project). Never put secrets (keys, tokens, PII) in a handoff — it's committed to git.

<!--
🇷🇺 Russian trigger phrases (same actions):
1. «продолжаем X» / «давай продолжим» / (мульти, без имени) «что в работе»
2. «подытожь для завтра» / «давай хендоф» / «зафиксируй для нового чата»
Full RU spec: handoff-protocol.ru.md
-->
