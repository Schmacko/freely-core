# FREELY engineering update — 29 November 2026, 13:45 UTC

## Executive summary

This run delivered two small CI/engineering corrections and refreshed implementation evidence:

1. **PR #27**: repaired the focused core-chain workflow. The CTest regex now has its closing quote and end anchor, and the duplicate fail-closed startup-test step was removed.
   - Commit: `135e921427e2d845cabeef6abaf37ce38ad55df2`
   - New full CI `46269502792`: 1 successful, 10 in progress, 16 queued at the latest poll; ancestor replay remains in progress.
   - Focused consensus `46269502877` and core-chain plumbing `46269502801` both passed on this exact head. The logs confirm builds of `bitcoind`, `bitcoin-cli` and `test_bitcoin`; 7 chain-type tests and 1 genesis coinbase/Merkle test passed; `pow_tests` and `validation_tests` passed 2/2; the fail-closed startup functional test passed 1/1.

2. **PR #10**: restored executable modes on three upstream CI helper files. Full-tree comparison showed the blob contents were unchanged from integration; only the modes had been lost.
   - Commit: `e92a5306c791e6029ab49f2f53d1acf8c577aef4`
   - Restored mode `100755` on `.github/ci-test-each-commit-exec.py`, `.github/ci-windows.py` and `ci/test/03_test_script.sh`.
   - New full CI `46269911387`: 1 successful, 4 in progress, 22 queued; focused preflight `46269911688` queued. No new-head pass claimed.

PR #26 now has a verified full 29/29 CI pass on exact head `a3a3042b2bbe7d33ff6f67004175dbe9a75f171b`. This validates the monetary-policy and first-block-template tests added there, but does not remove its dependency on PR #25's incomplete matrix.

No PR was merged in this run.

## Repository heads

| Repository/ref | Head |
|---|---|
| `Schmacko/freely-core` default `main` | `710c05b84f7551d00b1316eedb6d11ca077e7f1f` |
| `Schmacko/freely-bitcoin-core.` default `master` | `498b598cf27317b7306a859ce82b0571a0f9e348` |
| Dedicated v32.1 integration `freely/upstream-v32.1` | `40fda3525a323098e76b36a9f33a05a0b02f21e3` |
| Coordination PR #2 head before this report | `ccfff1baa46d36b8a5d1030089eb6d99c80f79e1` |

The implementation repository currently has 46 matching `freely/*` branch refs. The coordination branch `m1-consensus-design` is tracked separately in `freely-core`.

## Open PR branches and estimates

Estimates are work-scope estimates, not CI or release-readiness scores. PR #8 and #24 are retained as superseded audit branches; #21 is an older alternative lineage.

| PR | Branch | Exact head | Estimate | State |
|---:|---|---|---:|---|
| freely-core #2 | `m1-consensus-design` | `ccfff1baa46d36b8a5d1030089eb6d99c80f79e1` | 85% | Open draft; documentation/design |
| #4 | `freely/pow-difficulty-audit` | `8576438636fd79749a7048c55430d485e9a192d7` | 90% | Open draft |
| #5 | `freely/retarget-policy` | `eaa64a77dd28cf4366a057acf6753f66d0406fd1` | 95% | Open draft |
| #6 | `freely/retarget-test-vectors` | `00c6afec352aa1c3460432a28404391b48cce6d7` | 90% | Open draft; ancestor conflict |
| #8 | `freely/core-chain-implementation` | `2707d09686003dcc1eb78d9644fd853a0a388dae` | 75% | Open draft; superseded by #27 |
| #10 | `freely/network-safety-preflight` | `e92a5306c791e6029ab49f2f53d1acf8c577aef4` | 75% | Open draft; fresh CI in progress |
| #11 | `freely/wallet-node-readiness` | `86aeb0676c3bfd81fb896177cf3baedf0a558cad` | 70% | Open draft; old #8 base |
| #12 | `freely/reconciled-docs` | `3a3af58b5cc2b4508913303d9904368459e37ae1` | 95% | Open draft |
| #17 | `freely/genesis-and-network-code` | `8a567e0f11a3405d62f52b4b3a7c89869f1d5ec3` | 85% | Open draft; old #8 base |
| #18 | `freely/genesis-miner-implementation` | `8e81ea9fbf9c0b079bad1d14e8383cd36a4912b5` | 95% | Open draft; depends on #17 |
| #21 | `freely/private-node-startup` | `8423e716103ca6e64373f97e4763e8c62f447d71` | 89% | Open draft; older alternative |
| #22 | `freely/chainparams-reconciled-20261122` | `87e494b444889ae5aacd6b35fdd2313ed115115e` | 92% | Open; depends on #17 |
| #24 | `freely/private-node-integration-20261124` | `56a0012480c5014c9cd77f764bb6f53c80bcccef` | 85% | Open draft; superseded by #25 |
| #25 | `freely/private-node-integration-squashed-20261126` | `e46167bc48b2037fe8e368e7c64ce2ec5bdbb830` | 85% | Open draft; one cancelled CI job |
| #26 | `freely/issuance-consensus-binding-20261126` | `a3a3042b2bbe7d33ff6f67004175dbe9a75f171b` | 90% | Open draft; full CI passed |
| #27 | `freely/core-chain-implementation-reconciled-20261129` | `135e921427e2d845cabeef6abaf37ce38ad55df2` | 82% | Open draft; focused C++/functional checks passed; full CI pending |

## CI and test evidence

| PR | Exact-head result | Strict assessment |
|---:|---|---|
| #27 | Full CI `46269502792`: 1 success, 10 in progress, 16 queued; focused consensus and core-chain workflows passed | Focused C++ build/tests and startup functional test passed; full matrix pending |
| #10 | Full CI `46269911387`: 1 success, 4 in progress, 22 queued; focused preflight queued | Pending; no new-head pass yet |
| #26 | Full CI `46150590448`: 29/29 success | Pass |
| #25 | Full CI `45832040012`: 28 success, 1 cancelled; focused security and offline-wallet workflows passed | Incomplete |
| #22 | Full CI `45413263894`: 29/29; focused core-chain `45413263918` passed | Pass, but depends on #17 |
| #18 | Full CI `45204040649`: 29/29; focused genesis verification `45204041280` passed | Pass, but depends on #17 |
| #4 | Full CI `46151185805`: 29/29 | Pass; documentation only |
| #5 | Full CI `46151193651`: 29/29 | Pass; documentation only |
| #12 | Full CI `46152253184`: 29/29; focused specification `46152253220` passed | Pass; documentation/specification only |
| #6 | Full CI `46151958684`: 26 success, 1 failed, 2 cancelled; focused M1 and retarget workflows passed | Blocked by ancestor conflict in `ci/test/03_test_script.sh` |
| #11 | Full CI `45028317116`: 28 success, ancestor replay skipped; focused wallet/node passed | Not a strict full-matrix pass |
| #17 | Full CI `45028325268`: 28 success, ancestor replay skipped; focused core-chain passed | Not a strict full-matrix pass |
| #8 | Full CI `46268895927`: 18 failed; ancestor replay conflicts in three CI helper files; lint reports three mode failures | Failed; superseded by #27 |

The PR #8 branch tree has three helper files at mode `100644` while the integration base has `100755`. Its ancestor-replay job also conflicts in `.github/ci-test-each-commit-exec.py`, `.github/workflows/ci.yml` and `ci/test/03_test_script.sh`. PR #27 is a two-commit snapshot directly based on integration, avoiding the duplicated CI-helper history.

## Review and dependency state

No unresolved inline review threads were returned for the inspected open PRs. GitHub reports the inspected open PRs as mergeable; this is not equivalent to CI readiness.

The intended integration chain remains:

`#8/#27 → #17 → #22 → #25 → #26`

PR #27 is the replacement selector candidate; #17 and #11 still target the older #8 branch and need reconciliation after #27 passes. PR #18 depends on #17. PR #6 has an ancestor replay content conflict. PR #25 has one cancelled MSan/fuzz job. PR #10 requires its new full and focused workflows to complete.

## Completion metrics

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
| **Weighted overall estimate** | **69.05%** | **100%** |

The testing estimate moved from 51% to 52% because PR #26's exact-head full CI completed 29/29, validating its new C++ monetary-policy assertions and functional first-block-template checks. This is not a claim that the full integrated node is production-ready.

- Active-branch average: **87.0% across 14 scored branches**, versus 86.1% across 14 previously. PR #27 replaces #8 in this active-candidate mean; superseded #8 and #24 are excluded, while legacy alternative #21 remains included.
- All scored feature-branch average: **approximately 91.3% across 27 branches**, versus 91.4% across 26. The denominator increases by one for PR #27; the #26 estimate also rises from 85% to 90% after its exact-head CI pass. The all-branch average includes historical/superseded scored branches.
- These averages describe estimated work, not test results.

## Merge and release decision

No PR was merged this run. PR #27 and #10 have pending new-head CI; #8 has failed CI; #6 has an ancestor conflict and cancellations; #11/#17 have skipped ancestor replay; #25 has a cancelled job; #18/#22 remain dependency-blocked. No candidate satisfies all conditional merge requirements.

Normal FREELY startup remains fail-closed. No production genesis activation, public testnet/mainnet launch, DNS seeds, public mining, deployment, paid infrastructure or public network exposure occurred. No Bitcoin hashpower/security inheritance is implied.

## Next actions

1. Complete PR #27's full CI, ancestor replay, focused Boost.Test and startup functional checks.
2. Complete PR #10's full CI and focused preflight after the executable-mode repair.
3. Reconcile PR #17 and #11 onto the validated #27 selector base; then revalidate #18 and #22.
4. Re-run the cancelled PR #25 MSan/fuzz job.
5. Repair PR #6's ancestor replay history without changing retarget test semantics.
6. Revalidate #8 only if PR #27 fails; otherwise close it after replacement validation is complete.
7. Keep production startup fail-closed until final genesis nonce/hash identity sign-off and separate launch approval.


### Focused validation addendum — 29 November 2026, 14:05 UTC

The two focused PR #27 workflows have completed successfully on exact head `135e921427e2d845cabeef6abaf37ce38ad55df2`. The core-chain job built `bitcoind`, `bitcoin-cli` and `test_bitcoin`; all seven chain-type tests, the genesis coinbase/Merkle test, `pow_tests` and `validation_tests` passed, and `feature_freely_startup.py` passed 1/1. The M1 consensus job independently built `test_bitcoin` and passed its PoW/validation CTest suites 2/2. Full CI run `46269502792` remains 1 successful, 10 in progress and 16 queued, with ancestor replay in progress. This is focused exact-head validation, not a full-matrix pass.


### CI pulse — 29 November 2026, 14:08 UTC

PR #10 exact head `e92a5306c791e6029ab49f2f53d1acf8c577aef4`: full CI `46269911387` has 1 successful job, 6 in progress and 20 queued; no failures at this poll. Focused network preflight `46269911688` remains queued. PR #27 full CI `46269502792` remains 1 successful, 10 in progress and 16 queued, with no failures; both focused C++/functional workflows are passed as detailed above.
