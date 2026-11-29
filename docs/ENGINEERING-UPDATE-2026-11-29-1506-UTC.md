# FREELY engineering update — 29 November 2026, 15:06 UTC

## Executive result

Two engineering workstreams advanced during this run:

1. **PR #27** now has exact-head focused C++ and functional validation on 907effb8be44b092d41a162acce008c3570d153e. The full cross-platform CI matrix remains incomplete.
2. **PR #28** adds a fail-closed production-readiness evidence validator, a 0/9 NOT_STARTED ledger, malformed-input tests and a dedicated Python workflow. Its first full and focused workflow runs are queued; no pass is claimed.

No PR was merged in this run. No production consensus activation, genesis activation, public network launch, mining deployment or public exposure occurred.

## Repository heads

| Repository/reference | Branch | Exact head |
|---|---|---|
| Schmacko/freely-core default | main | 710c05b84f7551d00b1316eedb6d11ca077e7f1f |
| Schmacko/freely-bitcoin-core. default | master | 498b598cf27317b7306a859ce82b0571a0f9e348 |
| FREELY integration base | freely/upstream-v32.1 | 40fda3525a323098e76b36a9f33a05a0b02f21e3 |
| Coordination PR #2 | m1-consensus-design | current report/dashboard branch |

PR #1 and PR #23 are merged into the dedicated FREELY integration lineage, not into default master. The implementation repository's PR #2 is closed unmerged; the separate coordination-repository PR #2 remains open draft.

## Code delivered

### PR #27 — clean chain selector and fail-closed startup

[PR #27](https://github.com/Schmacko/freely-bitcoin-core./pull/27) head: 907effb8be44b092d41a162acce008c3570d153e; 4 commits ahead / 0 behind integration base.

Exact-head focused evidence:

- [M1 consensus tests, run 46272515343](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46272515343): success.
- [Core-chain plumbing, run 46272515391](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46272515391): success. Job log confirms test_bitcoin built; all 7 chaintype_tests cases passed; the genesis coinbase/Merkle test passed; pow_tests and validation_tests passed 2/2; feature_freely_startup.py passed 1/1.
- [Full CI, run 46272515586](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46272515586): 2 successful, 3 in progress and 22 queued at the latest job inspection; no failures reported. Ancestor replay remains queued.

The earlier PR #8 full-CI run [46268895927](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46268895927) has 18 failed jobs. Logs confirm ancestor-replay content conflicts in .github/ci-test-each-commit-exec.py, .github/workflows/ci.yml and ci/test/03_test_script.sh, plus an executable-mode failure (permission denied) for 03_test_script.sh. PR #27 is a clean snapshot from the current integration base and avoids replaying those duplicated helper/workflow changes. Keep PR #8 as historical dependency traceability; do not merge it.

### PR #28 — production evidence validator

[PR #28](https://github.com/Schmacko/freely-bitcoin-core./pull/28) head: 5b541058d7dbe3affe987b146bc38c0546905c2c; 7 commits ahead / 0 behind default master.

The default branch contained contrib/freely/test_check_production_readiness.py, but the validator module and its referenced production-readiness.json ledger were absent at that exact base. The new PR supplies:

- contrib/freely/check_production_readiness.py: standard-library-only schema/evidence validator.
- contrib/freely/production-readiness.json: nine gates G0–G8, all NOT_STARTED, no release-candidate SHA, no owner approvals and no launch authorization.
- contrib/freely/test_production_readiness_hardening.py: malformed-input regression tests for IDs, statuses, evidence types, boolean values, invalid URLs and final-gate protections.
- .github/workflows/freely-production-readiness.yml: Python 3.12 unit tests plus default-ledger validation.

Every PASS must record internally consistent evidence tied to the exact release-candidate SHA, named tests/reviewer/date and zero open findings. The validator checks URL shape and declared fields but does not remotely verify the GitHub run, its commit or logs; a reviewer must independently inspect the linked run. G0 requires explicit owner approvals. G8 requires independent-audit evidence and a separate launch-authorization flag. The validator does not change statuses or launch/deploy anything.

Initial exact-head runs are queued:
- [Full CI, 46276812841](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46276812841).
- [Evidence validator, 46276812908](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46276812908).

No PR #28 test result is claimed yet.

## Active PR branches and estimates

Estimates are branch-scope completion, not CI or release-readiness scores. PR #8 is superseded by #27 and PR #24 by #25; both remain open for traceability and are excluded from the active-branch mean.

| PR | Branch | Exact head | Estimate | Current role/state |
|---:|---|---|---:|---|
| freely-core #2 | m1-consensus-design | current report/dashboard branch | 85% | Open draft; coordination |
| #4 | freely/pow-difficulty-audit | e0c3522419bf7905dd802f350d8270660ae4e82d | 90% | Open draft; CI queued |
| #5 | freely/retarget-policy | f5ad94f7bdb177968fba20ccdf022d751bca879c | 95% | Open draft; CI queued |
| #6 | freely/retarget-test-vectors | 00c6afec352aa1c3460432a28404391b48cce6d7 | 90% | Open draft; focused tests pass, full CI failed |
| #8 | freely/core-chain-implementation | 2707d09686003dcc1eb78d9644fd853a0a388dae | 75% | Open draft; superseded legacy parent |
| #10 | freely/network-safety-preflight | e92a5306c791e6029ab49f2f53d1acf8c577aef4 | 75% | Open draft; focused pass, full CI queued |
| #11 | freely/wallet-node-readiness | 86aeb0676c3bfd81fb896177cf3baedf0a558cad | 70% | Open draft; rebase required |
| #12 | freely/reconciled-docs | cd47630fb268082cb450bc996a72983c3bc6dc4b | 95% | Open draft; focused spec pass, full CI queued |
| #17 | freely/genesis-and-network-code | 8a567e0f11a3405d62f52b4b3a7c89869f1d5ec3 | 85% | Open draft; rebase/port required |
| #18 | freely/genesis-miner-implementation | 8e81ea9fbf9c0b079bad1d14e8383cd36a4912b5 | 95% | Open draft; depends on #17 |
| #21 | freely/private-node-startup | 8423e716103ca6e64373f97e4763e8c62f447d71 | 89% | Open draft; older alternative |
| #22 | freely/chainparams-reconciled-20261122 | 87e494b444889ae5aacd6b35fdd2313ed115115e | 92% | Open, not draft; rebase/port required |
| #24 | freely/private-node-integration-20261124 | 56a0012480c5014c9cd77f764bb6f53c80bcccef | 85% | Open draft; superseded by #25 |
| #25 | freely/private-node-integration-squashed-20261126 | e46167bc48b2037fe8e368e7c64ce2ec5bdbb830 | 85% | Open draft; based on #22 |
| #26 | freely/issuance-consensus-binding-20261126 | a3a3042b2bbe7d33ff6f67004175dbe9a75f171b | 85% | Open draft; based on #25 |
| #27 | freely/core-chain-implementation-reconciled-20261129 | 907effb8be44b092d41a162acce008c3570d153e | 87% | Open draft; focused exact-head passes |
| #28 | freely/production-readiness-evidence-validator-20261129 | 5b541058d7dbe3affe987b146bc38c0546905c2c | 85% | Open draft; new validator, CI queued |

### Branch averages

- **Active scored PR-branch mean: 86.9% across 15 branches.** Includes coordination PR #2 and older alternative #21; excludes superseded PR #8 and PR #24.
- **All scored feature-branch mean: approximately 91.1% across 28 branches.** The denominator increased from 27 to 28 because PR #28 adds a new scored branch. The implementation repository now has 47 FREELY-named refs: 46 feature refs plus the pinned integration baseline; 18 retained/snapshot feature refs are unscored.
- Compared with the 14:31 snapshot: active mean 87.0%/14 → 86.9%/15; all-scored mean ~91.3%/27 → ~91.1%/28. The new branch estimate is 85%; it lowers the mean slightly.
- The weighted project estimate is unchanged at 69.05% because PR #28's new validator has not yet passed CI. No completion increase is inferred from unvalidated code.

## Exact CI and dependency status

| PR | Exact-head result | Strict assessment |
|---:|---|---|
| #27 | Focused M1 and core-chain passed; full CI 2 success, 3 running, 22 queued | Focused pass; full matrix incomplete |
| #28 | Full CI and validator workflow queued | No pass |
| #26 | Full CI [46150590448](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46150590448) 29/29 success | Passed on this head; dependency remains |
| #25 | Security [45832040167](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/45832040167) and wallet [45832039994](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/45832039994) passed; full CI [45832040012](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/45832040012) cancelled | Incomplete |
| #22 | Full CI [45413263894](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/45413263894) 29/29; focused core-chain passed | Passed historically; dependency stale |
| #18 | Full CI [45204040649](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/45204040649) 29/29; focused genesis verification passed | Passed historically; depends on #17 |
| #17 | Full CI [45028325268](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/45028325268) 28/29, ancestor replay skipped; focused passed | Not full pass |
| #11 | Full CI [45028317116](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/45028317116) 28/29, ancestor replay skipped; focused wallet passed | Not full pass |
| #10 | Focused preflight [46269911688](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46269911688) passed; full CI [46269911387](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46269911387) queued | Incomplete |
| #12 | Focused specification [46273000971](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46273000971) passed; full CI [46273001000](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46273001000) queued | Incomplete |
| #4 / #5 | Full CI [46273003079](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46273003079) / [46273006186](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46273006186) queued | Incomplete |
| #6 | Focused M1 [46151958664](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46151958664) and retarget [46151958757](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46151958757) passed; full CI [46151958684](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46151958684) failed ancestor replay | Incomplete |
| #8 | Full CI [46268895927](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46268895927) has 18 failures, including replay conflicts and executable-mode lint failure | Superseded |

### Dependency comparisons

- PR #17 versus PR #27: **2 ahead / 5 behind, diverged**.
- PR #11 versus PR #27: **2 ahead / 5 behind, diverged**.
- PR #22 versus PR #27: **6 ahead / 5 behind, diverged**.
- PR #25 versus PR #22: **2 ahead / 0 behind**.
- PR #26 versus PR #25: **2 ahead / 0 behind**.

The #17/#11/#22 comparison counts were refreshed from live commit comparisons and supersede the earlier 2/4 and 6/4 estimates. Preserve their unique changes and selectively port them only after PR #27's full CI passes. The downstream #22 → #25 → #26 stack is linear, but it does not yet include the clean selector replacement.

## PR inventory and review

- PR #1: merged into the integration lineage.
- PR #2 in the implementation repository: closed unmerged; the separate coordination-repository PR #2 remains open draft.
- PR #3, #7, #9, #13–#16, #19–#20: closed unmerged.
- PR #23: merged into freely/upstream-v32.1 at 40fda3525a323098e76b36a9f33a05a0b02f21e3 after 29/29 full CI.
- PR #4–#8, #10–#12, #17–#18, #21–#22, #24–#28: open.
- No unresolved inline review threads or submitted review objects were returned for the 16 open implementation PRs inspected. This is not a substitute for independent review.

## Weighted project completion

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

The 69.05% estimate is unchanged from the 14:31 baseline. It is an estimate of work scope, not a CI, merge, security or production-readiness result.

## Merge and safety decision

No PR meets the complete merge conditions in this run. PR #27 has focused passes but 25 full-CI jobs remain incomplete; PR #28 has no terminal workflow result; downstream candidates have stale dependencies, cancelled jobs, skipped ancestor replay or failed matrices. No merge was performed.

FREELY remains an independent Bitcoin Core v32.1-derived UTXO SHA-256d proof-of-work chain. Approved monetary facts remain 8 decimals, 50 FLY initial subsidy, 210,000-block halving, 600-second spacing and 2,016-block retarget; scheduled issuance remains 20,999,999.9769 FLY. No inherited Bitcoin hashpower/security is implied.

Normal production startup remains fail-closed. No production genesis activation, DNS seeds, public testnet/mainnet launch, public mining, paid infrastructure, deployment or public network exposure occurred.

## Next actions

1. Complete PR #27 full CI and ancestor replay on exact head 907effb8be44b092d41a162acce008c3570d153e.
2. Run PR #28's Python validator/hardening tests and full CI on exact head 5b541058d7dbe3affe987b146bc38c0546905c2c; inspect any failure logs and fix the validator before considering merge.
3. Reconcile PR #17 and #11 onto PR #27, preserving unique genesis/network and wallet/node work.
4. Port PR #22 candidate-parameter/retarget work onto the reconciled PR #17 chain; then revalidate #18, #25 and #26 in dependency order.
5. Finish/retry incomplete PR #25 MSan/fuzz and the full CI runs for #4, #5, #6, #10 and #12.
6. Keep production activation and launch separate from code readiness; final derived genesis commitment and launch approval remain explicit gates.


### Validator evidence boundary — 29 November 2026, 15:11 UTC

PR #28 was hardened after review: workflow URLs must now be canonical HTTPS GitHub Actions run paths on github.com; schema_version must be an actual integer (not a boolean or float); and the hardening tests cover non-GitHub hosts and non-run URLs. Exact branch head is 5b541058d7dbe3affe987b146bc38c0546905c2c, 7 commits ahead / 0 behind master. Full CI 46276812841 has 25 jobs queued; focused evidence-validator run 46276812908 has one job queued. No test result is claimed.

The validator is deliberately offline: it checks ledger shape and internal consistency only. It does not remotely verify the referenced workflow run, commit or logs; a reviewer must independently verify those external facts.
