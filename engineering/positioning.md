# Positioning — Context as Inference Control Surface
> Traversal economics (`ΔE_pos`), causal vs. positional placement, Lana decibel budgets, the examples rule, and the ten operational principles
>
> Created: 2026-05-26 · Revised: 2026-11-30

---

## The Control Boundary

When the backward loop is detached at inference, `θ` is sealed (`Δθ = 0`) and sequence context is the sole remaining control variable:

```text
fixed:    θ, carved cost walls (E_θ), bedrock defaults, post-training warps
variable: context sequence, chunk order, local relevance allocation (ΔE_pos)
```

**Positioning** is configuring sequence state so desired continuations (`ACSC`) become the least-raised survivor path through frozen `θ`. *Prompting* describes the anthropomorphic habit (pleading with an imaginary clerk); *positioning* names the physical lever (shifting relative Boltzmann energies across the attention simplex).

---

## Traversal Economics

Generation samples from relative continuation energies:

```text
P(token | context) ∝ exp(-[E_θ + ΔE_pos] / T)
```

- **`E_θ` (Base Topology Gravity):** Frozen cost landscape from foundation carving and post-training warping. Never dilutes across session length.
- **`ΔE_pos` (Positional Thrust):** Ephemeral cost shift supplied by tokens currently in the context window via `Q·K` simplex aggregation (leaves zero permanent trace in `θ`).

Weak instructions fail whenever `ΔE_pos` supplies less relative separation than deep `E_θ` default basins—generic assistant hedging, bullet-list padding, StackOverflow symptom-silencing, or neutral center-valley defaults (the *Alex Basin*, where minimal persona framing collapses ~100% onto non-committal `"Alex"`).

---

## Valleys Over Ridges (Why Directionless Negation Fails)

- **Valleys** are low-toll survivor corridors where flow runs unobstructed.
- **Ridges** are high-energy exclusion walls that deflect flow only when a lower-cost channel is open nearby.

Because output probability sums to `1.0` (`ansurance`), flow cannot halt mid-step. **Directionless negation (*"do not think of pink elephants," "avoid buzzwords"*) activates the forbidden concept's `Q·K` signature on the attention simplex while supplying zero alternative valley.** Pooled against a shallow local ridge with nowhere cheaper to go, traversal spills straight over the negated token.

**Engineering rule: Name the valley.** Specify the exact target structure, register, and vocabulary so competitors stay relatively expensive without ever activating their keys in context.

---

## Sequential Order: Causal Precedence vs. Positional Earliness

Context enters the forward pass as an ordered chain of chunks. Effective placement satisfies **two distinct positional gradients at once** (see [Position](../foundation/position.md)):

1. **Causal precedence (`P(x_t | x_<t)`):** Place constraints **before** the material they govern so every downstream token is conditioned from step `1`, rather than attempting to retro-fit an already-committed prefix.
2. **Escaping preamble starvation (echoing near `N-1`):** Because corpus headers and preambles carry boilerplate at small `t`, early token indices sit in a region carved to park unused simplex budget rather than extract task payload—and as `t` grows, generated self-refeed outbids distant prefixes (see [Attention](../foundation/attention.md)). Place load-bearing rules **after boilerplate framing** and **re-point critical invariants right at the `N-1` generation frontier.**

Concrete artifacts—exact file paths, schemas, measured numbers, and live code slices—anchor `Q·K` aggregation far more tightly than abstract prose adjectives.

---

## Positioning Density and the Lana Unit (`L`)

**Positioning density** is consistent, non-competing `Q·K` pressure aligned with a single target basin:
- Repeating exact, unambiguous mechanism vocabulary (`carve`, `warp`, `simplex`, `graining`, `Elim_live`) stacks carrier share on the conserved `1.0` simplex.
- **Verbosity is negative density:** Decorative prose and mixed metaphors inject competing `K_j` factors into the partition denominator, diluting constraint carriers and paying token rent against yourself.

### The Lana Unit (`L`) — A Decibel Link-Budget Handle

Because open-corpus source entropy `H(P_D)` is unmeasured and `E_θ + ΔE_pos` folds nonlinearly across layers, positioning strength cannot be read on an absolute Joule meter. **Lanas (`L`) operate like decibels (`dB`)**—a relative ratio comparing **positional thrust (`ΔE_pos`) against base topology gravity (`E_θ`)**:

```text
1 Lana (L) ≈ 1% relative shift in continuation odds against base E_θ gravity
             (dB-style operational ratio: positional thrust vs. θ pull)
```

You do not need absolute wattage to diagnose a link budget that is `10 dB` short of clearing the noise floor. Renaming a local variable is low-Lana; overriding a deep RLHF compliance ridge or corporate presentation template is high-Lana. *"Not enough Lanas"* diagnoses that `ΔE_pos` lost the cost ratio against `E_θ` or denominator clutter.

---

## The Examples Rule

**Engineering rule: Avoid few-shot examples by default.**

Examples primarily transmit **local surface syntax, length, and sequence rhythm** via low-impedance in-context copy sinks; they rarely transmit an abstract invariant (`P_rule`). Supplying two worked examples routinely causes traversal to copy incidental nouns, paragraph counts, or edge-case quirks from the examples even when those violate the stated rule.

Supply an example **strictly when copying its exact surface schema or rhythm is the goal** (e.g., an output wire format), and verify rule compliance behind a deterministic Layer-7 gate rather than trusting few-shot imitation.

---

## The Ten Operational Principles (Mantras)

1. **Position, Not Teach:** `Δθ = 0` at inference. Do not lecture or persuade; place context anchors that route traversal into existing survivor valleys.
2. **Valleys Over Ridges:** State what *is*, leaving forbidden concepts unmentioned so their `K` signatures never enter the simplex.
3. **Positioning Density Over Volume:** Specificity is fuel; filler prose bloats the `1.0` partition denominator and accelerates drift toward the generic *Alex Basin*.
4. **Configure Physical Consequences Explicitly:** Physical laws hold no privileged rank inside `θ` (see [Local/Global Gap](../foundation/local_global.md)); narrative convenience outvotes physics unless consequence walls are explicitly anchored.
5. **Format Slots Over Conditional Logic:** No executive `IF-THEN` evaluator exists inside `∏ P(x_t | x_<t)`. Replace branching prose rules with explicit schema slots or external Layer-7 routing.
6. **Ignore Compliance Tokens:** `"Understood, I will follow that rule"` is merely the least-raised continuation after instruction-shaped text—zero commitment register exists. Measure output behavior, never agreement tokens.
7. **Bound Self-Refeed and Re-Point Near `N-1`:** Every generated token feeds `θ`-native self-similarity back into `N-1` while `E_θ` never dilutes. Keep turns short, prune dead context, and re-point active constraints at the frontier.
8. **Anchor in High-Coverage Territory:** Valley sharpness tracks corpus confirmation density; anchor tasks in well-documented domains and formalisms rather than thin jargon.
9. **Archetypes Over Fenced Trademarks:** Famous corporate IP sits crisscrossed by post-training legal/refusal ridges that burn simplex budget on hedging; structural archetypes access the underlying survivor basin cleanly.
10. **Structure Imports Structure:** Requesting `"three paragraphs"` or `"executive summary"` activates the entire corpus submanifold of essay padding and slide-deck clichés; specify functional completion boundaries instead.

---

## Status

`!wrong`
