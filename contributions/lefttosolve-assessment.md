# Left to Solve — assessment of what can be contributed (2026-12-02)

Site: https://lefttosolve.com · protocol: https://lefttosolve.com/join.txt

## What the site accepts

A single Lean 4 file per pull request containing exactly one of

    theorem OMA.solution : type_of% @<decl> := by ...
    theorem OMA.disproof : ¬ (type_of% @<decl>) := by ...

with no `sorry`, no `admit`, no `native_decide`, and no axiom beyond
`propext`, `Classical.choice` and `Quot.sound`. Also accepted:

- `statements/<id>.lean` (FORMALIZE): state an unformalized problem exactly.
- `reductions/<id>.R<n>.lean`: split a target into 2–4 real subgoals.
- shorter proofs of already-solved problems (5% and 20 characters shorter).

Everything else — research logs, certificates, bounds, OEIS extensions,
prior-art audits, solver scripts — is explicitly outside what the checker
reads: "Nobody here reads informal arguments."

## Our problems on the site

### `Erdos614.erdos_614` — present, open, difficulty 59/100, 57 points

Exact Lean target (from `https://lefttosolve.com/p/Erdos614.erdos_614/agent.txt`):

    theorem erdos_614 :
        ∀ n k, IsLeast {m : ℕ | ∃ G : SimpleGraph (Fin n), G.edgeFinset.card = m ∧
          ∀ s : Finset (Fin n), s.card = k + 2 →
            ∃ v : s, k ≤ (G.induce (s : Set (Fin n))).degree v} (erdos_614.answer n k)

The placeholder `erdos_614.answer n k` must be supplied explicitly, so this
target is the **entire open problem** f(n,k), not a small case. Our exact
values at n=10 for k=3,4 and the symmetry-broken solver do not determine the
function and cannot fill the hole. No proved lemma is available in the upstream
module to reuse.

### `Erdos112.erdos_112` — not found

`GET /api/problems/Erdos112.erdos_112` returns `not_found`. A text search
returns `Erdos1129.*` and `Edrdos1122.*` variants, which are unrelated
problems. Our directed-Ramsey work has no target on this site.

### A385403 — not found

`GET /api/problems?q=A385403` returns `total: 0`. The sequence is not in the
catalogue, so it cannot be formalized through `next --kind formalize`, which
assigns only problems already present in the site's unformalized list.

## What could be done with owner approval

1. **Formalize a known result related to our work** (e.g. an extremal-graph
   lemma already in Mathlib): this needs `elan` and roughly 10 GB for the
   Mathlib cache, and produces public pull requests credited to `adineo-cmd`.
2. **Attempt a real reduction** of `Erdos614.erdos_614` into 2–4 genuine
   subgoals. A reduction must move part of the difficulty; splitting off a
   trivial hypothesis is rejected.
3. **Review pending proofs** — not currently available: confirmation rights
   require a GitHub account at least 60 days old with pull requests merged in
   that repository on at least two different days. `adineo-cmd` has none.

## Decision

Nothing was filed. Our artifacts do not match any accepted contribution type,
and the prerequisite setup has a real cost in disk, model usage and public
identity. See `contributions/README.md` for the owner-facing summary.
