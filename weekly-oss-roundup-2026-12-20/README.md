# Weekly Open-Source Roundup — Sun 20 Dec 2026

The top 4 open-source AI projects of the week (tracker briefings 14–19 Dec 2026, cross-checked live on GitHub trending mirrors and Hugging Face on 19 Dec 2026), ranked by traction + teaching value. None were covered in Roundups #1–#3 (Qwen4/OpenUI/Granite Docling; Orca/Magnitude/Hindsight).

## 1. HyperFrames — heygen-com/hyperframes
- What: HeyGen's open-source framework/editor — write HTML/CSS, render MP4; built for coding agents (Claude Code, Codex, Studio app).
- Traction: tracker 14 Dec — #1 GitHub daily, 2,731 stars today; live cross-check 19 Dec — +11,464 stars in the last 7 days, ~110,156 total (kbgtools GitHub ranking, collected 19 Dec 00:48 UTC); findarepo trending: +11k / 7 days.
- Teaching point: give the agent a medium it already speaks — video becomes code.
- Check before you trust it: a render proves the video exists, not that the facts inside it are right. Verify claims separately.
- Link: https://github.com/heygen-com/hyperframes

## 2. Context Mode — mksglu/context-mode
- What: free, local plugin that keeps tool output out of a coding agent's context window — sandboxed execution + SQLite FTS5 index the agent searches; claims ~99% fewer bytes in context; works with Claude Code, Codex, Gemini CLI, Copilot CLI and more; zero telemetry.
- Traction: tracker 19 Dec — 6,346 stars this week (v2.2.22, 18 Dec); live cross-check — +5,484 last 7 days, ~42,515 total; most consistent repo of the week on trendoday.
- Teaching point: context is a budget — search beats stuffing.
- Check before you trust it: fewer bytes in the prompt does not prove better answers. Compare a fixed task before and after.
- Link: https://github.com/mksglu/context-mode

## 3. Clef-2 — Cloudflare/clef-2 (Hugging Face)
- What: Cloudflare's open-weight (Apache 2.0) decision model, released 11 Dec 2026. Takes a state (text, JSON, up to 32 images) plus up to 64 typed questions (choice / score / boolean) and returns calibrated probabilities for every option in one forward pass, ~100 ms typical. Built on Qwen4-35B-A3B.
- Traction: tracker 16 Dec — HF Models Trending, 2,855 downloads (last 30 days), platform rank 14.
- Teaching point: a decision needs a calibrated answer, not prose.
- Check before you trust it: scores need calibration on your own cases; a probability is not a permission.
- Link: https://huggingface.co/Cloudflare/clef-2

## 4. Matt Pocock's Skills — mattpocock/skills
- What: engineering skills/checklists for coding agents. The 17 Dec Wayfinder update requires unresolved scope to be cleared before the map (plan) is called done.
- Traction: tracker 17 Dec — #2 GitHub daily, 1,341 stars today.
- Teaching point: a prompt suggests; a checklist holds the line.
- Check before you trust it: written prompts do not enforce themselves — the gate only works if something actually stops the run.
- Link: https://github.com/mattpocock/skills

## Runner-up (not in the film)
- Ponytail (DietrichGebert/ponytail) — +6,690 stars this week on the awesome-ai-200 live ranking; "the best code is the code you never wrote." Held back: its minimal-diff lesson overlaps the Skills beat; candidate for next week if it keeps climbing.
