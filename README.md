# A finite preparation bound for Zhang, Ying and Schmid's nonclassicality conjecture

**Authors:** Haobo Ma, Wenlin Zhang

We prove Conjecture 1 of Zhang, Ying and Schmid (Quantifiers and witnesses for the nonclassicality of measurements and of states, Section 4.3, p. 10, arXiv:2504.02944v3). Every nonclassical finite-outcome POVM in finite dimension admits a strictly violated noncontextuality inequality with finitely many preparations, retaining all linear preparation and effect identities. If the response polytope has k vertices whose linear span has dimension r, at most d²(k−r)+1 pure preparations suffice in Hilbert dimension d. The bound follows from convex feasibility in the space of linear lifts of the Born map. Flag-convexification transfers the construction to finite collections of measurements.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25415224](https://doi.org/10.5281/zenodo.25415224)
- Concept DOI: [https://doi.org/10.5281/zenodo.25415223](https://doi.org/10.5281/zenodo.25415223)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [zhang-ying-schmid-finite-preparation-certification](https://mathesis-omega-research.apps.chrono-ai.fun/papers/zhang-ying-schmid-finite-preparation-certification?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). A finite preparation bound for Zhang, Ying and Schmid's nonclassicality conjecture. Mathesis, version 2. https://doi.org/10.5281/zenodo.25415224

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/5b826473401381d60f84c0102fa3fff96b8903aa/D5/S3/QuantumContext/FinitePreparationCertification.lean) | No public receipt |
| Lemma (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/5b826473401381d60f84c0102fa3fff96b8903aa/D5/S3/QuantumContext/FinitePreparationCertification.lean) | No public receipt |
| Lemma (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/5b826473401381d60f84c0102fa3fff96b8903aa/D5/S3/QuantumContext/FinitePreparationCertification.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/5b826473401381d60f84c0102fa3fff96b8903aa/D5/S3/QuantumContext/FinitePreparationCertification.lean) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/5b826473401381d60f84c0102fa3fff96b8903aa/D5/S3/QuantumContext/FinitePreparationCertification.lean) | No public receipt |
| Theorem (s6) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/5b826473401381d60f84c0102fa3fff96b8903aa/D5/S3/QuantumContext/FinitePreparationCertification.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
