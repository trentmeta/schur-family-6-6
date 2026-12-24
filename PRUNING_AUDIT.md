# Pruning + reduction audit — Schur (6,6) (2026-12-24)

Prepared with AI assistance. Priority UNCERTAIN; no prior claim
found as of 2026-12-24. Independent audit with a separate
pure-Python code path from the C encoder/audit/count tools
(exit 0, wall 67.8 s, max RSS 810,404 KB), plus exact duplicate
checks. A fresh-agent audit of the assembled artefacts also
returned SOUND (hashes, counts, finite table, lower colouring and
assembly re-checked; DRAT/LRAT re-execution rested on hash-bound
logs for RAM reasons).

## Reduction re-derived at (s,t,B,J)=(6,6,49,2)

- M=st−t−1=29. E={(a,b): 0≤a≤29, −49≤b≤49, ¬(a=0,b≤0),
  ¬(a=29,b≥0)}, |E|=29·99−1=2,870. e(U)=aU+b maps E into
  [1,29U−1] for U≥u0=50: corners (1,−49)↦1 at U=50,
  (28,49)↦1,449=29·50−1=(29,−1)↦1,449 (collision; collisions
  only weaken the relaxation). (M−1)U+B≤MU−1 ⟺ U≥B+1, so
  u0=B+1=50 exactly; symbolic UNSAT covers u≥50, finite side
  must cover u=6..49 — it does, no gap, no overlap fudge.
- Colours 1,2 (k=6 each, labelled, no symmetry breaking):
  R_i[j][e], j=1..5, semantic value "e(U) is a sum of j
  colour-i values"; Rforbid at j=5 exhibits a genuine L(6).
- Colour 3: P_c[j][x], c=1..29, j=0..2, with the χ(c)=3
  conjunct via P0 clause (−col((0,c),3) ∨ P_c[0][(c,−c)]);
  base expressions (0,c),(c,−c)∈E for c≤29 (c=29=M edge:
  b=−29<0, so the a=M exclusion does not bite). Pforbid
  exhibits U−1−j copies of c plus j colour-3 values = U−1
  summands: genuine L(U), j=0 included.
- Auxiliaries are one-directional: UNSAT ⇒ no avoiding
  colouring of [1,29U−1] for any U≥50. SAT would have meant
  nothing; it did not occur. Margin J(B−M)=40, excess 13 —
  viability heuristic only, not used for soundness.

## Pruning exactness (small cases, exact clause sets)

Independent Python generation of FULL and PRUNED clause sets
(canonical packed-int keys), checking pruned⊆full, every
dropped clause has an unreachable P var as negative literal,
no kept clause mentions an unreachable P var (extension:
set unreachable P vars false), and encoder_pruned output
equals the independent pruned set exactly, header included:

| (s,t,B,J) | full | pruned | dropped | unreach P |
|---|---:|---:|---:|---:|
| (6,6,5,2) | 652,013 | 368,671 | 283,342 | 3,183 |
| (6,6,10,1) | 2,379,558 | 1,116,198 | 1,263,360 | 9,585 |
| (6,6,8,3) | 2,715,992 | 1,298,223 | 1,417,769 | 9,330 |
| (6,6,3,0) | 124,265 | 123,662 | 603 | 603 |
| (6,6,1,1) | 25,896 | 23,260 | 2,636 | 142 |
| (4,4,6,2) | 118,724 | 44,668 | 74,056 | 1,800 |
| (5,7,8,2) | 1,783,320 | 838,192 | 945,128 | 7,372 |
| (3,3,4,2) | 8,084 | 2,629 | 5,455 | 390 |
| (6,6,10,0) | 1,117,138 | 1,111,068 | 6,070 | 6,070 |

All OK, including s=t, B<M (CMAX=B), J=0, J=1, J=3. A first
version also tried (6,6,29,2)/(6,6,20,0) full sets in Python;
killed for memory/time and replaced by the cases above — the
c=M edge at swing size is covered by the swing recount below
(c=29 reachability) and the family-count audit, not by a
full-set comparison. Encoder has no caps (read directly;
caps exist only in the counting tool, set to no-cap for counts).

## Swing-parameter recount (independent)

Grid-convolution recount (numpy FFT) at (6,6,49,2):
|E|=2,870, pair2=3,086,790; families exactly 11,480,
R1 5,740, Rtrans 24,694,320, Rforbid 5,740, P0 29,
Ptrans 24,730,908, Pforbid 73,097; **total 49,521,314**,
vars 287,000, reachable P 73,097, isolated unreachable
P-vars 176,593. Matches encoder header/emitted count,
the counter, and the clause-audit family counts exactly.

## Clause audit + duplicates on the swing CNF

- Clause audit (`code/audit_cnf.c`) streaming (--no-dup): AUDIT OK,
  all 7 family counts exact, wall 3.7 s.
- Full audit with duplicate hashes: family counts exact but
  "duplicate clause hashes: 1", exit 1. Investigated, not
  waved away: external sort of clause lines found 0 duplicate
  lines (wall 20.37 s, RSS 68,644 KB), and an exact canonical packed-key check (wall 23.96 s,
  RSS 1,936,924 KB)
  found **0 exact duplicate clauses** and located the single
  FNV-64 collision pair: clause indices 44,196,611
  (`-127618 -3690 131707 0`) and 44,196,858
  (`-127619 -732 130722 0`), hash a63298ae6e7a1beb — distinct
  clauses. Duplicate-freeness stands on the exact check;
  the audit tool's hash leg is the only failing sub-check and
  it is a hash collision, recorded here.
- P-set exactness: the clause audit pins P-family shapes+counts;
  exactness of the reachable-P set rests on encoder reading +
  small-case exact set equality + independent recount above.

## Certificates

- Kissat 4.0.5 UNSAT (exit 20), DRAT 3,411,474 B,
  drat-trim `s VERIFIED` (core 113,661 clauses, 20,820 of
  62,482 lemmas, 1,154,111 resolution steps, 0 RAT),
  LRAT 445,920,027 B, lrat-check `c VERIFIED`. Hashes in
  LARGE_ARTEFACTS.sha256.
- Finite u=6..49: per-case audit PASS + CaDiCaL UNSAT +
  drat-trim VERIFIED; spot re-verification from gzipped certs
  (u=6,27,49: sha256 match, audit PASS, drat-trim VERIFIED).
- Lower bound: chi2 string matches `colourings/chi2_6_6.txt`;
  brute-force re-check; band u=6..200 re-verified
  (`checker/lower_bound_66.py`). Scope u≥6.

## Not done / limits

- No top-restricted control SAT run (optional checklist item);
  soundness does not depend on it, and the semantic-assignment
  direction was re-derived above instead.
- This audit used separate code from the swing; a fresh-agent
  audit of the assembled artefacts was also run and returned
  SOUND (see header). No external or referee review.
