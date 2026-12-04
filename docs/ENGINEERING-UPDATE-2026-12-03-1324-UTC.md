# FREELY engineering update — 3 December 2026, 13:24 UTC

## Executive status

- Weighted scope estimate: **69.05%**, unchanged from 2 December.
- No PR merged in this run.
- PR #32's four dedicated FREELY workflows passed on its exact head. Its full matrix is not complete: 26 jobs succeeded, one is in progress, and two remain cancelled after partial retry attempts.
- PR #33's CI-portability matrix has 25 successful jobs, one queued and one cancelled. Its Windows/CMake fixes remain unproven by a complete exact-head matrix.
- PR #28 remains blocked by five full-CI failures, including the trailing-period Windows checkout path and ancestor replay.
- Production startup remains fail-closed. No genesis identity activation, public network launch, DNS seeds, mining deployment or deployment occurred.

## Repository defaults and integration

| Repository/reference | Branch | Head |
|---|---|---|
| `Schmacko/freely-core` | `main` | `710c05b84f7551d00b1316eedb6d11ca077e7f1f` |
| `Schmacko/freely-bitcoin-core.` | `master` | `498b598cf27317b7306a859ce82b0571a0f9e348` |
| Implementation integration | `freely/upstream-v32.1` | `40fda3525a323098e76b36a9f33a05a0b02f21e3` |
| Coordination PR #2 | `m1-consensus-design` | `e893f992de4ab3e0607493e1d4a3d92878cae266` |

The FREELY integration branch is separate from default `master`. The current coordination PR #2 reports mergeable=false after its dashboard update; it is documentation-only and no merge was attempted.

## Current open PR inventory and scope estimates

Estimates are branch-scope completion, not CI or release readiness.

| PR | Branch | Exact head | Estimate | State |
|---:|---|---|---:|---|
| freely-core #2 | `m1-consensus-design` | `e893f992de4ab3e0607493e1d4a3d92878cae266` | 85% | Open draft; mergeability false |
| #4 | `freely/pow-difficulty-audit` | `e0c3522419bf7905dd802f350d8270660ae4e82d` | 90% | Open draft |
| #5 | `freely/retarget-policy` | `f5ad94f7bdb177968fba20ccdf022d751bca879c` | 95% | Open draft |
| #6 | `freely/retarget-test-vectors` | `00c6afec352aa1c3460432a28404391b48cce6d7` | 90% | Open draft; ancestor replay failed |
| #8 | `freely/core-chain-implementation` | `2707d09686003dcc1eb78d9644fd853a0a388dae` | 75% | Open draft; superseded |
| #10 | `freely/network-safety-preflight` | `e92a5306c791e6029ab49f2f53d1acf8c577aef4` | 75% | Open draft |
| #11 | `freely/wallet-node-readiness` | `86aeb0676c3bfd81fb896177cf3baedf0a558cad` | 70% | Open draft; older selector lineage |
| #12 | `freely/reconciled-docs` | `cd47630fb268082cb450bc996a72983c3bc6dc4b` | 95% | Open draft |
| #17 | `freely/genesis-and-network-code` | `8a567e0f11a3405d62f52b4b3a7c89869f1d5ec3` | 85% | Open draft; older selector lineage |
| #18 | `freely/genesis-miner-implementation` | `8e81ea9fbf9c0b079bad1d14e8383cd36a4912b5` | 95% | Open draft; depends on #17 |
| #21 | `freely/private-node-startup` | `8423e716103ca6e64373f97e4763e8c62f447d71` | 89% | Open draft; alternative lineage |
| #24 | `freely/private-node-integration-20261124` | `56a0012480c5014c9cd77f764bb6f53c80bcccef` | 85% | Open draft; superseded |
| #28 | `freely/production-readiness-evidence-validator-20261129` | `be492a4b21a97b37f221c4ee2299613a58931b46` | 85% | Open draft; full CI failed |
| #32 | `freely/private-network-integration-20261201` | `652b38f9378e22cd6dd14f53d18887d25dbd3f7e` | 88% | Open draft; focused tests passed, full CI incomplete |
| #33 | `freely/ci-portability-master-20261202` | `4a42b9e5b16960bcc56413b40a35b4a702b4a043` | 90% | Open draft against master; full CI incomplete |

PR #22 and #30 are closed unmerged. PR #23's CMake fix was integrated into the dedicated FREELY base, not default master. PR #1 was merged into the FREELY integration lineage, not default master. PR #8/#24 remain open for traceability but are superseded.

## Work and exact-head evidence

### PR #32 — private-network integration

Head: `652b38f9378e22cd6dd14f53d18887d25dbd3f7e`.

The complete PR patch was inspected (32 changed files). The latest addition binds the message-magic lookup regression to `CChainParams::FreelyCandidate()->MessageStart()`, rather than a duplicated byte literal.

Exact-head focused runs:
- M1 consensus [46895839539](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46895839539): success.
- Core-chain plumbing [46895839411](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46895839411): success.
- Offline wallet [46895840041](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46895840041): success.
- Private-node security [46895839558](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46895839558): success.
- Full CI [46895839388](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46895839388): latest snapshot 26 successful, one in progress, two cancelled. A retry was accepted for fuzzer/address/undefined/integer; retries for macOS native-fuzz and MSan/fuzz were rejected while the workflow was active. Not a full pass.

### PR #33 — CI portability on default master

Head: `4a42b9e5b16960bcc56413b40a35b4a702b4a043`.

The complete five-file patch was inspected. It narrows the CMake 4.5 warning exception to `non-target-directive`, makes the PR-head helper available during ancestor replay, and replaces the problematic Windows default checkout directory with a temporary path that has no trailing period.

- Full CI [46895358609](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46895358609): latest snapshot 25 successful, one queued, one cancelled. Retry accepted for macOS native; MSan/fuzz retry rejected while the workflow remained active. Not a full pass.
- No consensus/runtime code changes.
- PR #33 has no inline review threads or submitted reviews returned.

### PR #28 — prior portability failures

Full CI [46891019692](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46891019692): 20 successes, 5 failures, 2 cancelled. Job logs confirm Windows checkout errors caused by the repository's trailing-period path; ancestor replay also failed. Focused validator [46891019637](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46891019637) passed but does not override full-CI failures. Rerun PR #28 only after PR #33's portability fix is fully validated and integrated.

### Other known exact-head evidence

- PR #6 full CI [46151958684](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46151958684): ancestor replay failed. Focused M1 [46151958664](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46151958664) and retarget [46151958757](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46151958757) passed.
- PR #4 and #5 have historical complete CI evidence on prior heads; fresh exact-head runs must be inspected before merge.
- PR #11/#17 remain on older selector dependencies; their historical skipped ancestor jobs are not complete full-matrix passes.

No unresolved inline review threads or submitted review objects were returned for PR #32/#33. GitHub's mergeable flag alone is not a merge gate.

## Weighted project scope estimate

Weights: foundation 5%, consensus specification 15%, network architecture 10%, core implementation 25%, testing 15%, wallet/node readiness 10%, mining 5%, security 10%, testnet 5%, production readiness 5%.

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

- Active scored branch mean: **87.1% (13)**. Includes the coordination PR #2 and the current implementation workstreams; excludes superseded #8/#24, while retaining #21 as an alternative for continuity.
- All scored feature-branch mean: **90.4% (30)**.
- Raw implementation branch refs: **52**, of which 30 are scored and 22 retained/unscored.
- Compared with the 2 December baseline: no denominator change; weighted completion and branch averages remain unchanged.

These are estimated work-completion figures, not CI, merge, or release readiness.

## Safety and next actions

Approved project parameters remain 8 decimals, 50 FLY initial subsidy, 210,000-block halving, 600-second spacing and 2,016-block adjustment; scheduled issuance 20,999,999.9769 FLY. No premine, founder allocation or ICO. FREELY is an independent SHA-256d UTXO chain; no Bitcoin hashpower/security inheritance is implied.

1. Complete PR #32's remaining fuzzer, macOS-fuzz and MSan jobs on the exact head.
2. Complete PR #33's macOS native and MSan/fuzz jobs; inspect the full matrix and Windows/ancestor replay results before any merge.
3. After PR #33 passes and is integrated into `master`, rerun PR #28 on an updated exact head.
4. Reconcile PR #11/#17 dependencies against the current selector/integration line; then revalidate PR #18 and downstream work.
5. Create a clean PR #6 snapshot on the updated CI baseline and rerun full CI.

No PR was merged. Production startup remains fail-closed. No genesis nonce/hash final activation, DNS seeds, public testnet/mainnet launch, mining deployment, paid infrastructure, deployment or public exposure is authorized.
