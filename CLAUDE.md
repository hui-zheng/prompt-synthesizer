# prompt-synthesizer

A Claude Code skill (`/synthesize`) that compiles messy multi-source input
(Slack threads, meeting notes, JIRA links, PR URLs) into a structured,
deduplicated, reference-resolved prompt — then executes it in-session.

## What we're building

Skill command: `/synthesize`
Distribution: copy `SKILL.md` to `~/.claude/skills/synthesize/SKILL.md`
No server, no build step, no required external dependencies.

## Core loop (from design doc)

1. CLASSIFY — short/simple input? Pass through immediately (< 1s, no tool calls)
2. EXTRACT — intent, external references (`\b[A-Z]{2,}-\d{2,}\b`, URLs, PR links), duplicates
3. RESOLVE — one batched AskUserQuestion listing all detected references, then fetch
4. COMPILE — Goal / Context / Constraints / Ask structure
5. PRESENT + EXECUTE — "Execute this? (y / edit / n)"

## Repo layout

- `SKILL.md` — the skill itself; this is the deliverable
- `design.md` — design rationale, premises, alternatives considered
- `fixtures/` — input fixtures + expected behavior, used to verify the skill
- `INSTALL.md` — install instructions for end users

## Soft dependencies

- [`jira-cli`](https://github.com/ankitpokhrel/jira-cli) — JIRA reference resolution; falls back to `[UNRESOLVED]` if absent
- [`gh`](https://cli.github.com/) — GitHub PR reference resolution; same fallback

## Build / verification order

1. Edit `SKILL.md`
2. Verify pass-through against `fixtures/simple.txt` (no tool calls expected)
3. Verify reference detection against `fixtures/slack-thread.txt` (1 consent + 1-2 fetches)
4. Verify deny-list against `fixtures/false-positive-ref.txt` (0 fetches)
5. Verify ambiguity step against `fixtures/ambiguous.txt` (1 clarifying question)
