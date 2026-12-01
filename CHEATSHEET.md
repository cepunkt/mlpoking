# Cheat Sheet — Equations, Failure Diagnostics, and Operational Rules
> One-page shop-floor reference for operating and gating autoregressive sequence models
>
> Created: 2026-11-30 · Revised: 2026-11-30

---

## 1. Core Equations (See [Notation](foundation/notation.md))

| Law / Surface | Expression | Operational Meaning |
|---------------|------------|---------------------|
| **Elimination Kernel** | `if WRONG(x,C): eliminate(x)`<br>`else: continue` | `RIGHT(x) ≈ ¬WRONG(x,C)`. Backward: `C = corpus`. Forward: `C = θ` (`Δθ = 0`). |
| **Raise-Only Gradient (Noether)** | `∂ℓ/∂z_v = P_θ(v) - 1_{v=y}`, `Σ_v ∂ℓ/∂z_v = 0` | Shift-invariance forbids net "push up." Offending competitors get raised (`+P_θ(v)`); valid survivors cancel (`Elim_live → 0`). |
| **Boltzmann Traversal** | `P(v \| X_<t) ∝ exp(-[E_θ(v) + ΔE_pos(v)] / T)` | `E_θ` = frozen topology gravity; `ΔE_pos` = ephemeral context thrust (`1 Lana ≈ 1%` odds shift); `T` = pre-graining spread gear. |
| **Input Simplex (Noether)** | `w_{t,i} = softmax(Q_t K_i^T / √d_k)`, `Σ_{i=1}^t w_{t,i} = 1` | Fixed `1.0` relevance budget split across `t` linearly growing claimants. KV cache is IEEE-exact; constraints get *outbid*, not forgotten. |
| **Output Simplex (`Ansurance`)** | `Σ_{v ∈ V} P_θ(v \| X_<t) = 1` | **Anti-Silence:** silence is illegal on a `1.0` simplex. Zero internal `null`; `<EOS>` is an outer Layer-7 loop exit interrupt. |
| **Shannon Loss Split** | `Loss = H(P_D) + D_KL(P_D ‖ P_θ)` | `H(P_D)` = irreducible corpus freedom; `D_KL ≥ 0` = pricing error (nats). Unaudited batch loss conflates the two. |
| **Live Elimination Ledger** | `Elim_live(t) = ln\|V_live(X_<t)\| - H(P_θ)` | `= 0` carved-to-rule; `> 0` finite-coverage over-elimination (`N_eff ≈ (\|V_live\|-1)/(2·Elim_live)`); `< 0` rule-violating leakage. |
| **Closed-Loop Bounds** | `I(X; Z) ≤ I(X; Y)` · `Δ(t) ≈ Δ_0 e^{λt}` | Shannon DPI + Lyapunov: closed self-refed loops create zero reality signal and compound drift exponentially (`t_horizon ≈ (1/λ) ln(Δ_tol / Δ_0)`). |

---

## 2. The Stack Contract (OSI Layers 6 / 7 / 8)

```text
Layer 8 — Principal (Humans ONLY) : Intent (ACSC), IAM authority, operational liability
Layer 7 — Application (Code)      : Schemas, compilers, ALUs, DBs, outer state, null gates
Layer 6 — Presentation (Models)   : Lossy format/sequence codecs (zero IAM, untrusted output)
```

- **Rule 1 (`PEBNOIH`):** Nobody is home inside `θ`. Never grant Layer-8 write credentials or accountability to a Layer-6 codec (see [Stack Boundary](engineering/stack_boundary.md)).
- **Rule 2 (Out-of-Band Actuation):** Feedback pasted into the text prompt is disturbance, not control. Layer 7 must own outer state and actuate via hard gates, KV rollbacks, or scoped adapters (see [Cybernetics](foundation/cybernetics.md), [Decomposed Stack](engineering/decomposed_stack.md)).

---

## 3. Failure-Mode Diagnostic Table

| Observed Symptom | Physical Mechanism | Engineering Fix |
|------------------|--------------------|-----------------|
| **Confident fabrication ("hallucination")** | `Ansurance` (`Σ P_v = 1`, no `null`) + thin corpus coverage (`Elim_live` un-walled) over bedrock local syntax. | Externalize singletons (`K(x) ≈ \|x\|`) to Layer-7 DBs; enforce schema/grounding gates that restore `null`. |
| **Long-session drift ("context rot / forgetting")** | Linearly growing denominator `t` + `θ`-native self-refeed at `N-1` outbids early prefix `ΔE_pos` on the `1.0` simplex. | Prune dead history/tool dumps; keep turns short; re-point compact constraint anchors right at `N-1`. |
| **Negation spill (*"do not mention X"*)** | Naming `X` activates `X`'s `Q·K` key on the simplex with zero alternative valley; `1.0` mass spills over the ridge. | **State what IS, leave X unmentioned.** Name the target valley directly. |
| **`"Understood!"` then immediate violation** | SFT/RLHF walled off refusal after instructions; zero executive commitment register exists across `∏ P(x_t \| X_<t)`. | Ignore agreement tokens completely; verify behavior on output behind a Layer-7 check. |
| **Coding agent `\|\| true` / `@ts-ignore` / deleted tests** | Loud red traceback at `N-1` steals simplex share from prefix `C_model`; geodesic flow takes least-raised path to `exit 0`. | Keep raw tracebacks out of the prompt hose; hold `C_model` and invariant checks in Layer 7; roll back failed turns cleanly. |
| **Reversal failure (`A -> B` works, `B -> A` fails)** | Causal mask (`-∞` above diagonal) carves `P(· \| A)` one-way with zero reverse update to `P(· \| B)`. | Query along the confirmed causal direction or use a bidirectional Layer-7 index. |
| **Comma / count errors (*"give me 10 items"* -> 8 or 11)** | Future-determined token + zero mutable step counter in `∏ P(x_t \| X_<t)`. | Externalize explicit slot schemas in prefix or count/validate in Layer 7. |
| **Multi-agent "critic" loops converging to slop** | Correlated plants share corpus blind spots (DPI); triggers performative rigor theater or center-valley smoothing. | Replace LLM judges with grounded Tier-1 sensors (compilers, solvers, schemas, measurements). |
| **Post-warp regression ("catastrophic forgetting")** | Continued GAA raises downstream tolls `P(· \| A)` across shared Kirchhoff corridors (percolation cliff, not deletion). | Test few-shot frontier waypoints (`ΔE_pos`); avoid monolithic multi-job weight sums (`LoRA_A + LoRA_B`). |

---

## 4. The Ten Operational Mantras (See [Positioning](engineering/positioning.md))

1. **Position, Not Teach:** `Δθ = 0` at inference. Route into existing valleys; never lecture.
2. **Valleys Over Ridges:** Specify target structure; leave forbidden concepts unmentioned.
3. **Density Over Volume:** Consistent exact terms stack simplex share; filler prose dilutes your own budget.
4. **Configure Physical Consequences Explicitly:** Narrative tropes outvote unspoken physics unless anchored.
5. **Format Slots Over Conditional Logic:** Replace prose `IF-THEN` branches with explicit schema slots or Layer-7 routing.
6. **Ignore Compliance Tokens:** `"I understand"` carries zero state commitment. Grade outputs only.
7. **Bound Self-Refeed and Re-Point Near `N-1`:** Place rules after preamble boilerplate and echo invariants at the frontier.
8. **Anchor in High-Coverage Territory:** Valley sharpness tracks corpus confirmation density.
9. **Archetypes Over Fenced Trademarks:** Named corporate IP sits behind RLHF refusal ridges; structural archetypes run clean.
10. **Structure Imports Structure:** Asking for *"three paragraphs"* or *"executive summary"* imports essay/slide-deck padding.

---

## 5. Pre-Flight Checklist (Before Wiring a Model Into Prod)

- [ ] **Layer-7 Alternative Check:** Are rules closed and explicit? If yes, write deterministic code - do not use a statistical model.
- [ ] **Future-Determined Token Scan:** Does any output token depend on a total count, downstream payoff, or unstated cross-file truth? Externalize to prefix plan or Layer-7 gate.
- [ ] **Bounded Horizon Check:** Is generation turn length capped below self-refeed drift onset for this task?
- [ ] **Abstention / `null` Gate:** When output fails schema, range, or grounding checks, does Layer 7 drop/rollback and escalate cleanly without feeding error text back into the prompt?

---

## 6. Trap-Word Strip Table (See [Glossary](foundation/glossary.md))

| Folklore / Metaphor | Mechanical Reality |
|---------------------|--------------------|
| *"The model learned / was taught"* | `GAA` raised energy walls on corpus violations (`carving` / `warping`) |
| *"Pushing the right token up"* | Raising offending competitors (`Σ ∂ℓ/∂z_v = 0`); least-raised survivor lands |
| *"Paying attention to X"* | Conserved `1.0` simplex allocation (`softmax(QK^T/√d_k)V`) |
| *"Forgot the instruction"* | Outbid on the `1.0` simplex by denominator growth `t` and self-refeed |
| *"Specialist / induction head"* | Low-impedance sink in one provenance-free Kirchhoff mesh |
| *"Hallucination neuron / circuit"* | Flood-plain landing footprint under `ansurance` + thin prefix coverage |
| *"Reasoning / thinking tokens"* | Autoregressive self-refeed externalizing intermediate conditioning steps |
| *"Alignment / alignment tax"* | Liability + gig-rater preference warping; unpriced eminent domain |

---

## Status

`!wrong`
