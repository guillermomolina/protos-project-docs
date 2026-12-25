# TEST014 / PLAT085-A — Special-file refusal in the reinforced Linux Filesystem grant: publication and validation

Historical, non-normative evidence for [TEST014 #1736](https://github.com/protoslang/protos/issues/1736), which completes the regression tests required by the [PLAT085-A decision](../../decisions/platform/PLAT085_A_REINFORCED_REGULAR_FILE_ACQUISITION_RATIFIED_2026_12_25.md) ([PLAT085 #1373](https://github.com/protoslang/protos/issues/1373)).

## 1. Identity

| Item | Value |
|---|---|
| Pull Request | [#1739](https://github.com/protoslang/protos/pull/1739), merged 2026-12-25 15:33:58 UTC |
| Integrated revision | [`a7b1b0f2d0b3d0b35fd3e1b0b6731e859177251c`](https://github.com/protoslang/protos/commit/a7b1b0f2d0b3d0b35fd3e1b0b6731e859177251c), 0.4.379-SNAPSHOT |
| Parent on `main` | `04ef0198221769d330a93c76a25230141e2ca89e` |
| Substantive head | `e5c17f37c0bd73734f7a66949c24a28e5a8949da` |
| Prospective validated commit | `5690d9563c5b9a63c83b708bf4bf27d816459cc3` |
| Finalized head | `46f071f782a92f87b08d2e2cc75723951eaf956b` |
| Common tree of the validated, finalized and integrated revisions | `2f53569d84ec4bfbd356d86becddae5dd3d802a1` |
| FULL validation | [CI 51805875826](https://github.com/protoslang/protos/actions/runs/51805875826): 34 of 34 jobs successful |
| Acceptance of the finalized head | [CI 51807735172](https://github.com/protoslang/protos/actions/runs/51807735172): `protos-pr-exhaustive` successful |

## 2. Integrated change

Only `ProtosLinuxConfinedReadWriteTreeFilesystemBackendTest` and the release metadata change. There is no change to production code, `spec/`, documentation, tutorials or examples, because the behavior of programs does not change.

- A FIFO is refused in eight combinations of read, write, `create`, `createNew` and truncation. The same modes are repeated with both ends of the FIFO held, so that a write-only native open succeeds and the refusal must come from the type of the descriptor.
- A Unix socket is refused in the same eight modes.
- After each refusal the open has not committed an effect and no File resource remains registered.
- A name that alternates between a regular file and a FIFO yields the regular file or a failure. The test requires at least 32 of each result.
- A failed `mkfifo` on a supported host now fails the test. Before, the FIFO checks were silently left out.

## 3. Validation

| Check | Result |
|---|---|
| Focal class, run by the maintainer | 55 tests, 0 failures, 0 skipped, 1.06 s |
| `make check-all`, run by the maintainer | PASS |
| Focal class in the FULL validation, read from its Surefire report (`java-evidence-parallel-3`) | 55 tests, 0 failures, 0 skipped, 1.557 s |

## 4. Acceptance

| Criterion | Result |
|---|---|
| The focal class passes with no skipped case on a supported Linux host | Met, locally and in CI |
| `make check-all` passes | Met |
| No production change | Met |

These tests were the last pending part of PLAT085-A.

## 5. Limitations

- Device entries are not tested, because creating them needs privileges.
- The tests do not remove the residual effect accepted in PLAT085-A: a FIFO or device already present in the granted directory may be opened for an instant before it is refused.
- The substitution test exercises a race; it does not prove every interleaving.
- The tests cover the `reinforced` provider only, not `portable`.
