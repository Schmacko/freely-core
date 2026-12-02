# FREELY engineering update — 2 December 2026, 13:15 UTC

## Executive status

- Weighted estimated project completion: **69.05%**, unchanged from 1 December.
- No PR merged during this run.
- Two reversible fixes committed:
  - PR #32: add the transaction-relay/RBF functional test to the focused core-chain workflow's path filter and execution steps.
  - PR #28: correct the production-readiness validator's Git executable bit from 100644 to 100755, resolving the exact lint failure found in its previous CI log.
- The PR #32 current-head build/test matrix is still running. PR #28 current-head full CI and its focused validator workflow are queued.
- Production startup remains fail-closed. No public network, deployment, mining or production identity activation occurred.

## Repository references

| Repository/reference | Exact head |
|---|---|
| `Schmacko/freely-core` default `main` | `710c05b84f7551d00b1316eedb6d11ca077e7f1f` |
| `Schmacko/freely-core` coordination branch `m1-consensus-design` | `280a992dac11238472444bcf7f4a41dc5970d3ee` |
| `Schmacko/freely-bitcoin-core.` default `master` | `498b598cf27317b7306a859ce82b0571a0f9e348` |
| `freely/upstream-v32.1` integration base | `40fda3525a323098e76b36a9f33a05a0b02f21e3` |

The integration branch is not default `master`. PR #1 and PR #23 were merged into this integration lineage, not into `master`. Coordination PR #2 is open and 58 commits ahead, 0 behind `main`.

## Work completed

### PR #32 — isolated offline and loopback private node

- Branch: `freely/private-network-integration-20261201`
- Current head: `cd28bc4f530375d66c3932d8164e2a83e070511d`
- Base: `freely/upstream-v32.1` at `40fda3525a323098e76b36a9f33a05a0b02f21e3`
- Comparison: 19 commits ahead, 0 behind; 32 files changed.
- Commit `cd28bc4f530375d66c3932d8164e2a83e070511d` updates `.github/workflows/freely-core-chain-tests.yml` to trigger when `feature_freely_tx_relay.py` changes and to execute that relay/RBF regression test explicitly.
- PR body updated with exact head, workflow evidence and safety gates.

Previous head `ad21f97bc1e955025877831bd55251006b5f8b02`:
- Core-chain workflow 46754398273: success.
- Private-node security 46754398427: success.
- M1 consensus 46754398408: success.
- Offline wallet 46754398422: success.
- Full CI 46754398406: 27/29 success; macOS native and macOS native-fuzz cancelled.

Current head `cd28bc4f530375d66c3932d8164e2a83e070511d`:
- M1 consensus 46890334233: build in progress.
- Core-chain plumbing 46890334266: build in progress; the new peer-relay/RBF test step is pending.
- Private-node security 46890334395: build in progress.
- Offline wallet 46890334300: build in progress.
- Full CI 46890334236: 1 successful lint job; remaining jobs in progress or queued (25 jobs were listed in the latest snapshot).
- No current-head C++ or functional-test pass is claimed yet.

### PR #28 — production-readiness evidence validator

- Branch: `freely/production-readiness-evidence-validator-20261129`
- Current head: `be492a4b21a97b37f221c4ee2299613a58931b46`
- Base: `master` at `498b598cf27317b7306a859ce82b0571a0f9e348`
- Comparison: 8 commits ahead, 0 behind; 4 files changed.
- Commit `be492a4b21a97b37f221c4ee2299613a58931b46` changes only the Git tree mode of `contrib/freely/check_production_readiness.py` from 100644 to 100755. The validator contents are unchanged.
- Verified tree entry: mode 100755.
- Previous full CI 46276812841: 20 successful, 7 failed. The lint log explicitly required executable mode 100755; this issue is fixed in the current head.
- Previous focused evidence-validator workflow 46276812908: success.
- New exact-head evidence-validator workflow 46891019637: queued.
- New exact-head full CI 46891019692: 25 jobs queued.
- Remaining known `master`-baseline blockers from the prior run: Windows checkout path contains the repository's trailing period; CMake 4.5 `non-target-directive` diagnostics break ancestor replay/macOS jobs. These are not treated as passes.

### Additional CI retries

Accepted GitHub Actions retries:
- PR #5 MSan/fuzz job 142691356940. Its prior failure was infrastructure: Ubuntu package mirrors timed out and `curl` could not be installed.
- PR #4 fuzzer/address/undefined/integer job 142691303689, previously cancelled.
- PR #10 ancestor-replay job 142691390397, previously cancelled.
- PR #21 macOS native-fuzz job 139230368345, previously cancelled.
- PR #21 macOS native job 139230370463 was already running; GitHub rejected a duplicate retry with 403.

No retry is counted as a pass until its new job completes successfully.

## Open PRs and branch estimates

Estimates are work-scope estimates, not build or release readiness.

| PR | Branch | Exact head | Estimate | Latest evidence |
|---:|---|---|---:|---|
| freely-core #2 | `m1-consensus-design` | `280a992dac11238472444bcf7f4a41dc5970d3ee` | 85% | Design/coordination; 58 ahead, 0 behind main |
| #4 | `freely/pow-difficulty-audit` | `e0c3522419bf7905dd802f350d8270660ae4e82d` | 90% | Full CI 28 success, 1 cancelled; retry accepted |
| #5 | `freely/retarget-policy` | `f5ad94f7bdb177968fba20ccdf022d751bca879c` | 95% | Full CI 28 success, 1 infra failure; retry accepted |
| #6 | `freely/retarget-test-vectors` | `00c6afec352aa1c3460432a28404391b48cce6d7` | 90% | Full CI 26 success, 1 ancestor-replay failure, 2 cancelled; focused M1/retarget pass |
| #8 | `freely/core-chain-implementation` | `2707d09686003dcc1eb78d9644fd853a0a388dae` | 75% | Full CI 7 success, 22 failure; superseded by #32 |
| #10 | `freely/network-safety-preflight` | `e92a5306c791e6029ab49f2f53d1acf8c577aef4` | 75% | Full CI 28 success, ancestor replay cancelled; retry accepted; focused preflight pass |
| #11 | `freely/wallet-node-readiness` | `86aeb0676c3bfd81fb896177cf3baedf0a558cad` | 70% | Full CI 28 success, ancestor replay skipped; 1 ahead, 10 behind base |
| #12 | `freely/reconciled-docs` | `cd47630fb268082cb450bc996a72983c3bc6dc4b` | 95% | Full CI 29/29 success; focused spec pass |
| #17 | `freely/genesis-and-network-code` | `8a567e0f11a3405d62f52b4b3a7c89869f1d5ec3` | 85% | Full CI 28 success, ancestor replay skipped; 1 ahead, 10 behind base |
| #18 | `freely/genesis-miner-implementation` | `8e81ea9fbf9c0b079bad1d14e8383cd36a4912b5` | 95% | Full CI 29/29 success; depends on #17 |
| #21 | `freely/private-node-startup` | `8423e716103ca6e64373f97e4763e8c62f447d71` | 89% | Full CI 26 success, 2 cancelled, ancestor replay skipped; retries accepted |
| #24 | `freely/private-node-integration-20261124` | `56a0012480c5014c9cd77f764bb6f53c80bcccef` | 85% | Full CI 26 success, 1 ancestor failure, 2 cancelled; superseded |
| #28 | `freely/production-readiness-evidence-validator-20261129` | `be492a4b21a97b37f221c4ee2299613a58931b46` | 85% | New full CI and focused validator queued |

PR #8 and #24 remain open for audit traceability but are superseded by #32. PR #21 is an older alternative lineage and is retained in the active-branch mean for continuity. PRs #22, #25, #26, #27 and #30 are closed unmerged; PR #32 is the current integration candidate. PR #23 is merged into the integration branch. PR #1 is also merged into the integration lineage.

All 13 open implementation PRs reported mergeable status and no unresolved inline review threads or submitted review objects. Mergeable metadata does not override CI or dependency requirements.

## Dependency and integration assessment

- PR #32 is 19 ahead, 0 behind `freely/upstream-v32.1`.
- PR #17 and #11 are each 1 commit ahead and 10 behind their `freely/core-chain-implementation` base; both are divergent.
- PR #18 is 8 commits ahead of PR #17 and depends on it.
- PR #24 is 11 commits ahead of `freely/chainparams-reconciled-20261122`; it is superseded.
- PR #28 is 8 commits ahead of default `master`.
- PR #12 and #10 are independent of the PR #17/#11 selector divergence.
- PR #6's ancestor replay fails on a retarget-vector commit conflict; focused final-head retarget tests passed. It needs a clean snapshot/replay solution, not a blind retry.
- PR #5's sole full-CI failure was an apt mirror timeout, not a source/test failure; retry accepted.

No inline review threads or submitted reviews were returned for any of the 13 open implementation PRs. No merge conflicts were reported by PR metadata.

## Completion metrics

Phase weights: foundation 5%, consensus specification 15%, network architecture 10%, core implementation 25%, testing 15%, wallet/node readiness 10%, mining 5%, security 10%, testnet 5%, production readiness 5%.

| Phase | Estimate | Weight |
|---|---:|---:|
| Foundation | 100% | 5% |
| Consensus specification | 92% | 15% |
| Network architecture | 88% | 10% |
| Core implementation | 66% | 25% |
| Testing | 53% | 15% |
| Wallet/node readiness | 45% | 10% |
| Mining | 90% | 5% |
| Security | 75% | 10% |
| Testnet | 10% | 5% |
| Production readiness | 0% | 5% |
| **Weighted total** | **69.05%** | **100%** |

- Active scored PR-branch mean: **86.8% across 12 branches**.
- All scored feature-branch mean: **approximately 91.0% across 29 branches**. This is a carry-forward adjustment from the prior 90.4% (29) estimate, replacing closed PR #30's 70% score with PR #32's 88% score.
- Raw implementation repository inventory: **51 `freely/*` refs**, of which 29 have tracked estimates and 22 are retained/snapshot or otherwise unscored. The 22 unscored refs are excluded; an average over all 51 would require inventing scores.
- Active-mean denominator decreased from 16 to 12 because PRs #22, #25, #26, #27 and #30 closed unmerged; PR #32 was added. Superseded #8 and #24 remain excluded, and #21 remains included for continuity.

The 70% weighted project milestone has not been reached. No completion increase is claimed from workflow-only or unvalidated changes.

## Safety and merge status

- Candidate genesis nonce/hash remain non-final identity candidates.
- Production startup remains fail-closed; explicit offline or loopback-private mode is required for FREELY development operation.
- No DNS seeds, public listener, public testnet/mainnet launch, deployment, mining deployment or paid infrastructure is enabled.
- No PR was merged this run. PR #32 and #28 have pending current-head workflows. #12 and #18 have green historical full matrices, but #18 depends on divergent #17. Other PRs have failures, cancellations or skipped ancestor replay.
- FREELY remains an independent SHA-256d UTXO chain; no Bitcoin hashpower or security inheritance is assumed.

## Next actions

1. Complete PR #32's exact-head full CI and four focused workflows; inspect the new peer-relay/RBF step and ancestor replay.
2. Complete PR #28's focused evidence validator and full CI; verify the executable-mode lint fix, then address only confirmed remaining failures.
3. Review accepted retries for #4, #5, #10 and #21.
4. Reconcile PR #17 and #11 against the current selector/integration branch without losing their unique changes.
5. Revalidate #18 after #17; keep #24 and #8 out of the integration path.
6. Reconcile PR #6 ancestor replay through a clean snapshot if needed; do not retry its deterministic merge conflict.
7. Keep all production identity and launch gates closed pending explicit authorization.


## Post-report implementation update — 2 December 2026, 13:34 UTC

A further test-only commit was added to PR #32 after the report was first written:

- Commit/current head: `1a13c19558819d44d502589ba149d27add91f6b5`.
- Branch comparison: 20 commits ahead, 0 behind `freely/upstream-v32.1`.
- Added `invalid_chain_type_enum_is_rejected` to `src/test/chaintype_tests.cpp`. It verifies `ChainTypeToString`, `CreateBaseChainParams` and `CreateChainParams` throw `std::invalid_argument` for invalid enum values, including release-build behavior where assertions may be compiled out.
- PR #32 remains open draft and mergeable. Its previous `cd28bc4...` runs do not validate this new test.
- New exact-head workflows: M1 consensus 46892848307 (queued), core-chain 46892848327 (pending), offline wallet 46892848278 (pending), private-node security 46892848384 (pending), full CI 46892848415 (pending).
- No C++ or functional-test pass is claimed on the new exact head.
