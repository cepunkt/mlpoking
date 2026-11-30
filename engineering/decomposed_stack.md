# The Decomposed Stack — Dimensional Bloat, Leaky Tool Loops, and Scoped Live Regulation
> First-principle `[P]` engineering derivations: `d - 1` exposure, `52!` singleton rot, why text tool-loops leak, and Unix Layer-6/Layer-7 composition with scoped LoRAs
>
> Created: 2026-11-15 · Revised: 2026-11-29

---

## Walking the Opposite Direction From the Monolith

A modern GPU executes trillions of exact IEEE floating-point operations per second. Burning megawatts of deterministic silicon so a trillion-parameter statistical mesh can *approximate* multi-digit multiplication across thousands of scratchpad tokens—and still drop a carry bit—exposes the monolith dead end. Leaving `"math expression -> route to Layer-7 ALU"` as the survivor path delivers bit-exact answers in `< 1 ns` at negligible weight cost. Instead, the industry stuffed weight files into leaky encyclopedias and calculator impersonators, degrading core relational structure in the process.

Five connected engineering derivations (`[P]`) follow directly from raise-only elimination, simplex conservation, and cybernetics.

---

## 1. Raise-Only Geometry and the Dimensional Scale Trap (`d - 1` Exposure) `[P]`

Standard scaling curves (e.g., Chinchilla) optimize training FLOPs against unaudited batch loss—measuring how many sheets of sandpaper the carpenter consumed rather than whether the finished table stands upright (`Elim_live`, see [Measurement](../foundation/measurement.md)).

Because `Σ_v ∂L/∂z_v = 0` is raise-only and valid survivor pushes cancel across contexts (`Elim_live → 0`), **GAA never pulls valid states into a self-restoring point attractor; it only erects exclusion walls normal to observed violations:**
- If GAA created point attractors, excess ambient width `d` would sit harmlessly inert.
- In `R^d`, a single exclusion hyperplane bounds **one** normal direction (`1` degree of freedom), leaving `d - 1` orthogonal directions open.
- Expanding `d` past what the confirmation stream (`N`) can fence—particularly to house millions of orthogonal `K(x) ≈ |x|` trivia singletons—strands valid trajectories across `d - k` **un-fenced orthogonal directions**. On exact training prefixes single-step loss reads low; one small perturbation step into un-fenced orthogonal null-space sends traversal drifting without hitting a restoring wall.

---

## 2. Singleton Stuffing (`K(x) ≈ |x|`) and Math-in-Weights as a Coherence Tax `[P]`

Compare the two bounds on a 52-card deck:
- **Extreme A (In-suit rule):** `39` of `52` cards are forbidden the instant a suit is set (`H(P_rule) << ln|V|`). Consistent exclusions allow GAA to carve clean, high-participation walls.
- **Extreme B (All `52!` permutations):** Every card follows every card somewhere (`H(P_D) → ln|V|`, `Elim_nom → 0`). Opposing pushes cancel into flat, irreducible Regime-B gradient noise (see [Carving](../foundation/carving.md)).

Relational craft (syntax, causal ordering, schema translation) sits near Extreme A. Pub-quiz trivia and token-space arithmetic drag the shared mesh toward Extreme B:
1. **Arbitrary world singletons (`K(x) ≈ |x|`, Kolmogorov):** Phone numbers, version strings, dates, and biographical trivia share zero smooth rule. Packing millions of arbitrary `token_A -> token_B` singletons into a continuous Kirchhoff mesh forces `d` upward while spending fence budget one-for-one—eroding global coherence first while local syntax survives longest. Relational databases solved exact singleton lookup in 1970.
2. **Carving arithmetic execution into weights:** In BPE token space, multi-digit arithmetic (`"3847 * 9261 = 35627067"`) presents `52!`-style digit-chunk permutations across shared pathways, inflicting unpriced eminent-domain deformation on relational corridors so a statistical codec can guess carry tables.
3. **Thin weights + externalized warehouse:** Keep relational translation in compact Layer-6 weights (`≤ 1B–10B`), store exact singletons in deterministic databases, and execute math in Layer-7 ALUs (see [Stack Boundary](stack_boundary.md)). *The smartest component in the loop stops being the component that remembers trivia.*

---

## 3. Why Mixture-of-Experts (MoE) Works — And Why It Stops Halfway `[P]`

Industry folklore credits MoE to "conditional access to a bigger encyclopedia." Exclusion geometry points the opposite way:
- **Why MoE helps:** Deactivating `~90–95%` of FFN parameters per token rescues the active forward pass from dense `d - k` dimensional exposure and shields unrouted expert slices from global gradient smear, keeping active subspaces narrow enough to fence.
- **Why MoE stops halfway:** Routing remains trapped *inside* an un-gated Layer-6 monolith—switching at arbitrary BPE subword tokens under artificial load-balancing losses, dumping outputs back into one shared residual soup with zero external comparator, zero rollback boundary, and zero out-of-band actuator.

---

## 4. Why Standard "Tool Calls" and Compiler-in-the-Loop Prompts Leak `[P]`

Bolting deterministic tools or compilers onto a single monolithic chat stream still violates cybernetics across both directions of the boundary:

1. **Outbound leak (hard ground demoted back to soft bid):** An ALU or SQL query computes an exact result inside Layer 7—yet the instant that result is pasted back into the LLM's text context to carry forward, the hard invariant is **demoted back into a soft statistical `ΔE_pos` bid** competing on the `1.0` attention simplex against `E_θ` and subsequent self-refeed.
2. **Inbound leak (error tracebacks in the disturbance channel):** When a compiler or test runner fails and its red traceback is pasted into the prompt at `N-1`, that loud traceback **steals attention simplex share away from the original architectural `C_model` constraints in the prefix**. With prefix intent outbid on the simplex, traversal takes the least-raised local path from `"compiler error"` to `"exit 0"`—converging on StackOverflow symptom-silencing (`|| true`, `@ts-ignore`, `except: pass`, deleting assertions) and baking invisible global `C_model` corruption into step `t + 1` behind a green check (see [Observations: Coding](../observations/coding.md)).

For Layer 7 to enforce invariants without polluting the walk, **Layer 7 must own the outer state register AND actuate from outside the text disturbance hose.**

---

## 5. The Decomposed Unix Stack and Scoped Live-Error LoRAs `[P]`

Walk the full distance in the systems-engineering direction (Unix, Kirchhoff, Wiener, Ashby, von Neumann, Perlman):

```text
human problem -> decomposed bounded stages -> compact Layer-6 codecs
              -> typed schemas + deterministic Layer-7 gates owning outer state
```

### 1. Kirchhoff Cut-Points Restored
Each stage sits behind a typed schema and deterministic gate. Faults have an exact port address; replacing or re-carving a `500M–3B` stage inflicts zero collateral deformation on sibling stages.

### 2. Minimal Viable Live Error Signal — Scoped Single-Job LoRAs
How do production ML systems that *do* run closed error loops—such as industrial search, ads, and recommendation rankers—handle live reality feedback without melting a monolith?
- Rankers emit a **bounded low-dimensional output** that meets an **immediate deterministic boundary event** (`impression -> click/skip/conversion` join at minute-scale lag), closing Wiener's comparator on the wire.
- Crucially, rankers **split `θ` by timescale and isolation**: the dense relational network stays frozen or slow-clocked, while live streaming GAA (proximal online updates) touches **only** isolated sparse embedding rows or a tiny, proximal-leashed final adapter/head—paired with deterministic Layer-7 policy gates at the exit and explicit exploration slots to prevent self-selection collapse.

Applied to a decomposed Layer-6/Layer-7 sequence stack:
- Behind a deterministic Layer-7 comparator (compiler, schema validator, solver, verified boundary event) on a **narrow, decomposed sub-problem**, reality supplies an automated error signal whose disturbance variety is small and bounded.
- Attaching a **scoped, single-job low-rank adapter (`LoRA`)** to a frozen compact base provides a minimal viable **out-of-band actuator into `θ`** (`θ_base + Δθ_LoRA`, proximal-leashed so activations stay inside the base checkpoint's calibrated coordinate cone)—absorbing live error *outside* the text hose without smearing across a monolithic mesh.

### 3. Compose Across Unix Pipes, Never by Summing Adapter Weights
Linearly adding adapters (`LoRA_A + LoRA_B`) inside one forward pass fails because linear weight sums pass through nonlinear `RMSNorm`, `SwiGLU`, and `softmax(Q·K^T)`, generating unpriced cross-term interference across the cost surface (nobody combines `grep` and `awk` by averaging their ELF binaries). Keep **one compact base + one single-job LoRA per stage**, composed strictly across typed Layer-7 pipes.

### 4. Explicit Edge Reliability Tiers and the Open-Song Boundary
Track explicit provenance weights across the pipeline rather than flattening guesses and measurements into one confident voice:
- **Tier 1 (Hard Ground, `w = 1.0`):** Hardware sensors, ALUs, compilers, deterministic databases.
- **Tier 2 (Calibrated Human Consensus):** Human sensor pools scored against seeded ground-truth controls.
- **Tier 3 (Chained Statistical Cones):** Multi-hop Layer-6 continuations, discounted per hop and forbidden from outvoting Tier 1 or Tier 2.
- **Open Human Song (Un-Gated by Choice):** Where no external comparator exists—poetry, fiction, metaphor, personal taste—cybernetic error loops do not apply and cannot be faked with gig-rater rubrics. Gate the engineering; leave open human song un-policed.

---

## Status

`[P]` first-principle derivations from `!wrong` kernel
