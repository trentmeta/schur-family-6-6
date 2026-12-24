# Verification — S(3;6,6,u) = 29u−1

Prepared with AI assistance. 2026-12-24. No prior claim found as of
2026-12-24; priority uncertain.

| Instance | Variables / clauses | Result | Solver |
|---|---|---|---|
| F(6,6,49,2) pruned | 287,000 / 49,521,314 | UNSAT, 371 s, 3,822 MB | Kissat |
| 44 finite cases u=6..49 | N=29u−1 each | all UNSAT | CaDiCaL |

- Symbolic: clause audit PASS (family counts exact; 0 duplicate
  clauses by exact sort checks — one FNV-64 hash collision between
  distinct clauses, documented in PRUNING_AUDIT.md); DRAT drat-trim
  `s VERIFIED` (core 113,661 clauses, 0 RAT); LRAT lrat-check
  `c VERIFIED`. CNF sha256
  d0c83cf9c5cd6c31615b68b8094a80c37bcfdaeb0fa947d9f3b740ac6cf03347.
- Finite: every case clause-audited, CaDiCaL UNSAT, drat-trim
  VERIFIED, 0 CEGAR iterations (FINITE_LOWER.md).
- Lower bound: band colouring valid u=6..200 by three exact methods.
- Independent reduction+pruning audit: SOUND (PRUNING_AUDIT.md;
  9 small cases exact pruned-vs-full clause sets, 0 failures), plus
  a fresh-agent audit of the assembled artefacts: SOUND.
- Hashes: SHA256SUMS.txt (repo files), LARGE_ARTEFACTS.sha256.
