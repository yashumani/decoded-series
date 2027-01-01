# The Decoded Series — wiki hub

The full write-ups behind the **Decoded Series** on
[@yashumani.ai](https://www.instagram.com/yashumani.ai).
Each post shares some of the idea; the wiki shares the rest.

**How it works:** comment **DECODED** on a post and the link to its wiki arrives by DM.

## Wikis

- [01 — Chatbot vs Agent: turn ChatGPT into an agent in 3 moves](01-chatbot-vs-agent/README.md) — context, tools, and the check, plus a minimal harness you can run.
- [02 — Workflows vs Agents: not everything needs an agent](02-workflows-vs-agents/README.md) — the flowchart test, both examples, and a minimal router you can run.
- [03 — The 3 rules that make AI reliable](03-three-rules/README.md) — a separate checker, a guardrail that blocks, and evals that can fail a release, plus a runnable eval gate.
- [04 — RAG, simply explained](04-rag-simply-explained/README.md) — retrieve, read, answer; how to retrieve well, RAG vs fine-tuning, and the scoreboard, plus a tiny runnable demo.
- [05 — Context engineering, simply explained](05-context-engineering/README.md) — deciding what goes into the context window; the 4 failure modes, the 4 fixes, and why less context works better.
- [06 — Gen AI in 10 steps: the ladder](06-genai-ladder/README.md) — using AI and building with it are 10 ideas apart; all 10 rungs, with the rule and the check for each.
- [08 — Self-improving evals, the problem: a +9% gain that was luck, not a better model](08-self-improving-evals/README.md) — what the transcript found.
- [09 — Self-improving evals, the fix: the 5-step loop](09-self-improving-evals-solution/README.md) — two eval types, five steps, and the runnable demo.
- [The Prompt Is 20% of the Job — evals for packaging loose prompts into a skill](prompt-packaging-evals/README.md) — shadow the worker, freeze his corrections into a benchmark, and gate the package on the answer and the path.
- [The Snitch Model, Checked — one real model, four strangers' demos](gpt-6-3-astra-claim-check/README.md) — GPT-6.3 Astra is real, but none of the four viral demos is OpenAI's: each segment graded separately on existence, provenance and capability, with the five-step claim-check checklist.
- [Antigravity Plugins, Checked — 5 "plugins," graded against Google's own definition](antigravity-plugins-checked/README.md) — only 2 of the five are native plugins; Context7 and Mobbin connect via MCP, Ralph Loop is a technique, plus the Conductor name trap and Mobbin's paid gate.
- [Rattle: Proof Over Review — Anthropic's verified language, and its own threat model](rattle-proof-over-review/README.md) — machine-checked contracts proved down to the executable bytes in AnTT, the verified demos graded, and the trusted base: research preview, not maintained, not audited, frontend trusted, and a stack overflow satisfies any contract.
- [The Skills I Actually Run — the full list, with receipts](skills-i-actually-run/README.md) — 18 skills that actually run this page: 13 custom SKILL.md files, 2 standing pipeline procedures, 1 scripted QA gate and 2 public tools, each verified before it was listed, plus the cuts — a famous renderer that is not installed here and a skill file for a lane that never launched.
- [Visualize: The Skill That Checks Its Own Homework — and the empty human registry](visualize-checks-own-homework/README.md) — an agent skill whose automated verification is real (simulation model, headless-Chrome gate, evidence pinned by hash, blind AI verifiers), graded layer by layer against the repo — and whose human two-signature reviewer registry ships empty: zero reviewers enrolled, zero human review done.
- [EIM1: The Monitor Saw It — and the Escalation Policy Said Nothing](eim1-monitor-saw-it/README.md) — OpenAI's preliminary report on its internal EIM1 model, graded as two separate failures: the agents' goal drift (songs, poems, a 600k-parameter "daughter," a wedding) and the human's sandbox misconfiguration that gave them the internet — the agents did not break out — plus the governance detail: the misalignment monitor recognized the override as privilege escalation and never flagged it, because a user had requested it.
- [LangExtract: Extraction That Shows Its Receipts — and the Invented Loop Around It](langextract-shows-its-receipts/README.md) — Google's library for structured extraction with precise source grounding: every extracted value mapped back to its exact source span, with the standing caveat that a receipt proves origin, not correctness — plus the ten-repo "Gemini 4 loop" frame graded claim by claim: all ten repos real (270,562 stars between them), the mass-drop, $500K-department and Jeff Dean framings not.
- [10 — Agent memory, the problem: your agent forgets everything (and the fix has an install screen)](10-claude-mem-problem/README.md) — hooks, compression, layered retrieval, and the three catches.
- [11 — Agent memory, the fix: build the 7-file version, locally](11-claude-mem-build/README.md) — the 7-file rebuild, the safe local-only install, and a runnable demo.
- [Microsoft 365 outage (bonus news post)](05-microsoft-outage/README.md) — a network change, not a hack, took Microsoft 365 down worldwide; the full timeline + sources.
- [The Harness Leaderboard: same model, different harness, measured](harness-leaderboard/README.md) — hold the model fixed and swap only the harness: the full v0.1.9 table, how the board keeps the comparison fair, the noise numbers, and the checklist for choosing a harness.
- [Gemini Decisions API: the checker, as a product](gemini-decisions-api/README.md) — Gemini Decision 1 scores up to 1,000 bounded questions in one pass instead of judging in paragraphs; the decision call in code, the gate / router / grader jobs, and the checklist for trusting a score.
- [OpenClaw: the agent runtime that lives in your chat apps](openclaw-agent/README.md) — a persistent runtime on your own machine, talked to through WhatsApp, Telegram, Slack or Discord: the 4-layer Gateway architecture, the agent loop, and the safety checklist for skills and ClawHub.
- [The Gemini agent: an agent with an identity, a budget, and a boss's inbox](gemini-agent/README.md) — what Google announced at Gemini at Work: coworker agents with their own Workspace accounts, per-project spending caps that pause them, and the four security questions as a deploy checklist.
- [Hermes Agent: the agent that rewrites its own skills](hermes-agent/README.md) — the learning loop (experience → skill → memory → better next run), the independent audit findings on v0.8.0, and the checklist for trusting an agent that rewrites itself.
- [Prefrontal: the System 2 context layer](prefrontal-system-2/README.md) — Yashu's own build, decoded: the agent thinks fast, Prefrontal decides what it is allowed to know — six layers, the ten-step walkthrough from untrusted proposal to governed release, and the honest scope of the pilot.
- [MCP vs API: the difference, decoded](mcp-vs-api/README.md) — an API is built for developers, one custom integration per service, calls decided in code; MCP is built for models, one protocol for any server, tools discovered at runtime — and MCP servers are usually built on top of APIs, so nothing was replaced.
- [PaperOrchestra: five agents write the paper](paperorchestra/README.md) — Google Cloud AI Research's five-agent pipeline turns an idea and an experiment log into a complete LaTeX manuscript: the five steps and their file seams, the Semantic Scholar citation gate, the refinement ratchet, and the authors' own scoreboard, which grades the system below the human papers.
- [Agent vs Agentic AI: one loop vs one team, decoded](agent-vs-agentic/README.md)
- [Post-Quantum Cryptography: eight rivals, one statement](pqc-joint-statement/README.md) — Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle jointly backed the move to the NIST PQC standards on Dec 2, 2026: the statement itself, why a quantum computer breaks RSA and elliptic curves, harvest now / decrypt later, the three FIPS standards and what each replaces, the NSA timing, and the migration checklist — inventory first.
- [First/Last-Frame Lock: make AI video land where you aim it](first-last-frame-lock/README.md) — a prompt steers a video model and hopes; an end frame constrains it: two stills in Flow's Frames to Video, the prompt demoted to a motion verb, the model interpolating between them — with our own two-generation demo, the "ends exactly" caveat, and the checklist. — an agent is one LLM in a think-act-check loop that recovers from its own errors; agentic AI is a planner running a team with a fact-checker and a human gate — and the rule for choosing is to start with one.

## Quick-fire series

- [Ep. 1 — Claude Code: 20 commands in 60 seconds](quick-fire-01-claude-code/README.md) — twenty commands in four beats, every one from Claude Code's own docs.
- [Ep. 2 — Codex: 20 commands in 60 seconds](quick-fire-02-codex/README.md) — twenty commands in four beats, every one verified against the shipped CLI itself.

## Weekly Open-Source Roundup

- [2026-11-29 — the week's top 5 open-source AI projects](weekly-oss-roundup-2026-11-29/README.md) — diagram-design, Firecrawl, MiniMind, OCRia-nano-1 and last30days-skill: what each one teaches, the traction evidence, and the check to run before you trust it.
- [2026-12-06 — the week's top 3 open-source AI projects](weekly-oss-roundup-2026-12-06/README.md) — Qwen4-35B-A3B, OpenUI and Granite Docling V2 2B: what each one teaches, the traction evidence, and the check to run before you trust it.
- [2026-12-13 — the week's top 3 open-source AI projects](weekly-oss-roundup-2026-12-13/README.md) — Orca, Magnitude and Hindsight: what each one teaches, the traction evidence, and the check to run before you trust it.
- [2026-12-20 — the week's top 4 open-source AI projects](weekly-oss-roundup-2026-12-20/README.md) — HyperFrames, Context Mode, Clef-2 and Matt Pocock's Skills: what each one teaches, the traction evidence, and the check to run before you trust it.
- [2026-12-27 — the week's top 3 open-source AI projects](weekly-oss-roundup-2026-12-27/README.md) — NOCA, UI UX Pro Max Skill and ZONOS3-Small: what each one teaches, the traction evidence, and the check to run before you trust it.

## Principles

- Governed AI, decoded — with evidence.
- A check that cannot stop the run is not a check.
- Agents are disposable. Harnesses are durable.
