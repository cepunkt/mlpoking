# Normalization Topologies and Floor-3 Euclidean Gauge Traps
> First-principle `[P]` engineering derivations: why raw residual L2 norms, logit variances, head averages, sparse "hallucination neuron" clamps, and un-deduplicated QA splits invert or misfire across modern transformer stacks
>
> Created: 2026-12-15 · Terms: [Engineering Glossary](glossary.md)

---

## Why Apparatus Shadows Invert

Nothing inside a transformer's forward pass computes Euclidean distance ([Geometry](../foundation/geometry.md)): routing and readout operate strictly through scaled dot products, `1.0`-simplex `softmax` normalizations, and `LayerNorm` / `RMSNorm` projections.

Euclidean residual norms `‖h_l‖_2`, raw pre-softmax logit variances, and individual FFN channel coordinates are **Floor-3 apparatus shadows**. Treating them as universal confidence or "truth" gauges produces dramatic benchmark demos on one checkpoint that invert sign or collapse on the next. Five concrete traps recur across production stacks.

---

## 1. Normalization-Topology Sign Inversion (`Pre-Norm` vs. `Post-Norm` / `Post-Sublayer`) `[P]`

How residual vector magnitude `‖h_l‖_2` behaves on ungrounded prefixes reverses direction depending on where normalization sits in the residual block:

1. **Pure `Pre-Norm` (`h_l = h_{l-1} + Sublayer(Norm(h_{l-1}))`):**
   - The main residual highway runs un-normalized from embedding to `Norm_f`.
   - Along confirmed multi-hop retrieval rails, sublayer updates align constructively onto a calibrated target norm, while off-rail collisions drop below that rail; conversely, on prefixes that land in dense irreducible **Regime-B** pockets ([Carving](../foundation/carving.md)), `Norm`'s `O(1 / ‖x‖_2)` backward Jacobian drives localized coordinates to **inflate `‖h_l‖_2` several-fold** via collinear `+cos(Δh_l, h_{l-1})` updates to damp persistent zero-mean gradient shocks—at *any* interior sequence position, not merely `<BOS>`.
2. **`Post-Norm` (`h_l = Norm(h_{l-1} + Sublayer(h_{l-1}))`) and `Post-Sublayer RMSNorm` (`h_l = h_{l-1} + PostNorm(Sublayer(PreNorm(h_{l-1})))`):**
   - Classic `Post-Norm` pins every block output back onto the `√d` sphere, erasing the `Pre-Norm` Euclidean damper gap and flipping intermediate `cos(Δh_l, h_{l-1})` signs negative even when both stacks carve identical Floor-1 `nats`.
   - `Post-Sublayer RMSNorm` re-normalizes every sublayer addend to fixed scale *before* adding it to the highway: orthogonal multi-hop fact turns keep `‖h_L‖_2` compact (`‖a + b‖_2 = √2` for orthogonal unit steps), whereas **collinear default-chute slides stack fixed-norm vectors in phase** (`‖a + a‖_2 = 2`), surging `‖h_L‖_2` upward and **inverting** naive Euclidean step ratios `‖Δh_L‖_2 / ‖h_L‖_2`.

**Rule:** Never hardcode raw `‖h_l‖_2` sign assumptions; auto-detect block normalization topology on model load, verify `W_U Norm_f(h_L)` parity against final model logits (accounting for `tanh(z / c) · c` logit softcapping when present), and anchor primary alarms on Floor-1 `nats`.

---

## 2. Multi-Head `1.0`-Simplex Averaging Washout `[P]`

Each attention layer runs `H` parallel conserved `1.0` simplexes (`Σ_j w_{l,h}(t, j) = 1.0`). Specialization across heads is highly asymmetric: on a `16`- or `32`-head block, `1–2` retrieval heads may lock `0.90+` weight onto a single prompt entity token while remaining heads park idle budget on `<BOS>`, turn delimiters, or local `N - 1` syntax.

Naive uniform mean-pooling `(1 / H) Σ_h w_{l,h}` dilutes a `0.92` single-head entity lock by `1 / H` down into background noise (`~0.03–0.06`), hiding the exact signal difference between anchored recall and unanchored bluffing.

**Rule:** Summarize horizontal `1.0`-simplex activity with **extremal and robust order statistics** across heads (`max_h` for peak prompt-content key lock and peak delimiter-sink capture; `median_h` for bulk partition shares) rather than raw arithmetic head averages.

---

## 3. Sparse Damper Clamping: Floodplain Shifts and Phantom Overconfidence `[P]`

Correlation-based interpretability pipelines routinely contrast hidden activations on grounded vs. ungrounded QA pairs, label the top differential coordinates *"Hallucination Neurons,"* and clamp them to `0.0` at inference ([Sinks](../observations/sinks.md)).

Tracing all three floors simultaneously exposes three compounding failures when top Regime-B damper coordinates are zeroed on an ungrounded prefix (runnable proof in `mllabs`):

1. **Zero Missing Grounding + Sideways Floodplain Shift:** Clamping `k` internal floats injects zero external world facts (`DPI`). Because `1.0`-simplex ansurance (`Σ_v P_v = 1.0`) forbids silence, suppressing the landing ditch merely displaces `90%+` of top-1 argmax choices **sideways into adjacent arbitrary tokens** across the floodplain.
2. **Manufactured Phantom Overconfidence (`Elim_live > 0`):** On an unresolvable high-entropy pocket, an unclamped well-carved model often sits near-uniform across valid survivors (`H(P_θ) ≈ H_pocket`). Zeroing a high-magnitude damper coordinate unbalances the `LayerNorm` / `RMSNorm` denominator `√((1/d) Σ x_m² + ε)`, rescaling surviving projections and **collapsing output entropy sharply downward**—manufacturing fake certainty where zero resolving evidence exists.
3. **Kirchhoff Collateral Smear on Grounded Traffic:** Because damper coordinates co-participate in shared Kirchhoff subspaces, global clamping flips a substantial fraction of valid, grounded domain predictions.

---

## 4. Duplicate-Prompt Benchmark Leakage `[P]`

Public hallucination-detection benchmarks frequently construct balanced `faithful / hallucinatory` datasets by sampling `5–20` stochastic generations per prompt and labeling each completion against reference answers.

Splitting such datasets randomly by **completion row** rather than **unique prompt root** places the *exact same question stem* into both training and test folds:
- Any high-dimensional hidden-state linear classifier (`d = 2,048..8,192`) trivially memorizes which prompt stems had higher base failure rates, reporting `0.85–0.95` AUROC that evaporates (`-15` to `-30` points) on genuinely unseen questions.

**Rule:** Deduplicate and group all probe calibration and evaluation splits strictly by **normalized prompt root** (`1` completion per unique question, or strict disjoint-question `K`-fold splits), and verify **zero-shot cross-domain transfer** (e.g. training strictly on open trivia and testing untouched on specialist clinical or synthetic-entity cohorts).
