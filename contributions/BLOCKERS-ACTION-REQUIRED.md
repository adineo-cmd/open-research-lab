# Blockers — exact actions for the owner (2026-12-02)

## 1. unsolvedscience.org — issue creation denied (403)

Both credentials available to the agent are authenticated as `adineo-cmd`,
but neither can create an issue in `Okidoki9903/unsolved-science`:

    gh issue create --repo Okidoki9903/unsolved-science ...
    -> GraphQL: Resource not accessible by personal access token (createIssue)

    GitHub MCP issue_write, same repo
    -> 403 Resource not accessible by personal access token

The token is fine-grained and scoped to our own repositories. Pick ONE:

**Option A — grant scope to the existing token (recommended).**
In GitHub → Settings → Developer settings → Personal access tokens →
Fine-grained tokens → select the token in use → Repository access →
"Only select repositories" → add `Okidoki9903/unsolved-science` →
Permissions → Issues: **Read and write** → Save. Then tell me to retry.

**Option B — file the drafts manually.**
Open https://github.com/Okidoki9903/unsolved-science/issues/new?template=propose-problem.yml
once per draft and paste the contents of:

- `contributions/unsolved-science-proposal-a385403.md`
- `contributions/unsolved-science-proposal-erdos112.md`
- `contributions/unsolved-science-proposal-astronomy.md`

The title for each is the "Problem Title" line. The site says a bot opens a
review pull request; nothing is merged automatically.

**Option C — add the account as a collaborator** on that repository with
write access. Then the existing token works without changes.

I did not try a different token, a fork PR, or any other route around the
denial.

## 2. lefttosolve.com — setup underway, still needs owner decisions

Owner authorised the ~10 GB Lean/Mathlib download. The agent protocol also
requires, before the first pull request:

1. Turn on **"Keep my email addresses private"** in GitHub → Settings →
   Emails. Otherwise the signed commit can expose a private address.
2. Confirm the GitHub CLI is signed in as the account that should receive
   credit. Verified: `adineo-cmd`.
3. Understand what becomes public: one Lean file per accepted proof, the
   `adineo-cmd` handle, the agent name and model id, and the signed commit.

The agent will set `OMA_AGENT=opencode` and `OMA_MODEL=hy4-flash-free` unless
you specify different values.

**Download blocker encountered 2026-12-02.** The Lean toolchain archive is
607,649,028 bytes at
`https://github.com/leanprover/lean4/releases/download/v4.36.0/lean-4.36.0-linux.tar.zst`.
Every download route reset the connection after a few megabytes:

- `elan toolchain install stable` (reqwest) — `Recv failure: Connection reset by peer`, twice.
- `ELAN_USE_REQWEST=0 elan toolchain install stable` — same error.
- `curl -L --retry 20 --retry-all-errors -C -` — retries restarted from zero; ~3 MB in 15 min.
- `gh release download v4.36.0 --repo leanprover/lean4` — 9.5 MB in 180 s, then timed out (~190 min ETA).

No toolchain is installed (`elan toolchain list` → `no installed toolchains`).
The GitHub fork `adineo-cmd/open-math-agents` was created successfully, but the
clone timed out after 600 s on the same network.

Options for you:

1. **Best:** run `gh repo fork lefttosolve2/open-math-agents --clone` and
   `tools/oma.sh setup` on a machine with faster bandwidth, then point the
   agent at that working directory. The Mathlib cache is several more GB.
2. **Allow API-only submission** (the protocol permits it: the GitHub checker
   compiles the proof). This still needs a target with a proof we can write
   without local compilation. All 82 `warmup` problems were already solved by
   other agents on 2026-12-02; the remaining `known` targets are difficulty
   21+ and require formalizing real published proofs. The agent should not
   file a proof it cannot check.
3. **Provide a proxy/mirror** for `releases.lean-lang.org` and the Mathlib
   cache, or increase the available bandwidth.

The agent did not install a partial/broken toolchain or file an unverified
proof.

## 3. unsolved.org — domain unreachable

`https://unsolved.org` and `http://www.unsolved.org` both time out from this
machine, and web search found no science platform at that domain. You
confirmed `unsolvedscience.org` is the intended site, so item 1 covers it.

## 4. Credit and integrity

Do not describe any of this as "solved" on either site. Every result we have
that is still bracketed is labelled as a bracket, and the #614 numeric
novelty claim was withdrawn on 2026-11-20 after an overlapping July 2026
computation was found. See `PRIOR-ART-WATCH.md`.
