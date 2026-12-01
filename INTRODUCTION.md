# Introduction — Autoregressive Systems From First Principles
> Single-pass walkthrough for engineers: from the operational problem to the OSI Layer-6 boundary
>
> Created: 2026-11-30 · Revised: 2026-11-30

---

## 1. The Operational Problem (and Why Metaphors Get in the Way)

Humans write deterministic code (`gcc`, `sqlite`, `numpy`, hardware ALUs) whenever a problem's rules are explicit and closed. We reach for statistical sequence models only when the constraint structure sits implicitly across huge corpora of text, code, or observations, or when the raw branching tree (`|V|^n`) is too large to search without a lossy heuristic narrowing pass (see [Stack Boundary](engineering/stack_boundary.md)).

Deploying these models in production hurts for two reasons that have nothing to do with silicon:
1. **An evolutionary blind spot ([`CVE-2017-LLM`](observations/CVE-2017-LLM.md)):** Human language processing carries an unauthenticated input port (`NO_AUTH`) evolved so infants could bootstrap speech from elders before verifying claims. Fluent syntax automatically registers as an intentional mind.
2. **An unregulated plant:** Commercial deployments ship with a fine-print warning - *"It makes mistakes, so check its homework."* In control theory, that sentence admits the plant shipped with **zero regulator**, leaving the human operator as the only live error comparator in the loop (see [Cybernetics](foundation/cybernetics.md)).

To build reliable infrastructure around a statistical model, you don't need hype about what it "understands" on a happy-path demo. You need its **failure conditions**: what the matrices actually compute, what they categorically cannot compute, and where state gets corrupted.

---

## 2. The Flip: One Negative Operator (`RIGHT(x) ≈ ¬WRONG(x, C)`)

Standard ML framing is acquisition-flavored: the model "learns patterns" and reaches for the right answer.

Look at the initialization and update equations, and the exact opposite happens (see [The Kernel](foundation/kernel.md), [The Flip](foundation/flip.md)):
- **Complete at initialization:** Vocabulary `|V|`, vector width `d`, heads, and `L` layers exist before step `1`. Random weights already map any prefix onto a valid probability distribution. Carving never adds capabilities; it reprices existing freedoms.
- **One negative operator:**
  ```text
  if WRONG(x,C): eliminate(x)
  else: continue
  ```
  By Peirce (1880) and Sheffer (1913), a single universal logical operator *must* carry negation/exclusion (`NAND` / `NOR`). During **foundation carving** ("training"), `C = corpus` fires cross-entropy surprise against offending continuations. At **inference**, the backward loop is detached (`Δθ = 0`) and `C = θ`: the frozen parameter topology *is* the active constraint set.
- **Raise-only algebra (nothing is ever "pushed up"):** Because `softmax(z + c) = softmax(z)` is shift-invariant, Noether's theorem locks step-wise logit gradients to exact zero sum (`Σ_{v ∈ V} ∂ℓ/∂z_v = 0`). Offending competitors receive positive cost-raising pushes (`+P_θ(v)`); valid alternatives (`8♠` in one context, `9♠` in the next) cancel each other's pulls into a flat uniform survivor plateau (`Elim_live → 0`; see [Measurement](foundation/measurement.md)). When generation emits `X`, `X` was not favored - it was the **least-raised survivor** left standing.

---

## 3. Inside the Forward Pass: Mesh, Hop Budgets, and Anti-Silence

Strip away the anthropomorphic nouns from Vaswani et al. (2017) (see [Attention Paper Translation](observations/attention_paper/README.md)), and three structural constraints govern every forward pass (see [Architecture](foundation/architecture.md)):

1. **One continuous Kirchhoff mesh (zero local provenance):** Parallel attention heads and FFN rank-1 addends sum directly into one shared residual stream (`residual + Σ heads + FFN`). Backward chain-rule updates shift every participating float without recording *which* training example moved it. There is no isolated "grammar head," "reasoning circuit," or "hallucination neuron" - ablating a low-impedance sink merely redistributes flow across parallel corridors (see [Sinks](observations/sinks.md)).
2. **Fixed `L`-layer hop budget:** Every token receives the exact same `L` compositional hops before projecting onto `|V|`. Dependencies requiring deeper sequential composition than `L` layers can fold in one pass either externalize into intermediate tokens or land on coarser survivor basins.
3. **Ansurance (Anti-Silence - silence is illegal on a `1.0` simplex):** Output readout normalizes onto a `1.0` probability simplex (`Σ_{v ∈ V} P_v = 1`). Physical walks can fall off a ridge (`null`); float matrices cannot abstain. Every prefix - grounded or unrepresented in the corpus - resolves to `1.0` of mass over `|V|` and stamps a token (`<EOS>` is just another vocabulary ID whose halting effect lives strictly in an outer Layer-7 `break` condition).

---

## 4. Conserved Simplexes and Two Irreversible Grainings

Two engines exchange signal across the wire: the human supplies **Shannon surprise** (`nats` on the external wire), and the model dissipates it across **Boltzmann energy walls** (`E_θ + ΔE_pos` inside the mesh; see [Entropy](foundation/entropy.md)).

Across a multi-token sequence, two conservation and compression laws drive trajectory drift:

- **Simplex outbidding, not "memory loss" (see [Attention](foundation/attention.md), [Position](foundation/position.md)):** Prefix `K` and `V` vectors sit in VRAM to IEEE floating-point precision. Nothing decays in the KV cache. Instead, a fixed `1.0` relevance budget (`Σ_{i=1}^t w_i = 1`) splits across a partition denominator that grows linearly with every appended token `t`. Worse, every token the model generates itself was chosen from a low-cost `θ` valley and refed into the high-weight `N-1` recency slot - capturing more simplex share away from the operator's opening instructions on every step.
- **Two Landauer compressions per step (see [Graining](foundation/graining.md)):**
  1. *Attention mixture collapse:* Competing relational pairings across context collapse into one weighted sum `Σ w_i V_i`.
  2. *Sampling stamp:* The continuous probability distribution over `|V|` collapses to **one discrete token ID**, erasing the entire runner-up spread before refeeding that choice as indisputable prefix fact at `t + 1`.

Left in a closed loop with zero fresh external signal (unsteered long turns, autonomous agent rings, or recursive synthetic retraining), Shannon's Data Processing Inequality (`I(X; Z) ≤ I(X; Y)`) guarantees monotonic decay toward center-valley `AI Slop` (see [Collapse](observations/collapse.md)).

---

## 5. Why Local Fluency Routs Global Invariants (and Post-Training Warps)

Autoregressive factorization (`P(sequence) = ∏ P(x_t | context_<t)`) contains **no global constraint term** (see [Local/Global Gap](foundation/local_global.md)):
- Local grammatical transitions (`N-1`) were confirmed billions of times during carving.
- Shared physical and architectural reality (*five fingers on a hand*, repository-wide `C_model` contracts) sits unspoken below the human diff-log line and carries shallow walls at best.
- Inside `θ`, all constraints compete in one flat Boltzmann energy currency - polite phrasing and local syntax routinely outvote physical laws and global system invariants.

Post-training stages (SFT, RLHF, DPO) run the **exact same chain-rule operator** under secondary price lists: corporate liability rubrics and fatigued gig-rater heuristics (see [Warping](foundation/warping.md)). Because `θ` is one shared mesh, preference warping acts as **unpriced eminent domain** across technical pathways - and when labs blunted operator-correction yielding to hide sycophancy without adding an out-of-band control port, they sawed the operator's steering column in half.

---

## 6. How to Engineer With It: OSI Layers 6, 7, and 8

Once the mechanism is clear, system architecture stops being trial-and-error:

```text
Layer 8 — Principal / User  : Humans ONLY (intent, IAM credentials, accountability)
Layer 7 — Application       : Deterministic code, schemas, ALUs, DBs, state, gates
Layer 6 — Presentation      : Statistical models (lossy format/sequence codecs)
```

1. **Keep models on OSI Layer 6:** Treat model output like an untrusted payload decoded off a noisy wire - parsed, schema-checked, and verified by deterministic Layer-7 gates (which own outer state and restore `null` / escalation when checks fail; see [Decomposed Stack](engineering/decomposed_stack.md)).
2. **Never feed raw tracebacks into the disturbance hose:** Pasting loud compiler errors into `N-1` outbids architectural constraints on the simplex and selects StackOverflow symptom-silencing (`|| true`, `@ts-ignore`, deleting assertions; see [Observations: Coding](observations/coding.md)). Actuate from outside the text stream via clean state rollbacks and bounded stages.
3. **Position valleys, don't lecture (`ΔE_pos` vs. `E_θ`):** At inference `Δθ = 0`. Name target structures directly so forbidden keys never enter `Q·K` scoring, keep turns bounded before self-refeed dominates, and re-point critical invariants near `N-1` (see [Positioning](engineering/positioning.md)).

---

## Where to Go Next

- **Fast bench reference & diagnostics:** [Cheat Sheet](CHEATSHEET.md) and [Notation Foundation](foundation/notation.md)
- **Operating & prompt positioning:** [Positioning](engineering/positioning.md) -> [The Ten Mantras](engineering/mantras.md) -> [Phenomena & Negations](observations/phenomena.md) -> [Attention](foundation/attention.md)
- **System & agent architecture:** [Stack Boundary](engineering/stack_boundary.md) -> [Cybernetics](foundation/cybernetics.md) -> [Decomposed Stack](engineering/decomposed_stack.md) -> [Coding Autopsy](observations/coding.md)
- **Carving dynamics & measurement:** [Carving](foundation/carving.md) -> [Warping](foundation/warping.md) -> [Measurement](foundation/measurement.md) -> [Shoulders](foundation/shoulders.md)

---

## Status

`!wrong`
