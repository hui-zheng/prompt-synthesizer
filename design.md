# Design: /synthesize — Prompt Compiler Skill for Claude Code

Status: APPROVED (v1) — see `SKILL.md` for current behavior.
Skill command: /synthesize
Repo name: prompt-synthesizer
Mode: Builder (Open source / research)

> **v2 amendment.** Step 5 changed from *execute-after-approve* to *copy-to-clipboard, ready for any feedback*. The skill no longer runs the compiled prompt in-session — it copies it to the system clipboard via `pbcopy` (with `wl-copy` / `xclip` fallbacks on Linux) and yields. Corrections in the user's next message trigger a re-compile + re-copy. The rest of the pipeline (classify → extract → resolve → compile) is unchanged. Sections below that argue execute-after-approve is essential reflect the v1 reasoning; `SKILL.md` is the source of truth for behavior.

## Problem Statement

Power users of Claude Code frequently paste messy, unstructured input — copy-pasted Slack threads, meeting notes, JIRA links, decision summaries — as prompts. Claude Code handles these adequately for simple tasks but poorly for complex multi-source inputs:

1. **No deduplication** — repeated info from copy-pasted conversations gets treated as potentially different information
2. **No reference resolution** — JIRA links, PR URLs sit as dead text; Claude won't fetch them unless asked
3. **No ambiguity challenge** — vague instructions get guessed at rather than clarified
4. **Context waste** — raw dumps are ~4x the tokens of a structured prompt

**Concrete example:**
Raw input (~40 lines): Slack thread with 3 restatements of the same decision (bundle search index rebuild with analytics pipeline upgrade), a JIRA link (PROJ-1234), 4 BigQuery table names, and meeting notes with @mentions.
After refinement (~15 lines): Structured into Goal / Decision Context / New Data Source / What I Need. JIRA fetched. Duplicates collapsed.
Token savings: ~60–70%. More importantly, the structured version produces better Claude output because intent is unambiguous.

## What Makes This Cool

It's a **prompt compiler with a linker** — not a linter (tells you what's wrong) or a template (fills in blanks). It:
- **Parses** messy input to extract intent
- **Links** external references (JIRA, PRs, Slack) by fetching them with user consent
- **Deduplicates** repeated information semantically
- **Compiles** everything into a structured prompt
- **Executes** the refined prompt in the same session after user approval

The "whoa" moment: paste garbage in, the skill makes 2-3 tool calls you didn't ask for, hands back a prompt better than you would have written.

## Target User

Power users already deep in Claude Code with complex workflows (skills, hooks, CLAUDE.md). They paste messy prompts daily and know the pain. Not beginners — people who understand what a good prompt looks like but don't want to manually restructure every time.

## Premises

1. **Value is in the complex case.** The skill auto-detects complexity and short-circuits simple prompts. A 3-sentence "add a logout button" gets a pass-through, not a 2-second detour through the refinery.
2. **Skill is the right mechanism** — hooks can't modify prompts in Claude Code's architecture; CLI tools break flow. The ~2s of `/synthesize` friction is acceptable for the value delivered.
3. **Core value = three operations:** (a) deduplicate repeated info, (b) resolve external references via one batched consent question, then act, (c) restructure into goal/context/constraints/ask format. Not general "prompt improvement."
4. **Execute-after-approve is essential** — the refined prompt runs in the same session, not copy-pasted elsewhere.
5. **OSS packaging as standalone skill** — single `SKILL.md` + optional small script, no external dependencies, no server, no API keys required for core functionality.

## Cross-Model Perspective

Claude subagent cold read. Three findings:

**Coolest version not yet considered:** `/synthesize --teach` mode — after compiling, shows a diff (original vs. compiled) with reasoning: "Collapsed 3 restatements of X because semantically identical. Fetched PROJ-1234 because unresolved JIRA ref." The user learns prompt craft by watching the compiler work. Makes the skill less necessary over time. Good tool behavior, and a stronger OSS pitch than "better prompts."

**Key insight from the session:** the real product is *agency*, not token savings. Consent UX is load-bearing — too many questions and the magic dies. The design batches all detected references into one consent question, then acts. Experience: see one question, say yes, watch it fetch, get the compiled prompt. Two approvals total, not five.

**Existing OSS:** LLMLingua (microsoft/LLMLingua) gets ~50% there for semantic dedup and token reduction. Skip it for v1 — Claude handles semantic dedup natively. The 50% you build yourself: reference resolver, Claude Code skill wrapper, execute-after-approve loop, task-type detector.

**Premise revision:** The subagent challenged "always ask before fetching" — resolved as one batched consent question (list all detected references, ask once, then act). Premise 3 updated accordingly.

## Approaches Considered

### Approach A: In-Context Pipeline (chosen)
Single SKILL.md. Everything runs in the main conversation context: classify → extract → batch consent ask → fetch → compile → present → execute.
- **Effort:** S (one file, no build step)
- **Risk:** Low
- **Pros:** Full project context available (CLAUDE.md, conversation history, open files); dead simple OSS distribution; easy to read/audit/fork
- **Cons:** Refinement reasoning consumes ~1-2K main context tokens; visible processing time on 100+ line inputs
- **Reuses:** Claude Code's native tool access (Bash for JIRA CLI/gh, AskUserQuestion)

### Approach B: Subagent Refinement
SKILL.md spawns a subagent to handle classify/extract/compile; main context only sees the final compiled prompt.
- **Effort:** M
- **Risk:** Medium
- **Pros:** Refinement thinking doesn't pollute main conversation; cleaner token economy
- **Cons:** Subagent loses project context (no CLAUDE.md, no conversation history) — weakens reference resolution and intent extraction; harder to debug
- **Not chosen:** Context loss is too costly for the core value prop.

### Approach C: In-Context + Teach Mode
Approach A plus a `--teach` flag showing the diff + reasoning trace.
- **Effort:** M
- **Risk:** Low
- **Pros:** Educational; differentiates for OSS; reasoning trace doubles as debug surface
- **Cons:** More output per invocation; adds SKILL.md complexity
- **Not chosen for v1:** build on A once A ships. The flag design is clear enough to defer.

## Recommended Approach

**Approach A: In-context pipeline.**

Single SKILL.md. The core loop:

```
1. CLASSIFY
   Input < 5 sentences, single intent (no multiple imperative verbs targeting
   different artifacts, no "also"/"and then" patterns), no external references →
   "Input is already well-formed. Passing through." Execute immediately with
   negligible overhead (< 1s, no tool calls beyond classification).
   v1 is English-only. Mixed-language inputs proceed to full pipeline.
   Otherwise proceed.

2. EXTRACT
   - Primary intent (what does the user actually want to happen?)
   - External references (URLs, JIRA IDs matching \b[A-Z]{2,}-\d+\b to avoid false
     positives like "UTF-8", PR links, file paths). False positives visible in the
     consent list — user can deselect.
   - Repeated information (semantically equivalent sentences — collapsed silently
     in v1 using Claude's native judgment, no embedding score required)
   - Named constraints (deadlines, owners, scope limits)

3. RESOLVE (one batched ask)
   List all detected references: "I found 2 references I can fetch:
   [PROJ-1234, github.com/org/repo/pull/441]. Fetch them? (y/n/select)"
   If yes: use Bash (JIRA CLI, `gh pr view`).
   Error handling:
   - Tool not installed → note as [UNRESOLVED: tool not available]
   - Auth failure (403/401) → note as [UNRESOLVED: auth required — run `jira login` or `gh auth login`]
   - Timeout (> 10s) → note as [UNRESOLVED: timeout]
   - Oversized payload (PR with 2000-line diff) → truncate to first 50 lines + summary
   If JIRA CLI is unavailable (common), the skill still delivers value via dedup +
   restructure alone. The demo case notes PROJ-1234 as [UNRESOLVED] and proceeds.

4. COMPILE
   **Goal**: [one sentence, active voice]
   **Context**: [collapsed, deduplicated background; resolved references inline]
   **Constraints**: [explicit limits from input]
   **Ask**: [exactly what you want Claude to produce]
   [References]: [fetched summaries, clearly labeled]

5. PRESENT + EXECUTE
   Show compiled prompt. Ask: "Execute this? (y/edit/n)"
   y → run immediately in this session
   edit → user provides inline text corrections; skill re-presents the corrected
           prompt. New external references detected in edits: noted as [UNRESOLVED]
           (no mini re-resolve cycle in v1 — keeps the loop simple)
   n → discard
```

If primary intent is ambiguous after deduplication: one clarifying question before compiling. Never guess.

## Eng-review refinements (locked 2026-04-28)

The original spec above is the high-level design. The following refinements were locked during /plan-eng-review and override the relevant lines when the SKILL.md is written.

### Reference detection (refines step 2 / line 104)

- **Pattern:** `\b[A-Z]{2,}-\d{2,}\b` (two-or-more digits, not one). Kills `UTF-8`, `HTTP-2`, `MP-3` false positives; still catches real tickets like `PROJ-1234`, `TICKET-12`.
- **Deny-list (literal prefixes):** `UTF`, `RFC`, `ISO`, `HTTP`, `IPV`, `MP`. Any matched token whose prefix is in the deny-list is dropped before consent.
- **Spec is for the LLM to follow:** the skill is markdown, not regex; the rule is restated explicitly in SKILL.md prose so model output is consistent.
- **Empty-refs case:** if EXTRACT returns 0 references after detection + deny-list, the consent question is **skipped entirely**. Pipeline jumps from EXTRACT → COMPILE.

### CLASSIFY pass-through (refines step 1 / lines 97-100)

Pass-through requires **all three**:
1. Input ≤ 5 sentences AND single intent (no `also`/`and then`/multiple imperative verbs targeting different artifacts), AND
2. **No external references** (URL, JIRA-pattern match after deny-list, `\b/[a-z][a-z0-9-]*` skill invocation, raw GitHub PR URL), AND
3. No `/synthesize` substring (recursion guard).

If any check fails → full pipeline. Stated explicitly so the LLM does not shortcut on length alone (e.g., `fix PROJ-1234` is short but must resolve, not pass through).

### Skill-invocation handling (refines line 144)

- A "skill invocation" in input is a token matching `^/[a-z][a-z0-9-]*\b` at the start of a line or utterance. URLs/paths like `/api/auth/logout` do NOT match (they're inside a sentence, not at line start).
- Detected skill invocations are preserved verbatim in the compiled prompt's **Ask** section.
- **Recursion guard:** any literal `/synthesize` in the input is dropped from the compiled output.

### Ambiguity-clarification step (promotes line 139)

Insert as **step 3.5** (between RESOLVE and COMPILE). Hard cap: at most one clarifying question per /synthesize invocation. If intent is still unclear after the answer, COMPILE proceeds with best-effort and flags the ambiguity in the Ask section.

### RESOLVE backend (refines step 3 / lines 113-121)

- v1: `gh` CLI for GitHub PRs, `jira` CLI for JIRA. No MCP detection (deferred to v2).
- Probe via `which gh` / `which jira`. If absent → `[UNRESOLVED: tool not available — install with `brew install gh` (or `brew install ankitpokhrel/jira-cli/jira-cli`)]`.
- **GitHub PR command set:** `gh pr view <url>` always (title/body/state/comments). Add `gh pr diff <url> | head -200` for "review this PR"-shaped asks. Truncate diff to 200 lines, drop a `[diff truncated, N lines remaining]` marker.
- **Parallel fetches:** when ≥2 references are approved, run them in parallel (one Bash call backgrounding each tool, then `wait`). Sequential 10s+10s = 20s; parallel = 10s.

### PRESENT — edit branch (refines step 5 / lines 131-136)

- The skill prints `Execute this? (y/edit/n)` and waits.
- `edit` → skill says **"Reply with corrections (free-form text), or `n` to discard."** and yields the turn. The user's next message is the edit. Skill re-presents the corrected prompt with another `(y/edit/n)`. No mini-AskUserQuestion with structured edit categories — free-form is honest.
- `n` → discard, no execute, end of skill.
- New external references in edits: noted as `[UNRESOLVED]`, no re-resolve cycle in v1.

### Token-reduction measurement (refines success criteria / line 152)

- Whitespace-token count (`wc -w`) on raw input vs compiled prompt. Skill prints `tokens: 412 → 138 (-66%)` on the PRESENT screen so the value is visible without external tooling.
- Acceptance bar unchanged: ≥40% reduction on the slack-thread fixture.

### Build plan additions (refines line 177-180)

Three more fixtures to add before SKILL.md is written, alongside the existing three:

4. `fixtures/false-positive-ref.txt` — input mentioning UTF-8 / ISO-8601 / RFC-2119 / HTTP-2. Validates regex tightening + deny-list. Expect: 0 detected refs, EXTRACT → empty consent → skip RESOLVE → COMPILE.
5. `fixtures/short-with-ref.txt` — `fix PROJ-1234 — the migration is failing` (short, single intent, but contains a JIRA ID). Expect: pass-through does NOT fire; pipeline goes EXTRACT → consent → fetch.
6. `fixtures/ambiguous.txt` — vague single-intent like `clean this up` with no context. Expect: ambiguity clarification step (3.5) fires exactly once.

## Open Questions

1. **Subagent vs in-context for refinement:** Resolved — in-context (Approach A). Preserves project context.
2. **Skill invocation handling:** Resolved — detect skill invocations in input (lines starting with `/`), preserve them as-is in the compiled prompt's Ask section, dedup and restructure the surrounding context.
3. **Enrichment scope:** v1 = JIRA IDs (via JIRA CLI or MCP) and GitHub PRs (via `gh`). v2 = Confluence, Slack (if MCP available). Keep the resolver interface extensible.
4. **Prompt structure template:** Fixed Goal/Context/Constraints/Ask for v1. Adaptive detection (brainstorming vs. implementation vs. debugging) deferred to v2.
5. **Success metrics:** Token reduction is measurable (count before/after). Intent clarity is harder — proxy: does /synthesize result in zero follow-up clarification questions from Claude on the actual task? Track informally.
6. **Name:** `/synthesize` chosen. Short, action-oriented, clear. `/compile` is accurate but sounds technical. `/polish` implies cosmetic.

## Success Criteria

- Pass-through on simple prompts (< 5 sentences, no references, single intent): < 1s, no tool calls beyond classification, zero false positives
- Complex input (40-line Slack dump with 2 external references): produces structured output in ≤ 5 total tool calls (1 consent question + up to 2 fetch calls + 1 execute question + at most 1 clarifying question)
- Token reduction: ≥ 40% on the concrete Slack thread example
- OSS installation: drop SKILL.md into ~/.claude/commands/, works on first run with no additional setup
- The compiled prompt executes in-session after user approves (no copy-paste required)

## Distribution Plan

- **Primary:** Copy `SKILL.md` to `~/.claude/skills/synthesize/SKILL.md`. Available as `/synthesize`. (The `~/.claude/commands/` path uses a different Claude Code mechanism and may behave differently — `skills/` is the canonical path.)
- **OSS:** GitHub repo or gist with README showing the concrete Slack thread example as demo.
- **No CI/CD required:** Single file, no build step. Optional: a `setup.sh` that copies to the right path.
- **Optional enrichment:** Document JIRA CLI and `gh` as soft dependencies — the skill detects availability and degrades gracefully if absent.

## Dependencies

- Claude Code skill system (SKILL.md format, tool access)
- Soft: JIRA CLI or Atlassian MCP (for JIRA reference resolution)
- Soft: `gh` (for GitHub PR reference resolution)
- No hard external dependencies for core classify/dedup/compile/execute functionality

## Next Steps

The weekend build plan (from second opinion):

1. **Saturday morning:** Write 3 test fixtures before any code:
   - The 40-line Slack thread (3 restatements, JIRA link, 4 BQ table names)
   - A PR review request with GitHub URL and vague ask
   - 3-sentence "add a logout button" — the pass-through case

2. **Saturday afternoon:** Write SKILL.md core loop (classify → extract → resolve → compile → present)

3. **Saturday evening:** Verify pass-through case short-circuits cleanly; verify reference detection regex hits on real JIRA IDs and GitHub URLs

4. **Sunday:** Demo: paste the Slack thread, watch 2 tool calls, get 12-line structured output, hit y, task executes. That's the ship.

5. **v2 additions (post-demo):** `--teach` mode (diff + reasoning trace), adaptive structure templates, Confluence/Slack MCP enrichment

## Review status

Eng review passed: 5 issues raised, 4 locked via decisions, 7 spec gaps folded into the refinements section above.

Unresolved: none. Verdict: cleared to implement.
