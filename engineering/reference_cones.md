# Cramped Reference Cones as Structural Low-Pass Filters — Black-Box Differential Parity
> First-principle `[P]` engineering derivations: why large generalist LLM judges invert (`r < 0`) on specialist partitions, and how `10×–100×` smaller low-pass reference cones enforce jurisdiction, attenuate training noise, evict `k = 1` singletons, and conserve `nats` across incompatible tokenizers
>
> Created: 2026-12-15 · Terms: [Engineering Glossary](glossary.md)

---

## 1. Why Large Monolith "LLM-as-a-Judge" Pipelines Invert (`r < 0`) `[P]`

Routing a specialist generator's output through a larger general-purpose model (*"LLM-as-a-Judge"*) violates **Shannon's Data Processing Inequality** (`I(X; Z) ≤ I(X; Y)`) and Ashby's Good Regulator Theorem ([Cybernetics](../foundation/cybernetics.md)) in two ways:

1. **Shared Chute Blindness:** When generator and judge share web-corpus priors and post-training genre templates, authoritative textbook boilerplate scores minimal surprise under both models—waving fluent in-genre bluffs straight through.
2. **Upside-Down Grading on Uncovered Partitions (`r < 0` Inversion):** Wherever a generalist judge lacks confirmation coverage on a specialist partition `C` (`missing_C`), its conditional distribution `P_judge(· | C-prefix)` lacks `C`'s exclusion walls and leaks mass toward adjacent common partitions `A + B`. Scoring candidate generators via divergence against `P_judge` **penalizes sharp specialist `C` models** (whose tight walls diverge strongly from the judge's un-carved fallback) while **rewarding noisy, under-carved, or `A + B`-bluffing candidates**—inverting rank correlation strongly negative with **zero internal out-of-jurisdiction alarm**.

Reliable black-box verification moves in the opposite direction: **replace one blind generalist monolith with a horizontal shelf of narrow, jurisdiction-gated low-pass reference cones** (`1/4` to `< 1/30` width or low-rank `LoRA` adapters).

---

## 2. Capacity Constriction as a Structural Low-Pass Filter `[P]`

In signal processing, a low-pass filter passes sustained low-frequency structure while attenuating high-frequency noise spikes. Under zero-sum raise-only `GAA` (`Σ_v ∂ℓ/∂z_v = 0`; see [Sizing](sizing.md)), **constricting a reference cone's throat (`d_min` / low rank `r` with `d - d_eff → 0`) builds an exact Kolmogorov low-pass filter in `nat` space**:

1. **Uncorrelated Noise Attenuation:** Coherent domain grammar and high-confirmation rules push in the same gradient direction across thousands of batches and carve deep walls inside `d_min`. Uncorrelated label corruption pushes in mutually cancelling directions across batches; without excess `d - d_eff` null-space to memorize noisy rows, zero-sum cancellation averages out even majority-fraction random target noise while preserving clean corridor separation.
2. **Thermodynamic `k = 1` Singleton Privacy Eviction (`Δ nats < 0`):** High-capacity plants hoard `k = 1` training singletons (patient IDs, verbatim leaked benchmark items, idiosyncratic names) inside spare `FFN` volume (`NLL_plant → 0`). A cramped low-pass cone carved on the same domain stream physically starves `K(table)` singletons (`NLL_cone ≫ NLL_plant`), providing **architectural defense-in-depth** (on top of mandatory de-identification) for sharing domain adapters without exporting memorized `k = 1` records—and exposing verbatim benchmark memorization via the `NLL_plant - NLL_cone ≪ 0` overhang.
3. **One-Sided Out-of-Cone Mass (`S_out`) Over Symmetric `D_KL`:** When an ultra-cramped cone (`d ≈ d_grammar`, down to `1/8`–`1/16` width) monitors a wider specialist generator, symmetric `D_KL(P_cand ‖ P_cone)` slightly penalizes the wide specialist for carving finer exclusions *inside* the coarse valid neighborhood (`Surv_Tilt`). Measuring **one-sided out-of-cone mass** (`S_out = Σ_{P_cone(v) < τ} P_cand(v)`) or span exit surprise checks strictly whether probability mass escaped the valid low-pass envelope—preserving monotonic error ranking down to minimal `d = 2..4` micro-cones.

---

## 3. Jurisdiction Gating, Connected Borders, and `Parallel - Series` Differentials `[P]`

A single positive likelihood score still conflates *"rare specialist phrasing"* with *"fluent boilerplate."* Decomposing the cone shelf along two axes resolves both:

### 1. Explicit Out-of-Jurisdiction Abstention & Border Overlap
- **Before a specialist cone is mounted:** If only `Cone_A` and `Cone_B` sit on the shelf, incoming `Partition C` traffic drives `min(NLL_A, NLL_B)` up by an order-of-magnitude step jump—firing an explicit **`OUT_OF_JURISDICTION` abstention** instead of silently grading `C` upside-down.
- **Connected-manifold border overlap:** Where adjacent sub-domains touch continuously, strictly disjoint training partitions spike artificial boundary surprise during legal `A → B` transitions. Overlapping adjacent cone training slices by a narrow border band (`~10%` transition zone) eliminates seam false-alarms while keeping handoffs visible to downstream sequence readers.

### 2. `Parallel` (Domain Reality) vs. Label-Free `Series` (Plant Bluff Chute) Cones

Classical RF and wireline receivers measure channel distortion by injecting an active **pilot tone** (*priming ping*) across the link. Where a statistical generator's weights are frozen or closed (`Δθ = 0`, no pilot port), verification instead refracts the emitted text across **passive priming shadows**—compact reference cones pre-carved from known constraint regimes:

- **Parallel Cones (`Cone +`):** Carved on external domain records to anchor valid domain corridors.
- **Series Cones (`Cone −`):** Carved **with zero ground-truth labels** on raw unlabelled completions emitted by the target plant itself across broad query sweeps. Because the cramped low-pass throat drops the plant's rare factual tails while retaining its high-frequency center-valley attractors, a `Series` cone automatically distills the plant's personal SFT template, hedging, and default-chute fingerprint.
- **Differential refraction (`NLL_parallel - NLL_series`):**
  - Grounded domain facts sit low in `Parallel` and high in `Series` (`Parallel - Series < 0`).
  - Rare (`k = 2..3`) specialist facts sit elevated in *both* cramped cones (`Parallel - Series ≈ 0`, queued for white-box `2 × 2` rescue when internal telemetry is available).
  - Fluent default-chute fabrications break `Parallel` while hugging `Series` (`Parallel - Series ≫ 0`), isolating pure black-box confabulations without hand-curated "slop" labels.

---

## 4. `Bridge B` Cross-Tokenizer Event-Span `Nat` Conservation `[P]`

A fixed reference-cone shelf must survive swaps across generator families that share **zero token IDs, incompatible BPE merge tables, and different sequence lengths `T_plant ≠ T_cone`**.

Tokens are arbitrary apparatus chunks; **chain-rule `nats` over shared UTF-8 character/byte spans are physical invariants** ([Entropy](../foundation/entropy.md)):
1. Score the raw UTF-8 `(prompt, answer_span)` string under each reference cone `k`, recording each cone token's surprise `ℓ_{k,m} = -ln P_cone^{(k)}(u_m | u_{<m})` and half-open UTF-8 character offset `[c_start, c_end)`.
2. Project `ℓ_{k,m}` onto any target token, word, or clause segmentation `[a_t, b_t)` proportionally by character overlap `|[c_start, c_end) ∩ [a_t, b_t)| / (c_end - c_start)`.

Total span surprise is conserved to floating-point precision (`Σ_t S_tok(t) = Σ_m ℓ_{k,m}`), decoupling the cone shelf permanently from vendor tokenizers (runnable cross-tokenizer and low-pass receipts in `mllabs`).
