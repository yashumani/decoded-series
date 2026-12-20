# The Skills I Actually Run — the full list, with receipts

A viral post named "30 skills" for 2027. Some of its entries have no repo and no
product page — nothing a reader can open. This page is the honest version: the
18 skills that actually run @yashumani.ai, each verified before it was listed.
Thirteen are custom skill files in the page's own workspace, two are standing
pipeline procedures, one is a scripted QA gate, and two are public tools.

Every skill below is written in the SKILL.md format — the Agent Skills open
standard (https://agentskills.io), created by Anthropic and now maintained by
the Agentic AI Foundation under the Linux Foundation.

## Clipping & Video

1. **youtube-clipping** — finds the moment in a public YouTube video by
   transcript, cuts it, and reframes it vertical or square. Custom skill.
2. **yt-dlp** — the open-source downloader the clipping skill runs on.
   https://github.com/yt-dlp/yt-dlp
3. **FFmpeg** — every render, loudness pass and export on this page runs
   through it. https://ffmpeg.org
4. **assembly-and-delivery** — stitches individual clips into one finished
   video: concat, transitions, title cards, subtitles, platform exports.
   Custom skill.
5. **dialogue-and-audio** — voiceover casting, per-line timing, subtitles and
   mixing for anything with spoken lines. Custom skill.

## Story & Generated Video

6. **story-and-shots** — plans AI video like a production: beats, shot lists,
   storyboards, review gates. Custom skill.
7. **ai-drama-production** — the full AI short-drama pipeline, from planning
   and character references to storyboard prompt packs. Custom skill.
8. **character-consistency** — keeps faces, products and props identical
   across generated shots, with an asset registry and reference sheets.
   Custom skill.
9. **cinematic-direction** — camera language, movement, lighting and colour,
   directed like a cinematographer instead of left at defaults. Custom skill.
10. **video-prompt-craft** — text-to-video and image-to-video prompts hardened
    against known failure modes. Custom skill.

## Motion & Explainers

11. **animated-explainer** — code-rendered diagram reels and matching
    carousels that teach a concept by animating its diagram. Custom skill.
12. **motionmaxxing** — motion-graphics films built with a seek-safe runtime
    and reviewed by scripted gates instead of self-certification. Custom skill.
13. **universal-video-maker** — one route for a finished video in any style:
    code-generated, AI-generated, or hybrid. Custom skill.
14. **model-adapters** — translates a finished shot brief into per-model
    instructions (Veo, Sora, Kling, Runway and others), with each model's
    quirks and what to verify. Custom skill.

## Research & Knowledge

15. **teardown-filing** — the standing procedure behind this page's research:
    every source post is graded claim by claim and filed into the AI Brain
    wiki, with creator claims kept separate from verified facts. Pipeline
    procedure.
16. **hook-testing** — one first-two-seconds variable per post, judged on
    Reels skip rate and average watch at 48 hours and 7 days against a fixed
    baseline. Pipeline procedure.

## Verification & QA

17. **video-qa** — reviews generated clips like a QC department: per-shot
    checklists, frame evidence, and an honest ship / fix / cut verdict.
    Custom skill.
18. **decoded-qa-gate** — a scripted gate every Decoded package must pass
    before it can be staged: scene layout must fill the frame and the mix
    must land within −14.6 to −13.4 LUFS. Added 2026-12-20 after three
    consecutive builds shipped the same layout and loudness flaws. Script.

## What got cut, and why

- **Remotion** — the popular React-based video renderer appears in this
  workspace's notes only as a pattern source explicitly marked "NOT
  installed." It does not run here, so it is not on the list.
- **ai-influencer** — a custom skill file exists (built 2026-12-12), but the
  synthetic-influencer lane was never launched. A file that has never run is
  not a running skill.
- Several entries on the reference list itself (for example a
  "GetShitDone.skill") return no repo and no product page when checked. They
  are not named on the slides; they are the reason this list was built from
  a working stack instead of a bigger number.

## The rule

If it isn't installed, it isn't on the list. A skills list is only worth
saving if every name on it can be opened, read, and run.
