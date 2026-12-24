# I177 — Verification of formatted output

**Integrated:** 2026-12-24. **Recorded:** 2026-12-24.

**Disposition:** integrated into `main` through [PR #1655](https://github.com/protoslang/protos/pull/1655). With the [comparison of contextual `else` positions](2026-12-23-contextual-else-position-comparison.md), it completes [I177 #1177](https://github.com/protoslang/protos/issues/1177).

## 1. Identity

| Item | PR #1655 |
|---|---|
| Integrated product | [`faaf5d40`](https://github.com/protoslang/protos/commit/faaf5d40e43423193effdbd1cbd6cf29f9beb9c3), `0.4.351-SNAPSHOT` |
| Parent on `main` | `11f02e8c382651fc368918cf1c10f00d60d97596` |
| Substantive head, after the automatic rebase | `216b737c44f28e15661d5797ebb0c1cb74007038` |
| Finalized head | `4610d495d69d6e889671876897957c7933025510` |
| Finalized tree, equal to the integrated tree | `f2400c7890c36d87f7346eea2fe2f7c155453bb2` |
| FULL validation of the substantive head | [CI 51532562892](https://github.com/protoslang/protos/actions/runs/51532562892): 33 of 33 jobs successful |
| CI of the finalized head | [CI 51536904983](https://github.com/protoslang/protos/actions/runs/51536904983): 2 jobs successful, 12 skipped |

Skipped jobs are not new test executions.

## 2. Integrated change

Before this change, `ProtosWholeDocumentFormatter` returned whatever text the bundled formatter produced. The CLI and the LSP share that class. It now admits the text only after these checks:

1. The text is parsed again, without executing it.
2. Its canonical tree has the same meaning as the original. The new `equalsSemantic`, implemented by each canonical node type, ignores source positions.
3. The bundled `Preservation.protos` policy accepts it. A second tool Process runs that policy through the new `PreservesSource.protos` entry.

| Outcome | Result |
|---|---|
| A check rejects the text | `FAILURE` with the original text and a reason. The CLI reports it; the LSP returns no edits |
| The policy fails or does not return a Boolean | `IOException`, like other formatter failures |

Spec impact: none. The [mechanism and its Truffle precedent](https://github.com/protoslang/protos/issues/1177#issuecomment-8001808848) were approved by the owner on 2026-12-23.

## 3. Cost

Measured on the JVM on 2026-12-24 at `3a6cea78f9cbdbb921ae9fc4aebcbe2ebf621d8c`, before the change was written, with a temporary diagnostic that was not published. Each round opened a new runtime host, as a CLI or LSP request does. "Added" covers parsing the result and running the policy in a second Process.

| Document | Rounds | Format | Added | Bare tool start |
|---|---|---:|---:|---:|
| Tiny, cold JVM | 1 | 932 ms | 325 ms | 82 ms |
| Tiny | 5 | 87–195 ms | 72–141 ms | 34–58 ms |
| `Preservation.protos`, about 320 lines | 5 | 291–661 ms | 327–534 ms | 21–38 ms |
| `Structural.protos`, about 2500 lines | 3 | 379–887 ms | 356–618 ms | 22–29 ms |

Each format takes roughly twice as long. A single combined start would save little on real documents, because most of the added time is spent loading and running the policy. The owner accepted this cost on 2026-12-24.

Limits: few rounds with wide variation; the semantic comparison was not included; Native was not measured; the indented comments of both real files were removed first, because of the defect in section 5.

## 4. Validation

| Check | Revision | Result |
|---|---|---|
| Seven affected classes | working tree on `3a6cea78` | 128 run, 1 error |
| `ProtosFormattedOutputVerificationTest`, input corrected | working tree on `3a6cea78` | 4 run, 0 failures |
| `make check-all` | working tree on `3a6cea78` | PASS: 40 Java smoke tests, 1629/1629 Protos tests |
| FULL validation | `216b737c`, prospective finalized candidate | 33 of 33 jobs successful |

The error came from a test input that used a comment position the formatter does not support, not from the verification.

The rejection tests run the production path over a copy of the tool whose formatting entry returns a chosen text. They cover invalid syntax, changed meaning, lost, duplicated, reordered and moved comments, removed grouping, a policy that fails, and a policy that does not return a Boolean. Other tests cover idempotence and the absence of LSP edits after a rejection.

## 5. Outside I177

The formatter fails on documents with a comment at the start of a Closure body. It also failed on a document with a comment after the last expression of a body. This predates I177 and is tracked in [BUG064 #1654](https://github.com/protoslang/protos/issues/1654).
