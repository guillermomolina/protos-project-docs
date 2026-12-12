# I194 — Portable application Filesystem publication — 2026-12-12

## Authority and published revision

- Work item: [I194 #1375](https://github.com/guillermomolina/protos/issues/1375).
- Decision: [D280-P2 ratification](https://github.com/guillermomolina/protos-project-docs/blob/347660f759f8f614ddeddb4b13b81109f60b98f1/docs/project/decisions/language/D280_P2_PORTABLE_FILESYSTEM_DEFAULT_RATIFIED_2026_12_12.md).
- Product PR: [#1476](https://github.com/guillermomolina/protos/pull/1476), merged 2026-12-12 at 14:03:53 UTC.
- PROTOS_REVISION: [`6ed40b6a336cd4483f7fe458fd2d35a47f0eed47`](https://github.com/guillermomolina/protos/commit/6ed40b6a336cd4483f7fe458fd2d35a47f0eed47).
- Implementation series: `0.4.287-SNAPSHOT`; source integration, not a new numbered release.
- [Published implementation changelog fragment](https://github.com/guillermomolina/protos/blob/6ed40b6a336cd4483f7fe458fd2d35a47f0eed47/changelog/pending/I194.md).

The unqualified application CLI Filesystem grant now selects the portable ordinary controlled-namespace provider. Explicit `--filesystem-mode=portable|reinforced` selects one provider without fallback. Unqualified grants emit a migration notice; existing Java host grant constructors and factories retain reinforced behavior, with an explicit portable factory added. Portable operation requires a host-controlled namespace; this is not a claim of reinforced confinement. The portable provider does not advertise durable sync, timestamp mutation or I207 safe publication. No guest API expansion is implied.

## Validation evidence

Maintainer-reported local outcomes for I194:

| Gate | Result |
| --- | --- |
| JVM focal | 416 tests, 0 failures/errors, 3 skipped |
| Native JUnit focal | 164 tests, 0 failures, 1 skipped |
| Native production build | PASS |
| Native CLI default, explicit portable and explicit reinforced | PASS |
| `make check-all` | PASS |
| `git diff --check` | PASS |

CI candidate `a1cb9629de177cc72276cb7fde741ca689f06610`, [run 48979604332](https://github.com/guillermomolina/protos/actions/runs/48979604332): first attempt 29/30 jobs passed; Native Wayland Clipboard failed. The latest attempt was independently inspected after merge: all 30 listed jobs succeeded, including Native and JVM Wayland interoperability. This is not a first-attempt clean run. Windows and macOS JVM acceptance has not been reported; cross-platform acceptance beyond Linux must not be claimed.

## Independent defect retained

[BUG056 #1477](https://github.com/guillermomolina/protos/issues/1477) tracks the unresolved intermittent Native Clipboard termination. The [first failed job](https://github.com/guillermomolina/protos/actions/runs/48979604332/job/150651688766) and [diagnostic artifact](https://github.com/guillermomolina/protos/actions/runs/48979604332/artifacts/16619397833) identify early termination after the Unicode publication and initiation of ack-1, before the large transfer was verified. The harness lost already-exited guest output and return code; a local Python-only correction and regression passed two focal tests but are not part of this product publication. A later successful attempt does not establish a root cause or repair. No causal link to I194 has been established. Local Podman reproduction has not produced a result log.

I194 is already closed by the merged PR; BUG056 remains independently actionable. Do not treat either the passing retry or the I194 closure as BUG056 completion.
