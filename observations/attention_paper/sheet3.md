# Sheet 3 — The Causal Masking Matrix
> Enforcing the one-dimensional arrow of sequence continuation via `-∞` arithmetic
>
> Created: 2026-02-02 · Revised: 2026-11-29

---

## 1. The Parallel-Carving Constraint

Autoregressive continuation requires predicting token `t + 1` strictly from prefix `0 .. t`. During foundation carving, however, an entire sequence `[x_0, ..., x_{T-1}]` sits in GPU memory simultaneously so all `T` next-token predictions can execute in one parallel matrix multiply. Without a causal barrier, position `t` would read `x_{t+1}` directly from the unmasked simplex—collapsing the task into trivial identity copying useless at inference.

---

## 2. Upper-Triangular `-∞` Addition

Instead of slow sequential `for`-loops or branching conditionals on GPU warps, causal directionality is enforced by adding a fixed upper-triangular matrix `M` to `Q·K^T / √d_k` prior to softmax:

```text
Position:    0    1    2    3
          ┌                   ┐
        0 │  0   -∞   -∞   -∞ │
   M =  1 │  0    0   -∞   -∞ │
        2 │  0    0    0   -∞ │
        3 │  0    0    0    0 │
          └                   ┘
```

Because `lim_{z → -∞} exp(z) = 0` (implemented in float hardware via large negative constants such as `-1e9` or float `-inf` prior to max-shifted `exp`), masked entries contribute **exact zero** to both the numerator and the partition denominator of the attention simplex:

```text
w_{t, j} = 0    for all j > t,        Σ_{j=0}^t w_{t, j} = 1.0
```

Zero weight yields `0.0 × V_j = 0` in the forward mixture and zero gradient path from future tokens into past representations.

---

## 3. Structural Consequences of the Triangular Mask

That single triangular matrix locks three permanent properties into the artifact:

1. **Strict causal directionality (`A -> B != B -> A`):** Confirming `[A, B]` updates the conditional cost landscape `P(· | A)` while never exposing `A` as a target conditioned on `B`. Forward carving grants zero reverse lookup (the Reversal Failure).
2. **Linearly growing denominator (`t = 0 .. T - 1`):** Row `0` splits its `1.0` budget across `1` claimant; row `t` splits that identical `1.0` budget across `t + 1` claimants—creating both **small-`t` preamble simplex starvation** at the top of the triangle and **large-`t` denominator dilution** at the bottom (see [Attention](../../foundation/attention.md), [Position](../../foundation/position.md)).
3. **Implicit coordinate leakage (`NoPE`):** Even without explicit positional encodings, row `t` averages `t + 1` value vectors while row `0` passes `V_0` unaveraged; activation variance shrinks as `~1/(t + 1)`, allowing `GAA` to carve coarse positional awareness directly from the mask's triangular asymmetry.
