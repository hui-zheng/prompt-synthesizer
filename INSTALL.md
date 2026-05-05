# Installing `/synthesize` for Claude Code

A one-file skill. No build step, no server, no API keys.

## Requirements

- [Claude Code](https://docs.claude.com/en/docs/claude-code) installed and working
- Optional: [`gh`](https://cli.github.com/) for GitHub PR resolution
- Optional: [`jira-cli`](https://github.com/ankitpokhrel/jira-cli) for JIRA resolution

The skill works without `gh` or `jira-cli`. Unresolvable references render as `[UNRESOLVED]` with an inline install hint.

## Install

```bash
mkdir -p ~/.claude/skills/synthesize
curl -fsSL https://raw.githubusercontent.com/<owner>/<repo>/main/SKILL.md \
  -o ~/.claude/skills/synthesize/SKILL.md
```

Or if you've cloned the repo:

```bash
mkdir -p ~/.claude/skills/synthesize
cp SKILL.md ~/.claude/skills/synthesize/SKILL.md
```

That's it. Open a new Claude Code session and `/synthesize` is available.

## Verify

In Claude Code, type:

```
/synthesize
```

Claude should acknowledge the skill. Paste a messy multi-source input and watch the pipeline run.

## Quick demo

Paste this into Claude Code:

```
/synthesize

hey team wanted to document the decision we landed on yesterday

so we're going to combine the search index rebuild with the analytics pipeline upgrade
basically the decision is: bundle search index rebuild with analytics pipeline upgrade
we decided to combine these two workstreams - search index rebuild + analytics pipeline upgrade

the ticket with full context is PROJ-1234

what I need: can you help me think through the risks of doing these two migrations simultaneously?
```

Expected behavior:
1. Skill detects `PROJ-1234` and asks once whether to fetch it.
2. If you approve and `jira` is installed, it fetches the ticket; otherwise it marks `[UNRESOLVED]`.
3. It collapses the three restatements into one, produces a `Goal / Context / Constraints / Ask` block.
4. It copies the compiled prompt to your clipboard via `pbcopy` (or `wl-copy` / `xclip` on Linux) and prints `Copied to clipboard. Reply with corrections if any, otherwise the prompt is ready to use.`
5. Reply with corrections to refine and re-copy, or paste the clipboard contents wherever you want to run the prompt.

## Optional dependencies

### GitHub PRs

```bash
brew install gh
gh auth login
```

After this, paste a `github.com/<org>/<repo>/pull/<n>` URL inside a `/synthesize` input and the skill can fetch the PR body and diff with your consent.

### JIRA tickets

```bash
brew install ankitpokhrel/jira-cli/jira-cli
jira init
```

After this, paste any token like `PROJ-1234` and the skill can fetch the ticket with your consent.

## Uninstall

```bash
rm -rf ~/.claude/skills/synthesize
```

## Troubleshooting

**`/synthesize` doesn't appear.** Confirm the file is at exactly `~/.claude/skills/synthesize/SKILL.md` and restart Claude Code. The skill name comes from the `name:` field in the YAML frontmatter, not the directory.

**Skill runs but never fetches references.** That's expected if `gh` or `jira` isn't on `PATH`. The compiled prompt will include `[UNRESOLVED: <tool> not in PATH — install via ...]` so you know which dependency to add.

**Auth errors during fetch.** Run `gh auth login` or `jira login`. Errors like `401`, `403`, or stderr containing `auth` get mapped to `[UNRESOLVED: auth required — run jira login / gh auth login]`.

**Want to see what the pipeline is doing.** Read `SKILL.md`. It is the implementation — no compiled binary, no hidden config.
