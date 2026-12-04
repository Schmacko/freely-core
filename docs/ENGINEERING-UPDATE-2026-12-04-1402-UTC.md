# FREELY engineering cycle report — 4 December 2026, 14:02 UTC

## Executive result

- Weighted project estimate: **69.05%**, unchanged.
- PR #32: four dedicated FREELY workflows passed on exact head; full CI has 27 successes, one job in progress and one cancelled.
- PR #33: Windows native/cross-built and ancestor-replay jobs passed; a rerun of the cancelled MSan/fuzz job was accepted and is in progress; macOS native remains cancelled.
- No PR merged. No production parameters activated or network launched.
- This run made no new C++ source commit. It advanced CI retry activity, reviewed source/diffs, and updated the PR descriptions and live dashboard.

## Repository references

| Repository | Default branch | Exact default head |
|---|---|---|
| `Schmacko/freely-core` | `main` | `710c05b84f7551d00b1316eedb6d11ca077e7f1f` |
| `Schmacko/freely-bitcoin-core.` | `master` | `498b598cf27317b7306a859ce82b0571a0f9e348` |

Dedicated FREELY integration base: `freely/upstream-v32.1` at `40fda3525a323098e76b36a9f33a05a0b02f21e3`.

Coordination PR #2 in `freely-core` remains open/draft at `c9bd1dc753972b4b0f96e0da3458c48e10eb5008`, based on `main`. Its review-comment query returned no comments.

## Current open PRs and branch estimates

| PR | Branch | Exact head | Base | Estimate | State |
|---:|---|---|---|---:|---|
| #4 | `freely/pow-difficulty-audit` | `e0c3522419bf7905dd802f350d8270660ae4e82d` | `freely/upstream-v32.1` | 90% | Open draft |
| #5 | `freely/retarget-policy` | `f5ad94f7bdb177968fba20ccdf022d751bca879c` | `freely/upstream-v32.1` | 95% | Open draft |
| #6 | `freely/retarget-test-vectors` | `00c6afec352aa1c3460432a28404391b48cce6d7` | `freely/upstream-v32.1` | 90% | Open draft; ancestor replay conflict |
| #8 | `freely/core-chain-implementation` | `2707d09686003dcc1eb78d9644fd853a0a388dae` | `freely/upstream-v32.1` | 75% | Open draft; superseded |
| #10 | `freely/network-safety-preflight` | `e92a5306c791e6029ab49f2f53d1acf8c577aef4` | `freely/upstream-v32.1` | 75% | Open draft |
| #11 | `freely/wallet-node-readiness` | `86aeb0676c3bfd81fb896177cf3baedf0a558cad` | `freely/core-chain-implementation` | 70% | Open draft; older dependency base |
| #12 | `freely/reconciled-docs` | `cd47630fb268082cb450bc996a72983c3bc6dc4b` | `freely/upstream-v32.1` | 95% | Open draft |
| #17 | `freely/genesis-and-network-code` | `8a567e0f11a3405d62f52b4b3a7c89869f1d5ec3` | `freely/core-chain-implementation` | 85% | Open draft; older dependency base |
| #18 | `freely/genesis-miner-implementation` | `8e81ea9fbf9c0b079bad1d14e8383cd36a4912b5` | `freely/genesis-and-network-code` | 95% | Open draft; depends on #17 |
| #21 | `freely/private-node-startup` | `8423e716103ca6e64373f97e4763e8c62f447d71` | `freely/chainparams-candidate-integration` | 89% | Open draft; alternative lineage |
| #24 | `freely/private-node-integration-20261124` | `56a0012480c5014c9cd77f764bb6f53c80bcccef` | `freely/chainparams-reconciled-20261122` | 85% | Open draft; superseded |
| #28 | `freely/production-readiness-evidence-validator-20261129` | `be492a4b21a97b37f221c4ee2299613a58931b46` | `master` | 85% | Open draft; previous full-CI failures unresolved |
| #32 | `freely/private-network-integration-20261201` | `652b38f9378e22cd6dd14f53d18887d25dbd3f7e` | `freely/upstream-v32.1` | 88% | Open draft; focused tests passed, full CI incomplete |
| #33 | `freely/ci-portability-master-20261202` | `4a42b9e5b16960bcc56413b40a35b4a702b4a043` | `master` | 90% | Open draft; MSan retry running, macOS native cancelled |

The implementation repository's open-PR search returned these 14 PRs. The coordination repository has PR #2 open. PR #1 and #23 are merged into the dedicated FREELY integration lineage, not into default `master`. PR #8 and #24 remain open for traceability but are superseded.

## Exact-head CI

### PR #32

Exact head: `652b38f9378e22cd6dd14f53d18887d25dbd3f7e`.

- M1 consensus [46895839539](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46895839539): success.
- Core-chain plumbing [46895839411](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46895839411): success.
- Offline wallet [46895840041](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46895840041): success.
- Private-node security [46895839558](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46895839558): success.
- Full CI [46895839388](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46895839388): 27 successful, MSan/fuzz in progress (job 145088568308), macOS native/fuzz cancelled (job 145088632768), no failures.

### PR #33

Exact head: `4a42b9e5b16960bcc56413b40a35b4a702b4a043).

- Full CI [46895358609](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46895358609).
- Windows native, Windows cross-built unit/functional tests, ancestor replay and other 22 jobs passed.
- A rerun of cancelled MSan/fuzz was accepted; replacement job 145097651593 is in progress.
- macOS native remains cancelled (job 145088707104).
- Latest job snapshot: 23 successful, 1 in progress, 1 cancelled. Not a full pass.

GitHub previously rejected retries while the same workflow run was still active. The successful MSan retry request is recorded in PR #33. The rerun does not waive any required job.

### Other blockers

- PR #28 full CI [46891019692](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46891019692) still has known Windows checkout and ancestor-replay failures on its older exact head. Focused validator [46891019637](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46891019637) passed. Rerun #28 after CI portability is integrated.
- PR #6 full CI [46151958684](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46151958684) failed ancestor replay on historical commit `c639e73` due conflicts in three CI files. Focused M1 [46151958664](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46151958664) and retarget [46151958757](https://github.com/Schmacko/freely-bitcoin-core./actions/runs/46151958757) passed. Rebuild a clean snapshot on the current integration base before merge.
- PR #32 and #33 review-discussion queries returned no inline comments or submitted reviews. GitHub reports both mergeable; neither is merge-eligible while full CI is incomplete.

## Code review performed

The complete PR #33 patch was reviewed: five files, 104 additions and 11 deletions. It is CI-only. It retains `-Werror=dev`, downgrades only CMake 4.5+'s `non-target-directive` diagnostic, supplies the PR-head helper to ancestor replay, and moves Windows jobs to a temporary path without the repository's trailing period. Relevant Windows and ancestor-replay jobs passed on the exact head. No consensus or runtime behavior is changed.

The FREELY startup guards in PR #32 were reread. FREELY selection requires exactly one explicit development mode. Offline mode requires `-listen=0` and `-connect=0`, and blocks discovery/NAT-PMP, configured peers/proxies/overlay services and ZMQ publish endpoints. Loopback mode requires explicit loopback P2P binds and blocks external discovery, port mapping, proxies, external peers and non-default RPC binding. The candidate parameter class marks the derived genesis nonce/hash as not final production identity approval. Normal production startup remains fail-closed.

PR #32 compare against `freely/upstream-v32.1`: 21 commits ahead / 0 behind, 32 files changed. PR #33 compare against `master`: 2 commits ahead / 0 behind, 5 files changed.

## Branch averages and project completion

- Active scored branch mean: **87.1% across 13 branches**. Includes coordination PR #2 and the 12 current implementation workstreams excluding superseded #8 and #24; retained alternative #21 remains included.
- All scored feature-branch mean: **90.4% across 30 scored branches**. Raw FREELY refs remain 52 (30 scored / 22 unscored) from the last complete ref inventory; the full raw inventory was not re-enumerated in this run.
- Previous 3 December baseline: active 87.1%/13, all-scored 90.4%/30, weighted project 69.05%. No denominator change is claimed for the all-scored mean.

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

The estimate remains unchanged because no new C++ implementation commit or completed full-CI matrix was verified in this run. Scope completion is separate from build, test and merge readiness.

## Next actions

1. After PR #32's MSan job finishes, retry its cancelled macOS native/fuzz job.
2. After PR #33's MSan retry finishes, retry its cancelled macOS native job.
3. If #33 passes every required job and its complete diff remains clean, consider its independent CI-only merge into `master`; then rerun #28.
4. Rebuild PR #6 as a clean snapshot on the current integration base to remove its historical ancestor-replay conflict.
5. Reconcile #11 and #17 onto the consolidated selector/integration line before dependent wallet/genesis merges; #18 remains dependent on #17.

## Approved protocol and safety boundary

FREELY remains an independent Bitcoin Core v32.1-derived UTXO SHA-256d proof-of-work chain. Approved monetary policy remains 8 decimals, 50 FLY initial subsidy, 210,000-block halving, 600-second spacing and 2,016-block difficulty adjustment; scheduled issuance is 20,999,999.9769 FLY. No premine, founder allocation or ICO. No inherited Bitcoin hashpower/security is implied.

Normal production startup remains fail-closed. No production genesis identity activation, DNS seeds, public testnet/mainnet launch, mining deployment, paid infrastructure, deployment or public exposure occurred.


## CI retry addendum — 4 December 2026, 14:04 UTC

PR #33's MSan/fuzz retry (job 145097651593) failed before compilation or tests because Docker's request to `mirror.gcr.io` for Ubuntu 26.04 returned HTTP 429 Too Many Requests; the log identifies an Artifact Registry per-minute quota exceeded. This is an infrastructure failure, not a C++ build or test failure. GitHub accepted another MSan rerun, now in progress as job 145099467160. The cancelled macOS native job remains cancelled; its retry was rejected with HTTP 403 while the MSan rerun made the workflow active.

PR #32 remains at 27 successful full-CI jobs, MSan/fuzz in progress (job 145088568308), macOS native/fuzz cancelled (job 145088632768). No retry is possible until its active job completes.

No new source code or consensus change. No full-matrix pass and no merge. Current weighted project estimate remains 69.05%. Dashboard addendum commit: `fabd6e10e65f9243c2398de1db43e7f46ff4f2ae`.
