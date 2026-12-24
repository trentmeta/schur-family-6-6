# Finite + lower — S(3;6,6,u)=29u−1

Prepared with AI assistance. Priority UNCERTAIN; no prior claim found as of 2026-12-24.

Finite u=6..49 (44 cases, N=29u−1, 173..1,420): seed encoding,
clause audit PASS, CaDiCaL UNSAT, drat-trim VERIFIED each, 0 CEGAR
iterations, 16,180,031 clauses total. Certificates: 88 gz files
(CNF+DRAT per case) in `finite-certificates.tar.gz`, Release v1.0
asset; download into `certificates/`, extract at repo root to
`certificates/finite/`. The u=6 (173) and u=7 (202) cells were
claimed earlier by others (mjbommar/axeyum); they are included for
completeness of the family assembly.
Lower: chi2 `1111222222222222222222221111` on [1,28], band colouring
valid u=6..200 by three exact methods (`checker/lower_bound_66.py`);
general proof REDUCTION.md §1.
