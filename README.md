# prompt-synthesizer

`/synthesize` — a Claude Code skill. Paste a messy multi-source prompt; get back a structured one and run it in the same session. Resolves JIRA tickets and GitHub PRs along the way, with your consent.

Paste a long Slack thread or meeting dump that mentions a JIRA ticket and a PR URL. The skill collapses the duplicates, asks once whether to fetch the references, then produces a clean `Goal / Context / Constraints / Ask` block. It lands on your clipboard, ready for any feedback before you use it.

## Why

Power users paste messy prompts into Claude Code daily — Slack threads, meeting notes, JIRA links, decision summaries. Claude handles each adequately, but four costs accumulate:

1. Repeated info from copy-paste burns tokens and confuses intent.
2. JIRA and PR links sit as dead text unless you ask for them explicitly.
3. Vague asks get guessed at instead of clarified.
4. A 40-line dump runs roughly 4× the tokens of the equivalent structured prompt.

`/synthesize` is a prompt compiler with a linker. It parses, deduplicates, fetches references on consent, then compiles and copies the result to your clipboard so you can review, tweak, and paste.

## Quick start

```bash
mkdir -p ~/.claude/skills/synthesize
cp SKILL.md ~/.claude/skills/synthesize/SKILL.md
```

Then in Claude Code: `/synthesize` followed by your messy input.

Full instructions in [INSTALL.md](./INSTALL.md).

## How it works

```
1. CLASSIFY — short, single-intent, no references? Pass through.
2. EXTRACT  — intent, references, duplicates, constraints.
3. RESOLVE  — one batched consent question, then parallel fetches.
4. COMPILE  — Goal / Context / Constraints / Ask.
5. PRESENT  — Copy to clipboard, ready for any corrections.
```

Full pipeline in [SKILL.md](./SKILL.md). Design rationale and alternatives considered in [design.md](./design.md).

## Soft dependencies

| Tool | Used for | Without it |
|---|---|---|
| [`gh`](https://cli.github.com/) | GitHub PR resolution | PRs marked `[UNRESOLVED]` |
| [`jira-cli`](https://github.com/ankitpokhrel/jira-cli) | JIRA ticket resolution | Tickets marked `[UNRESOLVED]` |

The skill works without either. It marks missing tools inline so you know which to install.

## Project structure

```
SKILL.md       the skill itself — copy this to ~/.claude/skills/synthesize/
INSTALL.md     install + verify + troubleshoot
design.md      design rationale, premises, alternatives
fixtures/      input fixtures with expected behavior
CLAUDE.md      contributor notes
```

## Contributing

The skill is a single markdown file. Read `SKILL.md`, edit, drop into `~/.claude/skills/synthesize/`, and verify against the inputs in `fixtures/`. Each fixture's header lists the expected behavior and tool-call count.

## License

See [LICENSE](./LICENSE).
