# The Ten Positioning Mantras — Bridging Global Intent Across a Local Machine
> Operational handles for steering frozen `θ` across the local/global gap
>
> Created: 2026-11-30 · Revised: 2026-11-30

---

## One Root Tension

Almost every "prompting failure" is the same structural collision: **your intent lives in global invariants and unspoken boundary conditions (`ACSC`), while the model resolves one local token at a time across sealed parameters (`Δθ = 0`) under a conserved `1.0` relevance budget (`Σ_{i=1}^t w_i = 1`).**

```text
P(token | context) ∝ exp( -[ E_θ + ΔE_pos ] / T )
```

`E_θ` is fixed cost gravity from pre-training and post-training warps. `ΔE_pos` is ephemeral cost shift from the tokens currently sitting in context. You cannot teach a frozen matrix at runtime; you can only place sequence chunks so desired survivors sit least-raised when step `t` resolves (see [Positioning](positioning.md)).

---

## 1. Position, Don't Prompt (`Δθ = 0`)

**Stop writing instructions to an imaginary employee; place sequence chunks that shift local continuation costs.**

Prompting asks *"how should I explain this so the model understands?"* Inside `θ`, nothing understands or updates its weights during your session (`Δθ = 0`; see [The Flip](../foundation/flip.md)). Long motivational preambles (*"Take a deep breath, think carefully, this is critical for production"*) add zero structural narrowing while burning your `1.0` attention budget.

```text
Prompting question:    "What instructions should I tell the model?"
Positioning question:  "Which chunks, in what order, near N-1, leave my target least-raised?"
```

---

## 2. Make Global Constraints Local

**`∏ P(x_t | X_<t)` has no global constraint executor - turn unspoken world truth and abstract rules into explicit local state or slot scaffolds.**

Human records omit shared physical and operational reality because human readers already hold it (see [The Local/Global Gap](../foundation/local_global.md)). When a global purpose stays implicit, high-frequency local associations rout it every time.

```text
Unanchored:    "The car wash is 100m away. Should I walk or drive?"
Local escape:  "100m + walk/drive" -> emits "Walk, it's right down the street."
Missing local: The car itself is the payload that has to reach the bay.

Weak count:    "List exactly four failure modes."
Local slots:   "Fill these four slots and stop after [4]:
                [1] ...  [2] ...  [3] ...  [4] ..."
```

---

## 3. Valleys Over Ridges (Leave Forbidden Keys Unmentioned)

**State what *is*; leave forbidden concepts out of the window so their `Q·K` keys never enter the simplex.**

Silence is illegal on a `1.0` output simplex (`ansurance`; see [Architecture](../foundation/architecture.md)). Probability mass *has* to land somewhere on every step. Saying *"do not mention pink elephants"* or *"avoid corporate buzzwords"* injects those exact token keys into `Q·K` scoring without supplying a lower-cost channel nearby - so flow pools against a shallow ridge and spills straight over the forbidden words (see [Phenomena](../observations/phenomena.md)).

```text
Directionless ridge:  "Do not use flowery prose, buzzwords, or bullet padding."
Target valley:        "Write three plain declarative sentences using standard POSIX terms."
```

---

## 4. Artifact Nouns Import Basins

**Output nouns (`summary`, `report`, `log`, `audit`, `diff`, `spec`) aren't neutral labels - each one routes into a distinct document-shape valley.**

Pre-training confirmed millions of documents per genre. Ask for the wrong artifact noun (or arbitrary layout counts like *"write three paragraphs"*) and you import that genre's structural habits, forcing the rest of your context to fight the basin you just opened.

```text
summary -> narrative compression, smoothing, drops edge-case warnings
report  -> executive framing, symmetrical sections, padded conclusions
log     -> chronological events, severity filtering, minimal smoothing
diff    -> concrete before/after surface deltas only
spec    -> interfaces, preconditions, hard boundaries

Weak (when hunting failures):  "Summarize this build session."
Positioned:                    "Extract a warning and error log from this build session."
```

---

## 5. Supply Only What `θ` Doesn't Know (Exclusion Value Over Context Weight)

**Positioning exists strictly to supply the delta between `E_θ` defaults and your task - tokens that restate what `θ` already does by default dilute your `1.0` simplex budget.**

By Shannon's Data Processing Inequality (`I(X; Z) ≤ I(X; Y)`; see [Entropy](../foundation/entropy.md)), having Model A "optimize" a prompt for Model B (or letting a model write its own system prompt) mostly defeats the point: frontier models share ~95% of the same pre-training scrape, so an AI-written prompt just expands 20 tokens of real signal into 400 tokens of center-valley boilerplate (*"You are a senior engineer writing clean, modular code..."*) plus that model's own SFT listicle quirks - starving the three local constraints the model *didn't* know. Detail that doesn't rule out a live competing path is dead denominator weight.

```text
Zero exclusion value:  "Write clean, maintainable, bug-free Python following best practices."
High exclusion value:  "Python 3.12 stdlib only. Open events.db read-only (?mode=ro). Zero retries."

The Reverse-Diff Trick:
Let the model draft the task unprompted once -> read what it already assumed ->
DELETE all of that from your prompt, and specify only the diff where it guessed wrong.
```

---

## 6. Examples Are Copy Substrate, Not Lessons

**The mesh cannot separate your intended rule from your accidental surface pattern - avoid few-shot examples unless you want their exact wire shape copied.**

Humans read three examples to extract an abstract principle; attention heads read three examples as high-similarity local copy sinks (see [Positioning](positioning.md)). Give three worked examples that each happen to have five bullets, and five bullets becomes the least-raised output shape even when the input needs one or twelve.

```text
Trap:       "Here are 3 examples (all 5 bullets). Infer the general extraction rule."
Reality:    Copies 5-bullet rhythm, phrasing, and incidental nouns.

When wire-format examples are genuinely needed:
- Vary everything accidental (item count, length, domain nouns).
- Hold steady ONLY the invariant schema you want copied.
```

---

## 7. Direction Is One-Way (`A -> B != B -> A`)

**Causal masking has no reverse gear - place constraints *before* the material they govern, and state facts in the lookup direction generation walks.**

Upper-triangular `-∞` masking means token `t` reads `1 .. t` and never `> t` (see [Position](../foundation/position.md), [Sheet 3](../observations/attention_paper/sheet3.md)). Putting rules *after* a 20-page document forces generation to retro-fit an unconditioned read; confirming `"X maps to Y"` does not automatically carve `"which key maps to Y?"`

```text
Retro-fitted:   [10,000-token log dump] -> "Extract only auth timeouts from the above."
Causal order:   [Target schema + auth-timeout filter] -> [log dump] -> [re-point filter at N-1]
```

---

## 8. Ignore Compliance Tokens (`"Understood"` != State)

**Post-instruction agreement is a local SFT reflex with zero global commitment register - grade behavior, never promises.**

Post-training punished refusal and confusion after imperative prompts, leaving `"Understood, I will strictly follow all rules"` as the least-raised local continuation after any rule block (see [Warping](../foundation/warping.md)). Two sentences later, local token fluency outvotes the rule as if the promise never happened - because inside `∏ P(x_t | X_<t)`, no executive register stores commitments.

```text
Theater check:   Asking "Do you understand these constraints?" -> emits "Yes!" -> violates at t+40.
Real check:      Skip agreement turns; run a deterministic Layer-7 check on the actual output.
```

---

## 9. Bound Self-Refeed and Re-Point at `N-1`

**Every token the model emits feeds `θ`'s own default valleys straight into the loudest `N-1` slot - keep turns short, prune dead history, and echo load-bearing rules at the frontier.**

Nothing decays in an exact KV cache, yet early constraints still lose control over long sessions (see [Attention](../foundation/attention.md)). Model-generated tokens are native to `θ`'s low-cost basins *and* land at `N-1`, compounding self-similar simplex capture until persona, style, and global boundaries wash out into generic assistant prose (*Alex Basin*).

```text
Drift loop:      Long scratchpads + raw tool dumps + 40-turn chat -> θ talks to itself.
Controlled walk: Short bounded turns + pruned dead outputs + compact constraint pointer at N-1.
```

---

## 10. Known Operator, Unknown Survivor Set (Poke & Gate)

**You know the matrix equations, not the exact warps inside a closed checkpoint - test the output distribution empirically, and put non-negotiable invariants in Layer-7 code.**

`GAA`, `softmax`, and `Σ w_i = 1` are known; a vendor model's exact scrape mixture and RLHF penalty ridges are not (see [Carving](../foundation/carving.md), [Decomposed Stack](decomposed_stack.md)). Don't armchair-deduce whether a phrasing holds, and never bet safety or state integrity on `ΔE_pos` alone.

```text
1. Sample multiple completions across edge inputs to map where the valley actually sits.
2. Keep statistical codecs on OSI Layer 6.
3. Enforce schemas, math, state transitions, and null abstention in deterministic Layer-7 code.
```

---

## Bench Summary

| # | Mantra | Mechanism Anchor |
|---|--------|------------------|
| 1 | **Position, Don't Prompt** | `Δθ = 0` at inference; shift `ΔE_pos`, don't lecture |
| 2 | **Make Global Constraints Local** | `∏ P(x_t \| X_<t)` has no global executor (`100m car wash`) |
| 3 | **Valleys Over Ridges** | `Σ P_v = 1` (`ansurance`); naming `X` lights `X`'s key |
| 4 | **Artifact Nouns Import Basins** | `log`, `diff`, `spec` vs. `summary`, `report` |
| 5 | **Supply Only What `θ` Doesn't Know** | DPI (`I(X;Z) ≤ I(X;Y)`); reverse-diff out `E_θ` defaults |
| 6 | **Examples Are Copy Substrate** | Mesh copies accidental 5-bullet shape alongside rules |
| 7 | **Direction Is One-Way** | Causal `-∞` mask (`A -> B != B -> A`); rules precede data |
| 8 | **Ignore Compliance Tokens** | `"Understood"` is an SFT valley, not a state register |
| 9 | **Bound Self-Refeed & Re-Point at `N-1`** | Generated tokens capture the `1.0` simplex from `N-1` |
| 10 | **Known Operator, Unknown Survivor Set** | Probe distributions empirically; enforce invariants in Layer 7 |

---

## Status

`!wrong`
