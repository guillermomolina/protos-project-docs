# BUG056 — Wayland Clipboard interoperability closure — 2026-12-12

## Publication identity

- [BUG056 #1477](https://github.com/guillermomolina/protos/issues/1477)
- [PR #1479](https://github.com/guillermomolina/protos/pull/1479), merged into main at 16:19:06 UTC on 2026-12-12.
- PROTOS_REVISION: [`87a2154bd9637619fe28d4f4ac365c0c019c33a9`](https://github.com/guillermomolina/protos/commit/87a2154bd9637619fe28d4f4ac365c0c019c33a9).
- [Implementation changelog fragment](https://github.com/guillermomolina/protos/blob/87a2154bd9637619fe28d4f4ac365c0c019c33a9/changelog/pending/BUG056.md).
- Discovery context: [I194 publication evidence](https://github.com/guillermomolina/protos-project-docs/blob/50818f5d51b1c44a80c4a0ff17e48282f22724c7/docs/project/evidence/I194/I194_PORTABLE_FILESYSTEM_PUBLICATION_2026_12_12.md). Independent defect; no established causal link to I194.

## Diagnostic evidence

The initial Native real-compositor failure in [run 48979604332, attempt 1](https://github.com/guillermomolina/protos/actions/runs/48979604332/attempts/1), [job 150651688766](https://github.com/guillermomolina/protos/actions/runs/48979604332/job/150651688766), reported premature termination after starting the first external acknowledgement. The old harness discarded already-exited guest output and exit status, leaving the historical exact cause unconfirmed.

Maintainer-reported local reproduction used candidate `a1cb9629de177cc72276cb7fde741ca689f06610`, Native artifact 16619074111, JVM artifact 16619041857 and the same locked CI image manifest `sha256:995be9b248317b685f7447a8d4a7f78f799617ff9cdd332ed5f14ae8c9fbad39`. Eleven unchanged real-compositor Native scenarios passed. A controlled scripted compositor then forced replacement during an old selection read, announcing `ack-1` while ending the old transfer with empty EOF:

| Probe | Result |
| --- | --- |
| Original acknowledgement check | Exit 1; `external pastes, then replacement` CheckFailure |
| Explicit observation of old empty text and subsequent acknowledgement | Exit 0; PROBE-PASS |
| Protocol violations | None in either probe |

The original test treated any value different from the previous publication as an acknowledgement. Under [CLIPBOARD.md section 5](https://github.com/guillermomolina/protos/blob/87a2154bd9637619fe28d4f4ac365c0c019c33a9/spec/io/CLIPBOARD.md), end of stream establishes only the delivered octets, not completeness of the intended text. The deterministic probe establishes a real test-handshake defect consistent with the earlier failure stage; it does not retrospectively prove the exact cause of the original CI incident.

## Published correction

- Preserve already-exited guest return code, stdout, stderr and stage-specific failure context.
- Wait for exact expected selections within the existing bounded rounds; preserve error propagation.
- Require the scripted replacement regression before real compositor acceptance in both JVM and Native profiles.
- Preserve real Unicode, repeated paste, 122880-octet transfer, clearing and close-preserves-external-selection checks.

The exact product commit changes five paths: the two Clipboard harness modules, the interoperability guest fixture, the Python CI interoperability tests and the pending changelog fragment. No production runtime, Standard Library implementation, Java, normative specification or version changes.

## Validation and integration

Maintainer-reported local checks:

| Check | Result |
| --- | --- |
| Corrected scripted replacement, Native and JVM | PASS; both required stages, exact CLIPBOARD-REPLACEMENT-PASS, exit 0 |
| Real Sway scenario, Native and JVM | PASS; 122880 octets transferred, exact CLIPBOARD-WAYLAND-PASS, exit 0, no problems or guest stderr |
| Python CI interoperability tests | PASS |
| git diff --check | PASS |
| make check-all | PASS |

Remote verification: [CI run 48995420382](https://github.com/guillermomolina/protos/actions/runs/48995420382), attempt 1, PR candidate `ff1d0bbcca0846f45e4f4ddabf275ba44a5ff0b0`, completed successfully; all 30 listed jobs succeeded. Includes [JVM Wayland](https://github.com/guillermomolina/protos/actions/runs/48995420382/job/150699872127), [Native Wayland](https://github.com/guillermomolina/protos/actions/runs/48995420382/job/150702939677), Clipboard foreign tests and Native regressions. PR integration and main revision independently verified.

## Disposition

Close the demonstrated test-handshake and diagnostic defects as completed. Do not claim that all possible intermittent Clipboard failures have been eliminated, or that the lost original diagnostic has been recovered. No remaining actionable defect is established by the published evidence. A recurrence must be investigated using the now-preserved guest diagnostics.
