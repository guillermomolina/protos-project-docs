# BUG059 — Rich TextBox history popup publication and validation

## Publication

- [BUG059 #1548](https://github.com/guillermomolina/protos/issues/1548): closed completed.
- [PR #1549](https://github.com/guillermomolina/protos/pull/1549): merged 2026-12-16 15:45:39 UTC.
- Baseline: `34c32d5ae282bb260e7133294e4cbf2f2fa8cd76`.
- Substantive commit: [efc7c6e453a0dfae2fffbd70dde4bea05024fbca](https://github.com/guillermomolina/protos/commit/efc7c6e453a0dfae2fffbd70dde4bea05024fbca).
- Metadata finalization: [02e3a91e42b371fc40e2a143e53778acd371fbe2](https://github.com/guillermomolina/protos/commit/02e3a91e42b371fc40e2a143e53778acd371fbe2).
- Integrated revision: [bb50d23b16c8313b03c461c99e380c202d4afda7](https://github.com/guillermomolina/protos/commit/bb50d23b16c8313b03c461c99e380c202d4afda7), 0.4.300-SNAPSHOT; no normative change or standalone release claimed.

## Repair

History popup admission uses successfully drawn field geometry and exact widget, edit-holder and history snapshot identity rather than unallocated fresh semantic geometry. Retirement invalidates observations; ordinary closure preserves valid observations. Recall consumes its own Enter without overlay acceptance. Existing popup machinery is reused across desktop, regional and modal presentations. Four production Protos files, three test files and a pending changelog fragment; no production Java or new runtime infrastructure.

## Validation

Maintainer-executed local results, not independently rerun:

| Gate | Result |
|---|---|
| JVM focal | 88/88 |
| Native focal | 88/88 |
| Complete UI JVM | 782/782 |
| Complete UI Native | 782/782 |
| Original 32x100 history PTY | JVM and Native PASS, seven stages each |
| Official Desktop PTY | JVM and Native PASS, 302 stages each |
| make check-all | PASS, 1626/1626 |
| Diff check | PASS |

Twenty added conformance cases cover recall, preview, cancellation, pointer interaction, stale observations, resizing and presentation lifecycle. Original PTY confirms Down displays both entries, first Enter recalls newest without acceptance, second Enter accepts exactly once, history identity and terminal restoration. Initial auxiliary fixture/provider failures were corrected without production changes.

Remote evidence independently queried: [prospective CI 49833446752](https://github.com/guillermomolina/protos/actions/runs/49833446752), all 30 returned jobs successful; [finalized acceptance 49836745944](https://github.com/guillermomolina/protos/actions/runs/49836745944), classify and protos-pr-exhaustive successful, executable jobs skipped by design.

## Downstream disposition

[TOOL022 #1547](https://github.com/guillermomolina/protos/issues/1547) is no longer blocked by BUG059. Application acceptance and publication remain separate. No claim that ProtosEdit has passed the previously failing cases or that independent performance issues are resolved.
