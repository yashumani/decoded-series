# Antigravity Plugins, Checked — 5 "plugins," graded against Google's own definition


A viral carousel (Outskill, @outskill.io, 2026-12-01) listed "5 Plugins That Supercharge Google Antigravity." Every tool on it is real, and every one-line description is accurate. The headline word is the problem: in Antigravity, "plugin" has a precise technical meaning, and only two of the five meet it.

## The definition (Google's own docs)

Google Antigravity is Google's agent-first IDE. Its documentation defines a **plugin** as a single versioned bundle — skills, MCP servers, rules, custom agents/subagents, and lifecycle hooks — packaged behind a `plugin.json` manifest, installed in one click from the Marketplace (Customizations → Marketplace) or with `agy plugin install <name>`. Antigravity also supports MCP natively through its MCP Store / `mcp_config.json`. So three different attachment mechanisms exist — native plugin, MCP server, and technique — and they carry different trust, cost, and maintenance profiles.

## The verdicts

| Tool | What it is | Antigravity relationship |
|---|---|---|
| CodeRabbit | AI code review (CodeRabbit Inc.) | **Native Marketplace plugin** (`agy plugin install coderabbit`), plus an IDE extension |
| Conductor (gemini-cli-extensions) | Spec-driven development: context → spec & plan → implement | **Native plugin** (`agy plugins install` from its repo) |
| Context7 (Upstash) | Version-specific docs and code examples via two MCP tools | **Via MCP** — a server Antigravity accepts; no plugin bundle |
| Mobbin | Design-reference library (600,000+ screens) with an official MCP server | **Via MCP** — maker documents Antigravity as a client; **paid-plan gated** (Pro, Team, Enterprise); returns references, not design tokens |
| Ralph Loop | Geoffrey Huntley's technique (July 2025): a Bash loop re-feeding one prompt file to a fresh agent process | **Technique, not a plugin** — no official Antigravity plugin; community wrappers only |

**Headline verdict: PARTLY VERIFIED — 2 native plugins, 2 MCP attachments, 1 technique.**

## The traps a buyer hits

- **The Conductor name trap.** The plugin on the list is from the `gemini-cli-extensions` org. Searching "Conductor" lands most people on Melty Labs' conductor.build — a Mac app for running agents in parallel worktrees. A different product; not this plugin.
- **Mobbin's paid gate.** The carousel's "gives the agent access" is true only on paid plans, and what the agent receives is screen imagery plus metadata — references to imitate, not tokens or rules.
- **Ralph is free and demanding.** It costs nothing and is a discipline, not an install: one item per pass, state on disk, and backpressure (tests/checks that reject bad output) — without backpressure, a loop that never stops is a persistence mechanism, not a quality mechanism.

## The durable lesson

On agent platforms, "plugin" is becoming the generic creator word for "anything that attaches to an agent," while the platforms give it a strict meaning underneath. Before installing anything from a list like this, ask which of the three it is: for a plugin, *what does the bundle contain and who signs it*; for an MCP server, *what tools does it expose and what does it cost*; for a technique, *what discipline does it demand*.

## Sources

- The list, checked: Outskill carousel (2026-12-01) — https://www.instagram.com/p/DgZ69uUI76W/
- Google Antigravity and its plugin documentation — https://antigravity.google
- CodeRabbit's Antigravity plugin — https://docs.coderabbit.ai/cli/antigravity
- Conductor (gemini-cli-extensions) — https://github.com/gemini-cli-extensions/conductor
- Context7 (Upstash) — https://github.com/upstash/context7
- Mobbin MCP documentation — https://docs.mobbin.com/mcp
- Ralph Loop: Geoffrey Huntley, "Ralph Wiggum as a 'software engineer'" (2025-07-14)

_Grades rest on maker documentation and Google's docs; none of the five was installed or run for this check._
