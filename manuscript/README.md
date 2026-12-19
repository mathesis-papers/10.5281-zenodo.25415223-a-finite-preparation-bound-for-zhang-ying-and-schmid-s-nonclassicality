# Finite preparation certification

This package gives a proof of finite preparation certification of nonclassical finite-outcome POVMs in finite dimension, with all real linear preparation and effect identities. In Hilbert dimension d, at most d²(k−r)+1 pure preparations suffice, where the response polytope has k vertices and their linear span has dimension r. Flag-convexification transfers the result to finite measurement collections.

Build `note.tex` with Tectonic 0.17.0:

```
tectonic note.tex
```

Alternatively run `pdflatex -no-shell-escape note.tex` twice. The TeX source contains its bibliography and is self-contained.

The declaration `D5.S3.QuantumContext.FinitePreparationCertification.result` proves Theorem 1 for positive finite dimension and outcome count, normalized preparations, and summable discrete ontic models. Corollaries 4 and 5 and Theorem 6 have written proofs. [Pinned Lean source](https://github.com/the-omega-institute/trureturing/blob/5b826473401381d60f84c0102fa3fff96b8903aa/D5/S3/QuantumContext/FinitePreparationCertification.lean)

`check.py` is a standard-library Python program using exact rational arithmetic. Run:

```
python3 check.py
```

The output is `check.out`. The finite checks cover the probability table and noncontextual model of Appendix E of arXiv:2504.02944v3, bases of all preparation and effect identities, the 16 extreme-ray/response-vertex score values, 1,677 rational qubit cases of denominator at most 6, four rational pure preparations for each of 95 distinct rational noise values of denominator at most 32, and compression of 25 rational responses to four vertices. The 1,677 cases comprise 1,480 explicit models (including 21 equality cases), 68 strict violations, and 129 zero-noise cases. The note proves the universal existence theorem by compactness and separation and proves the preparation bound using convex feasibility in a finite-dimensional affine space.

The main source is Yujie Zhang, Yìlè Yīng and David Schmid, *Quantifiers and witnesses for the nonclassicality of measurements and of states*, Quantum 10, 2180 (2026), DOI 10.22331/q-2026-07-30-2180, arXiv:2504.02944v3. Its Section 4.3, Conjecture 1, p. 10 is the posing locator. The finite-scenario vertex and inequality framework is David Schmid, Robert W. Spekkens and Elie Wolfe, Physical Review A 97, 062103 (2018), DOI 10.1103/PhysRevA.97.062103, arXiv:1710.08434v3, Sections IV A--C.

Authors: Haobo Ma (ChronoAI Pte Ltd, Singapore) and Wenlin Zhang (National University of Singapore; ChronoAI Pte Ltd, Singapore), in that order. License: Creative Commons Attribution 4.0 International (CC BY 4.0).
