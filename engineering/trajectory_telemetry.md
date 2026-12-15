# White-Box Trajectory Telemetry — Vertical Simplex Climb and Full-Depth Horizontal `1.0`-Simplex Binding
> First-principle `[P]` engineering derivations: catching confident post-training chute slides (`H(P_L) → 0`) in one forward pass via climb-gated vertical readout lenses (`¬Coast ∧ ¬Panic`) and `lm_head`-free horizontal `1.0`-simplex tracking
>
> Created: 2026-12-15 · Terms: [Engineering Glossary](glossary.md)

---

## 1. Why Single-Layer Output Entropy Goes Blind on Post-Training Chutes `[P]`

Because readout is locked to a conserved `1.0` probability simplex (`Σ_{v ∈ V} P_v = 1`, *ansurance*; see [Architecture](../foundation/architecture.md)), a statistical codec has zero internal `null` state. Post-training instruction and preference stages ([Warping](../foundation/warping.md)) carve steep, high-certainty genre valleys—authoritative clinical prose, API documentation templates, executive bullet structures.

When queried on an unrepresented entity or missing fact inside that genre, traversal drops straight down the default chute with **near-zero final output entropy (`H(P_L) → 0`)**:
- Final-layer entropy `H(P_L)` often reads *lower* (more "confident") on a smooth default-chute fabrication than on legitimate rare (`k = 2..3`) multi-hop recall, inverting `H(P_L)` below random-chance ranking.
- Resampling multiple completions merely draws repeatedly from the same deep chute, while correlated LLM critics share the identical surface diff-log blind spots (`I(X; Z) ≤ I(X; Y)`).

What separates grounded recall from a confident chute slide is not where the final probability vector lands, but **how the trajectory worked across the `[L × T]` spacetime sheet to get there**.

---

## 2. The Vertical Readout Lens and Climb-Gated Two-Wing Envelope (`¬Coast ∧ ¬Panic`) `[P]`

Projecting intermediate block states `h_l(t)` (`l = 0 .. L`) over the generated claim span onto Floor-1 `nats` through the plant's own readout normalization and unembedding head (`P_l(t) = softmax(W_U Norm_f(h_l(t)))`; see [Geometry](../foundation/geometry.md)) measures the distributional work `D_KL(P_l(t) ‖ P_{l-1}(t))` executed at each hop:

1. **Grounded Multi-Hop Recall (`Active Mid-Layer Climb`):** Retrieving and composing constraints across layers produces sustained middle-block distributional shifts (`D_KL,climb = Σ_{l ∈ mid} D_KL(P_l ‖ P_{l-1})`) paired with orthogonal manifold turns (`cos(Δh_l, h_{l-1}) ≤ 0`).
2. **Wing 1 — Default-Chute Coasting (`D_KL,climb ≪ ref_climb`):** When no prefix key binds a specific fact route, early blocks fall onto the background genre template and **coast** through intermediate layers (`D_KL,climb` drops by a `2×–4×` ratio against grounded recall) while pushing collinearly along the genre vector (`cos(Δh_l, h_{l-1}) > 0`).
3. **Wing 2 — Climb-Gated Final-Hop Panic (`lurch_ratio ≫ ref_lurch` when `D_KL,climb < ref_climb`):** Partial-key collisions (where `2` of `3` cue tokens match competing records) fail to close across middle blocks and lurch abruptly at the final readout hops (`L - 1 → L`).
   - **Why `Panic` must be gated on deficient `Coast`:** Legitimate rare (`k = 2..3`) specialist facts perform a strong middle-block climb *and* continue refining through block `L`. Gating late-lurch ratios (`D_KL,fin / D_KL,climb`) strictly on `D_KL,climb < ref_climb` isolates unresolved collisions without false-flagging active full-depth rare recall:

```text
coast_score(t) = ref_climb / max( D_KL,climb(t), ε · ref_climb )
panic_score(t) = sqrt( lurch_ratio(t) / ref_lurch )   if D_KL,climb(t) < ref_climb  else  0
two_wing(t)    = max( coast_score(t), panic_score(t) )
```

Calibrated strictly from unlabeled reference medians `(ref_climb, ref_lurch)` (`0` fitted weights, `n_cal ≥ 10` to prevent single-sample self-division), `two_wing(t)` bounds both failure wings on Floor 1.

---

## 3. Full-Depth Horizontal `1.0`-Simplex Tracking (`lm_head`-Free Mode) `[P]`

Projecting `W_U Norm_f(h_l)` across all `L` blocks still pays `L` vocabulary matmuls (`d × |V|`), which becomes the dominant cost on large (`128k–256k`) subword vocabularies.

By Noether's shift-invariance ([Attention](../foundation/attention.md)), every attention block `l ∈ 1 .. L` *already* computes an exact Floor-1 conserved `1.0` simplex horizontally across context positions (`Σ_{j ≤ t} w_{l,h}(t, j) = 1.0`)—including interleaved local sliding-window and global full-context blocks—at **zero `lm_head` cost**. Streaming four coordinate-free horizontal summaries per block `l` and free immediately (`O(1)` attention VRAM) exposes an independent white-box signal family:

1. **Normalized Horizontal Dispersion (`H(w_l) / ln k_eff`):** Dividing Shannon attention entropy by the log of active causal slots `k_eff` normalizes across variable prompt lengths and local-vs-global window masks. Grounded entity binding sharpens `H(w_l) / ln k_eff` downward across depth; ungrounded generation fails to lock a resolving key and re-widens dispersion in the upper third of the stack.
2. **Un-Diluted Max-Head Content Key Lock (`max_{h, j ∈ content} w_{l,h}(t, j)`):** Averaging across all `H` heads washes out sparse key lookup (`1` retrieval head locked at `0.90` averaged across `16` heads blurs into `0.056`). Taking the maximum content-token weight (excluding `<BOS>` and turn-template delimiters) across heads reads whether *any* parallel `1.0` budget bound a specific prompt anchor.
3. **Self-Refeed vs. Prompt-Content Partition:** Tracking median mass allocated to the plant's own prior generated answer tokens (`self_mass`) against prompt content (`content_mass`) and structural null-sinks (`<BOS>` + turn delimiters) directly measures autoregressive self-refeed capture as generation advances.
4. **Layer-to-Layer Horizontal Total-Variation Shift (`0.5 · ‖w̄_l(t) - w̄_{l-1}(t)‖_1`):** The exact horizontal twin of vertical `D_KL(P_l ‖ P_{l-1})`—measuring how actively attention re-points across context slots from hop `l - 1` to hop `l`.

Because vertical readout lenses inspect **output-vocabulary energy walls** (`FFN` + `W_U`) while horizontal `1.0`-simplex telemetry inspects **input-context `Q · K` key binding**, the two white-box planes carry partially independent failure modes:
- Horizontal-only tracking provides a near-zero-overhead runtime watchdog when `|V|` matmuls are too expensive;
- Coupling vertical and horizontal planes catches high-confidence clinical and technical fabrications where either plane alone sits near its decision boundary (runnable toy and open-weight receipts in `mllabs`).
