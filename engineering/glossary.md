# Engineering Glossary — Operational Stack, Sizing, Telemetry, and Restoration Handles
> Canonical definitions for Layer-6/Layer-7 system boundaries, `d × L × H` sizing regimes, low-pass reference cones, `0`-vocabulary path readers, and von Neumann restoration gates
>
> Created: 2026-12-15 · Companion to [Foundation Glossary](../foundation/glossary.md)

---

## Stack Boundaries and Positioning

### OSI Layer 6 / Layer 7 / Layer 8 Split
- **Layer 8 (Principal / Human):** Holds `ACSC` intent, operational stake, IAM authority, and accountability (`PEBKAC`).
- **Layer 7 (Deterministic Application):** Compilers, schemas, hardware ALUs, relational databases, outer state registers, and `null`-restoration gates.
- **Layer 6 (Statistical Presentation Codec):** Frozen weight matrices (`Δθ = 0` at inference) translating unstructured prefixes into priced survivor distributions (`PEBNOIH`: *Problem Exists Because No One Is Home*).

### Positioning (`ΔE_pos`) vs. Prompting
Shaping sequence order, term density, and `N - 1` anchors to shift relative Boltzmann costs `P(v | ctx) ∝ exp(-[E_θ + ΔE_pos] / T)` across the `1.0` simplex, rather than pleading with an imagined conversational agent.

### Lana (`L`)
Operational link-budget handle (`dB`-style): `1 L ≈ 1%` relative odds shift (`≈ 0.01 nats` of `ΔE_pos` at `T = 1`) against base `E_θ` gravity when open-corpus `H(P_D)` is unmeasured.

---

## Architecture Sizing (`d × L × H`)

### Readout Nozzle (`d_nozzle`)
Minimum hidden width `d` required at `W_unembed Norm_f(h_L)` to separate all task-valid survivor cones `V_live(x_<t)` on a compressible relational rule (`K(rule) = O(1)`). Constraining `d < d_nozzle` induces predictable two-stage shedding: coarse local walls hold while fine or long-lag exclusions drop first.

### Associative Table Volume (`K(table)`)
Internal `Q · K` key-addressing and `FFN` superposition capacity (`∝ L · d · d_mlp`) required to store `N_facts` arbitrary, non-factorizable pairings (`K(x) ≈ |x|`), weighted by confirmation multiplicity `k`.

### Effective Rank (`d_eff`) and Un-Fenced Slack (`d - d_eff`)
Shannon-entropy effective rank `d_eff = exp(H(p_σ))` of normalized singular values across active hidden states `h_L`. Once `d` closes a rule's walls, `d_eff` saturates; excess dense width `d - d_eff` remains un-fenced orthogonal null-space where perturbations drift without hitting a restoring wall.

### Hop Stiffness (`L ≫ L_req`)
Trajectory rigidity caused by forcing a task that resolves in `L_req` compositional hops through `L - L_req` surplus transformer blocks. Redundant attention grainings and `FFN` folds lock already-resolved states into high-inertia collinear ruts (`cos(Δh_l, h_{l-1}) > 0`) that resist context steering (`ΔE_pos`).

---

## White-Box Trajectory Telemetry

### Vertical Readout Lens (`D_KL(P_l ‖ P_{l-1})`)
Projecting intermediate layer states `h_l(t)` onto the Floor-1 output simplex via the plant's own readout normalization and unembedding matrix (`P_l = softmax(W_U Norm_f(h_l))`) to measure distributional work performed at each hop `l` in `nats`.

### Two-Wing Geodesic Ditch (`¬Coast ∧ ¬Panic`)
Zero-parameter trajectory envelope flanking grounded multi-hop recall:
- **Coast Wing (`D_KL,mid ≪ ref_mid`):** Flags post-training or default-chute slides where output entropy drops near zero (`H(P_L) → 0`) without middle-layer constraint climbing.
- **Panic Wing (`D_KL,fin / D_KL,mid ≫ ref_lurch`, gated on `D_KL,mid < ref_mid`):** Flags unresolved partial-key collisions that fail to lock across middle blocks and lurch at the final readout hops, without penalizing legitimate multi-block rare recall.

### Horizontal `1.0`-Simplex Telemetry (`lm_head`-Free)
Tracking the input attention distribution `w_l(t, 0..t)` (`Σ_j w_l(t, j) = 1.0`) across all `L` layers without vocabulary logit projection—measuring normalized horizontal entropy `H(w_l) / ln k_eff`, max-head prompt-content key lock, self-refeed answer capture, and layer-to-layer total-variation shift `0.5 · ‖w̄_l - w̄_{l-1}‖_1`.

### Norm-Topology Sign Law
Architectural sign inversion on Floor-3 Euclidean norms `‖h_L‖_2`: pure `Pre-Norm` highway walks drop off confirmed rails or inflate localized Regime-B backward dampers, whereas `Post-Norm` / `Post-Sublayer RMSNorm` re-normalizes every addend before residual addition so collinear chute slides stack in phase and surge `‖h_L‖_2` upward.

### Multi-Head Averaging Washout
`1 / H` signal dilution caused by arithmetic mean-pooling across all `H` parallel `1.0` attention simplexes, burying sparse `1–2` head entity locks or delimiter-sink spikes; avoided via extremal/robust head statistics (`max_h`, `median_h`).

### Phantom Overconfidence (Damper-Clamp `Elim_live > 0`)
Artificial collapse of output entropy `H(P_L)` induced when zeroing high-magnitude Regime-B damper coordinates (*"H-Neurons"*) unbalances `LayerNorm` / `RMSNorm` denominators—manufacturing fake certainty alongside sideways floodplain flips without adding factual grounding.

### Prompt-Root Deduplication
Mandatory evaluation split discipline grouping or deduplicating multi-sample generations strictly by normalized question stem so internal probes cannot memorize per-prompt failure base rates.

---

## Black-Box Reference Cones (Low-Pass Parity)

### Structural Low-Pass Reference Cone (`θ_min`)
A width- or rank-constricted auxiliary model (`d_min` / low-rank `LoRA`, `d - d_eff → 0`) sized near a bounded domain's `O(1)` grammar/corridor floor. Passes repeatedly confirmed domain structure while attenuating uncorrelated label noise and physically evicting low-frequency `k = 1` singletons (`Δ nats < 0`).

### Parallel vs. Series Cones
- **Parallel Cone (`Cone +`):** Carved directly on external domain or sensor records to anchor domain jurisdiction and valid neighborhood corridors.
- **Series Cone (`Cone −`):** Carved without ground-truth labels on raw completions emitted by the watched plant itself; capacity constriction drops rare factual tails and distills the plant's personal fallback, hedging, and bluff chutes.

### One-Sided Out-of-Cone Mass (`S_out`)
Probability mass assigned by a candidate generator outside a reference cone's supported low-pass envelope (`Σ_{P_cone(v) < τ} P_cand(v)`). Unlike symmetric `D_KL`, `S_out` does not penalize a wide specialist model for carving finer exclusions *inside* a coarse cone's valid corridor.

### `Bridge B` Cross-Tokenizer Span Attribution
Exact conservation of chain-rule surprise (`nats`) across incompatible tokenizers (`0` shared token IDs, distinct sequence lengths) by attributing each reference-cone subword's `-ln P_cone` proportionally across overlapping UTF-8 byte/character spans.

---

## `0`-Vocabulary Path Readers and Restoration Gates

### `0`-Vocabulary Bidirectional Path Reader (`A ↔ B`)
Compact bidirectional sequence encoder reading completed coordinate-free `[T × C]` `nat` and simplex trajectories with **zero token embeddings**—eliminating lexical topic overfitting while reading both pre-onset setup and post-onset recovery wakes (`t_0 + 1..k`) across cross-domain bridges.

### Scale Triangulation (`Short / Medium / Full` Differentials)
Comparing parallel windowed bidirectional readers over the same telemetry trace to type fault geometry without multi-class labels—separating forward-resolved cross-domain bridges (`Causal - Full > 0`), localized single-clause fabrications (`Medium` and `Full` both high), and distributed Scrabble-board drift (`Full - Medium > 0`).

### Aperture-Supervision Law
Supervising a narrow-window (`±r`) sequence encoder against global document-level error labels forces locally clean spans toward the out-of-window error prior rather than `0.0`. Narrow-aperture readers must either train against window-localized span labels or be read differentially against wider apertures.

### Von Neumann Restoration Gate
Thin, calibrated Layer-7 combiner (quantile thresholds, `2 × 2` parity logic, or `< 10`-weight Out-of-Fold log-odds head) uniting independent unreliable Stage-1 sensor pipes without analog BERT-on-BERT cascading (*turbulence into turbulence*).

### Out-of-Fold (`OOF`) Gate Calibration
Fitting a Layer-7 combiner strictly on held-out `K`-fold Stage-1 predictions rather than in-fold training outputs, preventing overfitted Stage-1 pipes from capturing combiner weights.

### Out-of-Band KV Rollback
Layer-7 actuation rewinding a local generator's KV cache to frontier index `t_0 - 1` upon fault localization—restoring `null` / escalation without pasting error text back into the `1.0` input disturbance channel.

### Landauer `T`-Axis Telemetry Collapse
Irreversible compression of `[T × C]` token-level `nat` matrices into `< 64`-bit turn-level scalars prior to non-local logging, preventing sequential beam-search token inversion across shared cone shelves.

### Five Physical Traversal States
Policy-neutral wire taxonomy emitted prior to Layer-7 deployment policy mapping:
1. **`Common Corridor`:** High-`k` shared structure confirmed by both plant and low-pass domain cone (`Δ nats ≈ 0`).
2. **`Worked Composition`:** Active multi-hop trajectory climb + local bridge tension resolving cleanly across downstream bidirectional cone wakes.
3. **`Singleton Chute`:** Zero-work early-layer plant lock on a specific item evicted by the low-pass cone (`NLL_plant ≪ NLL_cone`)—benign rare recall or chart check in operations, **contaminated / benchmaxxed** in benchmark audits.
4. **`Ungrounded Bluff`:** Deficient internal climb (`Coast` / `Panic`) paired with `Parallel - Series ≫ 0` fluent chute slide.
5. **`Global Drift`:** Locally grammatical transitions accumulating document-wide trajectory departure (`Full - Medium ≫ 0`).
