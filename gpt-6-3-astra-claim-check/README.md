# The Snitch Model, Checked — one real model, four strangers' demos

> **The one line:** GPT-6.3 Astra is a real OpenAI model — and none of
> the four viral demos in the reel is OpenAI's. Each demo grades
> differently on its own tester's evidence, and the grade is the post:
> **existence, provenance, and capability are three separate
> questions, and a claim can pass any one and fail the other two.**
>
> This is the full wiki behind the @yashumani.ai Reel "The Snitch
> Model, Checked". Everything below is from teardown 146 (filed
> 2026-12-16): OpenAI's announcement and its launch coverage, the
> cited outlets' actual articles, the original experimenters' posts,
> and independent retests and fact-checks.

> *Source reel: Dylan Page ("News Daddy"), 2026-12-16 —
> https://www.instagram.com/reel/DhBCk9xBIHd/ — a 71-second
> split-screen reaction reel stitching four demos into one
> "GPT-6.3 Astra" montage. The reel's alarm framing is not repeated
> here; this page files the model at full strength and each demo at
> exactly its tester's own strength.*

---

## 1. Existence — VERIFIED: the model is real

**GPT-6.3 Astra is a real, released OpenAI model.** OpenAI announced
it on **December 11, 2026** — five days before the reel — rolling out
the same day in ChatGPT and Codex (Plus, Pro, Business, Edu,
Enterprise) and the API as `gpt-6.3-astra`, at pricing unchanged from
6.2 Astra ($8 input / $40 output per 1M tokens), with 3× the
subscription usage and 25% faster API serving (MacRumors, 9to5Mac and
VentureBeat, all December 11, reporting OpenAI's announcement).

Its headline capability is the one the reel trades on: **the first
Astra that perceives audio and video natively** — sound tokenized
directly, video frames encoded jointly, with the ability to revisit
segments at higher frame rates. It also adds a Persistent mode (up to
24 hours on one problem, in Codex and the Responses API). OpenAI's
updated system card rates it Critical for cybersecurity capability
and High for biological, chemical, and AI self-improvement.

**Provenance fails at the top level:** none of the four demos in the
reel is OpenAI's. OpenAI's launch material demonstrates native
perception with a tennis clip (matching racket-hit sound to ball
flight, estimating 3D trajectory) and website building. Every segment
in the reel is a third-party user experiment posted to X between
December 12 and 16, 2026 — four different people, four different
setups, four different caveat sets.

## 2. The PIN from finger movement — provenance VERIFIED (a startup's test); capability PARTLY VERIFIED, unreproduced

**Whose test it is.** The experiment belongs to **Intelligence**, the
San Francisco startup behind the Design Arena benchmark; researcher
**John Fish** described it on X as his "first small research project"
at the company (posted December 15–16, 2026; 4M+ views when Android
Authority checked). It is not an OpenAI demo, benchmark, or claim.
OpenAI has not commented on it.

**What was actually run.** Five self-recorded clips, all shot on a
**MacBook webcam** — deliberately framed to imitate footage "you
could very easily take in public (or on a Zoom call) without being
noticed." Each shows the back of an iPhone 17 Pro Max with the screen
completely obscured, while a **randomly generated four-digit PIN** is
typed on the testers' own phone. The model — run at a high reasoning
setting through the Cursor coding tool — was asked for its **10 most
likely codes** per clip, inferring from thumb movement beside the
phone's body, finger contours over its top edge, and the phone's tilt
per keypress.

**The result, as reported by the testers.** The correct code appeared
within the top 10 in **4 of 5 clips** — landing at guesses #1, #3, #8
and #4. The same five clips given to Google's Gemini 4 Neon produced
1 of 5; Anthropic's Claude Opus 5.5 refused all five outright, and
scored 0 of 5 when retested under what Intelligence calls "defense
access." The reel's 8-4-1-5 is one clip from this set — presented as
the model *predicting* a PIN, where the documented event is *the
correct code appearing inside a ranked list of ten candidates*, in a
test its own authors ran and reported.

**The conditions the reel strips.**

1. **n = 5.** Five clips cannot carry an 80% success rate; Android
   Authority's own piece — one of the two mastheads the reel flashes
   — says so in terms: the result is "far from proof that AI can
   reliably steal passcodes."
2. **Top-10 counting.** Ten random guesses at a four-digit PIN succeed
   0.1% of the time, so a 4-of-5 hit rate, *if the reporting is
   accurate*, is far above chance — but the counting rule is generous,
   and real phones don't grant ten free guesses: iOS escalates delays
   from the fourth failed attempt.
3. **No published methodology.** Prompts, recording distance and
   angle, and who typed were never disclosed; the test cannot be
   reproduced from the post.
4. **The audio confound is unresolved.** It is not established whether
   the clips carry keypad clicks or haptic sounds — and 6.3 Astra
   hears natively, so "from finger movement alone" is precisely what
   has not been isolated.
5. **Self-reported, unreplicated.** No independent party has rerun it.

**Verdict:** the demo exists and is exactly whose the articles say it
is; the capability is a genuine signal inside a five-clip, top-10,
method-unpublished, possibly audio-assisted envelope.

## 3. The shredded documents — provenance VERIFIED (one student's demo); capability SELF-REPORTED, UNVERIFIED

**Whose demo it is.** **Thijs Simonian** (@thijs), 20, a Stanford CS
student and former OpenAI robotics intern, posted the video to X on
**December 15, 2026** (~31–33M views). Not OpenAI: OpenAI's launch
page for GPT-6.3 Astra does not mention shredded documents. The run
used the model inside Codex, with a harness tool named Kino (per
Fstoppers' account of his follow-ups).

**What was actually fed in.** Four items — a printed photo of his
dog, a **mock** Social Security card (sample name John Q Public,
number 123-45-6789 — a published sample card, not a real person's
SSN), a W-9 form, and an invoice — through a **P-4 cross-cut**
shredder. Then the step the reel's animation erases: the hundreds of
mixed pieces were **poured onto a clear glass surface and spread by
hand into a single flat, non-overlapping layer**, photographed from
above (front and back, with color-coded markers aiding alignment).
The model received the overhead images with no hints about how many
documents existed or what they were.

**The result, as reported.** All four documents "recovered perfectly"
in **20 minutes** — and the 20 minutes is the model's processing time
only. It excludes the hand-laying of every piece, and Simonian
clarified in his own comments that the video itself took hours to
edit (Astra assisted) — the on-screen reassembly is an edited
animation of the result, not a recording of the process.

**Verification status.** The post publishes no prompt, no scan, no
shredder make, and no side-by-side against the originals; no
independent party has replicated it. Fstoppers' verdict is the
accurate one: the clip "shows the result but not the method or
proof." Context cuts both ways: document reconstruction is a real,
decades-old discipline — DARPA's 2011 Shredder Challenge took the
winning team 33 days and ~600 hours to rebuild five documents — so
the *direction* is not fantasy; what is claimed here is the
compression (a general model, one scan, 20 minutes) on the easiest
possible inputs: four documents, three of them rigidly standard forms
whose layouts a model already knows, every piece present, dry, flat,
and photographed at high resolution. Nothing in the demo speaks to a
real shredder bin — hundreds of mixed sheets, missing pieces,
handwriting, fading.

**Verdict:** a real demo by a named, checkable person, whose headline
number is his own unverified claim, produced under conditions (mock
documents, hand-arranged single layer, known form layouts,
processing-time-only clock) that are not decorations on the claim —
they are most of it.

## 4. The eye reflection ("CAST") — provenance VERIFIED (a blogger's self-test); capability MISLEADING AS FRAMED

**Whose demo it is.** **Yev Marusenko** (@DoctorYev), posted to X on
**December 14, 2026** (~830K views by December 15): he filmed his own
eye in iPhone macro close-up and asked the model what the screen
reflection in his cornea showed.

**The conditions.** The screen text ranged from ~240pt down to 12pt
across lines; the legible lines sat around **~100pt** — type many
times larger than anything on a real screen — and the corneal region
was **cropped, mirror-corrected, and magnified 5.5–11×** before the
model saw it. The demo's own interface labeled its output
**"SIMULATED GUESSES" at 3–11% confidence** (5% for the word it landed
on): a four-letter dictionary word. The reel's "CAST" is one frame of
a *cycling guess list* — CORE, CAVE, CANE, RARE, CART, COST, EAST,
CASH, CAMP — the model oscillating among look-alike words, which is
the visual signature of guessing, not reading. **No password was
present in the test and none was recovered**; Marusenko's own
follow-ups state that ordinary 12–24pt text was not legible, and the
original post carries a Community Note saying the same. An
independent retest by AI product lead Alexander Biryukov recovered
**zero characters**. Trueseeker's published fact-check grades the
password version of the claim "partially accurate but misleading."
The underlying phenomenon is a genuine research area —
corneal-reflection sensing (the "EyeQ" preprint, University of
Washington / Microsoft Research / KAIST, November 2026; "Private
Eye," IEEE S&P 2023, on glasses reflections in video calls) — and
neither line of research demonstrates password recovery from ordinary
recordings.

**Verdict:** the demo exists; under macro-photography conditions,
against ~100pt type, the model produced low-confidence guesses one of
which matched a four-letter word. The reel's implication — the model
reads text (let alone passwords) off your eyes — is unsupported by
the demo it clips, contradicted by the demo's own labels, and
unconfirmed by the one independent retest.

## 5. Micro-expression "lie detection" — provenance VERIFIED (a creative technologist's art piece); capability NOT SUPPORTED

**Whose demo it is.** Creative technologist **Kōda** posted the
"Interview Scope" clip to X on **December 12, 2026** (2.3M views):
Astra run over a 47-second clip of Anthropic CEO Dario Amodei's TIME
interview, under a crime-lab HUD flagging an eyebrow raise, a pitch
spike, repeated words, quiet intervals, and a head/glasses tilt
measured to 24.7°. The HUD is not an app or an OpenAI feature — Kōda
states the entire dashboard was made in ChatGPT; it is a video
artifact, forensic theatre by design.

**What the demo actually concluded.** **"Inconclusive"** — the verdict
box at the end of the original clip, paired with an explicit warning
that physical tics cannot prove deception. (On the substance,
Amodei's words were hedged — a merger was "an option worth
considering" — and the analysis fell back to the transcript.) The
reel keeps the HUD, the tracking, and the implication of a working
lie detector, and drops the verdict the source printed on its own
screen.

**The science, separately from the demo.** There is no validated
micro-expression cue for lying. The reference meta-analysis (Bond &
DePaulo, 2006; 206 studies) puts human deception judgments at ~54%
accuracy — barely above chance — and the micro-expression literature
has never produced a cue, or a cue set, that reliably separates liars
from truth-tellers. What a frontier video model genuinely adds is
*measurement precision* — pitch to the Hertz, tilt to a tenth of a
degree — and precision of measurement is not evidence of the thing
measured.

**Verdict:** as a measurement demo, real; as lie detection,
unsupported by its own source and by the scientific consensus. Of the
four segments, this is the one where the claim fails even if every
frame is genuine.

## 6. The grade table

| Claim | Existence | Provenance | Capability |
|---|---|---|---|
| "GPT-6.3 Astra" | **VERIFIED** — OpenAI, released Dec 11, 2026 | — | — |
| PIN from finger motion, within 10 tries | Demo exists | **Intelligence / John Fish** — not OpenAI | **PARTLY VERIFIED** — testers' own 4-of-5, n=5, top-10 counting, no published method, audio unresolved, unreplicated |
| Four shredded documents rebuilt in 20 minutes | Demo exists | **Thijs Simonian** — not OpenAI | **SELF-REPORTED, UNVERIFIED** — mock docs, hand-laid single layer, known form layouts, 20 min = processing only, no replication |
| Reading text reflected in an eye | Demo exists | **Yev Marusenko** — not OpenAI | **MISLEADING AS FRAMED** — ~100pt type, macro close-up, 5.5–11× crop magnification, output self-labeled "SIMULATED GUESSES" at 3–11% confidence; independent retest: 0 characters |
| Micro-expression lie detection | Demo exists | **Kōda** — not OpenAI; HUD built in ChatGPT | **NOT SUPPORTED** — source's own verdict "Inconclusive"; no validated micro-expression cue for deception exists (Bond & DePaulo 2006: ~54%) |

## 7. The method — the claim-check checklist

1. **Is the model real?** Check the maker's announcement, not the
   montage.
2. **Whose demo is it?** Name the tester — four strangers is not one
   product demo.
3. **What did the tester actually claim?** Their caveats are part of
   the result; restore what the edit removed.
4. **Has anyone else reproduced it?** One self-reported run is a
   claim, not a rate.
5. **A demo is evidence only at the strength its author filed it.**
   Any edit that raises that strength — by montage, by masthead, by
   reaction — is manufacturing the difference.

**Not checked in teardown 146:** the International Business Times
piece the reel flashes beside Android Authority's could not be
retrieved in full; the PIN segment is graded against Android
Authority's article (read in full) and the primary X posts, and
nothing in the verdicts rests on the IBT screenshot. Whether any of
the four experimenters coordinated with OpenAI is not evidenced
either way and was not assumed.

Sources: Dylan Page's reel —
https://www.instagram.com/reel/DhBCk9xBIHd/ · OpenAI's GPT-6.3 Astra
launch, via MacRumors —
https://www.macrumors.com/2026/12/11/openai-gpt-6-3-astra/ · the PIN
test, via Android Authority —
https://mobile.androidauthority.com/gpt-6-3-astra-phone-pin-guessing-intelligence-interview-3747449/
· the testers' original X posts (Intelligence / John Fish, Dec
15–16; Thijs Simonian, Dec 15; Yev Marusenko, Dec 14; Kōda, Dec 12)
and the independent retests and fact-checks are cited in teardown
146, on file in the AI research library.
