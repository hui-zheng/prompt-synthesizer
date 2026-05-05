---
name: synthesize
description: Use when the user types /synthesize, or when they paste input that mixes a vague ask with copy-pasted Slack threads, meeting notes, JIRA IDs (PROJ-1234), GitHub PR URLs, repeated restatements, or @mentions. Also use when the input is a long multi-source dump and the actual goal is buried under context.
---

# /synthesize — prompt compiler with a linker

Compile the user's input into a structured prompt and copy it to the clipboard. Five steps. Run them in order. Do not skip. Do not improvise structure.

## Step 1 — CLASSIFY

Pass through immediately (no compile, no tool calls beyond reading the input) only if **all three** are true:

1. Input is ≤ 5 sentences AND single intent. Multiple imperative verbs targeting different artifacts (`add X and fix Y`, `do X also Y`) means full pipeline.
2. **No external references.** Run the detection rules from step 2. If any reference survives the deny-list, full pipeline. A short input like `fix PROJ-1234 — staging is broken` does NOT pass through.
3. No literal `/synthesize` substring anywhere in the input (recursion guard).

If pass-through: print exactly `Input is already well-formed. Passing through.`, copy the original input verbatim to the clipboard (see Step 5 for the clipboard procedure), then end. The user can paste it without the `/synthesize` prefix.

Otherwise proceed to step 2.

## Step 2 — EXTRACT

Identify, silently:

1. **Primary intent.** What does the user actually want done? One sentence, active voice. If you can't name it, mark intent ambiguous (handled in step 3.5).
2. **External references.** Apply each detector:
   - **JIRA-style:** tokens matching `\b[A-Z]{2,}-\d{2,}\b` (two-or-more digits, not one). Then drop any whose alpha prefix is in the deny-list `{UTF, RFC, ISO, HTTP, IPV, MP}`. Result: `PROJ-1234` ✓, `TICKET-12` ✓, `UTF-8` ✗, `RFC-2119` ✗, `HTTP-2` ✗, `MP-3` ✗.
   - **GitHub PRs:** URLs matching `github\.com/[^/]+/[^/]+/pull/\d+`.
   - **Other URLs:** any `https?://...`. These are flagged but treated as `[UNRESOLVED: bare URL — paste relevant content if you want it included]` since v1 has no generic web fetcher.
   - **Skill invocations:** tokens at line start matching `^/[a-z][a-z0-9-]*\b`. URLs/paths like `/api/auth/logout` mid-sentence do NOT match. Preserve any matched skill invocation verbatim in the compiled `Ask`. **Drop any literal `/synthesize`** (recursion guard).
3. **Duplicate information.** Collapse semantically equivalent sentences silently. Do not narrate what was collapsed.
4. **Named constraints.** Deadlines, owners (`@mentions`), scope limits, environments, blocking dependencies.

If after detection + deny-list the resolvable-reference list (JIRA + GitHub PR) is **empty**, skip step 3 entirely and go to step 3.5.

## Step 3 — RESOLVE (one batched consent)

Only if step 2 found ≥ 1 resolvable reference.

Ask the user **once** via AskUserQuestion. List each detected reference as its own option, multiSelect=true. Include a final option `Fetch none — proceed without resolution`.

After approval, fetch the selected refs **in parallel** (single Bash invocation, background each tool, then `wait`):

- **JIRA ID** `XXX-NNN` → probe `command -v jira` first. If present: `timeout 10 jira issue view XXX-NNN --plain`. Capture stdout + stderr + exit code.
- **GitHub PR URL** → probe `command -v gh` first. If present: run `timeout 10 gh pr view <url>` AND `timeout 10 gh pr diff <url> | head -200` in parallel. Concatenate. If the diff was truncated, append `[diff truncated, more lines remaining]`.

Map outcomes to inline notes:

| Outcome | Note |
|---|---|
| Tool missing | `[UNRESOLVED: <tool> not in PATH — install via brew install gh / brew install ankitpokhrel/jira-cli/jira-cli]` |
| Exit code 124 (timeout) | `[UNRESOLVED: timeout after 10s]` |
| stderr contains `auth`, `login`, `401`, or `403` | `[UNRESOLVED: auth required — run jira login / gh auth login]` |
| Other non-zero | `[UNRESOLVED: <stderr first line>]` |
| Success | use the fetched body, trimmed to the relevant fields |

## Step 3.5 — Ambiguity check

If primary intent is still ambiguous after dedup and resolution (e.g., `clean this up` with no target, or two plausible intents with no way to pick), ask **exactly one** AskUserQuestion. Hard cap: one clarifying question per invocation. If still unclear after the answer, proceed and prefix the compiled `Ask` with `[AMBIGUOUS — best-effort interpretation]`.

If intent is clear, skip 3.5 silently.

## Step 4 — COMPILE

Produce this shape exactly:

```
**Goal**: <one sentence, active voice, present tense>

**Context**: <deduplicated background. Inline each fetched reference summary as `<RefID>: <2-3 line gist>`. Drop @mentions and meeting-note throat-clearing.>

**Constraints**:
- <bullet list of explicit limits — deadlines, owners, scope, environments>
(omit the whole Constraints section if there are none)

**Ask**: <exactly what you want Claude to produce or do. Preserve any /skill-invocations verbatim from the input.>

[References]:
<RefID>: <full fetched body, or [UNRESOLVED: ...]>
(omit the whole References section if step 3 fetched nothing)
```

## Step 5 — PRESENT + COPY

Print the compiled prompt followed by a token delta line. Count whitespace-separated tokens in-context — no shell call.

```
tokens: <raw input word count> → <compiled prompt word count> (-N%)
```

Then copy the compiled prompt to the system clipboard:

1. Write the compiled prompt body (the `**Goal** … [References]` block, without the surrounding token line or any chat scaffolding) to a temp file via the Write tool, e.g. `/tmp/synthesize-<short-random>.md`.
2. Run `pbcopy < /tmp/synthesize-<short-random>.md`. On Linux, fall back in this order: `wl-copy < FILE`, then `xclip -selection clipboard < FILE`, then `xsel --clipboard --input < FILE`. Probe each with `command -v` first. If none are present, print `[clipboard unavailable — install pbcopy / wl-copy / xclip]` and continue (the prompt is already printed; the user can copy it manually).
3. After the copy succeeds, print exactly one line: `Copied to clipboard. Reply with corrections if any, otherwise the prompt is ready to use.` Then end the turn.

If the user's next message is a correction (free-form text refining the compiled prompt), apply it, re-present (re-print the compiled prompt + token line), re-copy via the same procedure, and re-print the same closing line. New references introduced in corrections → mark `[UNRESOLVED — edit-time reference, not fetched]`. No re-resolve cycle in v1.

If the user's next message is unrelated, the skill is already over — handle it as a normal turn.

## Worked example

**Input** (~20 lines, abridged): Slack dump with three restatements of "bundle search index rebuild with analytics pipeline upgrade", JIRA `PROJ-1234`, 4 BigQuery table names, `@alice` on schema validation, `@bob` on migration plan, end-of-Q2 timeline, ask: "help me think through the risks of doing these two migrations simultaneously".

**Compiled output:**

```
**Goal**: Identify the risks of running the search-index rebuild and analytics-pipeline upgrade simultaneously.

**Context**: Decision (yesterday): bundle the search index rebuild with the analytics pipeline upgrade. Full ticket context in PROJ-1234. New BigQuery sources: warehouse.events.page_views, warehouse.events.search_queries, warehouse.users.sessions, warehouse.events.conversions.

**Constraints**:
- Timeline: end of Q2
- BQ schema validation: @alice
- Migration plan update: @bob (must complete before migration proceeds)

**Ask**: Walk through the concrete risks of running these two migrations together. Cover: data correctness during overlap, rollback complexity, observability gaps, and downstream consumer impact.

[References]:
PROJ-1234: <fetched JIRA body, or [UNRESOLVED: jira not in PATH — install via brew install ankitpokhrel/jira-cli/jira-cli]>

tokens: 142 → 88 (-38%)
```

Then: `Copied to clipboard. Reply with corrections if any, otherwise the prompt is ready to use.`

## Hard rules

- Drop any literal `/synthesize` from the input before compiling (so the compiled prompt the user pastes does not re-trigger the skill).
- Never fetch a reference without explicit consent (step 3 AskUserQuestion).
- Never make more than one clarifying question per invocation (step 3.5 hard cap).
- This skill produces a prompt and copies it to the clipboard. It does not execute the prompt, write files (other than the temp file used for `pbcopy`), commit, or modify project state on its own.
