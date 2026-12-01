# Sheet 1 — Architecture and Matrix Operations
> Mechanical translation of Vaswani et al. (2017) architectural components
>
> Created: 2026-02-02 · Revised: 2026-11-29

---

## 1. Paper Says: "Training / Learning / Optimization"
### Mechanism: Foundation Carving via Gradient Anti-Ascent (`GAA`)

```python
logits = model(prefix_tokens)                 # shape: (|V|,)
loss = -log(softmax(logits)[target_token])    # Shannon surprise in nats
grads = backward_chain_rule(loss, params)

for p, g in zip(params, grads):
    p -= lr * g                               # step away from fired error
```

In 2D textbook cartoons, "gradient descent" looks like a ball rolling toward a truth-valley. In `10^9`-dimensional parameter space under `Σ_v ∂L/∂z_v = 0` (Noether), `∇_θ L` points **up** the error surface on the current batch, and the minus sign steps **away from higher error**—raising relative energy walls on competing continuations that fired surprise while valid survivors cancel into flat residue (`Elim_live → 0`). Nothing is "acquired"; existing freedoms initialized at `t = 0` are repriced.

---

## 2. Paper Says: "Hidden State" & Output Readout
### Mechanism: Residual Vector State & Boltzmann Energy Pricing

At each layer `l` and token index `t`, matrix operations transform a `d`-dimensional float vector `h_l(t) ∈ R^d`. At the final readout `W_unembed`, `h_L(t)` projects onto `|V|` logits (`z_v = -E_v`), converted by softmax into a Gibbs/Boltzmann ensemble:

```text
P(token_v | context) = exp(-E_v / T) / Σ_{u ∈ V} exp(-E_u / T)
```

No deliberation occurs; lower relative energy `E_v` retains exponentially larger probability share, and sampling graining stamps out one discrete token ID.

---

## 3. Paper Says: "Scaled Dot-Product Attention" & "Self-Attention"
### Mechanism: Relevance Allocation on a Conserved Noether Simplex

```python
Q = X @ W_Q                                   # (t, d_k)
K = X @ W_K                                   # (t, d_k)
V = X @ W_V                                   # (t, d_v)

scores  = (Q @ K.T) / sqrt(d_k) + causal_mask # (t, t)
weights = softmax(scores)                     # Σ_{j=1}^t w_{i,j} = 1.0
out     = weights @ V                         # collapsed mixture Σ w_{i,j} V_j
```

1. Three linear projections (`W_Q, W_K, W_V`) map the sequence matrix `X` into query, key, and value coordinates.
2. Pairwise dot products `Q_i · K_j` score geometric alignment between frontier position `i` and visible position `j`.
3. Softmax normalizes each row onto a **strictly conserved `1.0` simplex budget** split across `t` linearly growing denominator claimants.
4. Multiplying by `V` collapses all competing positional relations into **one weighted vector sum** (`Σ_j w_{i,j} V_j`), irreversibly erasing which individual pairs competed (Attention Graining).

"Self-attention" simply means `Q`, `K`, and `V` are projected from the same sequence matrix `X` rather than two separate sequences.

---

## 4. Paper Says: "Multi-Head Attention"
### Mechanism: Parallel Simplex Slack Summing Into One Kirchhoff Mesh

```python
heads = [softmax((X @ W_Qi) @ (X @ W_Ki).T / sqrt(d_k) + mask) @ (X @ W_Vi)
         for i in range(H)]
out = concat(heads) @ W_O                     # sums across all H heads
```

A single `1.0` softmax simplex has zero slack: one dominant dot-product spike starves secondary context positions. Running `H` parallel projections provides `H` simultaneous `1.0` simplex allocations before `W_O` sums them back into the shared residual stream.

**Crucial correction to ML folklore:** Heads do not "learn specialist roles" ("the syntax head," "the induction head"). By **Kirchhoff's *Summensatz***, `W_O` and the residual addition sum all `H` branches together, and backward gradients update every head simultaneously without local provenance. Heads that fire strongly on specific patterns are **low-impedance sinks** where confirmed flow pooled first; ablating one redistributes flow smoothly across the remaining mesh.

---

## 5. Paper Says: "Encoder / Decoder Stacks"
### Mechanism: Bidirectional Prefix Folding vs. Causal Autoregressive Walk

Vaswani et al. built a two-stack translation rig: an unmasked **Encoder** folding a complete source sentence bidirectionally, coupled via cross-attention to a causally masked **Decoder** emitting target tokens one step at a time. Modern LLM stacks drop the encoder entirely (see [Sheet 4](sheet4.md)), running a single causally masked decoder stack over `prefix + generated_tokens`.

---

## 6. Paper Says: "Positional Encoding," "Residuals," "LayerNorm," and "FFN"
### Mechanism: Coordinate Injection, Gradient Highways, Distribution Scaling, and Nonlinear Rank-1 Addends

- **Sinusoidal Positional Encoding (`X + PE(pos)`):** Because `softmax(QK^T)V` is permutation-equivariant (order-blind), fixed multi-frequency `(sin, cos)` offsets break position symmetry at Layer 0 so sequential order pre-existing in the corpus (`CSC`) can be carved (superseded by per-layer `RoPE` in modern stacks; see [Sheet 4](sheet4.md)).
- **Residual Connections (`x + Sublayer(x)`):** Identity addition creates an un-attenuated `∂(x)/∂x = I` highway for backward chain-rule transport across deep `L`-layer stacks—carving infrastructure, not a cognitive faculty.
- **Layer Normalization:** Rescales each position's vector to zero mean and unit variance prior to affine `(γ, β)`, stabilizing activation magnitudes across layers during `GAA`.
- **Position-Wise Feed-Forward Network (`max(0, x W_1 + b_1) W_2 + b_2`):** Applies identical per-position nonlinear folding across `d_ff` rank-1 addends (`Σ_m α_m(x) w_{2,m}`), supplying the nonlinear curvature required to bend cost walls between linear simplex aggregations.
