# REL-P3 — Sequential Jacobi transfer computational companion

Companion v1.0.0 to Atsuo Sadahiro, *Sequential auxiliary information for Jacobi transfer recovery: precision and regularity* (9 December 2026).

- Preprint: [Hexagon 2612.00894v1](https://hexagonmath.org/2612.00894v1)
- ORCID: [0009-0007-0245-0426](https://orcid.org/0009-0007-0245-0426)

## Reproduce

Download and extract `REL-P3-companion-v1.0.0.zip` from the repository. Python 3 standard library only. From the extracted directory, run:

```sh
python replay.py
```

Expected: 13,676 named finite exact-rational checks across three suites; each reference JSON is reproduced byte-for-byte.

- S02: 2,185 checks of centered-cell moments, quadrature, rank-five determinant blocks and grid scaling.
- S06: 2,316 checks including 216 abstract conditioned correction pairs.
- S08: 9,175 checks including 576 synthetic prefix-graph antipodal pairs and reply-coordinate mixing.

The mathematical groups and retained auxiliary fields match their original archived results. Some checks intentionally overlap. These are selected finite fixtures, not a physical ODE solver, a general collision test, a formal proof or independent human expert peer review. The general Lipschitz logarithmic gap and optimal regularity thresholds remain open. The full private ancestry is not redistributed; the public source has not been byte-compared to the local final source. See `PROVENANCE.json` for exact source hashes and exclusions.

Generative AI was extensively used in research, manuscript drafting and computational checks. Historical priority is not established.

- Software: MIT (see `LICENSE`).
- Manuscript: CC BY 4.0.
