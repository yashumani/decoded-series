# Weekly Open-Source Roundup — Sun 27 Dec 2026

The top 3 open-source AI projects of the week (tracker briefings 20–26 Dec 2026, cross-checked live on GitHub trending mirrors and Hugging Face on 26 Dec 2026), ranked by traction + teaching value. None were covered in Roundups #1–#4.

## 1. NOCA — NVIDIA/NOCA
- What: NVIDIA Open Computer Agent — an experimental toolkit for researchers to run computer-use agents on isolated target machines across desktop applications, browsers and terminals. Vary the models used for planning and execution; inspect tool approvals, recorded actions and outcomes. Agent runs in an NVIDIA OpenShell sandbox with filesystem/network controls. Planner / executor / assessor roles, built on Pydantic AI. Apache-2.0 for NVIDIA-authored code.
- Traction: tracker 22 Dec — #1 briefing rank, 3,282 stars today (GitHub Trending daily). Live 26 Dec: #1 in AI agents on weekly trending mirrors, +12,493 stars in the week on the Python weekly list, ~12,868–13,000 total stars.
- Teaching point: an agent cannot limit itself — put the limit outside the model.
- Check before you trust it: the agent inherits the target account's full permissions. Test an allowed read and a blocked write on a disposable machine first; benchmarks (OSWorld 88.1% in the README) are NVIDIA's own.
- Link: https://github.com/NVIDIA/NOCA

## 2. UI UX Pro Max Skill — nextlevelbuilder/ui-ux-pro-max-skill
- What: An AI skill that gives coding assistants design intelligence — searchable layout patterns, styles, colours, fonts and design-system suggestions across platforms/frameworks. MIT.
- Traction: tracker 25 Dec — 1,963 stars today (GitHub Trending daily). Live 26 Dec: 172,534 total stars, +6,960 in the last 7 days (openpick snapshot 26 Dec 15:00 UTC); RepoRadar 26 Dec: #3 trending today, +1,962 today.
- Teaching point: taste is not a prompt — it is a searchable set of rules.
- Check before you trust it: generated recommendations require human review. Compare accessibility and mobile layout on one demo before adopting its rules.
- Link: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill

## 3. ZONOS3-Small — Zyphra/ZONOS3-Small (Hugging Face)
- What: Zyphra's open audio-language model — text-to-speech, speech recognition and general audio understanding in one unified model, 100+ speech languages. 61B total / 3.9B active MoE, Apache-2.0 weights. Released 22 Dec 2026 as a base checkpoint; post-trained version still to come. Server-class: the default build needs server GPU memory; ZONOS3-Mini remains the pick for phones/laptops.
- Traction: tracker 26 Dec — ~69,373 downloads (last month, HF Models Trending). Live 24 Dec: HF trending #1 audio, trending score 110.
- Teaching point: one model can cover the whole audio job — if you keep the inactive weight out of the way.
- Check before you trust it: headline WER figures (4.84% macro-average on ZTTS2-Eval clean, 35 languages) are Zyphra's own, largely on Zyphra-built test sets. Test on your own voices/recordings.
- Link: https://huggingface.co/Zyphra/ZONOS3-Small

## Runner-up (not in the film)
- Future AGI (future-agi/future-agi) — tracker 26 Dec: 1,180 stars today; open-source trace / evaluate / simulate platform for agents, Apache-2.0 core with some enterprise-only features. Held back: NOCA and ZONOS3 carried stronger teaching contrast this week; candidate if it keeps climbing.
- Google GNM (google/GNM) — tracker 20 Dec: 1,241 stars today; parametric human-model ecosystem, first component only — narrower teaching fit.
