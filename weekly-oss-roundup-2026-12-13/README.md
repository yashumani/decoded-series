# Weekly Open-Source Roundup — week ending Sunday 13 December 2026

> **The one line:** three projects climbed this week — a workspace that runs your whole fleet of coding agents in parallel, an engine that spreads a model across GPU, RAM and SSD, and agent memory that learns instead of replaying chat history.
>
> This is the full wiki behind the @yashumani.ai Weekly Open-Source Roundup Reel for 13 December 2026. Sources: Yashu's Open Source Trends Rankings tracker (briefings 6 – 12 December 2026), cross-checked against live GitHub trending and repo pages on 12 December 2026. Numbers change fast — check the live repo before quoting one.

---

## 1. Orca — parallel agents need isolation, not just speed

- **What:** A desktop workspace from StablyAI that runs many coding agents (Claude Code, Codex and others) in parallel, each in its own isolated Git worktree, so agents working at the same time never collide in the same files. MIT.
- **Traction:** Tracker, 12 Dec: briefing rank #6, 19,578 stars this week on GitHub Trending weekly. An independent 11 Dec snapshot put it at 18,651 stars/week. Live repo page 12 Dec: 177,420 stars total.
- **Who should care:** anyone running more than one coding agent at a time — the bottleneck stops being generation speed and becomes collisions, review and merge order.
- **The check:** product telemetry stays on until you switch it off (per an independent write-up of the product). Review what is collected, and review the permissions you grant, before connecting accounts or private repos.
- **Link:** https://github.com/stablyai/orca

## 2. Magnitude — fitting a model is not the same as running it fast

- **What:** An open-source inference engine that spreads a model across GPU VRAM, RAM and SSD. For mixture-of-experts models only about 5% of experts are active per token, and Magnitude prefetches experts across those tiers, so large open models can run on everyday Macs and PCs. Apache-2.0.
- **Traction:** Tracker, 9 Dec: rank #2, 1,585 stars today and 3,172 stars this week. Tracker, 12 Dec: rank #3, 7,587 stars this week. Live repo page 12 Dec: 18,212 stars total.
- **Who should care:** anyone who wants to run a large open model locally without buying a bigger GPU first — tiered memory can be the difference between "does not load" and "actually usable".
- **The check:** its speed benchmarks are self-reported. Measure first-token delay and throughput on your own machine, with your own model and prompt lengths, before planning around the headline numbers.
- **Link:** https://github.com/magnitudedev/magnitude

## 3. Hindsight — memory is a system, not a transcript

- **What:** Agent memory that learns, built around three operations — Retain, Recall and Reflect — instead of replaying raw chat history back into the context window. MIT.
- **Traction:** Tracker, 10 Dec: rank #2, 1,573 stars today on GitHub Trending daily, and still trending on 12 Dec. An independent tracker snapshot on 12 Dec put it at about 70,667 stars total. Live repo page 12 Dec: 71,906 stars total.
- **Who should care:** anyone building agents that run for more than one session — what the agent keeps, how it recalls it, and how it revises it decides whether memory helps or quietly misleads.
- **The check:** stored memory is not authority. Trial it with fictional context and a rule you then withdraw, and see whether the withdrawn rule still leaks into later answers.
- **Link:** https://github.com/hindsightai/hindsight

---

## Near misses (checked, not picked)

- **OpenUI** — 5,928 stars this week, but already pick #2 in the 6 Dec edition; excluded by the prefer-uncovered rule.
- **Awesome Design MD** — 6,680 stars this week (8 Dec); a design-system text collection with a weaker AI teaching fit for this page this week.
- **Archify** — 4,283 stars this week (9 Dec); checked, held behind the three picks on traction plus teaching value.
- **OpenWorker** — 2,300 stars this week (9 Dec); still beta, with unsigned Windows builds — a caution flag for a roundup recommendation.
- **Context Mode** — #1 on 11 Dec at 469 stars today; strong daily rank, smaller absolute traction than the three picks.
- **Hugging Face side** — the week's HF tracker entries were mostly papers and datasets (for example Physical-Engineering's Last Exam dataset, 944,098 downloads, gated). No HF model outranked the three GitHub picks on traction plus teaching value this week.
