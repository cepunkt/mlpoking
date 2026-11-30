# Measurement — Closing the Input-Output Ledger in Nats
> Exact input-output entropy accounting (`Loss = H + D_KL`), the `Elim_live` gauge, closed-rule nat structure, and countable corpus slices
>
> Created: 2026-11-14 · Revised: 2026-11-30

---

## The Unaudited Half of the Pipe

The ML field routinely probes frozen checkpoints whose input confirmation stream was never audited, observes structured conditional outputs, and invents hidden internal faculties ("implicit Bayesian priors," "emergent reasoning," "world models," "hallucination neurons") to explain the residue. **Without the input ledger, every output probe is a Rorschach blot.**

Shannon cross-entropy decomposes into two exact, non-negative terms (Shannon, 1948/1951):

```text
Loss = H(P_D) + D_KL(P_D ‖ P_θ)
```

Reporting raw perplexity or batch loss without measuring source entropy `H(P_D)` conflates irreducible source freedom (`H(P_D)`) with model pricing error (`D_KL ≥ 0`, Gibbs' inequality). Closing the books requires auditing **both sides of the pipe in nats**: the exclusion pressure supplied by the confirmation stream going in, and the elimination carved into `θ` coming out.

Scale alters capacity, never the operator: chain rule, softmax shift-invariance, causal masking, and `D_KL ≥ 0` are scale-invariant. On any closed combinatorial or formal-grammar domain where source entropy `H(P_D)` and surviving branch count `|V_live(X_<t)|` are known in closed form, hypotheses face an exact Michelson–Morley null in nats before touching open prose.

---

## The Elimination Ledger

All quantities are measured in **nats (`ln`)** (convertible `1:1` to bits via `/ ln 2`) per sequence position `t`:

```text
Freedom(t)          = H(P_θ(X_t | X_<t))
Elimination_nom(t)  = ln|V_nom| − Freedom(t)
Elimination_live(t) = ln|V_live(X_<t)| − Freedom(t)
HardElim(t)         = ln|V_nom| − ln|V_live(X_<t)|
δElimination(t)     = I(X_t; X_{t-1} | X_<t-1)
```

Where `|V_nom|` is nominal vocabulary size and `|V_live(X_<t)|` is the exact count of valid surviving continuations at position `t` under rule `P_rule`. Nominal and live elimination are locked by the exact constant-offset identity:

```text
Elimination_live(t) − Elimination_nom(t) = −HardElim(t)
```

One physical gauge (`Elimination_live`), three readings, zero psychology:
- **`Elim_live = 0` -> Carved-to-rule:** Forbidden paths are priced out and valid survivors remain flat, least-committal residue (`Freedom(t) = ln|V_live|`). Nothing extra is stored among valid survivors.
- **`Elim_live > 0` -> Finite-coverage over-elimination:** Incomplete sampling (`∝ 1/N`) priced unobserved-but-valid survivors out alongside forbidden ones (what positive framing mislabels "memorization" or "overconfidence"). Under asymptotic multinomial sampling, local effective sample count inverts directly from over-elimination:
  ```text
  N_eff(t) ≈ (|V_live(t)| − 1) / (2 · Elim_live(t))
  ```
- **`Elim_live < 0` -> Leakage:** Probability mass still leaking onto rule-violating continuations (starting at `−HardElim(t)` at uniform initialization).

*(Accounting discipline: never mix nominal boundary elimination with incremental interior chain-rule elimination in a single percentage—state the convention explicitly.)*

---

## What Closing the Nat Ledger Separates

On any closed rule `P_rule` where `|V_live(X_<t)|` is known in closed form, auditing the carved topology in nats separates six structural effects that raw batch loss and top-1 accuracy conflate:

1. **Survivor neutrality (`Elim_live → 0`):** Starting at exact `−HardElim(t)` under uniform initialization, complete rule confirmation drives `Elim_live(t)` to `0` while leaving valid survivors as a flat, uniform plateau (`Freedom(t) = ln|V_live|`). Exclusion walls carry the carved structure; nothing extra is stored among valid survivors.
2. **Mini-batch sampling skew vs. the Gibbs floor (`D_KL ≥ 0`):** Single-batch cross-entropy routinely dips *below* the true Shannon source floor `H(P_D)` on low-entropy batches, whereas exhaustive full-distribution evaluation stays strictly above `H(P_D)` (`D_KL ≥ 0`, Gibbs' inequality). Batch training loss is a noisy pressure needle, not a topology map.
3. **Input-vs-readout geometric roles (eviction over clustering):** Input embeddings (`token_emb`) do not need to cluster into static Euclidean balls—separating angularly preserves per-token sequence-history resolution—whereas output readout rows (`unembed`) partition by equivalence class so forbidden continuation sets can be evicted together at readout while context-dependent exclusions route across attention and FFN projections.
4. **Redundant vs. non-redundant lag conditioning:** Where an invariant is carried redundantly by every prior token, `θ` carves the local `N-1` (`lag 1`) shortcut. Where every prior position holds a *distinct, non-redundant* exclusion (such as sampling without replacement), perturbation sensitivity (`D_KL`) and simplex allocation remain distributed across all active lags—tracking mutual-information redundancy rather than a hardware distance wall.
5. **Causal directionality vs. width scaling:** Reversal (`A -> B` vs. `B -> A`) and decide-before-evidence tasks remain at chance across width scaling (`d`), resolving only when evidence precedes decision along the causal mask; stripping explicit positional coordinates (`NoPE`) exposes local window floors until context spans the active run.
6. **Continuous cost shift beneath discrete `argmax`:** Chain-rule updates shift relative energies (`D_KL`, `Elim_live`) across the shared mesh unconditionally long before coarse top-1 `argmax` accuracy flips.

---

## Bridging the Input-Ledger Gap on Natural Corpora

Open natural-language corpora have unmeasurable global `H(P_D)`, blocking honest `Elim_live` claims on unconstrained prose. The measurement bridge out of that blind spot is **countable rule-constrained slices inside natural corpora**:
- Structured fields, bounded entity/name registries, citation slots, and schema-governed records embedded inside natural corpora preserve a countable `|V_live(X_<t)|` across natural coverage gradients (dense common entities vs. sparse stubs) under a constant tokenizer.
- *(Tokenizer merge tables offer a free, dated corpus-frequency proxy—unmerged subword pairs sat below the BPE frequency threshold—read strictly as typography coverage paint, never as nats of entropy.)*

---

## Ongoing Measurement Axes

- **Per-position directed geodesic neighborhoods:** Measuring pullback transport cost across layers using Fisher's information metric rather than flat Euclidean weight distances.
- **Incomplete coverage (`1/N`), curriculum order, and checkpoint trajectories:** Mapping `Elim_live`, `N_eff`, and FFN participation ratios across controlled coverage and ordering regimes.

---

## Status

`!wrong`
