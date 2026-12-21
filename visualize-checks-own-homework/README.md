# Visualize: The Skill That Checks Its Own Homework — and the Empty Human Registry

**Visualize** (github.com/Aaryan1524/Visualize, MIT) is an open-source agent skill in the SKILL.md sense: the repository is the skill folder, cloned into `~/.claude/skills/`, `~/.agents/skills/` or the Antigravity skills path, and invoked as `/visualize …` (or `$visualize` in Codex). It turns a one-line prompt into an interactive lesson. Every claim below was graded against the repo itself — README, SKILL.md and repo structure — verified live on 2026-12-13 (teardown 143).

## What it builds

- A **router** sends each prompt to one of two deterministic rendering engines:
  - **Engine A** — Three.js orthographic matte-clay 3D CAD with procedural GLSL volumetrics (airflow, exhaust, flames) for physical objects and machines.
  - **Engine C** — Braun/Rams-style tactile 2D instruments for algorithms, systems, ML and math.
- Output is **one standalone offline HTML file**: step-through lesson, orbit/tactile controls, light/dark themes, live telemetry, offline Kokoro voiceover, What-If variants, Tune sliders, and a "Now You Try" prediction/practice challenge.
- The examples in the gallery are real in-repo source projects — turbofan-studio, raptor-engine, V6-class engine projects, LRU, multi-agent, attention and ~20 more. They are the maintainer's own skill-generated, curated best cases: real artifacts, not independent user results.

## The verification stack, graded layer by layer

| Layer | Grade | Note |
|---|---|---|
| Simulation-model checks | VERIFIED | Every lesson is built on a single pure function, `simModel(params, variant, t)` — the one source of truth driving the animation, the on-screen telemetry, and the "Now You Try" answers, so the figure cannot drift from the numbers it teaches. Each lesson ships unit tests for its model, and the checker replays declared benchmark/reference cases, including deliberately-wrong nearby answers written before the model is coded. This verifies internal and declared consistency — not that the model matches reality. |
| Headless-Chrome verification | VERIFIED | `scripts/check-studio.mjs` is an ~1,800-line gate that launches headless Chrome and audits the finished HTML: runtime contract, console/page errors, unexpected external requests, callout overlap, bad telemetry values, the Evidence panel — plus a pixel-level canvas non-blank analysis. A flat or empty canvas fails. It exits non-zero listing every failure. |
| Evidence layer | VERIFIED, self-bounded | Primary sources collected before coding, excerpts pinned by hash, claims mapped to titles/narration/callouts/challenges, refresh dates, and a checker that matches cited excerpts against saved source text. The README states its own limit: reviewers "must reopen the originals to judge meaning and context… It cannot guarantee accuracy or certify an expert opinion." |
| Blind AI verifiers | VERIFIED as a mechanism | SKILL.md mandates two parallel, fresh-context, read-only agent verifiers per lesson — a Concept/Evidence/Physics auditor and a Visual Design director who sees only screenshots — with a fix loop capped at two rounds. A genuine worker≠checker implementation. But the "independent reviewers" are subagents, preferably of a different model family — not independent people. |
| Human reviewers | PARTIAL — mechanism real, registry empty | Public Commons/gallery lessons require two signatures from registered human reviewers (Ed25519 keys, `scripts/reviewer.mjs`, registry in `trust/reviewers.json`, author barred from signing). The registry ships — and still is — empty: `{"reviewers": []}`. The trust README is titled "Enrolling the first reviewers." As of filing, no human independent review has happened on any lesson, because there are no enrolled humans to do it. |

**Headline verdict: PARTIAL.** The automated verification (sim-model checks, headless-Chrome QA, blind agent verifiers, evidence pinning) is real, coded, and unusually thorough for a one-month-old project; the human "independent reviewers" layer is a designed, cryptographically serious system with zero reviewers enrolled — scaffolding presented in the post's compression as a running practice.

## The framing caveats

- **Young and fast, not yet durable.** The repo was created 2026-11-11 — one month before the source post — with 1,942 stars, 220 forks and 257 commits at filing (2026-12-13). A launch curve, not a track record.
- **The version in the post is already stale.** The screenshot showed v3.2.0, current on 2026-12-11; v4.0.0 shipped the next day. Anyone installing from the post gets a major-version jump whose changelog they should read first.
- **It is a heavy pipeline.** Node ≥24 plus Chrome required; recent CI runs take 42–50 minutes; per-lesson cost receipts are a built-in feature precisely because a lesson is not cheap to produce.
- **CI passing: VERIFIED.** The badge points at a real workflow (157 runs at filing); the latest run on `main` concluded success.

## The durable lesson

A checker can exist and still check nothing that matters if nobody staffs the last gate. Visualize enforces worker≠checker in code for its automated layers — and then publishes the one layer it cannot automate, the human registry, as an empty file with the enrollment doc still titled "first reviewers." Grade verification claims layer by layer: the layer with zero participants is the layer the headline quietly borrows.

## Sources

- The repo: https://github.com/Aaryan1524/Visualize (README, SKILL.md, `trust/reviewers.json`, `scripts/check-studio.mjs`, `src/review/`, `src/validation/`; created 2026-11-11, MIT)
- The source post (RammCodes, 2026-12-11): https://www.instagram.com/p/Dg0TM3iI-09/

_Nothing in the repo was built or run for this check; grades rest on the repo's own code and documentation, read 2026-12-13._
