# FREELY engineering update — 2 December 2026, 13:52 UTC

## Executive status

- Weighted project completion: **69.05%** (unchanged from the 13:15 snapshot).
- No PR merged during this run.
- Two engineering changes were delivered: a stronger chain-magic regression test on PR #32, and a new dedicated CI-portability PR #33.
- PR #32's new exact head has fresh M1, core-chain, wallet, security and full-CI workflows queued. PR #33's 25-job full matrix is queued. Neither new head has a test pass yet.
- Production startup remains fail-closed. No production genesis activation, public testnet/mainnet launch, DNS seeds, mining deployment, paid infrastructure, deployment or public network exposure occurred.

## Repository heads

| Repository/reference | Current head |
|---|---|
| freely-core default main | 710c05b84f7551d00b1316eedb6d11ca077e7f1f |
| freely-bitcoin-core. default master | 498b598cf27317b7306a859ce82b0571a0f9e348 |
| freely/upstream-v32.1 integration branch | 40fda3525a323098e76b36a9f33a05a0b02f21e3 |
| freely-core coordination branch before this report | 884c1daf047902110242191f806f76bc45225b62 |

The integration branch remains separate from the implementation repository's default master. PR #1 in the implementation repository merged into the integration lineage, not into master. PR #1 in freely-core is merged into main.

## Work completed

### PR #32 — bind the magic lookup test to actual candidate parameters

- Current branch: freely/private-network-integration-20261201.
- New commit: 652b38f9378e22cd6dd14f53d18887d25dbd3f7e.
- New exact head: 652b38f9378e22cd6dd14f53d18887d25dbd3f7e.
- Branch comparison: 21 commits ahead, 0 behind freely/upstream-v32.1.
- Changed src/test/chaintype_tests.cpp so the test obtains MessageStart() from CChainParams::FreelyCandidate() and passes those bytes to GetNetworkForMagic().
- This catches drift between the candidate's actual message-start bytes and the lookup registration. The previous test used a duplicated literal and could pass even if the candidate parameters diverged.
- No consensus value, genesis candidate, startup policy or production activation changed.

Fresh exact-head runs:
- M1 consensus: 46895839539 — queued.
- Core-chain plumbing: 46895839411 — queued.
- Offline wallet: 46895840041 — queued.
- Private-node security: 46895839558 — queued.
- Full CI: 46895839388 — queued.

The previous head 1a13c19558819d44d502589ba149d27add91f6b5 added invalid-enum regression coverage. Its runs do not validate the subsequent magic-lookup test change. No C++ or functional pass is claimed on 652b38f.

### PR #33 — CMake 4.5 and Windows checkout portability

- New draft PR: https://github.com/Schmacko/freely-bitcoin-core./pull/33
- Branch: freely/ci-portability-master-20261202.
- Exact head: 4a42b9e5b16960bcc56413b40a35b4a702b4a043.
- Base: master at 498b598cf27317b7306a859ce82b0571a0f9e348.
- Branch comparison: 2 commits ahead, 0 behind.
- Five files changed; two commits; 104 additions and 11 deletions.

The change:
1. Retains -Werror=dev, but on CMake 4.5+ downgrades only the new non-target-directive diagnostic to non-fatal in POSIX CI configuration, Windows native configuration and ancestor replay.
2. Copies the PR-head ancestor-test helper to the runner temporary directory before replay, so intermediate commits use the same CMake 4.5 compatibility flags.
3. Replaces default Windows checkout paths ending in the repository's trailing period with a fetch into $RUNNER_TEMP/freely-repo for Windows native and cross-built Windows test jobs.
4. Calculates the Windows vcpkg cache keys inside that checkout directory and downloads cross-built executables there.

This is CI-only: no consensus, chain parameters, genesis, wallet, P2P, startup authorization or production identity changed.

Exact-head full CI 46895358609 has 25 jobs queued. No pass is claimed. The complete diff was inspected; PR #33 is mergeable and has no inline review threads. It must remain draft until all required checks pass.

### PR #28 — production evidence validator CI diagnosis

Exact head be492a4b21a97b37f221c4ee2299613a58931b46.

- Focused evidence validator 46891019637 passed.
- Full CI 46891019692: lint passed; both Windows native jobs failed at checkout; ancestor replay failed during CMake configuration; other jobs were queued or in progress at inspection.
- Windows logs confirm the default path D:\a\freely-bitcoin-core.\freely-bitcoin-core. cannot be created because the final path component ends in a period.
- Ancestor replay fails on CMake 4.5's non-target-directive diagnostic under -Werror=dev.
- PR #33 is the independent portability fix for these shared CI failures on master. After #33 is merged, PR #28 must be rerun on its exact head. Its focused validator pass does not override the failed full matrix.

The evidence validator still checks only the ledger's internal structure and declared fields. It does not remotely verify a GitHub run, commit, or log. The default ledger remains 0/9 gates passed; it is not production-readiness evidence or launch authorization.

### PR #6 — retarget vectors and ancestor replay

Exact head 00c6afec352aa1c3460432a28404391b48cce6d7; 5 commits ahead, 0 behind the current integration branch.

- Full CI 46151958684 failed the ancestor-replay job.
- Focused M1 workflow 46151958664 passed.
- Focused retarget workflow 46151958757 passed.
- The ancestor log shows the first retarget commit c639e73 conflicts in .github/ci-test-each-commit-exec.py, .github/workflows/ci.yml and ci/test/03_test_script.sh because the merged CMake compatibility change overlaps those historical edits.
- This is a commit-history/replay conflict, not a failed retarget-vector assertion.
- Do not merge. A clean snapshot branch on the current integration base is the safe repair; preserve the final retarget vectors and tests, then run a fresh exact-head full matrix.

## Active open PR branches

Percentages are estimated work completion, not CI or release readiness. PR #8 and #24 remain open for audit traceability but are superseded by the consolidated PR #32 and excluded from the active scored mean.

| PR | Branch | Exact head | Estimate | State / role |
|---:|---|---|---:|---|
| freely-core #2 | m1-consensus-design | 884c1daf047902110242191f806f76bc45225b62 | 85% | Open draft; coordination |
| #4 | freely/pow-difficulty-audit | e0c3522419bf7905dd802f350d8270660ae4e82d | 90% | Open draft |
| #5 | freely/retarget-policy | f5ad94f7bdb177968fba20ccdf022d751bca879c | 95% | Open draft |
| #6 | freely/retarget-test-vectors | 00c6afec352aa1c3460432a28404391b48cce6d7 | 90% | Open draft; replay conflict |
| #8 | freely/core-chain-implementation | 2707d09686003dcc1eb78d9644fd853a0a388dae | 75% | Open, superseded |
| #10 | freely/network-safety-preflight | e92a5306c791e6029ab49f2f53d1acf8c577aef4 | 75% | Open draft |
| #11 | freely/wallet-node-readiness | 86aeb0676c3bfd81fb896177cf3baedf0a558cad | 70% | Open draft; older selector lineage |
| #12 | freely/reconciled-docs | cd47630fb268082cb450bc996a72983c3bc6dc4b | 95% | Open draft |
| #17 | freely/genesis-and-network-code | 8a567e0f11a3405d62f52b4b3a7c89869f1d5ec3 | 85% | Open draft; older selector lineage |
| #18 | freely/genesis-miner-implementation | 8e81ea9fbf9c0b079bad1d14e8383cd36a4912b5 | 95% | Open draft; depends on #17 |
| #21 | freely/private-node-startup | 8423e716103ca6e64373f97e4763e8c62f447d71 | 89% | Open draft; older alternative |
| #24 | freely/private-node-integration-20261124 | 56a0012480c5014c9cd77f764bb6f53c80bcccef | 85% | Open, superseded |
| #28 | freely/production-readiness-evidence-validator-20261129 | be492a4b21a97b37f221c4ee2299613a58931b46 | 85% | Open draft |
| #32 | freely/private-network-integration-20261201 | 652b38f9378e22cd6dd14f53d18887d25dbd3f7e | 88% | Open draft; consolidated candidate integration |
| #33 | freely/ci-portability-master-20261202 | 4a42b9e5b16960bcc56413b40a35b4a702b4a043 | 90% | Open draft; CI portability |

PR #23 is merged into freely/upstream-v32.1. PR #1 in the implementation repository is merged into that integration lineage. PRs #22, #25, #26, #27, #29, #30 and #31 are closed unmerged. PR #8 and #24 remain open but superseded. PR #21 is retained for audit comparison.

## CI and test evidence

| PR | Latest exact-head evidence | Assessment |
|---:|---|---|
| #32 | 5 workflows queued on 652b38f | No new-head pass |
| #33 | Full CI 46895358609, 25 queued | No pass |
| #28 | Validator 46891019637 success; full CI 46891019692 has 3 confirmed failures | Blocked |
| #6 | Full CI 46151958684 ancestor failure; M1 and retarget focused workflows pass | Blocked |
| #10 | Focused preflight 46269911688 passed; full CI 46269911387 in progress | Incomplete |
| #21 | Candidate, wallet and security focused workflows passed; full CI 45428003881 has macOS cancellation and skipped ancestor replay | Incomplete |
| #4 | Full CI 46273003079 in progress | Incomplete |
| #5 | Full CI 46273006186 queued | Incomplete |
| #12 | Previous exact-head full matrix 29/29 | Passed on its recorded head; verify again before merge |
| #18 | Previous exact-head full matrix 29/29 | Passed on its recorded head; depends on #17 |
| #17 | 28 successful, ancestor replay skipped on recorded head | Strict full pass incomplete |
| #11 | 28 successful, ancestor replay skipped on recorded head | Strict full pass incomplete |
| #8 | Historical full CI 7 success, 22 failure | Superseded |

Queued, in-progress, skipped, cancelled, failed and infrastructure-failed jobs are not passes. No PR was merged this run. The current #32 and #33 runs are new-head validation, not release readiness.

## Reviews and merge conflicts

- Reviewed open implementation PRs #4–#12, #17–#18, #21, #24, #28, #32 and #33 for inline review threads; no review threads or submitted reviews were returned.
- GitHub currently reports the inspected open PRs as mergeable. This does not satisfy the CI or dependency gate.
- PR #6 has an ancestor-replay conflict in CI files, despite the branch itself comparing cleanly against the current integration base.
- PR #28's failures are CI portability failures, not an unresolved merge conflict.
- PR #32 is 21 commits ahead and 0 behind the integration branch; PR #33 is 2 ahead and 0 behind master.

## Completion metrics

Established phase weights:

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

- Active scored branch mean: **87.1% across 13 branches**, including coordination PR #2 and the current implementation candidates, excluding superseded #8 and #24. The 13:15 baseline was 86.8% across 12; PR #33 adds one scored branch at 90%.
- All scored feature-branch mean: **90.4% across 30 branches**, up from 90.4% across 29; PR #33 adds one scored branch.
- Raw implementation repository inventory: **52 FREELY-named refs**, 30 scored and 22 unscored, versus 51 refs, 29 scored and 22 unscored at 13:15. One new scored CI branch was added.
- The active-branch denominator is deliberately different from the raw-ref inventory: retained snapshots and superseded open PRs are not counted in the active scored mean.

The 70% milestone has not been reached. The estimate remains 69.05% because the new PR #32 regression test and PR #33 CI portability change have not yet passed exact-head CI.

## Safety and merge decision

No merge was performed. PR #33 is a possible independent CI-only merge candidate after a complete exact-head 29/29 matrix and final compatibility review. PR #32 remains unmerged until all current focused workflows and full CI pass and the complete dependency/diff review is complete.

FREELY remains an independent SHA-256d UTXO proof-of-work chain. Approved monetary policy remains 8 decimals, 50 FLY initial subsidy, 210,000-block halving, 600-second target spacing and 2,016-block retarget interval. No premine, founder allocation or ICO. Scheduled issuance remains 20,999,999.9769 FLY. No inherited Bitcoin hashpower or security is assumed.

Normal FREELY startup remains fail-closed. The genesis nonce/hash remain a candidate, not final production identity approval. No DNS seeds, public listener, public testnet/mainnet launch, mining deployment, deployment or public exposure was enabled.

## Next actions

1. Complete PR #33 exact-head full CI; inspect Windows native, Windows cross-built tests and ancestor replay.
2. Complete PR #32 exact-head M1, core-chain, offline-wallet, private-node-security and full-CI runs.
3. Once PR #33 passes every required check and the complete diff remains clean, consider its independent CI-only merge; then rerun PR #28.
4. Create a clean PR #6 snapshot on the current integration base to eliminate the historical CI-file replay conflict while preserving retarget vectors.
5. Reconcile or retire the older #8/#11/#17/#18/#21/#24 branches against the consolidated PR #32 candidate before integration.
6. Revalidate #4, #5, #10 and #12 on their latest exact heads.

No owner decision is required for these engineering tasks. Production genesis identity approval and any launch authorization remain separate explicit gates.
