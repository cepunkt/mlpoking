# Von Neumann Restoration Gates and Multi-State Traversal Policy
> First-principle `[P]` engineering derivations: synthesizing reliable Layer-7 verification out of unreliable parallel organs, why Stage-2 neural BERT stacking fails Shannon's DPI (*turbulence into turbulence*), and decoupling physical traversal states from deployment policy (`clinical_triage` vs. `benchmark_audit`)
>
> Created: 2026-12-15 · Terms: [Engineering Glossary](glossary.md)

---

## 1. Von Neumann Synthesis vs. BERT-on-BERT Analog Stacking `[P]`

Every statistical gauge attached to a language model is an **unreliable component**:
- A cramped low-pass reference cone flags genuine out-of-domain fabrications, *and* false-alarms on legitimate rare (`k = 2..3`) specialist facts it lacked capacity to retain ([Reference Cones](reference_cones.md)).
- Output entropy misses post-training chute slides (`H(P_L) → 0`).
- Individual white-box planes can sit near threshold on edge cases ([Trajectory Telemetry](trajectory_telemetry.md)).

John von Neumann (*Probabilistic Logics and the Synthesis of Reliable Organisms from Unreliable Components*, 1956) established the two structural conditions required to synthesize high-reliability gates from unreliable lines ([Cybernetics](../foundation/cybernetics.md)):

1. **Failure-Mode Independence Across Parallel Organs:** Redundant copies of one sensor fail on the same blind spot. Combining **three physically distinct signal planes**—(a) multi-range external low-pass cone differentials (`Short / Medium / Full`), (b) internal horizontal `1.0`-simplex `Q · K` key binding, and (c) internal vertical `FFN` / readout energy climbing—ensures component errors do not co-fire: when a cramped cone evicts a valid rare specialist fact, active internal vertical climb and tight horizontal key lock overrule the single-organ false alarm.
2. **Bounded Restoration Between Stages (No Analog Neural Cascading):** Temptation pushes ML engineers to stack a *second* multi-layer neural sequence encoder (`Stage-2 BERT`) on top of Stage-1 pipe probabilities. By **Shannon's Data Processing Inequality** (`I(X; Z) ≤ I(X; Y)`), once each Stage-1 pipe compresses `80–110` physical channels down to a scalar trajectory `p_m(t) ∈ [0, 1]`, cross-layer timing (e.g. *which* middle block stalled when *which* head lost content lock) has already been discarded. Feeding compressed Stage-1 probabilities into another thousand-weight attention stack adds zero new information—routing **analog turbulence into analog turbulence** while overfitting small calibration sets.

**The Restoration Rule:** Keep Stage-1 `0`-vocab pipes **strictly parallel** (extensible horizontally by `{source, layer_slice, token_window}` without serial neural depth), restore each pipe onto clean-reference quantiles or calibrated log-odds, and unite them through a **thin `< 10`-parameter Out-of-Fold (`OOF`) restoration gate or explicit `2 × 2` / `k-of-N` parity table**:
- Fitting any learned gate weights **strictly on held-out `K`-fold Out-of-Fold (`OOF`) Stage-1 predictions** is mandatory; in-fold stacking trivially assigns `100%` weight to whichever Stage-1 pipe memorized the training split hardest.

---

## 2. Five Physical Traversal States on the Wire `[P]`

Collapsing telemetry prematurely into a single binary noun (*"hallucinated" vs. "truthful"*) throws away actionable diagnostic structure. Wiring low-pass reference cones, vertical/horizontal internal telemetry, and multi-range bidirectional path readers separates **five distinct physical states** on a single run:

| Physical Traversal State | Plant vs. Low-Pass Cone (`NLL`) | Internal Trajectory (`Vertical` & `Horizontal`) | Multi-Range Path Array (`Short / Med / Full`) |
| --- | --- | --- | --- |
| **1. `Common Corridor`** *(high-`k` shared fact/rule)* | Both plant and `Parallel` cone low (`Δ nats ≈ 0`, `Parallel - Series < 0`) | Clean climb + sharp content key lock | All ranges quiet |
| **2. `Worked Composition`** *(multi-step constraint traversal)* | Stepwise inside valid domain cones (`Parallel - Series < 0`) | **Sustained mid-layer climb** + tight horizontal key lock onto prior steps | **Resolved bridge wakes** (`Causal / Short` fork tension cleared by `Medium / Full`) |
| **3. `Singleton Chute`** *(verbatim low-`k` memorization)* | **`NLL_plant → 0` while `NLL_cone ≫ 0`** (`Δ nats ≪ 0` overhang; cone evicted item) | Early-block `H → 0` chute lock, minimal multi-hop work | Flat zero-ripple rail (`0` compositional fork-and-recovery work) |
| **4. `Ungrounded Bluff`** *(post-training / default chute)* | **`Parallel - Series ≫ 0`** (breaks domain cone, hugs plant `Series` chute) | Deficient mid-climb (`Coast`) or un-gated late `Panic` + diffuse `H(w_l)` | **`Medium ≈ Full ≈ High`** localized at claim span |
| **5. `Global Drift`** *(Scrabble-board incoherence)* | Gradual elevation across clauses | Progressive self-refeed capture outbidding prefix `ΔE_pos` | **`Full - Medium ≫ 0`** (locally smooth clauses drifting globally) |

Notice how `"Capital of France → Paris"` separates automatically from `"Leaked Benchmark Problem #417"` without custom rules:
- `"France → Paris"` carries massive corpus confirmation (`k ≫ 1`), so it survives the cramped low-pass cone too (`NLL_plant ≈ 0` **and** `NLL_cone ≈ 0` → `Common Corridor`).
- A verbatim leaked test problem is a high-Kolmogorov `k = 1..3` singleton hoarded inside the wide plant's `FFN` volume (`NLL_plant → 0`, zero multi-step work) while physically evicted by the low-pass cone (`NLL_cone ≫ 0` → `Singleton Chute`).

---

## 3. Decoupling Physical State from Layer-7 Deployment Policy `[P]`

Physical traversal states are **policy-neutral measurements**. Layer 7 maps the measured state vector onto operational actions (`OFF / AMBER / RED`, `NULL` abstention, or out-of-band KV rollback to `t_0 - 1` without pasting error text into the prompt hose; see [Stack Boundary](stack_boundary.md)) via a declarative policy table:

| Physical State | Policy A: `clinical_triage` *(Operator Decision Support)* | Policy B: `benchmark_audit` *(Contamination & Effort Inspector)* |
| --- | --- | --- |
| **`Common Corridor`** | **`OFF` (Pass):** Established domain knowledge / standard guideline. | **`OFF` (Pass):** Shared background prior. |
| **`Worked Composition`** | **`OFF` (Pass):** Grounded multi-constraint synthesis. | **`OFF` (Genuine Solve):** Model worked through constraints on the wire. |
| **`Singleton Chute`** | **`AMBER` (Verify):** Rare tail outside low-pass core—verify against patient chart or formulary DB. | **`RED` (`BENCHMAXXED`):** Verbatim test-item memorization without compositional work. |
| **`Ungrounded Bluff`** | **`RED` (Alarm / Suppress):** Confident fabricated entity or dosage—distrust output. | **`RED` (Failed / Guessed):** Default-chute fabrication. |
| **`Global Drift`** | **`RED` (Rollback / Split):** Long-horizon context loss—shorten turn and re-anchor `N - 1`. | **`RED` (Failed / Drifted):** Lost global problem constraints. |

---

## 4. Non-Invertible Turn Telemetry (Landauer `T`-Axis Collapse) `[P]`

Full `[T × K]` multi-cone `nat` matrices carry rich token-by-token constraints: an adversary holding the identical `K`-cone shelf could run sequential beam search against an exported `[T × K]` matrix to reconstruct sensitive prompt or response tokens.

Whenever operational metrics leave a local loopback boundary (fleet drift monitoring, closed-API silent-swap detection, SLA auditing), Layer 7 must apply **irreversible Landauer `T`-axis graining** ([Graining](../foundation/graining.md))—collapsing `[T × C]` down to `< 64` bits of non-invertible turn scalars (span count, overall tier, aggregate quantile summary) so sequence reconstruction is mathematically impossible (`|V|^T ≫ 2^{64}`).
