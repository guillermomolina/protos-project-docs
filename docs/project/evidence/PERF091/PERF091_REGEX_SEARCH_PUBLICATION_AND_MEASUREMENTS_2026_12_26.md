# PERF091 — Regex search cost: publication and measurements

Historical, non-normative evidence for [PERF091 #1781](https://github.com/protoslang/protos/issues/1781).

The search in the issue went from 5,729 to 1,069 ms in the first round on Native, with the same 1,125 matches. The change is entirely in Protos.

## 1. Identity

| Item | Value |
|---|---|
| Pull Request | [#1784](https://github.com/protoslang/protos/pull/1784), merged 2026-12-26 08:53:46 UTC |
| Integrated revision | [`8cf2f0c0a9893a71490fa158d403a4fd60c05cd5`](https://github.com/protoslang/protos/commit/8cf2f0c0a9893a71490fa158d403a4fd60c05cd5), 0.4.391-SNAPSHOT |
| Parent on `main` | `39e37d7666da95af107a8afa3eedd2dd97baa0a3` |
| Substantive head | `51f90acd98b2d878de6f3a081cb50394ce9d381e` |
| Finalized head | `8b54879a2195243dc35678b152f03c10c73f1e91` |
| Common tree of the finalized and integrated revisions | `d985c52398e0f2bed10e625ef24be9bb7bbd629e` |
| FULL validation of the substantive head | [CI 51922656933](https://github.com/protoslang/protos/actions/runs/51922656933): 34 of 34 jobs successful |
| Acceptance of the finalized head | [CI 51924446545](https://github.com/protoslang/protos/actions/runs/51924446545): `protos-pr-exhaustive` successful |

## 2. Integrated change

The changes are in `protos/lib/regex/regex/`, mainly `internal/Matcher.protos`.

- **Impossible starts:** compiling a pattern computes the scalars that can begin a match. The matcher skips all others while no thread is alive. Patterns that may match the empty String are not filtered.
- **`+` and `*`:** when the body always consumes input, `+` keeps no counter, and neither creates a `Map` at each position.
- **Threads:** a thread advances in place and allocates only when it branches or consumes a scalar. States that only lead to another state are resolved when the pattern is compiled.
- **Shared code:** the balanced range union moved from `CompilerClasses.protos` to `Ranges.protos`.
- **Benchmark:** `protos/benchmarks/regex/Run.protos` is new and opt-in. `protos/benchmarks/README.md` documents it.

The dialect, leftmost-first selection, captures, zero-width progression, scalar offsets and the bound of pattern size times input length are preserved. There is no change to `spec/`, Java code, the public API, guides, tutorials or examples. The Regex guide was checked and remains correct.

## 3. Method

- Run by the maintainer on 2026-12-26 on an AMD Ryzen 7 3700X, in the development container.
- The JVM and Native executables were the existing 0.4.387 builds. Both load the Regex library from the checkout, so only the `.protos` files changed between measurements.
- Each workload runs five rounds in its own process. The first round is what a short script pays.
- "Before" is one process per workload. "After" is the median of three processes, except where noted.
- Machine load was not controlled. `decode`, whose code did not change, was also faster in the later runs, so part of each difference may be noise.

## 4. The program in the issue

Search for `[A-Z]+[0-9][0-9][0-9]` over `CHANGELOG.md` at `e06f92ff7` (473,450 scalars), in milliseconds. "Before" comes from the issue, which did not measure the JVM.

| Round | Native before | Native after | JVM after |
|---:|---:|---:|---:|
| 1 | 5,729 | 1,069 | 1,829 |
| 2 | 4,590 | 786 | 992 |
| 3 | 4,284 | 523 | 388 |

## 5. Benchmark

1,024 lines, 95,232 scalars, in milliseconds, before → after.

| Workload | Native, first round | Native, fifth round | JVM, first round | JVM, fifth round |
|---|---:|---:|---:|---:|
| `decode` (control) | 18 → 14 | 20 → 3 | 418 → 274 | 19 → 3 |
| `selective` | 2,530 → 305 | 1,146 → 142 | 4,064 → 1,231 | 667 → 124 |
| `alternatives` | 2,538 → 879 | 1,022 → 319 | 5,185 → 1,616 | 796 → 117 |
| `words` | 3,592 → 1,660 | 2,113 → 800 | 5,628 → 1,967 | 963 → 381 |
| `broad` | 2,415 → 1,130 | 1,026 → 358 | 4,068 → 2,189 | 618 → 190 |
| `short-lines` | 3,100 → 1,480 | 1,443 → 348 | 3,709 → 1,677 | 941 → 302 |

These workloads were last measured before states were resolved at compilation. `split` is the median of three processes; the others are one process.

| Workload | Native, first round | Native, fifth round | JVM, first round | JVM, fifth round |
|---|---:|---:|---:|---:|
| `absent-sequence` | 1,747 → 55 | 672 → 52 | 2,147 → 784 | 532 → 6 |
| `short-lines-absent` | 1,597 → 110 | 1,006 → 70 | 2,086 → 783 | 426 → 17 |
| `split` | 886 → 127 | 497 → 67 | 2,519 → 891 | 135 → 17 |

`absent-literal` was measured only after the first step: 807 → 53 ms in the first Native round.

## 6. Attribution

The cost was attributed by comparing workloads, not with a CPU profile.

- Decoding the subject took under 1% of a first Native search.
- `absent-sequence`, where no match can begin, took 69% of the `selective` time in the first Native round. This confirmed the hypothesis in the issue.
- `broad` cost about as much as `selective`, so skipping positions was not enough. Reading the matcher then pointed to the counters, the `Map` per position and the object per step.
- Copying the text of matches is not the main cost: `split` copies about the same text as `broad` and took 145 ms against 1,814 ms after the first step.

## 7. Validation

Local checks run by the maintainer on the final library code:

| Check | Result |
|---|---|
| Regex focal suite | 144 passed, 0 failed; three tests are new |
| `make check-all` | PASS: 40 Java and 1,633 Protos tests, 0 failures |

## 8. Limits

- Patterns that keep a thread active at almost every position improve less: `broad`, `words` and `short-lines` are about twice as fast in the first Native round. The project owner accepted this result.
- In `broad` and `short-lines`, the first Native round still costs three to four times the fifth. This suggests that warm-up dominates; no profile confirms it.
- Large subjects were measured after the change only with the program in the issue.
