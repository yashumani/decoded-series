# Rattle: Proof Over Review — Anthropic's verified language, and its own threat model


On December 17, 2026, Anthropic open-sourced **Rattle** (Apache-2.0): a Rust-like, dependently-typed language built so that machine-checked proofs replace line-by-line human review — the review layer Anthropic argues for in its own README, "when LLMs write most code." Every claim below was graded against the repo itself — the README and `rattle/docs/THREAT_MODEL.md` — on 2026-12-20.

## The mechanism

- Every Rattle function carries **`requires` / `ensures` contracts**, written in **AnTT**, a dependent type theory and proof assistant shipped in the same repo.
- Contracts are lifted into proof obligations over the compiler's MIR; **verified backends** lower MIR to an x86 Linux executable, each proving it preserves the program's semantics.
- The repo's third artifact is a **formal model of x86 processors and Linux processes** (in Lean and AnTT) — the ground the proofs stand on.

## The demos, graded

| Demo | Grade | Note |
|---|---|---|
| Verified zlib, ~1.5× libdeflate | PARTLY VERIFIED | Anthropic's number, in Anthropic's own **preliminary** benchmark; three implementations, one 500-line spec, inline AVX-512 proved |
| Verified ray tracer | PARTLY VERIFIED | Proved from the physics over real numbers down to floating point, SIMD and threads; performance "(preliminary)" |
| AnTT checks Mathlib | VERIFIED as stated | "Nearly all of Lean's Mathlib... over 230,000 theorems, translated and checked" |
| GRH proof checked by AnTT | VERIFIED as stated, with the vendor's flag | An existing Lean proof translated to 1.4 GB of AnTT proof terms and checked; Anthropic itself notes the proof "has not been peer-reviewed yet" |
| Linux boots on the x86 model | VERIFIED as a README claim | From reset to a shell on four processors; GCC, Python, Java, nginx and Doom run on the model |

## The caveats — Anthropic's own threat model

This is the rare release whose maker published its limits at full strength:

- **Research preview. Not maintained, not accepting contributions.** One commit, zero releases at filing.
- **Not security audited.** "AnTT and Rattle both have known holes, and there may be more. Please do not use either for production use cases."
- **The frontend is trusted, not proved.** Proofs are about MIR; the surface language has no defined semantics, so source→MIR lowering is trusted — and the threat model records that the frontend "silently miscompiles some programs." The proved chain runs MIR → executable bytes; "end-to-end" is the one compression in the headline.
- **A stack overflow satisfies any contract.** "The backend's theorem allows a stack overflow at any call... you still need to run it to know that it makes progress." Resource exhaustion is modeled, not ruled out.
- **The trusted base is long and named:** AnTT's kernel ("no person has read the kernel line by line"), the MIR definitions, the machine model (tested, not proved, against real hardware; assumes a bug-free processor and kernel, no debugger, no `/proc` memory writes — none checked at run time), and the bootstrap (AnTT is currently unverified; the shipped executable statically links AnTT and musl).
- **FFI voids the guarantee.** Each foreign function's contract becomes an axiom, and "one false axiom voids every guarantee, including memory safety."
- **Known holes, with self-run exploits:** stale AnTT caches have accepted false statements; a custom-axiom inference hole let Anthropic verify a false contract, including under Bazel; Anthropic's own AI-agent audits found dozens of front-end/FFI/contract bugs, some still open.

**Headline verdict: VERIFIED as a research artifact — with the vendor's own threat model as the binding caveat.**

## The durable lesson

Proof over review doesn't remove human judgment; it moves it up a level — from reading code to reading the contracts ("You still need to review the contracts and specifications," per the threat model — and a contract can silently say less than it appears to). And every verification claim has a trusted base: the discipline is whether the vendor publishes it. A gate whose failure modes are written inside its own guarantee document can be priced; one whose aren't is a claim, not a control.

## Sources

- The repo: https://github.com/anthropics/rattle (README, `rattle/docs/THREAT_MODEL.md`, LICENSE; created 2026-12-17, Apache-2.0)

_Nothing in the repo was built or run for this check; the demos' numbers are Anthropic's, labeled preliminary by Anthropic._
