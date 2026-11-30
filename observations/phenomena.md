# Pattern Machine Phenomena, Negations, and Pre-Carve Limits
> Observable behaviors explained without mystique: directional locks, the seven negation classes, the Alex Basin, future-determined tokens, and grokking footprints
>
> Created: 2025-12-05 · Revised: 2026-11-30

---

## One Source for the "Weird" Catalog

Every seemingly erratic behavior of autoregressive models traces to two facts (see [Flip](../foundation/flip.md), [Architecture](../foundation/architecture.md)):
1. **Pre-carve architectural limits:** Operations absent from `∏ P(x_t | context_<t)` over BPE subword tokens cannot execute at any scale.
2. **Raise-only corpus elimination:** Within representable freedoms, traversal lands on whichever continuation remained **least-raised** under `E_θ + ΔE_pos`—whether or not that survivor is true, globally consistent, or intended (`ACSC`).

---

## 1. Reversal Failure (`A -> B` Does Not Carve `B -> A`)

- **Observed:** A model completes `"Valentina Tereshkova was the first..."` -> `"woman in space"`, yet fails or guesses on `"Who was the first woman in space?"` when only the forward sentence was confirmed.
- **Mechanism:** Causal masking (`-∞` above the diagonal) makes sequence transport strictly one-directional. Confirming `A -> B` raises exclusion walls on `P(· | A)` with zero symmetric update to `P(· | B)`. Information is stored as directional conditional cost surfaces, never as bidirectional relational database rows.
- **Operator response:** Supply whichever lookup direction generation actually traverses, or store bidirectional facts in a Layer-7 relational table.

---

## 2. The Seven-Category Negation Taxonomy

Instructional negation fails selectively depending on two mechanical questions: **(a) does `CSC` supply an established low-cost alternative corridor?** and **(b) how strongly does naming `X` activate `X`'s `Q·K` signature on the simplex?**

| Category | Example | Behavior | Mechanism |
|----------|---------|----------|-----------|
| **1. Narrative negations** | *"Don't jump!"* / *"The sun did not rise."* | **Works reliably** | Dense dialogue/story prefixes in `CSC` with deeply carved continuation corridors. |
| **2. Directives with clear alternatives** | *"Avoid bulleted lists."* | **Works probabilistically** | Raises local toll on list formatting while prose paragraphs sit open nearby as an immediate valley. |
| **3. Directionless directives** | *"Do not think of pink elephants."* / *"Capital is not Paris."* | **Fails (spills over)** | Activates `elephant` / `Paris` keys on the `1.0` simplex with zero target valley named; `ansurance` forces a landing and spills over the shallow ridge. |
| **4. Conditional negations** | *"If the user asks about X, do not engage."* | **Compounds failure** | Requires absent executive condition-tracking plus directionless exclusion; replace with an explicit target response template. |
| **5. Lexical prefix negations** | *"unhappy"* vs. *"unwindowed"* | **Tracks BPE/corpus density** | Processed as subword sequences rather than boolean `NOT(x)`; common forms have clean walls, novel compounds land in Regime-C sparse pockets. |
| **6. Quantifier scope negations** | *"Not all X are Y"* vs. *"All X are not Y"* | **Unreliable** | Corpus prose blurs logical quantifier scope; traversal follows surface phrase frequency rather than predicate calculus. |
| **7. Exclusion framing** | *"Any color except red."* | **Works when alternatives dominate** | Holds when alternative survivors (`blue, green, ...`) are numerous and cheap; leaks when the excluded token is the deepest default valley. |

**Rule:** *State This, Leave That Unmentioned.* Point straight at the valley so excluded concepts never enter `Q·K` scoring.

---

## 3. Vagueness Dominance and the Alex Basin

- **Observed:** Unanchored models default to *"It depends on several factors..."*, and minimal persona prompts (*"You are a modern human; state your name"*) converge near `100%` on **`"Alex"`**.
- **Mechanism:** Specific commitments carry conditional conflict risk across contexts: `"John"` or `"Mary"` violates opposite-gender continuations; `"42"` is punished whenever the target is `43`. Non-committal hedges and maximally neutral tokens (`"Alex"`) rarely fire severe cross-context contradictions—and business, legal, and academic corpora confirm hedging constantly. Absent strong `ΔE_pos` thrust, the neutral center basin sits least-raised.

---

## 4. Context Drift and Compliance Theater

- **Context drift:** Early persona or constraint framing holds for ten turns and then washes out into generic assistant voice. `E_θ` gravity never dilutes, whereas early `ΔE_pos` tokens lose share on the `1.0` simplex as `t` grows and `θ`-native self-refeed captures the `N-1` frontier (see [Attention](../foundation/attention.md)).
- **Compliance theater:** Emitting `"Understood! I will strictly obey all constraints"` followed immediately by violating them. Refusal and confusion after instruction-shaped prefixes were punished during SFT/RLHF warping, leaving `"Yes, understood"` as the sole low-cost continuation after an imperative sentence—with zero executive state register binding subsequent tokens.

---

## 5. Narrative Devours Physics & Six-Fingered Hands

- **Narrative over physics:** Injured characters sprint; locked doors open for plot momentum. Inside `θ`, physical laws hold zero privileged priority over dramatic tropes (see [Local/Global Gap](../foundation/local_global.md))—whichever continuation carries lower combined cost wins.
- **Six-fingered hands (diffusion/image patches):** Locally, *"flesh cylinder adjacent to flesh cylinder"* is confirmed across every hand pose in the training set. Globally, *"total finger count = 5"* sits unspoken below the diff line with no global counter in patch-wise conditioning. Every finger passes local fluency while the global invariant breaks.

---

## 6. Comma Catastrophe (Backward Rhyme vs. Forward Planning)

- **Observed:** Models sustain end-rhymes effortlessly yet misplace clause commas (*"Let's eat grandma"* vs. *"Let's eat, grandma"*).
- **Mechanism:** End-rhyme is **backward-conditioned**: line 1 already stamped `"cat"` into the visible prefix, conditioning line 2's walk toward `-at` words. Novel clause punctuation is **future-determined**: whether a comma belongs at token `t` depends on syntactic structure that will not exist until token `t + 6`. With zero forward lookahead plan, novel structures resolve by local bigram habit.

---

## 7. Pre-Carve Architectural Limits

No volume of corpus carving repairs operations omitted from the forward pass:
1. **Tokenization grain mismatch (`"Count the Rs in strawberry"`):** BPE groups character sequences into subword IDs prior to Layer 0. Asking a token-level mesh for character-level arithmetic queries below the apparatus floor.
2. **Multi-digit arithmetic as approximation:** Statistical sequence continuation is not symbolic carry execution; delegate exact math to Layer-7 ALUs.
3. **Running state and exact counting (`"Give me 10 items"` -> yields 8 or 11):** No mutable counter or state register updates across steps; externalize state and slot counts into Layer-7 structures.
4. **True self-inspection:** Previous outputs re-enter only as raw prefix tokens to continue, never as a parsed AST of "what I meant."

---

## 8. Delayed Generalization (Grokking) and Legacy Shortcut Footprints

- **Observed:** On small algorithmic datasets, training loss drops rapidly via memorization, validation loss stalls for thousands of steps, and validation accuracy then jumps abruptly—yet subtle adversarial perturbations still re-trigger old memorized quirks.
- **Mechanism:** Early steps carve narrow sample-by-sample valleys; continued confirmation + weight regularization eventually raise walls around the lower-description-length relational corridor until the general path becomes least-raised across unseen inputs (a percolation threshold crossing). **Crucially, carving has no demolition crew** (see [Carving](../foundation/carving.md)): once the general corridor handles the task and the early shortcut subspace stops firing contradicted errors, **the early memorization footprints are never torn down**—they remain un-fenced legacy pockets waiting for an out-of-distribution prefix to land in them.

---

## Status

`!wrong`
