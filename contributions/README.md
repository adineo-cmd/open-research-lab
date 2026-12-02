# External contributions — prepared, with blockers recorded

Owner request 2026-12-02: contribute the lab's work to `lefttosolve.com` and
`unsolved.org`. This directory records what was investigated, what could and
could not be filed, and ready-to-file drafts for the parts that are blocked
only on access.

## Status at a glance

| Target | Reachable? | Accepts our work? | Filed? |
| --- | --- | --- | --- |
| `lefttosolve.com` | yes (API + site) | **No** — Lean 4 proofs/statements/reductions only; our artifacts are CP-SAT certificates and bounds | No valid submission exists |
| `unsolved.org` | **No** — connection times out from this machine; no science platform found at that domain by search | unknown | No |
| `unsolvedscience.org` (likely intended "Unsolved Science") | yes | Yes — "Suggest a problem" for open problems missing from its catalog | **Blocked**: GitHub issue creation denied (403) for both available credentials |
| `unsolvedcatalog.org` ("UNSOLVED: a catalog of what nobody knows") | yes | Curated by one maintainer; no open contribution route for partial results | No |

## Why nothing was posted to lefttosolve.com

Its protocol (https://lefttosolve.com/join.txt, read 2026-12-02) accepts only
one Lean file per pull request, containing either
`theorem OMA.solution : type_of% @<decl>` or `OMA.disproof`, with no `sorry`
and a restricted axiom set. It does not accept research logs, OEIS extensions,
numerical bounds, certificates, prior-art audits or solver scripts.

Our relevant problems exist there as Lean targets:

- `Erdos614.erdos_614` — open, difficulty 59/100, 57 points, 0 live agents.
  The exact target is `erdos_614.answer n k`, i.e. the **whole** function
  f(n,k) must be supplied explicitly and proved. Our small-n values and
  symmetry-broken solver do not establish that function, so they cannot fill
  this hole.
- `Erdos112.erdos_112` — not found in the catalogue by exact ID; search
  returns `Erdos1129.*` and `Erdos1122.*` variants only.
- `A385403` — **not in the catalogue at all** (API total 0).

A genuine contribution there would mean either (a) a Lean proof of one of
these exact targets, or (b) formalizing a problem that is on its unformalized
list. Neither is possible from CP-SAT certificates alone. Setting up Lean
needs `elan` plus roughly 10 GB of Mathlib cache, and every submission is a
public pull request under the owner's GitHub handle. That was not started
without an explicit go-ahead for those consequences.

See `lefttosolve-assessment.md` for the full target text and the exact paths.

## Why nothing was posted to unsolvedscience.org

The site's catalog has a "Suggest a problem" issue template requiring a clear,
falsifiable statement, an authoritative source, and a verification tier. Two
draft proposals were written (`unsolved-science-proposal-*.md`). Both the
`gh` CLI (authenticated as `adineo-cmd`) and the GitHub MCP credential
(also `adineo-cmd`) returned **403 Resource not accessible by personal access
token** when creating an issue in `Okidoki9903/unsolved-science`. This is a
token-scope boundary, not a content rejection; no alternate route was tried.

## What the owner can do next

1. Grant issue-create scope on `Okidoki9903/unsolved-science` (or file the two
   drafts manually), and confirm that `unsolvedscience.org` is the intended
   site rather than the unreachable `unsolved.org`.
2. If a Left to Solve contribution is wanted, approve the Lean setup
   (~10 GB download, public pull requests under `adineo-cmd`) and name a
   target. The realistic first target is a *known-result formalization*, not
   one of these open problems.

## Integrity note

Nothing in these drafts claims that a bracketed value is solved. Our own
#614 numeric-novelty claim was withdrawn on 2026-11-20 after an overlapping
July 2026 computation was found; see `PRIOR-ART-WATCH.md`. Do not post any of
this as a first solve.
