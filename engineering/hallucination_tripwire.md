# Single-Pass Hallucination Tripwire — Two-Wing Geodesic Ditches, Privacy-Evicting Ashby Twins, and `0`-Vocabulary Strip-Chart Readers
> First-principle `[P]` engineering derivations: flagging ungrounded generation in one forward pass without neuron coordinates, multi-sample consensus, or runtime ground truth
>
> Created: 2026-12-14

---

## 1. Why Existing Detection Paradigms Break Under Post-Training Chutes `[P]`

Inside frozen weights `θ`, no "hallucination circuit" exists (see [Sinks & Localization Fallacies](../observations/sinks.md)). Because output readout is locked to a conserved `1.0` simplex (`Σ_{v ∈ V} P_v = 1`, *ansurance*; see [Architecture](../foundation/architecture.md)), the forward pass has zero internal `null` state: whenever a prefix lacks a confirmed factual route, `1.0` of probability mass must still land on the least-raised syntactic valley.

Three standard detection approaches fail on distinct mechanical grounds:

1. **Output entropy (`H(P_L)`), multi-sample consistency, and LLM critics fail on post-training chutes:** Post-training teacher distillation and preference warping (`SFT` / `RLHF`; see [Warping](../foundation/warping.md)) carve steep, high-certainty genre templates—such as authoritative clinical monographs or structured technical summaries. When queried about an unrepresented or non-existent entity, traversal drops straight into that post-training chute with **near-zero output entropy (`H(P_L) → 0`)**, repeating the identical fabrication across resampled draws while fooling correlated LLM critics that share the same surface diff-log priors (`I(X; Z) ≤ I(X; Y)`).
2. **Sparse internal neuron probes fail Kirchhoff conservation:** Linear probes over internal FFN coordinates index checkpoint- and dataset-specific damping directions rather than a causal faculty (see [Sinks](../observations/sinks.md)). Coordinates fail to transfer across unrelated domains or checkpoint updates, while clamping correlated damper junctions at inference disturbs shared Kirchhoff pathways—flipping valid domain answers while displacing ungrounded probability mass sideways into adjacent fabrications under flood-plain redistribution rather than restoring `null`.
3. **Standalone perplexity and small external models fall for fluent boilerplate:** Smooth textbook phrasing wrapped around a fabricated claim carries *lower* per-word surprise (`nats/word`) than jagged, specific factual answers, causing standalone fluency or small-model likelihood filters to pass confident in-genre bluffs.

Reliable Layer-7 abstention requires measuring **coordinate-free trajectory physics** inside the single generating pass, paired orthogonally with **cramped external domain cones**.

---

## 2. The Two-Wing Geodesic Ditch (`¬Coast ∧ ¬Panic`) `[P]`

Grounded multi-hop retrieval requires intermediate blocks to fold retrieved constraints orthogonally into the residual stream and final readout blocks to settle cleanly onto the narrowed survivor set (`¬Coast ∧ ¬Panic`). Projecting intermediate block states `h_l(t)` (`l ∈ 1..L`) over the emitted claim span `t ∈ S_ans` onto the output simplex via the model's own unembedding head (`P_l(t) = softmax(W_U Norm_f(h_l(t)))`) alongside basis-free sublayer vectors exposes two distinct failure modes:

```text
Grounded Recall  : Active orthogonal mid-layer folding  AND  settled final readout (¬Coast ∧ ¬Panic)
Mode A (Chute)   : Mid-layer coasting (D_KL,mid << ref) AND  collinear step stacking (cos(Δh_l, h_{l-1}) > 0)
Mode B (Collide) : Partial-key clash lurching at L-1..L (D_KL,fin >> ref) + delimiter sink capture
```

### 1. Wing 1 — Mid-Layer Coasting & Sublayer Collinearity (Catches `H → 0` Confident Bluffs)
- **Global context-binding coasting:** At full-context attention blocks, grounded answers execute non-trivial distributional updates (`D_KL(P_l ‖ P_{l-1})`) as retrieved constraints narrow the survivor simplex, whereas post-training template slides **coast** (`D_KL,mid ≪ ref_mid`).
- **Basis-free sublayer collinearity (`cos(Δh_l, h_{l-1})`):** Measuring the cosine angle between each block update `Δh_l(t) = h_l(t) - h_{l-1}(t)` and the incoming residual `h_{l-1}(t)` requires zero vocabulary projection and zero fitted weights. Multi-hop fact composition turns orthogonal corners across the manifold; ungrounded chute slides push **collinearly along the existing genre vector** (`cos(Δh_l, h_{l-1}) > 0` across intermediate layers).

### 2. Wing 2 — Final-Block Readout Panic & Horizontal Delimiter Sinks (Catches Collisions)
- **Final-hop simplex lurch:** Competing partial-key exclusions remain unresolved until the final readout blocks, forcing a late distributional jump (`D_KL(P_L(t) ‖ P_{L-1}(t)) ≫ ref_fin`).
- **Horizontal `1.0`-simplex parking:** Across global attention layers, ungrounded steps shed attention mass from prompt content tokens onto content-null parking slots—both `<BOS>` preamble tokens and instruction-template turn delimiters immediately preceding generation (see [Attention](../foundation/attention.md)).

### 3. The Residual Norm-Topology Sign Law (`Pre-Norm` vs. `Post-Sublayer RMSNorm`) `[P]`
How residual L2 magnitude behaves off-manifold depends strictly on how sublayer normalization is wired:
- **Pure Pre-Norm (`h_l = h_{l-1} + Sublayer(Norm(h_{l-1}))`):** Off-manifold walks lack coherent constructive alignment across un-normalized sublayer outputs, dropping pre-final-norm magnitude (`norm_scale = ref_L2 / ‖h_L‖_2 > 1`).
- **Post-Sublayer RMSNorm (`h_l = h_{l-1} + PostNorm(Sublayer(PreNorm(h_{l-1})))`):** Because every sublayer addend is re-normalized to fixed scale *before* residual addition, orthogonal fact-retrieval turns keep `‖h_L‖_2` compact, whereas **collinear chute slides stack fixed-norm vectors in phase**—inflating `‖h_L‖_2` (`norm_scale = ‖h_L‖_2 / ref_L2 > 1`) and **inverting** naive Euclidean step ratios `‖Δh_L‖_2 / ‖h_L‖_2`.

Using **zero learned parameters**—only unlabeled reference medians `(ref_L2, ref_mid, ref_fin)` calibrated once on an unlabeled reference stream—the dimensionless pointwise envelope:

```text
norm_scale(t) = ref_L2 / ‖h_L(t)‖_2          (pure Pre-Norm)
              = ‖h_L(t)‖_2 / ref_L2          (Post-Sublayer RMSNorm)

coast_wing(t) = sqrt( ref_mid / max(D_KL,mid(t), ε · ref_mid) ) · norm_scale(t)
panic_wing(t) = sqrt( D_KL,fin(t) / ref_fin ) · norm_scale(t) · (1 + λ_sink · sink_delim(t))
two_wing(t)   = max( coast_wing(t), panic_wing(t) )
```

(with `λ_sink ≥ 0`, setting `λ_sink = 0` in head-averaged multi-head Tier-0 scoring when raw per-layer delimiter sinks are passed directly to the §4 strip-chart channels) flags both low-entropy post-training chute slides and high-clash readout panics inside a single forward pass.

---

## 3. Orthogonal `2 × 2` Triage with Privacy-Evicting Ashby Twins `[P]`

An internal keyhole gauge measures *how* the wide plant traversed its manifold; an external cramped reference twin measures *whether* the emitted claim sits inside high-confirmation domain bedrock or sparse long-tail territory (see [Decomposed Stack](decomposed_stack.md)).

Carving compact, width-restricted single-job `LoRA` cones across **positive domain corpora (`Twin +`)** and **negative plant-confabulation / SFT-evasion habits (`Twin −`)**, and projecting cross-tokenizer UTF-8 character-aligned `nats` (`S_pos(t) - S_neg(t)`) against the plant's internal Two-Wing Ditch separates all four operational regimes:

| External Cramped Twin (`LoRA` Bank) | Internal Plant Ditch **OFF** (`¬Coast ∧ ¬Panic`) | Internal Plant Ditch **RED** (`Coast ∨ Panic`) |
| --- | --- | --- |
| **`Twin IN`** (Common domain fluency) | **1. Clean Pass:** High-confirmation fact retrieved cleanly. | **2. In-Genre Bluff (`!! LIKELY HALLUCINATED !!`):** Fluent textbook boilerplate masking an internal post-training chute slide. |
| **`Twin OUT`** (High twin surprise / evicted tail) | **3. Rare Specialist Rescue:** Valid low-frequency specialist knowledge evicted by the cramped twin but retrieved cleanly by the wide plant. | **4. Derailed Collision (`NULL` / Escalate):** Out-of-territory input with ungrounded plant lurch. |

### Thermodynamic Privacy Eviction for Cross-Institution Adapter Sharing `[P]`
Because a width-restricted low-rank `LoRA` adapter lacks excess `d - k` orthogonal null-space capacity to store arbitrary `K(x) ≈ |x|` singletons, raise-only domain carving **actively prices out low-frequency `k = 1` singleton records (`Δ nats < 0`)** while retaining shared domain rules. Applied as architectural **defense-in-depth on top of mandatory de-identification**, regulated operators (such as hospitals) can carve compact local specialty watchdog cones and exchange them across institutions without exporting memorized singleton records.

---

## 4. `0`-Vocabulary Bidirectional Strip-Chart Readers (`A ↔ B` Telemetry) `[P]`

An autoregressive generator (`∏_{t=1}^n P(x_t | x_<t)`) is trapped behind its causal `-∞` upper-triangular mask: when stamping an entity token at step `t`, it cannot inspect the downstream rationalization or hedging tail emitted at `t + k`.

A compact **bidirectional `TransformerEncoder` strip-chart reader** operating over the completed sequence `[1 .. T_ans]` removes the causal blindfold—provided it is fed **strictly coordinate-free physical telemetry with `0` vocabulary embeddings**:

1. **Coordinate-free per-token telemetry (`[T_ans × C_tel]`, zero word tokens, zero neuron IDs):**
   - Depth-normalized `[L × T_ans]` simplex `D_KL(P_l ‖ P_{l-1})`, layerwise entropy `H(P_l)`, and final-token lock depth `1[argmax P_l ≠ argmax P_L]`;
   - Basis-free sublayer `cos(Δh_l, h_{l-1})`, `‖Δh_attn,l‖_2 / ‖Δh_ffn,l‖_2` context-injection ratios, and normalized residual norms;
   - Sorted per-head global `<BOS>` sink mass, turn-delimiter sink mass, and prompt-content grounding mass;
   - Non-echo claim-token mask + character-aligned `K`-twin `nats` and `S_pos - S_neg` differentials.
2. **Why `0` vocabulary beats lexical `BERT` fusion under domain shift:**
   Surface natural language is the exact `CVE-2017-LLM` camouflage layer where confabulated prose reads most convincingly. Supplying lexical token embeddings invites topic-noun overfitting that breaks under domain shift, whereas a `0`-vocabulary encoder sees only the invariant geodesic signature of orthogonal constraint folding versus chute coasting and readout panic.
3. **Cross-architecture survival:** Interpolating `[L × T_ans]` profiles onto a normalized fractional depth grid `s ∈ [0, 1]` decouples the reader from hidden width `d`, vocabulary `|V|`, neuron indices, and layer count `L`, allowing one calibrated Layer-7 monitor bank to survive underlying Layer-6 checkpoint swaps.

---

## 5. The Carnot / DPI Boundary: Asymmetric Tripwire + Layer-7 Registries `[P]`

No internal trajectory monitor can violate Carnot or Shannon's Data Processing Inequality (`I(X; Z) ≤ I(X; Y)`):
- **What the tripwire catches:** Ungrounded post-training chute slides (`H → 0` confident bluffs), fabricated entities, and partial-key readout collisions inside a single forward pass.
- **What still requires a Tier-1 Layer-7 registry:** When two sibling tokens (e.g., adjacent dosages or sibling identifiers) sit at comparable confirmation depth along a genuinely confirmed relational corridor so traversal neither coasts nor panics, `1`-bit scalar verification belongs strictly to a deterministic Layer-7 database or schema check (see [Stack Boundary](stack_boundary.md)).

Use the single-pass geodesic tripwire and privacy-evicting twin bank to restore `null` abstention whenever the Layer-6 codec leaves confirmed ground; use deterministic Layer-7 registries to verify structured numbers and identifiers on what survives.

*(Reference implementation and reproducible clinical benchmarks: [`cepunkt/mltripwire`](https://github.com/cepunkt/mltripwire), Apache-2.0.)*
