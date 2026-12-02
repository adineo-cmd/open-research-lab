## Problem Title

Exact value of A385403 a(14): minimum forcing family of triples on 14 points

## Domain

Formal Sciences

## Field

Formal Sciences / Mathematics

## Exact Problem Statement

Let a(n) be the minimum number of 3-element subsets of {1,...,n} forming a family E such that:

1. every element of {1,...,n} belongs to at least one member of E, and
2. for every 2-colouring of {1,...,n}, at least one member of E is monochromatic.

Determine a(14) exactly.

The problem is open. Published values stop at a(10)=8 (OEIS A385403). The best currently known bracket is 9 <= a(14) <= 10: the upper bound is witnessed by a Fano plane plus three covering triples, independently verified over all 2^14 colourings. Proving the lower bound 10 requires ruling out every 9-triple forcing cover of {1,...,14}; the only unresolved case is a minimal non-2-colourable subfamily with 8 edges and no Fano sub-family.

Success condition: a proof that a(14)=9 or a(14)=10, with the result re-checkable by an independent program over all 2^14 colourings.

## Verification Tier

Code / computational verifier

## Authoritative Source

https://oeis.org/A385403 — sequence definition, published terms through a(10), and the %F upper bound a(n) <= 7 + ceil((n-7)/3).

## Optional Notes / Known Partial Progress

Our laboratory extended the sequence with machine-checked certificates:

- a(11)=9 and a(12)=9 proved exactly (INFEASIBLE at 8, FEASIBLE at 9; witnesses checked over all 2^11 / 2^12 colourings).
- a(13)=9 proved by counting: an edge-minimal non-2-colourable 3-graph has minimum degree at least 2 and hence at most floor(3e/2) vertices; with the Fano plane the unique 7-edge case, 8 triples cannot cover [13] and force.
- For n=14 the Fano-free 8-edge probe is INFEASIBLE at n=8,9,10,11 but UNKNOWN at n=12 after 1200 s of CP-SAT, so 9 <= a(14) <= 10 stands.
- Record: `math/property-b-covering/results/a385403-results.md` and `math/property-b-covering/results/fano-free-8edge-probe-2026-11-19.md` in https://github.com/adineo-cmd/open-research-lab
