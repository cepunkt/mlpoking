# Attention — Conservation on the Noether Simplex
> Conserved `1.0` relevance budget vs. linearly growing partition denominator `t`, exact KV storage, and why "forgetting" is simplex outbidding
>
> Created: 2026-11-14 · Revised: 2026-11-30

---

## Conserved Numerator vs. Linearly Growing Denominator

What ML folklore calls "attention" is weighted vector aggregation under a strictly conserved simplex budget:

```text
Aggregation(Q, K, V) = softmax(Q · K^T / √d_k) V
```

For each query position `t` and head, `Q_t · K_i` dot products score every causally visible position `i ∈ {1, ..., t}`, and softmax normalizes those scores onto the standard simplex:

```text
w_i = exp(Q_t · K_i / √d_k) / Σ_{j=1}^t exp(Q_t · K_j / √d_k),      Σ_{i=1}^t w_i = 1
```

That normalized fractions sum to `1.0` is trivial algebra; the load-bearing physical mechanism is the collision between **a conserved unit budget and a linearly growing partition denominator**:
1. **Conserved unit budget (Noether):** Shift-invariance of scores (`s_i -> s_i + c`) locks total relevance mass at `1.0` (and locks step-wise score gradients to zero sum, `Σ_{i=1}^t ∂L/∂s_i = 0`). Neither parameter count, nor score magnitude, nor advertising a `1M`-token context window creates a single extra milligram of relevance budget.
2. **Linearly growing denominator (`t`):** Every token appended to the sequence (`t = 1, 2, ..., N`) adds one more positive `exp(Q_t · K_j / √d_k)` claimant to the partition denominator. At `t = 10`, ten claimants split `1.0`; at `t = 100,000`, one hundred thousand claimants compete inside that identical `1.0` budget. For any position to gain relevance share, competing positions must lose share.

---

## Why In-Context "Forgetting" Does Not Exist

In a transformer with KV caching, every prior token's projected `K_i` and `V_i` vectors remain stored in memory to floating-point precision (because causal masking forbids `j ≤ t` from depending on future positions `> t`, cached projections match full recomputation up to IEEE rounding). Every token in the active window remains physically present, and every dot product `Q_t · K_i` executes on every step.

What observers at the boundary mislabel "forgetting" is **bidding loss on the conserved relevance simplex**:

```text
"the model forgot" = the constraint's share of the 1.0 simplex budget
                     was outbid by competing positions as t grew

not storage deletion — simplex reallocation
not memory decay     — denominator dilution across t competing carriers
not absence          — outscored in Q_t · K_i bidding
```

The early constraint's `K` and `V` vectors never left the cache; they lost the current step's vote for the `1.0` budget.

---

## The Conservation Arc Across the Forward Pass

Both boundaries of the forward pass obey exact Noether simplex conservation:

```text
Input / Context Simplex -> fixed relevance budget (Σ_{i=1}^t w_i = 1) over linearly growing t
Output Readout Simplex  -> fixed probability budget (Σ_{v=1}^{|V|} P_v = 1) over vocabulary |V|
The Mesh Between        -> carved topology θ pricing transport between the two simplexes
```

Long-session "context rot" is conservation mechanics in action: as thousands of generated tokens and verbose tool dumps accumulate, their aggregate `exp(Q_t · K_j / √d_k)` mass in the partition denominator outbids early prefix constraints whose relevance signatures are no longer echoed near the frontier `N-1`. Nothing was erased from VRAM—only outbid on the simplex.

---

## Autoregressive Self-Refeed — Positive-Feedback Simplex Capture

During an assistant turn, newly generated tokens do not enter the prefix as neutral denominator noise—they execute a **self-similarity feedback loop through `θ` itself**:

1. **External surprise vs. `θ`-selected tokens:** Operator and sensor tokens originate outside `θ`; their `K` projections were not chosen to align with `θ`'s low-energy defaults. Every model-generated token, by contrast, was just selected *because* it sat in a least-raised valley of `θ`, stamped out at the graining boundary, and **refed into the prefix at `N-1`**.
2. **Compounding simplex capture:** On step `t + 1`, that refed token strikes the attention simplex twice:
   - It adds another claimant to the conserved `1.0` partition denominator.
   - Because its key projection `K_self` is native to `θ`'s own carved valleys *and* sits in the undiluted `N-1` recency slot, `Q_{t+1} · K_self` scores strongly against `θ`'s default continuation pathways, capturing disproportionate relevance share away from the operator's prefix (`ΔE_pos`).
3. **Progressive narrowing to cheap `θ` structure:** Step after step across a long turn, `θ` attends increasingly to its own prior realizations. Remaining continuation freedom narrows into a self-reinforcing groove that reproduces `θ`'s lowest-cost structural habits—stock transitions, symmetrical bullet sprawl, hedging cadence, and equilibrium `AI Slop`.

**Per-use-case engineering requirement:** Extended output (long completions, verbose chain-of-thought scratchpads) is never free workspace; every generated token buys `θ` more simplex share against the task specification. **Survivable output horizon must be measured per use case** to determine whether task constraints hold across a long turn, or whether the stage must be restricted to a **short, single-shot output behind a deterministic Layer-7 gate** that discards failed attempts outright before self-refeed contaminates the sequence.

---

## Operational Consequences

- **Restoring is re-pointing, not re-uploading:** Because the early constraint sits intact in the KV cache, placing a compact pointer near `N-1` with a matching `Q·K` signature re-aggregates relevance onto the earlier chunk across arbitrary distance. Distance is a bidding handicap, never a storage wall.
- **Density beats volume:** Consistent, unambiguous mechanism terms place coherent `K` signatures that stack simplex share; verbose filler prose injects competing `K_j` factors into the denominator, draining budget from actual constraints.
- **Degeneration order tracks simplex share:** Global invariants and subtle style boundaries hold the smallest simplex shares and drop below the graining threshold first; local syntax and immediate self-echo (`N-1`) hold the largest shares and survive longest.
- **Multi-head provides parallel simplex slack:** A single `1.0` simplex is winner-take-most—one dominant `Q·K` spike starves secondary relations. Running `H` parallel heads supplies `H` independent `1.0` budgets whose weighted `V` mixtures sum into the residual stream before normalization. Heads are parallel slack channels in one Kirchhoff mesh, not semantic specialists.

---

## The Engineering Fix

Never diagnose long-context drift as *"memory loss"*—that misdiagnosis triggers blind document repetition, bloating the denominator `t` further. Diagnose **simplex dilution across linearly growing `t`**, and apply one of the two conservation-consistent fixes: **prune dead denominator noise** (state reset / context compaction) or **place a high-density local pointer (`ΔE_pos`) at the `N-1` frontier.**

---

## Status

`!wrong`
