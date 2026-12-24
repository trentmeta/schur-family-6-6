# Ahmed–Schaal Schur family (6,6): S(3;6,6,u) = 29u−1

Prepared with AI assistance.

**Candidate exact value, computational proof package, 2026-12-24:**

- **S(3;6,6,u) = 29u−1 for all integers u ≥ 6**

This is the (s,t) = (6,6) family of the Ahmed–Schaal generalized
Schur conjecture. No prior claim found as of 2026-12-24. Priority is
uncertain: unpublished or private computation cannot be excluded, and
this package has not had external or referee review. No novelty,
priority, or "first" claim is made. The general conjecture is not
proved; neighbouring families (4,8) and (5,6) were packaged
2026-12-22, (4,9) and (5,7) on 2026-12-23, and (4,4), (4,5), (4,6),
(5,5), (4,7) were claimed earlier by others (unrefereed). The finite
cells S(3;6,6,6)=173 and S(3;6,6,7)=202 were claimed earlier by
others (mjbommar/axeyum finite-cell ledger; 173 also in the published
finite tables); the family claim here is for all u ≥ 6.

## Plain terms

Colour 1, 2, 3, … with three colours. Colour 1 must avoid
x1+…+x5 = x6 all colour 1; colour 2 must avoid x1+…+x5 = x6 all
colour 2; colour 3 must avoid x1+…+x_{u−1} = x_u all colour 3.
Repetition allowed. S(3;6,6,u) is the smallest N where every
3-colouring of [1,N] is forced to contain one such monochromatic
solution. That forcing point is exactly N = 29u−1 for every u ≥ 6;
[1,29u−2] can still be coloured safely (explicit colouring included).
Formally L(k) is x1+…+x_{k−1} = x_k in positive integers, colours
labelled. Ahmed–Schaal predicts S(3;s,t,u) = (st−t−1)u−1 for
4 ≤ s ≤ t ≤ u; here st−t−1 = 29. See DEFINITIONS.md.

## How the proof works

Split at u = 50. See REDUCTION.md and PRUNING_AUDIT.md.

1. **All large u at once (u ≥ 50).** Symbolic SAT formula
   F(6,6,49,2), exact reachability-pruned (pruned SAT ⇔ full SAT;
   49,521,314 clauses, 287,000 vars incl. 176,593 isolated
   unreachable P-vars), encodes every u ≥ 50 simultaneously. UNSAT
   (Kissat, 371 s), DRAT and LRAT machine-checked. No symmetry
   breaking. Encoding design follows the published design in
   jerryj6/book-ramsey-schur; implementation here is original.
2. **Finite cases (u = 6..49).** 44 direct CNFs at N = 29u−1, all
   UNSAT, clause-audited, DRAT-checked (FINITE_LOWER.md).
3. **Lower bound (all u ≥ 6).** Band colouring of [1,29u−2] from
   chi2 `1111222222222222222222221111` on [1,28] (`colourings/`),
   proved in REDUCTION.md §1, machine-checked u = 6..200.

## Verify

    ./run_all.sh quick      # build, colourings, counts, one finite audit
    ./run_all.sh symbolic   # regenerate CNF, hash-check, DRAT if set

Finite certificates ship as `finite-certificates.tar.gz` in the
Release v1.0 assets (over the web-upload limit): download it into
`certificates/`, extract at repo root. Large artefacts (CNF 1,041 MB,
LRAT 446 MB) are regenerable / hash-listed in
LARGE_ARTEFACTS.sha256; see HOSTING.md and VERIFICATION.md.
