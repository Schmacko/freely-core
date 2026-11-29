# FREELY engineering update — 29 November 2026, 14:31 UTC

## Summary

- Estimated weighted completion: **69.05%** (previous daily report: 68.50%).
- New code commit: `907effb8be44b092d41a162acce008c3570d153e` on PR #27. The fail-closed selector test now restores the fixture's original MAIN chain selection after deliberately mutating global chain parameters.
- Documentation corrections committed to PR #4 (`e0c3522419bf7905dd802f350d8270660ae4e82d`), PR #5 (`f5ad94f7bdb177968fba20ccdf022d751bca879c`) and PR #12 (`cd47630fb268082cb450bc996a72983c3bc6dc4b`). These reconcile earlier audit wording with the owner's 18 November approval of all four protocol proposal areas.
- No PR merged. No production activation or public network activity.

## Repository heads

| Repository/reference | Exact head |
|---|---|
| `Schmacko/freely-core` default `main` | `710c05b84f7551d00b1316eedb6d11ca077e7f1f` |
| `Schmacko/freely-bitcoin-core.` default `master` | `498b598cf27317b7306a859ce82b0571a0f9e348` |
| `freely/upstream-v32.1` integration | `40fda3525a323098e76b36a9f33a05a0b02f21e3` |
| `freely-core:m1-consensus-design` | `69d747a449e2cc1cb4bcf4ace08add98bfb568b2` |

PR #1 and PR #23 are merged into the dedicated integration lineage, not into default `master`.

## Current open PRs and scope estimates

| PR | Branch | Exact head | Estimate | Status |
|---:|---|---|---:|---|
| freely-core #2 | `m1-consensus-design` | `69d747a449e2cc1cb4bcf4ace08add98bfb568b2` | 85% | Open draft |
| #4 | `freely/pow-difficulty-audit` | `e0c3522419bf7905dd802f350d8270660ae4e82d` | 90% | Open draft; fresh CI queued |
| #5 | `freely/retarget-policy` | `f5ad94f7bdb177968fba20ccdf022d751bca879c` | 95% | Open draft; fresh CI queued |
| #6 | `freely/retarget-test-vectors` | `00c6afec352aa1c3460432a28404391b48cce6d7` | 90% | Open draft; ancestor replay failure |
| #8 | `freely/core-chain-implementation` | `2707d09686003dcc1eb78d9644fd853a0a388dae` | 75% | Open draft; superseded by #27 |
| #10 | `freely/network-safety-preflight` | `e92a5306c791e6029ab49f2f53d1acf8c577aef4` | 75% | Open draft; focused pass, full CI running |
| #11 | `freely/wallet-node-readiness` | `86aeb0676c3bfd81fb896177cf3baedf0a558cad` | 70% | Open draft; requires reconciliation |
| #12 | `freely/reconciled-docs` | `cd47630fb268082cb450bc996a72983c3bc6dc4b` | 95% | Open draft; fresh full/focused CI queued |
| #17 | `freely/genesis-and-network-code` | `8a567e0f11a3405d62f52b4b3a7c89869f1d5ec3` | 85% | Open draft; requires reconciliation |
| #18 | `freely/genesis-miner-implementation` | `8e81ea9fbf9c0b079bad1d14e8383cd36a4912b5` | 95% | Open draft; depends on #17 |
| #21 | `freely/private-node-startup` | `8423e716103ca6e64373f97e4763e8c62f447d71` | 89% | Open draft; older alternative |
| #22 | `freely/chainparams-reconciled-20261122` | `87e494b444889ae5aacd6b35fdd2313ed115115e` | 92% | Open, not draft; depends on #17 |
| #24 | `freely/private-node-integration-20261124` | `56a0012480c5014c9cd77f764bb6f53c80bcccef` | 85% | Open draft; superseded by #25 |
| #25 | `freely/private-node-integration-squashed-20261126` | `e46167bc48b2037fe8e368e7c64ce2ec5bdbb830` | 85% | Open draft; depends on #22 |
| #26 | `freely/issuance-consensus-binding-20261126` | `a3a3042b2bbe7d33ff6f67004175dbe9a75f171b` | 85% | Open draft; full CI 29/29 |
| #27 | `freely/core-chain-implementation-reconciled-20261129` | `907effb8be44b092d41a162acce008c3570d153e` | 87% | Open draft; focused/full CI running |

PR #8 remains open as an old parent for #11/#17, but is not an integration candidate. PR #24 is superseded by #25. PR #21 is an older alternative.

## Exact CI evidence

| PR | Latest relevant evidence | Current interpretation |
|---:|---|---|
| #27 | Full CI `46272515586`: 3 in progress, 22 queued in returned job page; M1 `46272515343` and core-chain `46272515391` in progress | No current-head pass yet |
| #26 | Full CI `46150590448`: 29/29 success | Verified on exact head |
| #25 | Security `45832040167` and wallet `45832039994` passed; full CI `45832040012`: 28 success, 1 cancelled | Not a full-matrix pass |
| #22 | Full CI `45413263894`: 29/29; focused core-chain `45413263918` passed | Verified old head; dependency remains |
| #18 | Full CI `45204040649`: 29/29; focused genesis `45204041280` passed | Verified old head; dependency remains |
| #17 | Full CI `45028325268`: 28/29, ancestor replay skipped; focused `45028325235` passed | Not strict full CI |
| #11 | Full CI `45028317116`: 28/29, ancestor replay skipped; focused `45028317103` passed | Not strict full CI |
| #10 | Focused preflight `46269911688` passed; full CI `46269911387`: 4 success, 11 in progress, 12 queued | Incomplete |
| #6 | Focused M1 `46151958664` and retarget `46151958757` passed; full CI `46151958684` failed ancestor replay in `ci/test/03_test_script.sh`, 2 cancelled jobs | Incomplete/failing |
| #8 | Full CI `46268895927`: 18 failing jobs, including helper-file ancestor conflicts and executable-mode lint failures | Superseded |
| #4 | New head full CI `46273003079` queued | Previous head 29/29 does not validate new docs commit |
| #5 | New head full CI `46273006186` queued | Previous head 29/29 does not validate new docs commit |
| #12 | New full CI `46273001000` and focused spec `46273000971` queued | Previous head 29/29 does not validate new decision-register commit |

PR #27's previous head `135e921427e2d845cabeef6abaf37ce38ad55df2` passed focused C++/functional tests: `bitcoind`, `bitcoin-cli`, `test_bitcoin` built; all 7 chain-type tests and one genesis coinbase/Merkle test passed; `pow_tests` and `validation_tests` passed 2/2; and `feature_freely_startup.py` passed 1/1. The current head adds a global-state restoration assertion and must be rerun.

## Dependency and review state

- PR #17 and #11 are each 2 commits ahead / 4 behind and diverged from PR #27.
- PR #22 is 6 commits ahead / 4 behind and diverged from PR #27.
- Integration order remains #27 → #17 → #22 → #25 → #26; #11 also requires #27; #18 depends on #17.
- All inspected open PRs have zero review threads and zero submitted reviews. GitHub reports mergeable status, but dependency drift and incomplete CI still block merging.

## Completion metrics

Weighted phase estimate (weights total 100%): foundation 100% (5%); consensus specification 92% (15%); network architecture 88% (10%); core implementation 66% (25%); testing 53% (15%); wallet/node 45% (10%); mining 90% (5%); security 75% (10%); testnet 10% (5%); production readiness 0% (5%). Weighted result: **69.05%**.

- Active-PR branch mean: **87.0% across 14 scored branches**; #8 is replaced by #27 for this mean, #24 excluded, #21 retained as an older alternative.
- All scored feature-branch mean: **approximately 91.3% across 27 branches**; denominator +1 from PR #27; 18 of 45 feature refs remain unscored.

## Approved parameters and safety

All four baseline proposal areas were owner-approved on 18 November 2026. The approved baseline includes SHA-256d, powLimit `00000000ffffffffffffffffffffffffffffffffffffffffffffffffffffffff`, genesis `nBits=0x1d00ffff`, 600-second spacing, 2,016-block/1,209,600-second retarget, ¼×–4× clamp, minimum difficulty disabled, no-retargeting disabled, BIP94 from genesis, network identity and the script-activation matrix. Approval authorizes implementation and verification only. The derived genesis nonce and final block hash remain candidate outputs pending explicit owner sign-off.

No PR merged during this run. Normal FREELY startup remains fail-closed. No production genesis activation, public RPC/P2P exposure, DNS seeds, mining deployment, public testnet/mainnet launch, paid infrastructure or public network exposure occurred.

## Next actions

1. Complete PR #27 current-head focused C++ and functional tests, then all full CI jobs including ancestor replay.
2. Selectively reconcile PR #17 and #11 onto PR #27; preserve unique genesis/network and wallet/node work.
3. Reconcile PR #22, then #25 and #26; rerun exact-head full and focused workflows.
4. Finish PR #10 full CI.
5. Finish fresh CI on updated documentation PRs #4, #5 and #12.
6. Reconcile PR #6's ancestor-history conflict before considering merge.
7. Do not merge any branch with pending/cancelled/skipped/failing checks or unresolved dependencies.
