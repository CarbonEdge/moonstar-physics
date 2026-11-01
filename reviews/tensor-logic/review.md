# Tensor Logic: The Language of AI

**Authors:** Pedro Domingos  
**Draft date:** 2025-10-16  
**PDF:** [papers/pdfs/tensor-logic.pdf](../../papers/pdfs/tensor-logic.pdf)  
**Source:** [https://arxiv.org/abs/2510.12269](https://arxiv.org/abs/2510.12269)  

## Abstract

An AI-assisted hypothesis-verification review of Tensor Logic: The Language of AI by Pedro Domingos, testing 4 curated claims via the Moonstar proof-algebra pipeline (hand-transcribed algebraic sub-claims verified symbolically via sympy, cross-examined by an LLM proof critic and devil's advocate). Verdicts: 1 inconclusive, 3 plausible.

## Paper Summary

The paper "Tensor Logic: The Language of AI" proposes a unified framework that bridges neural and symbolic artificial intelligence by showing that logical rules and Einstein summation are fundamentally the same operation. At its core, tensor logic defines a program as a set of tensor equations, where each equation computes a tensor on the left-hand side from a series of tensor joins and projections, optionally followed by an elementwise nonlinearity. A key insight is that a relation is simply a compact representation of a sparse Boolean tensor, so Datalog rules correspond to einsums over Boolean tensors with a Heaviside step function. This means classical database operations like projection and join have direct tensor analogues, and symbolic reasoning becomes a special case of tensor computation. Inference in tensor logic generalizes forward and backward chaining—linear execution for forward reasoning and query-driven evaluation for backward—and queries that do not match any equation default to zero.

Beyond unification, tensor logic is remarkably expressive and computationally rich. Automatic differentiation of a tensor logic program yields another tensor logic program, so gradients of a loss with respect to any tensor can be expressed as tensor equations, enabling backpropagation through varying architectural structures across examples. The framework can implement a wide array of AI models from a small number of equations: neural networks (CNNs, RNNs, GNNs, transformers), kernel machines, probabilistic graphical models with belief propagation and sampling, and symbolic AI since Datalog is a subset. In learning settings, tensor decomposition effectively generalizes predicate invention—for instance, a learned Tucker decomposition can be thresholded into Boolean invented predicates. To achieve scalable approximate reasoning, the paper introduces embeddings of sets as superpositions of random unit vectors, where approximate set membership is determined by dot-product thresholding (analogous to a Bloom filter). Binary relations are embedded as tensor products of their argument embeddings, so querying a relation reduces to tensor contractions with approximately correct results. Datalog rules can be directly embedded, allowing forward and backward chaining in embedding space; error is mitigated by periodically extracting, thresholding, and re-embedding inferred tensors.

When object embeddings are learned, dot products form a Gram similarity matrix that enables analogical reasoning combining similarity and compositionality. A temperature parameter \(T\) interpolates between purely deductive reasoning at \(T=0\) and increasingly analogical behavior at higher temperatures, with low-temperature reasoning remaining transparent and hallucination-free. For scaling, the paper suggests using GPUs for dense tensors and either a database-engine/GPU split or Tucker decomposition to densify sparse tensors. Overall, tensor logic positions itself as a universal language for AI that unifies the scalability and learnability of neural networks with the reliability and transparency of symbolic reasoning.

## Methodology

Each hypothesis is tested through Moonstar's proof_hypothesis pipeline: an LLM Extractor pulls hand-transcribed algebraic sub-claims (equations transcribed from the paper by the human author) out of the natural-language hypothesis into structured JSON; each claim is verified symbolically via sympy (AlgebraicClaimsCheckTransform); an LLM proof critic assesses whether the verified algebra would actually support the hypothesis's broader claim; a devil's advocate LLM then challenges the emerging consensus; finally a synthesizer LLM produces the conversational verdict published here. PLAUSIBLE here means only that the transcribed algebra is internally consistent — it never means the underlying theorem is proven. Hypotheses, including their embedded equations, are hand-transcribed by the human author from the source paper before submission to the pipeline, and all pipeline output is reviewed by the author before publication.

Models used: extraction with deepseek/deepseek-v4-flash, critique and synthesis with deepseek/deepseek-v4-pro.

## Tested Hypotheses

| # | Hypothesis | Verdict | Details |
|---|---|---|---|
| 1 | Section 4.3 implements a polynomial kernel as K[i,i'] = (X[i,j] X[i',j])^n. For n = 2 and two features, (x1*y1 + x2*y2)^2 must equal x1^2*y1^2 + 2*x1*x2*y1*y2 + x2^2*y2^2, i.e. the explicit inner product of feature maps (x1^2, sqrt(2)*x1*x2, x2^2) and (y1^2, sqrt(2)*y1*y2, y2^2). | PLAUSIBLE | [full writeup](#hypothesis-1) |
| 2 | Section 4.3 implements a Gaussian kernel as K[i,i'] = exp(-(X[i,j] - X[i',j])^2 / Var). For one feature, exp(-(x - y)^2 / V) must equal exp(-x^2/V) * exp(-y^2/V) * exp(2*x*y/V). | PLAUSIBLE | [full writeup](#hypothesis-2) |
| 3 | Section 5 claims the sigmoid sigma(s,T) = 1/(1 + exp(-s/T)) at T -> 0 turns the Gram matrix into the identity, so orthogonal off-diagonal entries (s = 0) must map to 0. But at s = 0 for every T > 0: 1/(1 + exp(-0/T)) = 1/2, not 0. | PLAUSIBLE | [full writeup](#hypothesis-3) |
| 4 | Section 5 retrieval error for random unit vectors u and v in d dimensions: u.v is a sum of d terms u_i*v_i, each squared term has expectation (1/d)*(1/d), so the expected square of u.v is d*(1/d)*(1/d) = 1/d. | INCONCLUSIVE | [full writeup](#hypothesis-4) |

## Evidence

### Hypothesis 1

**Claim:** Section 4.3 implements a polynomial kernel as K[i,i'] = (X[i,j] X[i',j])^n. For n = 2 and two features, (x1*y1 + x2*y2)^2 must equal x1^2*y1^2 + 2*x1*x2*y1*y2 + x2^2*y2^2, i.e. the explicit inner product of feature maps (x1^2, sqrt(2)*x1*x2, x2^2) and (y1^2, sqrt(2)*y1*y2, y2^2).

**Verdict:** PLAUSIBLE

The single algebraic claim was checked symbolically and found consistent: the expansion of (x1·y1 + x2·y2)² into x1²y1² + 2x1x2y1y2 + x2²y2² is exactly the inner product of the quadratic feature maps (x1², √2 x1 x2, x2²) and (y1², √2 y1 y2, y2²). The proof critic confirms that this identity, if verified, is logically sufficient to demonstrate that the degree‑2 polynomial kernel equals an explicit feature‑map inner product. So the transcribed algebra is internally consistent — that’s all PLAUSIBLE means here, and it **does not** mean the wider theorem (e.g., about the kernel method’s learning guarantees or higher‑dimensional generalizations) is proven.

The numerical evidence check is inconclusive: one sandbox runner succeeded (max error 6.66e‑16) but the second failed to execute, so the double‑derivation safeguard was not satisfied. Inconclusive numerical evidence carries no weight in this verdict, though it’s worth noting that the single successful run aligns with the symbolic check. The devil’s advocate rightly points out that only the 2D quadratic case was verified, and that the paper’s overall claims likely depend on additional unexamined steps. Those are important caveats, but they don’t affect the consistency of this particular algebraic identity. Because the identity check passes with a clean “consistent” verdict, we rate the transcribed algebra as PLAUSIBLE.

**Deterministic checks:**

- `evidence_critic`: None
- `identity_checks`: consistent

[Raw run data](runs/local-b55427c67296.json)

### Hypothesis 2

**Claim:** Section 4.3 implements a Gaussian kernel as K[i,i'] = exp(-(X[i,j] - X[i',j])^2 / Var). For one feature, exp(-(x - y)^2 / V) must equal exp(-x^2/V) * exp(-y^2/V) * exp(2*x*y/V).

**Verdict:** PLAUSIBLE

The single algebraic claim that was transcribed and checked — the Gaussian kernel expansion  
\( \exp\!\bigl(-(x-y)^2 / V\bigr) = \exp(-x^2/V)\,\exp(-y^2/V)\,\exp(2xy/V) \) — was verified as **consistent** by symbolic identity checking. The proof critic confirmed that no logical gaps exist between this algebraic identity and the stated kernel expansion, and the devil’s advocate concurred that the local manipulation holds.  

Numerical corroboration from the independent sandbox runs was **inconclusive** (one reduction could not produce a tractable check, the other produced NaN results), so it does not add support but also does not undermine the symbolic verdict.  

**What this means:** The transcribed algebra is internally consistent — the claimed equality follows from elementary algebra of exponentials — but **this pipeline cannot and does not establish that any wider theorem is proven**. The verdict PLAUSIBLE refers only to the algebraic manipulation that was checked, not to any original mathematical result.

**Deterministic checks:**

- `evidence_critic`: None
- `identity_checks`: consistent

[Raw run data](runs/local-af8a9b34b35e.json)

### Hypothesis 3

**Claim:** Section 5 claims the sigmoid sigma(s,T) = 1/(1 + exp(-s/T)) at T -> 0 turns the Gram matrix into the identity, so orthogonal off-diagonal entries (s = 0) must map to 0. But at s = 0 for every T > 0: 1/(1 + exp(-0/T)) = 1/2, not 0.

**Verdict:** PLAUSIBLE

The proof paper’s sole algebraically‑checked claim — that the sigmoid at zero equals 1/2 for any positive temperature — is internally consistent. The identity_checks module verified this specific symbolic identity, and the proof_critic confirmed that if all such local algebraic steps were verified, the reasoning would be sufficient. So, **as far as the transcribed algebra that was actually checked goes, it holds up**.

However, the check covered only a single, trivial identity. The majority of the proof’s steps were not symbolically verified, so **this PLAUSIBLE verdict does not mean the overall theorem is proved**; it merely says the tiny fragment that was examined is consistent. The numerical evidence (evidence_critic) was inconclusive — only one of the two independent numerical runs completed successfully, so no double‑run corroboration was obtained. Even if it had been conclusive, numerical results cannot by themselves override or supplement the lack of symbolic verification of the broader proof. The devil’s advocate rightly points out that the checked identity is trivial and does not address the core reasoning. Therefore, while the algebraic step we looked at is correct, the pipeline’s coverage is far too narrow to establish anything about the paper’s main claim.

**Deterministic checks:**

- `evidence_critic`: None
- `identity_checks`: consistent

[Raw run data](runs/local-a43960338766.json)

### Hypothesis 4

**Claim:** Section 5 retrieval error for random unit vectors u and v in d dimensions: u.v is a sum of d terms u_i*v_i, each squared term has expectation (1/d)*(1/d), so the expected square of u.v is d*(1/d)*(1/d) = 1/d.

**Verdict:** INCONCLUSIVE

The hypothesis under examination is that for random unit vectors in dimension d, the expected squared inner product simplifies to 1/d. The proof paper's transcribed algebra attempted to check a single claim: that summing d terms each with an expected squared component product of \(1/d^2\) leads to the arithmetic identity \(d(1/d^2) = 1/d\). However, the symbolic checker could not parse the expression, so the verdict for that claim was **not_applicable** — no algebraic verification took place. As a result, the identity_checks aggregate verdict is likewise **not_applicable**. Even if the expression had parsed correctly, the proof_critic notes that this arithmetic step alone would be insufficient: the crucial probabilistic work (vanishing cross‑terms in expectation, justification that each component's expected squared product is \(1/d^2\)) was never included in any checked claim.

The numerical evidence (evidence_critic) is **inconclusive** — only one of the two independent sandbox derivations succeeded, so the double‑derivation safeguard could not produce a confirmable result. Numerical experiments, even if they had been consistent, cannot substitute for missing symbolic verification, and here they add no signal either way.

The devil's advocate reinforces that the proof's probabilistic core remains entirely unverified; the arithmetic identity, had it even been checked, would not address the gaps.

Because identity_checks' aggregate verdict is **not_applicable** and evidence_critic's verdict is **inconclusive**, the prescribed combination leads to an overall **INCONCLUSIVE** outcome. Nothing concrete about the proof's internal algebraic consistency was established, and the pipeline cannot — and does not attempt to — prove the theorem itself. (In this framework, “PLAUSIBLE” would only mean that the transcribed algebra is internally consistent; it never means the mathematical result has been proven.)

**Deterministic checks:**

- `evidence_critic`: None
- `identity_checks`: not_applicable

[Raw run data](runs/local-a5b6ecc105ac.json)

## References

1. Pedro Domingos (2025). Tensor Logic: The Language of AI. https://arxiv.org/abs/2510.12269
