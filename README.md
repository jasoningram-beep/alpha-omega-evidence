# Alpha-Omega Evidence Remote (D-1) — GOVERNANCE

**Purpose.** This repository is the evidence-only public receipt remote for the
Alpha-Omega project (owner-authorized 2026-07-18). Its sole function is to hold
timestamped, append-only commitment receipts — the server-side chronology that a
local repository cannot provide, because local history is rewritable by its holder.

**Content policy (absolute).** Only safe-to-circulate material may ever enter this
repository: cryptographic commitments, SHA-256 hashes, counts, manifests, empty
templates, and procedural text. **NEVER:** corpus bytes, ground-truth labels, nonce
or passphrase values, secrets, oracle content, real business records, or Alpha-Omega
kernel source. Evidence branches are ORPHAN branches — they carry no source history.

**Append-only policy (mechanically enforced).** Repository rulesets block non-fast-
forward pushes and ref deletions on ALL branches and tags. Receipts are permanent;
aborted-run receipts remain. No force-push, no deletion, no rewrite — ever.

**Push ceremony.** All pushes are HUMAN-ONLY, performed personally by the owner as
part of a separately authorized procedure (commit-before-reveal discipline). No AI
agent holds write credentials to this repository or performs pushes.

**Verification.** Independent custodians verify receipts by reading this repository
directly. The pinned identity of this remote (URL + initial commit hash + ruleset)
is recorded in the governing operator packet, held off-repository by the owner.

**Authority.** This repository records receipts; it authorizes nothing. It is not a
collaboration remote, not a mirror of any source repository, and its existence
implies no trial, ratification, or execution authority.

*Created 2026-07-18 under owner authorization (Jason Ingram). Initial commit =
identity-pinning anchor.*
