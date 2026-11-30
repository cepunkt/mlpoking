# Position — Coordinate Rooms, Carved Discount Policy, and Preamble Starvation
> Sequence lives in `CSC` before LLMs; RoPE and causal masking build the coordinate room; `N-1` discounting and preamble null-sinks are carved policies
>
> Created: 2026-11-14 · Revised: 2026-11-30

---

## Sequence Lives in the Corpus Long Before the Architecture

Human language, code, and operational logs are one-dimensional ordered sequences. Adjacency (`N-1`), clause order, and cause-before-effect existed in **human records (`CSC`) millennia before matrix models existed**. `A -> B` and `B -> A` carry distinct meanings in the data; the sequence-continuation problem inherits directional order from the corpus, not from the transformer.

---

## What the Architecture Supplies: The Coordinate Room

Without positional structure, `softmax(Q·K^T / √d_k) V` is **permutation-equivariant**—an order-blind bag of vectors where `"cat chased dog"` and `"dog chased cat"` evaluate identically.

Positional encoding and causal masking are architecturally mandatory because they **construct the coordinate room** in which the corpus's pre-existing sequential order can be represented and carved:

```text
1. Positional encoding (RoPE, ALiBi, sinusoidal PE) -> supplies coordinates / relative offsets (m - n)
2. Causal masking (-∞ above diagonal)              -> supplies the causal arrow (forbids t from reading > t)
```

In modern stacks, Rotary Position Embedding (`RoPE`) applies block-diagonal `2×2` phase rotations to `Q` and `K` across a geometric frequency bank so `Q_m · K_n` depends directly on relative offset `m - n`. While RoPE carries a broadband phase-decoherence envelope at random initialization, **neither RoPE nor causal masking legislates the U-shaped "lost in the middle" curve.** Any head can carve into low-frequency subspaces to allocate `0.999` of its simplex budget to position `1`, `t/2`, or `t-1` across any confirmed context window.

---

## Position Dominance Is Carved Policy

What shapes positional spending inside the coordinate room is **confirmation frequency during foundation carving**:

```text
N-1 is the most confirmed relationship in the entire topology.
```

Every token of every sequence in every batch exercises immediate-neighbor (`N-1`) and local-clause dependencies. Long-range cross-section dependencies fire orders of magnitude less often in natural records. Consequently, GAA carves a **statistical discount policy** into `θ` matching the mutual-information decay profile of human text:

```text
The architecture only built the coordinate room;
the recency discount curve is a carved portrait of corpus mutual-information decay.
```

Even architectures stripped of explicit positional encodings (`NoPE`) carve positional coordinates directly out of the causal mask's triangular asymmetry (position `t` averages over `t` visible terms, leaking `t` via variance) because reducing corpus surprise requires tracking `N-1`.

---

## Causal Precedence vs. Positional Earliness (Preamble Simplex Starvation)

Conflating **causal order** with **raw token index `0`** hides a second carved positional effect at the very head of a sequence:

1. **Small-`t` simplex starvation at the entry head:** By Noether conservation (see [Attention](attention.md)), `Σ_{i=1}^t w_i = 1` holds even at `t = 1..20`, when only a handful of positions exist and document headers carry boilerplate, titles, or delimiters rather than resolving content. With `1.0` of relevance budget forced onto positions carrying zero task payload, flow concentrates on structural null positions (position `0` / BOS / delimiter attention sinks) as harmless rescale parking.
2. **What gets carved at the head:** GAA does not carve *"rely on position 0 for content"*; for early preamble indices it carves **"park unused simplex budget here and discount content readout."** That carve is un-contradicted across pre-training corpora (document preambles rarely hold the local continuation answer)—and counterproductive when an operator stuffs critical session constraints into the opening lines of a prompt.
3. **Two axes, opposite gradients:**
   - **Causal axis (`P(x_t | x_<t)`):** Constraints must sit **before** the material they govern so downstream tokens are conditioned from generation step `1` rather than retro-fitted after commitment.
   - **Positional-carve axis:** Constraints buried in the cold preamble zone sit where `θ` was carved to park idle budget; constraints placed **after preamble framing and echoed near `N-1`** capture active readout share.

Both constraints are satisfiable simultaneously: place rules **before** the governed work in causal order, and **outside preamble boilerplate / re-pointed near `N-1`** in positional order.

---

## Operational Consequences

- **"Lost in the middle" is a carved spending habit, not a hardware reachability wall:** Middle positions remain reachable whenever `Q·K` content alignment outweighs the carved positional discount.
- **Operating past confirmed context length enters un-fenced phase coordinates:** Beyond the maximum sequence length exercised during carving, RoPE rotations land at relative phase angles where zero exclusion walls were ever raised, causing rapid collapse.
- **Context authority (`ΔE_pos`) relies on carved attachment points:** Positioning works at inference only because conditional prefix-to-continuation structures in `CSC` carved corresponding pathways into `θ`.

---

## Status

`!wrong`
