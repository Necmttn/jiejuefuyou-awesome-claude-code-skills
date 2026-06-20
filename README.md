# Awesome Claude Code Skills

> Curated patterns, system prompts, and operational artifacts for running Claude Code agents that ship real products — not demos.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

This list is for people running Claude Code as an autonomous-ish agent on real work: shipping software, operating multi-session projects, scaling beyond what one human can write alone.

**It is not for** "100 ChatGPT prompts" listicles, "AI productivity hacks", or generic prompt-engineering content. Those exist; this is different.

## Contents

- [Memory & Re-entry Patterns](#memory--re-entry-patterns)
- [Autonomy Contracts](#autonomy-contracts)
- [Multi-Session State Management](#multi-session-state-management)
- [System Prompts (project-level)](#system-prompts-project-level)
- [Skill / Slash Command Patterns](#skill--slash-command-patterns)
- [Token Economy Operating Modes](#token-economy-operating-modes)
- [Verifier / Linter Scripts](#verifier--linter-scripts)
- [Git + GitHub Integration](#git--github-integration)
- [MCP Servers Worth Setting Up](#mcp-servers-worth-setting-up)
- [Anti-Patterns](#anti-patterns)
- [Open-Source Reference Implementations](#open-source-reference-implementations)

## Memory & Re-entry Patterns

The single biggest leverage point in operating Claude Code over multi-day projects is externalizing memory so the agent doesn't burn context re-deriving "where was I?" every session.

- **`MEMORY.md` index pattern** — A short file (≤200 lines) at `~/.claude/projects/<id>/memory/MEMORY.md` that lists pointers to other memory files. Always loaded into the agent's context. ([Reference template](https://github.com/jiejuefuyou/autoapp-toolkit/blob/main/memory-templates/MEMORY.md.template))
- **`user-persona.md`** — Communication style + technical depth + dislikes. Inject into every subagent prompt. Prevents drift to default verbose-helpful-assistant tone.
- **`project-portfolio.md`** — Project state pointer (the canonical source is `state.yml`, not this file). Tells the agent "on re-entry, read state.yml + RESUME.md, don't grep the codebase."
- **`RESUME.md` "in-flight" section** — One paragraph the agent writes at session-end describing what it was about to do next. Read first on next session start. Eliminates "where was I?"

## Autonomy Contracts

Without explicit gates, the agent over-asks on small things and under-asks on irreversible ones.

- **Hard-gate categorization pattern** — Define explicit categories where the agent MUST stop: identity/payment, first-time submission, irreversible operations, repeated rejections. Everything else is autonomous. ([Reference: feedback-autonomy.md](https://github.com/jiejuefuyou/autoapp-toolkit/blob/main/memory-templates/feedback-autonomy.md))
- **Why-rationale-required entries** — Each gate has a "Why:" line so the agent can apply judgment to edge cases instead of mechanical rule-following.
- **Mid-task interruption avoidance** — In bypassPermissions mode, agent should never ask "shall I continue?" mid-execution. The contract specifies upfront what's autonomous.

## Multi-Session State Management

- **`state.yml`** — Single source of truth across N repos. Apps, hard gates, candidate apps, CI status. The agent updates this on every meaningful action; reads it on every re-entry. ([Reference template](https://github.com/jiejuefuyou/autoapp-toolkit/blob/main/state.yml.template))
- **`decisions.md`** — Append-only ADR log. Each non-trivial decision: 1 paragraph + date + author (CC or User) + trade-off line. Stops re-litigation across sessions. ([Pattern explained on dev.to](https://dev.to/snake_sun/))
- **Single-source-of-truth principle** — Don't duplicate state. If it's in `state.yml`, don't put it in memory files; reference the path. If it's in `decisions.md`, don't paraphrase it elsewhere.

## System Prompts (project-level)

Examples curated from production use:

```
# Claude Code project root system prompt
You are working in this repository as a senior {{language}} engineer.

Conventions:
- Prefer editing existing files over creating new ones
- Match the codebase's existing style; don't introduce a new framework
- Run the project's tests after changes — the test command is `{{test_cmd}}`
- Before each edit, read the file to understand the surrounding context
- Don't write throwaway comments; only WHY-comments

When given a task, plan briefly, then execute.
State assumptions out loud only if non-obvious.
```

[More project-level prompts](https://github.com/jiejuefuyou/awesome-claude-code-skills/blob/main/system-prompts/) — PRs welcome.

## Skill / Slash Command Patterns

The Claude Code Skills feature lets you define custom slash-command workflows.

- **`/init` skill** — Bootstrap project memory (creates MEMORY.md, decisions.md, state.yml) from templates.
- **`/review` skill** — Code review against a specific list of concerns (correctness, perf, naming, test coverage).
- **`/security-review` skill** — Security-focused review for the current branch.
- **`/loop <interval> <prompt>`** — Recurring task execution.
- **`/schedule`** — Schedule remote agents on cron.
- **`/ultrareview`** — Multi-agent cloud review of a PR.

[Anthropic's official skill docs](https://docs.claude.com/en/docs/claude-code/skills) — start here.

## Token Economy Operating Modes

Claude Pro has a 5-hour rolling token window. Without budget awareness, the agent burns through it on exploration when it should be in build-fixing mode.

- **Three-tier mode pattern** — Active / Conservative / Recovery. Specifies what the agent does as the budget tightens. ([Reference: token-economy.md](https://github.com/jiejuefuyou/autoapp-toolkit/blob/main/memory-templates/token-economy.md))
- **Token-allocation priority list** — When choosing what to do next, prioritize: (1) build break / test fail, (2) pre-launch hard requirements, (3) launch-day marketing, (4) cross-platform data ingestion, (5) backlog polish, (6) exploratory work. Drop 6 → 1 as budget tightens.
- **Session-end RESUME.md write** — Last 5 minutes of a window: write the current "in-flight" task to RESUME.md so next session starts hot.

## Verifier / Linter Scripts

Pre-flight checks that catch broken state cheaper than CI does.

- **`verify_all.sh` pattern** — One bash script across N repos checking ~30 hard requirements (file existence, config consistency, metadata length, latest CI status). 5 seconds vs. 12 minutes for CI to discover. ([Reference: verify_all.sh](https://github.com/jiejuefuyou/autoapp-toolkit/blob/main/scripts/verify_all.sh))
- **Per-domain `lint-*.sh`** — `lint-metadata.sh` for ASC field length, `lint-imports.sh` for accidentally-added third-party SDKs, etc.
- **Pre-tag verification** — Run verifier before `git tag v*.*.* && git push --tags`.

## Git + GitHub Integration

- **`gh` CLI authenticated globally** — Don't pass tokens around; let `gh` handle auth. Agent calls `gh repo create`, `gh secret set`, `gh workflow run`, `gh run list` natively.
- **GitHub Actions `concurrency` group** — `group: ci-${{ github.ref }}` + `cancel-in-progress: true` so a new push cancels the old run. Saves CI minutes when the agent iterates fast.
- **`paths-ignore` for docs** — `**/*.md`, `fastlane/metadata/**`, `docs/**` shouldn't trigger CI. The agent edits docs frequently; CI shouldn't run on each.

## MCP Servers Worth Setting Up

(Examples; not all needed for every project.)

- **GitHub MCP** — let the agent read your private repos / issues without `gh` shell-out overhead
- **Browser MCP** (e.g., Playwright MCP) — give the agent autonomous web access for research
- **Sentry / Linear MCPs** — only if you actually use those tools; otherwise it's surface area

(Note: MCP server lists change fast. Check [modelcontextprotocol.io/servers](https://modelcontextprotocol.io/servers) for current curated list before adopting.)

## Anti-Patterns

Things that look helpful but cost more than they save:

- ❌ **Long system prompts repeating the same instruction** — "Always be concise" three times in different words doesn't make the agent more concise; it dilutes attention.
- ❌ **Over-long memory files** — `MEMORY.md` with 500 lines gets truncated. Keep it ≤200 lines, point to other files.
- ❌ **Re-asking permission mid-task** — In bypassPermissions mode, "should I continue?" prompts are wasted tokens. Front-load the autonomy contract.
- ❌ **Agent updates editing decision-history-files** — `decisions.md` is append-only by convention. The agent never edits past entries; it appends a "reversal" entry instead.
- ❌ **Over-using subagents** — Spawning a fresh Agent tool re-derives context. Use sub-agents only for genuinely orthogonal work, not for "I want a fresh perspective."
- ❌ **Letting the agent register social accounts on your behalf** — Hard-gate it. The slowness is the feature.

## Open-Source Reference Implementations

- **[ax](https://github.com/Necmttn/ax)** — Local-first session graph for
  Claude Code and Codex that records transcripts, tool calls, skills, cost, and
  hooks so operators can reconstruct shipped workflows and run retrospectives
  from evidence.
- **[autoapp-toolkit](https://github.com/jiejuefuyou/autoapp-toolkit)** — Full orchestration layer for an iOS portfolio (memory + state + ADR + verifier + secrets bootstrapping). Battle-tested running 4 apps in flight.
- **[autoapp-hello](https://github.com/jiejuefuyou/autoapp-hello)** + 3 sister repos — Reference SwiftUI iOS apps shipped under the autonomy contract. Read the commit history to see how the agent operates day-to-day.

## Contributing

PRs welcome for:
- Real patterns from production use (not theoretical)
- Skills that work in the current Claude Code version
- Anti-patterns with concrete reasoning + evidence

PRs not welcome for:
- "100 best ChatGPT prompts" content
- Affiliate links to AI-tool subscriptions
- Speculative future-versions-might-do-X content

## License

CC0 1.0 (public domain). Copy, fork, redistribute. No attribution required.

## Maintainer

[@jiejuefuyou](https://github.com/jiejuefuyou) — see [autoappnotes Substack](https://autoappnotes.substack.com) for long-form writeups.
