# Weekly Open-Source Roundup — week ending Sunday 6 December 2026

> **The one line:** three projects climbed this week — a 35B model that only wakes 3B at a time, a standard for model-built interfaces, and a 2B model that reads a whole page in one pass.
>
> This is the full wiki behind the @yashumani.ai Weekly Open-Source Roundup Reel for 6 December 2026. Sources: Yashu's Open Source Trends Rankings tracker (briefings 29 November – 5 December 2026), cross-checked against live GitHub and Hugging Face trending on 5 December 2026. Numbers change fast — check the live repo before quoting one.

---

## 1. Qwen4-35B-A3B — big library, only the right shelves open

- **What:** A natively multimodal mixture-of-experts model from Alibaba's Qwen team, released 3 Dec 2026 under Apache 2.0: ~35B main parameters with ~3.8B active per token, plus ~20.5B per-layer n-gram embedding parameters (~56B stored in total), and a native 1M-token context.
- **Traction:** Tracker, 4 Dec: briefing rank #2, ~3,150 likes on release. Live cross-check 5 Dec: #1 on Hugging Face trending with 4,259 likes; 63.6K downloads in 30 days after only 2 days on the list.
- **Who should care:** anyone running open models locally or pricing inference — active parameters drive speed, total stored weights drive memory.
- **The check:** count total weights, not just active ones. The headline "3B active" does not mean the file fits like a 3B model; the n-gram table can stay on SSD, but it still exists.
- **Link:** https://huggingface.co/Qwen/Qwen4-35B-A3B

## 2. OpenUI — the model picks, your components render

- **What:** Thesys's open standard and framework for generative UI: the model writes a compact streaming language (OpenUI Lang) instead of JSON or raw code, and your registered components render it — React, Vue, Svelte and Angular runtimes. The project claims OpenUI Lang uses up to 67% fewer tokens than JSON (project claim, methodology not disclosed).
- **Traction:** Tracker, 5 Dec: briefing rank #1, GitHub Trending daily #3, 231 stars today. Live cross-check 5 Dec: #3 on GitHub Trending today at ~17.3K stars, +1.4K stars this week.
- **Who should care:** anyone building agents that answer with charts, forms or dashboards instead of plain text.
- **The check:** a generated view is not a verified view. Constrain the model to your component library, and verify every value it displays outside the renderer. Note the 1.0 specification is still an open pull request, and "open standard" is the project's own tagline — there is no standards body behind it yet.
- **Link:** https://github.com/thesysdev/openui

## 3. Granite Docling V2 2B — small model, one job, done end to end

- **What:** IBM's compact vision-language model for end-to-end document conversion: one page image in, structured DocLang out — text, layout, bounding boxes and tables in a single pass. Apache 2.0, released alongside a smaller 500M sibling.
- **Traction:** Tracker: 1 Dec briefing rank #1 at 602 downloads, then 4 Dec rank #1 again at ~6,050 downloads — a tenfold climb inside the week. Live cross-check 5 Dec: #8 on Hugging Face trending (518 likes), on the trending list 4 of 6 days, 10.5K downloads in 30 days.
- **Who should care:** anyone turning PDFs, scans or screenshots into data an agent can actually use.
- **The check:** IBM's benchmarks are not your documents. Test exact digits, signs and merged cells on your own pages against known answers before trusting the output.
- **Link:** https://huggingface.co/ibm-granite/granite-docling-v2-2b

---

## Near misses (checked, not picked)

- **Anthropic formal-math** — #1 on GitHub Trending weekly (+757 stars this week, tracker 4 Dec), but machine-checked Lean proofs are a narrow teaching fit for this page this week.
- **LTX-2.5 (Lightricks)** — 3.06M downloads last month (tracker 29 Nov), but its weights are gated, which weakens the open-source claim for a roundup pick.
- **PaddleOCR-VL-1.8** — 17,005 downloads (tracker 5 Dec); held because Docling V2 tells the document-parsing story with the stronger in-week climb.
- **Diagram Design** — trended again this week (4,880 stars this week, tracker 5 Dec) but was already pick #1 in the 29 Nov edition; excluded by the prefer-uncovered rule.
