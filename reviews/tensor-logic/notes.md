# Tensor Logic (Domingos) - review notes

Scope: algebra-level checks of Section 4.3 (kernels) and Section 5 (reasoning in
embedding space) of "Tensor Logic: The Language of AI" (arXiv:2510.12269v3).
Not a review of the paper's wider claims (scalability, GPU efficiency,
learnability, transformers-in-a-few-equations). Pipeline verdicts are in
`review.md`; this file adds the reasoning and a direct numerical check.

## Result in one line

The conventional parts are correct. The "T = 0 gives purely deductive
reasoning" claim does not follow from the construction as written.

## 1. Sigmoid at T -> 0 does not give the identity matrix

**Paper's claim (Section 5):** applying sigma(x, T) = 1 / (1 + exp(-x/T)) to the
Gram matrix Sim[x, x'] = Emb[x, d] Emb[x', d] and setting T = 0 "effectively
reduces the Gram matrix to the identity matrix", making reasoning purely
deductive.

**Problem:** as T -> 0+, sigma(s, T) tends to a step function of s:

| similarity s | limit of sigma(s, T) | needed for identity |
|---|---|---|
| s = 1 (diagonal) | 1 | 1 (ok) |
| s = 0 (orthogonal) | **1/2**, for every T > 0 | 0 |
| s > 0, even 0.1 | **1** | 0 |
| s < 0 | 0 | 0 (ok) |

Checked numerically (500 random unit vectors, T = 1e-4): the mean off-diagonal
entry is about 0.50 at d = 64, 256, 1024 and 4096. The identity matrix needs 0.

Two separate failures:
- Even **perfectly orthogonal** embeddings give 1/2 off the diagonal, not 0.
- Any **positive** similarity, however small, is pushed to 1, so unrelated
  objects with a slightly positive dot product "borrow" each other's inferences.
  With random embeddings about half of all pairs are positive.

So at T -> 0 the system is not deductive. It is a sign test on similarity.

## 2. What would fix it

Shift the sigmoid by a threshold theta so the step sits above the noise floor:

    sigma((s - theta) / T),   with   max_offdiag |s|  <  theta  <  1

Then as T -> 0 the diagonal goes to 1 and every off-diagonal entry goes to 0,
which is the identity. Verified: with theta = 0.5, T = 1e-3, d >= 256, the
largest off-diagonal entry is below 1e-80.

Conditions the fix needs, none stated in the paper:
- **Embedding dimension vs. object count.** The largest pairwise |s| among n
  random unit vectors is about sqrt(2 ln(n^2) / d). It must stay below theta.
  Measured: with n = 500, max |s| = 0.55 at d = 64 (fails for theta = 0.5, and
  the shifted version really does break there), 0.30 at d = 256, 0.14 at
  d = 1024, 0.08 at d = 4096.
- **Unit-norm embeddings**, so the diagonal is exactly 1.
- **Learned embeddings** need a regulariser or constraint to keep distinct
  objects below theta; otherwise "deduction at T = 0" depends on training.
- **Analogical regime (T > 0):** objects whose similarity lies between theta and
  1 are the ones that borrow inferences. The threshold is then a real modelling
  parameter, not a detail.

Net: the claim is repairable and the idea survives, but "sound reasoning" is
then conditional on embedding dimension, object count and a threshold.

## 3. Retrieval error is real but shrinks as 1/sqrt(d)

**Paper's claim:** D[A, B] approximately equals R(A, B) because the dot product
of two random unit vectors is "approximately 0".

**Check:** for random unit vectors, E[(u.v)^2] = 1/d. Measured over 500 vectors:

| d | measured E[(u.v)^2] | 1/d | rms cross-term |
|---|---|---|---|
| 64 | 0.01567 | 0.01562 | 0.125 |
| 256 | 0.00391 | 0.00391 | 0.0625 |
| 1024 | 0.00098 | 0.00098 | 0.0313 |
| 4096 | 0.00025 | 0.00024 | 0.0157 |

So the claim is fair for large d, but the error is order 1/sqrt(d), never 0.
Each retrieved entry also sums over every stored tuple, so with many facts the
errors accumulate. At small d (64) the noise is not negligible next to a 0/1
signal.

Status: this is **my own numerical check**. The pipeline could not parse the
claim and returned INCONCLUSIVE.

## 4. Checked and fine

- Polynomial kernel: (x1*y1 + x2*y2)^2 = x1^2*y1^2 + 2*x1*x2*y1*y2 + x2^2*y2^2,
  the inner product of feature maps (x1^2, sqrt(2)*x1*x2, x2^2). Numerics agree
  to about 1e-15.
- Gaussian kernel: exp(-(x-y)^2/V) = exp(-x^2/V) * exp(-y^2/V) * exp(2xy/V).

## Caveats

- Claim 3 (sigmoid) is my reading of "reduces the Gram matrix to the identity".
  The pipeline confirmed the arithmetic sigma(0, T) = 1/2; it did not rule on
  the paper. The paper may intend a threshold that it does not state.
- "PLAUSIBLE" in `review.md` means the checked algebra is internally
  consistent, nothing more.
- The pipeline's numerical-evidence stage was flaky on this paper: usually only
  one of the two independent derivations produced usable output.
