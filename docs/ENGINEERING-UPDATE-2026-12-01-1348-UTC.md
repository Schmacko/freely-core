# FREELY engineering update — 1 December 2026, 13:48 UTC

## Executive result

- Added replacement draft PR #30 for peer transaction relay and RBF replacement coverage after diagnosing two concrete defects in PR #29.
- PR #30 exact head: `8a591054c5cfde5754a4061f93dbbe2835ed1a14`; branch is two commits ahead and zero behind its validated private-node base.
- PR #30 full CI run `46661076861`: 1 successful, 19 in progress, 7 queued at the latest job snapshot. No failures at that snapshot; no test pass is claimed yet.
- PR #29 is marked superseded for audit traceability. No PR was merged in this run.
- Weighted project estimate remains 69.05%; no estimate increase is taken for unvalidated new test code.

## Repository references

| Repository/reference | Exact head |
|---|---|
| `Schmacko/freely-core` default `main` | `710c05b84f7551d00b1316eedb6d11ca077e7f1f` |
| Coordination branch `m1-consensus-design` | `767118f4d90b2ce9b688f5f3d8123f89d26a6125` |
| `Schmacko/freely-bitcoin-core.` default `master` | `498b598cf27317b7306a859ce82b0571a0f9e348` |
| Integration branch `freely/upstream-v32.1` | `40fda3525a323098e76b36a9f33a05a0b02f21e3` |

The coordination branch is 56 commits ahead and zero behind `main`. The integration branch is not the repository default branch.

## Implementation delivered this run

### PR #30 — peer transaction relay and RBF replacement

Branch: `freely/tx-relay-mempool-tests-squashed-20261201`

- Snapshot base: `e46167bc48b2037fe8e368e7c64ce2ec5bdbb830` (the validated private-node integration head).
- Test addition commit: `e09aadb831c9f4a9bcacbb276a83e2f69eb92721`.
- Functional-runner registration commit and current head: `8a591054c5cfde5754a4061f93dbbe2835ed1a14`.
- Files: `test/functional/feature_freely_tx_relay.py` and `test/functional/test_runner.py`.
- The test funds a deterministic MiniWallet on regtest, checks source-to-receiver P2P relay, submits a higher-fee opt-in-RBF replacement at the receiver, then checks eviction of the original and propagation of the replacement back to the source.
- It uses regtest only for spendable test UTXOs; it does not change FREELY production consensus parameters.
- The replacement branch is two commits ahead / zero behind its base, so ancestor replay does not revisit the defective intermediate history from PR #29.

CI: [run 46661076861](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46661076861) — 1 successful, 19 in progress, 7 queued at the latest job inspection. The ancestor-replay job is in progress. No functional or C++ pass is claimed for this head yet.

### PR #29 — failure diagnosis and supersession

[PR #29](https://github.com/Schmacko/freely-bitcoin-core./pull/29), head `84e06ce44f15a9eded7fd2e32e515c94c61fbd89`, full CI run `46554223942` failed.

The logs established two independent test defects:

1. An intermediate commit asserted that `getmempoolentry` returned a `txid` field. Bitcoin Core's response does not contain that field; ancestor replay therefore failed with `KeyError: 'txid'`.
2. The final test expected a mempool-conflict rejection, but MiniWallet's default input sequence is zero, which opts the transaction into BIP125 replacement. The higher-fee conflict was therefore correctly accepted as an RBF replacement; the assertion expecting an exception was wrong.

PR #30 corrects the expected behavior and starts from a clean snapshot. PR #29 remains open only for audit traceability; do not merge it.

## Active scored PR branches

Percentages are estimated scope completion, not CI or release readiness. PR #8, #24 and #29 are excluded from this active mean because they are superseded.

| PR | Branch | Exact head SHA | Estimate | Current interpretation |
|---:|---|---|---:|---|
| freely-core #2 | `m1-consensus-design` | `767118f4d90b2ce9b688f5f3d8123f89d26a6125` | 85% | Coordination/design and dashboard |
| #4 | `freely/pow-difficulty-audit` | `e0c3522419bf7905dd802f350d8270660ae4e82d` | 90% | Documentation audit; full-CI retry queued |
| #5 | `freely/retarget-policy` | `f5ad94f7bdb177968fba20ccdf022d751bca879c` | 95% | Approved policy specification; full-CI retry queued |
| #6 | `freely/retarget-test-vectors` | `00c6afec352aa1c3460432a28404391b48cce6d7` | 90% | Focused tests pass; ancestor replay failed |
| #10 | `freely/network-safety-preflight` | `e92a5306c791e6029ab49f2f53d1acf8c577aef4` | 75% | Focused preflight passed; full-CI retry queued |
| #11 | `freely/wallet-node-readiness` | `86aeb0676c3bfd81fb896177cf3baedf0a558cad` | 70% | Focused workflow passed; ancestor replay skipped historically |
| #12 | `freely/reconciled-docs` | `cd47630fb268082cb450bc996a72983c3bc6dc4b` | 95% | Focused specification passed; full-CI retry queued |
| #17 | `freely/genesis-and-network-code` | `8a567e0f11a3405d62f52b4b3a7c89869f1d5ec3` | 85% | Focused core-chain passed; ancestor replay skipped historically |
| #18 | `freely/genesis-miner-implementation` | `8e81ea9fbf9c0b079bad1d14e8383cd36a4912b5` | 95% | Full CI 29/29; depends on #17 |
| #21 | `freely/private-node-startup` | `8423e716103ca6e64373f97e4763e8c62f447d71` | 89% | Older alternative lineage; do not merge ahead of #25 |
| #22 | `freely/chainparams-reconciled-20261122` | `87e494b444889ae5aacd6b35fdd2313ed115115e` | 92% | Full CI 29/29; depends on #17 |
| #25 | `freely/private-node-integration-squashed-20261126` | `e46167bc48b2037fe8e368e7c64ce2ec5bdbb830` | 85% | Full CI 29/29; security and offline-wallet focused workflows passed |
| #26 | `freely/issuance-consensus-binding-20261126` | `a3a3042b2bbe7d33ff6f67004175dbe9a75f171b` | 85% | Full CI 29/29 including ancestor replay |
| #27 | `freely/core-chain-implementation-reconciled-20261129` | `907effb8be44b092d41a162acce008c3570d153e` | 87% | Focused M1/core-chain passed; two full-CI jobs cancelled |
| #28 | `freely/production-readiness-evidence-validator-20261129` | `5b541058d7dbe3affe987b146bc38c0546905c2c` | 85% | Evidence-validator workflow passed; full CI failed |
| #30 | `freely/tx-relay-mempool-tests-squashed-20261201` | `8a591054c5cfde5754a4061f93dbbe2835ed1a14` | 70% | New draft; full CI in progress |

Superseded but still-open for traceability: PR #8 (`2707d09686003dcc1eb78d9644fd853a0a388dae`) is replaced by #27; PR #24 (`56a0012480c5014c9cd77f764bb6f53c80bcccef`) is replaced by #25; PR #29 (`84e06ce44f15a9eded7fd2e32e515c94c61fbd89`) is replaced by #30.

## Exact-head CI and test evidence

| PR | Current exact-head result |
|---:|---|
| #30 | Full CI 46661076861: 1 success, 19 in progress, 7 queued; no failures at latest poll |
| #29 | Full CI 46554223942 failed; test expectation and intermediate-history defects diagnosed |
| #28 | Full CI 46276812841: 20 success, 7 failures; evidence validator 46276812908 passed |
| #27 | Full CI 46272515586: 27 success, 2 cancelled (Alpine and MSan/fuzz); focused M1 46272515343 and core-chain 46272515391 passed |
| #26 | Full CI 46150590448: 29/29 success, including ancestor replay |
| #25 | Full CI 45832040012: 29/29 success; private-node security 45832040167 and offline-wallet 45832039994 passed |
| #22 | Full CI 45413263894: 29/29 success; focused core-chain 45413263918 passed |
| #18 | Full CI 45204040649: 29/29 success; focused genesis verification 45204041280 passed |
| #17 | Full CI 45028325268: 28 success, 1 skipped ancestor replay; focused core-chain passed |
| #11 | Full CI 45028317116: 28 success, 1 skipped ancestor replay; focused wallet/node passed |
| #10 | Current full-CI retry 46269911387 queued; focused preflight 46269911688 passed |
| #12 | Current full-CI retry 46273001000 queued; focused specification 46273000971 passed |
| #4 | Current full-CI retry 46273003079 queued; previous attempt had 27 success and 2 cancelled |
| #5 | Current full-CI retry 46273006186 queued; previous attempt had 28 success and 1 cancelled |
| #6 | Full CI 46151958684: 26 success, ancestor replay failed, 2 cancelled; focused M1 46151958664 and retarget 46151958757 passed |
| #8 | Full CI 46268895927: 7 success, 22 failures; superseded by #27 |

PR #28's failed full-CI logs identify: (a) the validator script has a shebang but file mode 100644 rather than 100755; (b) Windows checkout attempts to use a path containing the repository's trailing period; (c) ancestor replay hits CMake 4.5's fatal secp256k1 `non-target-directive` diagnostic; and (d) macOS native configure hits unsupported `pthread_np.h`, inline-assembly and warning-flag checks. Its focused evidence-validator workflow passed, but that does not make the full matrix green.

A retry attempt for cancelled jobs on PR #27 returned GitHub 403 ("workflow run containing this job is already running"); the two jobs still appear cancelled in the latest job snapshot. Do not count them as passes.

## Dependency and integration state

- PR #17 and PR #11 are based on the older PR #8 selector lineage. Both are 2 commits ahead / 5 behind and diverged from replacement PR #27.
- PR #22 is 6 commits ahead / 5 behind and diverged from PR #27.
- PR #25 is 2 commits ahead / 0 behind PR #22.
- PR #26 is 2 commits ahead / 0 behind PR #25.
- PR #30 is 2 commits ahead / 0 behind PR #25's validated private-node snapshot.
- PR #18 depends on PR #17.

The correct integration order remains: validate #27 fully; reconcile #17 and #11 onto #27; port #22; then revalidate #18, #25 and #26. PR #30 is a test-only branch stacked on #25 and must be revalidated against the eventual reconciled base before integration.

No unresolved inline review threads were returned for the inspected open implementation PRs. Existing PRs generally report mergeable=true; PR #30's creation response initially reported mergeable=false, so its mergeability is not assumed.

## Completion metrics

The weighted estimate is unchanged from the previous dashboard:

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

- Active scored PR-branch mean: **85.8% across 16 branches**, down from 86.9% across 15 after adding PR #30 at 70%.
- All scored feature-branch mean: **approximately 90.4% across 29 branches**, down from approximately 91.1% across 28 after adding PR #30.
- Current implementation-repository branch search returns **49 `freely/*` refs**, compared with 46 in the prior dashboard. Of these, 29 are scored and 20 remain unscored. The raw ref inventory and scored denominators are different measures.
- PR #8, #24 and #29 are excluded from the active-PR mean as superseded. PR #21 remains included for continuity as an older alternative.

These are estimated work-completion metrics, not build, test, merge, security or production-readiness scores.

## Merge and release safety

No PR was merged in this run. PR #26, #25, #22 and #18 have complete 29/29 full-CI results on their recorded exact heads, but the dependency tree is not reconciled to the replacement selector PR #27. PR #27 still has two cancelled jobs, PR #28 has failed full CI, and PR #30 is in progress. No candidate satisfies all merge conditions.

FREELY remains an independent Bitcoin Core v32.1-derived UTXO SHA-256d proof-of-work chain. Approved monetary facts remain 8 decimals, 50 FLY initial subsidy, 210,000-block halving, 600-second spacing and 2,016-block retarget; scheduled issuance remains 20,999,999.9769 FLY. No inherited Bitcoin hashpower or security is implied.

Normal production startup remains fail-closed. No production genesis activation, DNS seeds, public testnet/mainnet launch, mining deployment, paid infrastructure, deployment or public network exposure occurred.

## Next actions

1. Complete PR #30's full CI and inspect the ancestor-replay and functional-test logs on exact head `8a591054c5cfde5754a4061f93dbbe2835ed1a14`.
2. Resolve PR #27's cancelled Alpine and MSan/fuzz jobs, then require a complete exact-head full-CI pass.
3. Reconcile PR #17 and #11 onto PR #27, preserving the unique genesis/network and wallet/node work.
4. Port PR #22 onto the reconciled chain and revalidate #18, #25 and #26 in dependency order.
5. Repair PR #28's executable mode and move its validation onto a compatible CI baseline before treating its full CI as actionable.
6. Recheck the queued full-CI retries for #4, #5, #10 and #12; resolve PR #6's ancestor-replay history conflict.
7. Keep production activation and launch behind their explicit approval gates.
