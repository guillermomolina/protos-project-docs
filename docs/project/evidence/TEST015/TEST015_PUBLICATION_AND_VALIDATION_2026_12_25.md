# TEST015 — Unused CPU SIMD diagnostics removed: publication and closure

Historical, non-normative evidence for [TEST015 #1741](https://github.com/protoslang/protos/issues/1741).

## Publication

- [PR #1742](https://github.com/protoslang/protos/pull/1742): merged 2026-12-25 15:50:57 UTC.
- Substantive commit and validated head: [`6bb8645f9688f3b9184a54cbd1a7d7f1fa314733`](https://github.com/protoslang/protos/commit/6bb8645f9688f3b9184a54cbd1a7d7f1fa314733), on `main` at `a7b1b0f2d0b3d0b35fd3e1b0b6731e859177251c`.
- Finalized head: [`8026eaa2a2febafe6ed56bf9fb70e40b68753799`](https://github.com/protoslang/protos/commit/8026eaa2a2febafe6ed56bf9fb70e40b68753799). It changes only the changelog, the consumed fragment and the version.
- Integrated revision: [`2c27c4abe0dcd4ec763b4eec3e38ee361e841302`](https://github.com/protoslang/protos/commit/2c27c4abe0dcd4ec763b4eec3e38ee361e841302), 0.4.380-SNAPSHOT. Its tree, `76bcefe9f693f8971665b6770f8e4abebb6f6f74`, is identical to the finalized head's tree.

## Change

[PLAT068](../../decisions/platform/PLAT068_R2_FLOAT_ADAPTIVE_MATRIX.md) rejected explicit SIMD, BLAS and GPU acceleration for `Vector` and `Matrix`, and [I123 #960](https://github.com/protoslang/protos/issues/960) was closed as not planned. The diagnostics that existed only for that question were removed: two standalone probes, one test class and its support class, 2,857 lines in total, plus one line of `Makefile`.

Three checks that only the removed tests made now live in `ProtosStandardLinearAlgebraProtocolTest`:

- Float `matmul` over five shapes up to 32 × 64 × 32, compared bit by bit with an independent strict loop;
- infinity times zero, which answers NaN;
- a product that underflows to a subnormal value and must not become zero.

No production Java, specification or public API change. The linear algebra guide already says that there is no GPU execution and no promised SIMD acceleration, so documentation, tutorials and examples needed no change.

## Validation

- `ProtosStandardLinearAlgebraProtocolTest`: 34 tests, 0 failures.
- `make check-all`: PASS, including 1629 Protos tests.
- [FULL CI 51807920479](https://github.com/protoslang/protos/actions/runs/51807920479) on the validated head: success, 34 of 34 jobs.
- [Exhaustive acceptance 51809870227](https://github.com/protoslang/protos/actions/runs/51809870227) on the finalized head: success.

Local tests were run by the maintainer.

## Acceptance criteria

| Criterion | Result |
|---|---|
| No tracked file outside the changelogs mentions `Plat068` or `ProtosI123` | Met at the integrated revision |
| The three moved checks pass | Met |
| `make check-all` passes | Met |
