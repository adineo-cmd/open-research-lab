## Problem Title

Directed Ramsey number k(4,4): independent 4-set versus transitive 4-tournament

## Domain

Formal Sciences

## Field

Formal Sciences / Mathematics

## Exact Problem Statement

Let k(n,m) be the least integer N such that every oriented graph on N vertices contains either an independent set of n vertices (no arc in either direction between any two of them) or a transitively oriented tournament on m vertices. Determine k(4,4) exactly.

The problem is open. Erdős problem #112 records the question and the general bounds. The best currently known bracket is 40 <= k(4,4) <= 50. The lower bound comes from verified circulant witnesses on 37 and 39 vertices; the upper bound is the recursion 2*k(3,4) + k(4,3) - 1 = 2*15 + 21 - 1 using the published exact values k(3,4)=21 and k(4,3)=15.

Success condition: an exact value with both a witness digraph on N-1 vertices and a machine-checkable refutation at N.

## Verification Tier

Code / computational verifier

## Authoritative Source

- https://www.erdosproblems.com/112 (problem statement, Erdős–Rado 1967; Larson–Mitchell 1997)
- F. Ihringer, D. Rajendraprasad, T. Weinert, "New bounds on the Ramsey number r(I_m, L_n)", Discrete Mathematics 344 (2021) 112268, arXiv:1707.09556 — proves the recursion and the exact values used for the upper bound.

## Optional Notes / Known Partial Progress

Our laboratory found and independently verified oriented circulant connection sets:

- Z_33 with S = {3,5,6,10,12,25,29,31,32} — reproduces the previously published lower bound 34.
- Z_37 with S = {9,15,18,21,23,26,29,30,33,36}.
- Z_39 with S = {2,4,8,15,16,19,27,32,33,36,38} — gives k(4,4) >= 40.

Each was checked from scratch by a stdlib verifier over all 4-subsets of Z_N (modulo translation symmetry). An exhaustive oriented-circulant census at N=34..49 found no further witness, so a circulant cannot close the remaining gap. Ihringer et al. also show that at N=49 any witness would have in-degree = out-degree = 14 and 20 non-neighbours at every vertex, which constrains a structured search.

Record: `math/directed-ramsey/results/k112-2026-11-19.md` in https://github.com/adineo-cmd/open-research-lab
