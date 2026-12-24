# Definitions — Ahmed–Schaal family (6,6)

Prepared with AI assistance. Date: 2026-12-24. No prior claim found
as of 2026-12-24; priority uncertain, no novelty or "first" claim.

- L(k): x1 + … + x_{k−1} = x_k, positive integers, repetition allowed.
- S(3;s,t,u): least N such that every 3-colouring of [1,N] contains a
  colour-1 L(s), colour-2 L(t), or colour-3 L(u) solution, colours
  labelled. Here (s,t) = (6,6), u ≥ 6, M = st−t−1 = 29. Colours 1
  and 2 have the same parameter but stay distinct; no symmetry
  breaking is used anywhere.
- Claim: S(3;6,6,u) = 29u−1 for all u ≥ 6. Cells with u < 6 are a
  different labelled problem and are not claimed.
- Finite cells S(3;6,6,6)=173 and S(3;6,6,7)=202 were claimed
  earlier by others (mjbommar/axeyum finite-cell ledger) and are
  credited, not claimed as new here.
- Encoding design source: jerryj6/book-ramsey-schur symbolic design,
  read directly; no code copied. Pruning is exact reachability
  pruning, proved in PRUNING_AUDIT.md.
