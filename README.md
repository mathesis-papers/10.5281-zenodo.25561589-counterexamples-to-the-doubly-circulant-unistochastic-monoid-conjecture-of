# Counterexamples to the doubly circulant unistochastic monoid conjecture of Rajchel-Mieldzioć, Korzekwa, Puchała and Życzkowski

**Authors:** Haobo Ma, Wenlin Zhang

We refute the monoid conjecture in arXiv:2101.11288v1, Section IV.B, p. 13, after (82), by constructing a doubly circulant unistochastic matrix whose square leaves the class in every composite order at least ten. In order qm, we group the cyclic diagonals by their offsets modulo m. If the matrix has a circulant unitary lift and its occupied residues lie in r+1 consecutive positions with 2r < m, each group carries a multiple of 1/q of the mass of a column. The square in our construction puts mass 1/q² in one group.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25561590](https://doi.org/10.5281/zenodo.25561590)
- Concept DOI: [https://doi.org/10.5281/zenodo.25561589](https://doi.org/10.5281/zenodo.25561589)
- License: CC-BY-4.0
- Version: 1
- Mathesis record: [rajchel-korzekwa-puchala-zyczkowski-2021-doubly-circulant-monoid](https://mathesis-omega-research.apps.chrono-ai.fun/papers/rajchel-korzekwa-puchala-zyczkowski-2021-doubly-circulant-monoid?version=1)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Counterexamples to the doubly circulant unistochastic monoid conjecture of Rajchel-Mieldzioć, Korzekwa, Puchała and Życzkowski. Mathesis, version 1. https://doi.org/10.5281/zenodo.25561590

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/28fd243b549659523e5969037c3b277d64b5cdde/D5/S3/Quantum/Matrix/Unistochastic/DoublyCirculantMonoid.lean) | No public receipt |
| Lemma (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/28fd243b549659523e5969037c3b277d64b5cdde/D5/S3/Quantum/Matrix/Unistochastic/DoublyCirculantMonoid.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/28fd243b549659523e5969037c3b277d64b5cdde/D5/S3/Quantum/Matrix/Unistochastic/DoublyCirculantMonoid.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
