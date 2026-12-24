# AUD027 — Python automation inventory and native Protos capability gaps

**Work item:** [AUD027 / #1644](https://github.com/protoslang/protos/issues/1644).
**Date:** 2026-12-24.
**Status:** final. On 2026-12-24 the project owner accepted deferring the JVM/Native measurements to the first migration pilot and closing AUD027 (section 8).
**Method:** static reading of the pinned revisions below. No Protos program, build or test was run.
**Private repository:** `protos-adoption` is private. Its 16 files are included in every total but appear only as aggregates; the CSV files omit them.
**Authority:** non-normative. Nothing here approves an API, a migration or a bootstrap design.

## 1. Result

- The nine `protoslang` repositories hold 242 tracked Python files on `main`, plus 9 that exist only on other branches: 251 in total.
- 83 are test modules. Of the other 168, 50 should stay in Python or are not automation (31 are benchmark subjects). **118 are migration candidates.**
- **36 of the 118 are blocked** by at least one missing or insufficient capability. 81 need adaptation but have no hard blocker. Only 1 standalone script can be ported as it is: `tools/unicode/generate_grapheme_unicode17_data.py`.
- **The main gap is that a program cannot choose its exit status.** It affects 26 scripts and is the only blocker for 21 of the 36. This audit recommends adding that capability to Protos.
- **The gap is real but not urgent.** No automated caller outside unit tests was found that treats status 2 or 3 differently from 1. Returning 1 for every failure is therefore possible as a temporary measure, but it loses information (section 6.1).
- **Effort is concentrated.** 23 scripts rated XL hold 31,889 of the 60,852 candidate lines. 66 scripts rated S or M hold 14,421. Existing tests add 40,734 lines that would also have to move.
- ZIP, gzip, permission bits, SHA-1, file locks and no-clobber publication are not hard blockers. Protos can start external commands that already do this work. 46 candidates would use at least one; 35 of them would otherwise be blocked.
- Capability is not the only limit. 30 candidates in `protos` build Protos or act as an integration gate, and 17 more test the candidate build. These need a trusted runtime that is not the candidate itself.

"Cleared" means no hard blocker remains. Adaptation, performance and bootstrap conditions still apply.

## 2. Coverage

### 2.1 Pinned revisions

| Repository | Branch | Revision |
|---|---|---|
| protos-project-docs | `main` | `51782cfff4d215370956212b33926b71346eb7c5` |
| protos | `main` | `59a2ddf377170e8124e38d7e4ae494b3d603e44f` |
| protos | `perf080` | `390048379ce823ad0d77e1623069dcadd348e3a9` |
| protos | `plat084-caller-demand-convergence` | `8febd8fbf8121299a90c756898cca65792b5078f` |
| protos | `plat084-lexical-storage` | `8b38b01d31c72e2c72209dccd9caf4b58c5fbcbf` |
| protos | `plat084-phase1-evidence` | `e38968005fc7963ebd99eed219a86122560f759f` |
| protos | `plat084` | `390048379ce823ad0d77e1623069dcadd348e3a9` |
| protos-benchmarks | `github032-build-reuse` | `b2fe3a05502613cf9bf524ebcd472fb2e8c1b1fb` |
| protos-benchmarks | `main` | `4bfff9bc3ca52b4d323e458f088dd615c776eeac` |
| protos-website | `main` | `e3c6fa690d51e8b8677666576f1b9576f5a3f530` |
| protos-website | `old` | `622e3d0996e3f960789c10a4cb872e3b793c87cb` |
| protos-tools | `main` | `bc668c874e1a61fa8b5e19b09eaa5d959e7d0db7` |
| protos-vscode-extension | `automate-marketplace-publishing` | `1747016494944aaa4d2deaa602af6b6377f8c185` |
| protos-vscode-extension | `fix-marketplace-oidc` | `cff736c77d52f8d7a72626319e81f8b66dae6fdb` |
| protos-vscode-extension | `main` | `974f0a4a45b6fa13b98804c42cfcd8db1b970eed` |
| protos-devcontainer | `main` | `eab8d5c7fd537ed8606e399d785b724bf1ec24d2` |
| protos-realworld-example-app | `archive/i153-h1-protos-journal` | `2ac90e2711838869fefd4676c940b6e580d33c11` |
| protos-realworld-example-app | `main` | `f772eb05a74eed9d4bc7f836dacdd1507c15f314` |

`protos-adoption` was read at pinned revisions of its `main` branch and one other branch. They are not listed because the repository is private.

Branches without distinct automation:

- `protos-benchmarks` `github032-build-reuse`, `protos-vscode-extension` `automate-marketplace-publishing` and `fix-marketplace-oidc` are behind `main` with no commits of their own.
- `protos` `perf080` and `plat084` are the same commit. They, `plat084-caller-demand-convergence` and `plat084-lexical-storage` change no Python, shell, workflow or Makefile.
- `protos-website` `old` has an earlier `smoke-production.py`; it is treated as a variant of the one on `main`.

Branch-only Python is included from `plat084-phase1-evidence` (2 files), `archive/i153-h1-protos-journal` (1) and a `protos-adoption` branch (6).

`protos-devcontainer`, `protos-project-docs` and `protos-realworld-example-app` have no tracked `.py` files on `main`. `protos-devcontainer` and `protos-realworld-example-app` have no Python invocations in the build files searched either.

### 2.2 Python embedded in other files

| Location | Operation | Readiness |
|---|---|---|
| `protos` `.github/actions/maven-cache-restore/action.yml:58` | `git ls-files`, SHA-256, step output | Retain: runs before a runtime exists |
| `protos` `.github/workflows/interop-image.yml:33`, `:91` | Read `toolchain.json`; write an indented JSON lock | Retain `:33` (pre-runtime); adapt `:91` |
| `protos` `.github/workflows/interop.yml:116` | Read one JSON field from stdin | Adapt |
| `protos` `.github/workflows/ci-diagnostics.yml:307` | Count test cases in Surefire XML | Adapt |
| `protos` `Makefile:681` | Shard index range check | Adapt; only needs status 0 or 1 |
| `protos` `scripts/native-test.sh:1303`, `:1323`, `:1398` | Call functions of the Python validators in `dist/` | Moves with those validators |
| `protos-benchmarks` `harness/igv_analyzer.sh:194`, `harness/igv-analyzer/Containerfile:117` | Check that JSON parses | Adapt; the container also needs a runtime |
| `protos-benchmarks` `harness/Containerfile:45`, `harness/Containerfile.protos:37` | Assert Python 3.12 | Retain with the Python harness |
| `protos-website` `.github/workflows/publish-image.yml:42`, `:157` | Validate a lock file; read the POM version | Retain: selects the runtime to install |

Some tests and PTY harnesses also write small Python child programs as fixtures. They belong to their parent file and are not counted separately.

### 2.3 External dependencies

The only third-party Python package imported is Playwright, on a `protos-adoption` branch. `protos-tools` loads the system `libvterm` through `ctypes`. External programs such as `git`, `gh`, `mvn`, `docker`, `podman`, `java` and `native-image` are legitimate commands, not hidden Python substitutes.

## 3. Capability matrix

Counts cover the 118 candidates. "Affected" includes blockers inherited through local Python imports. "Only blocker" counts scripts with no other hard blocker.

### 3.1 Blocking capabilities

| Capability | Status | Affected | Used directly | Only blocker | Smallest requirement shown by real use |
|---|---|---:|---:|---:|---|
| `EXIT` Program-selected exit status | MISSING | 26 | 26 | 21 | End an ordinary program with a chosen small status after output is written |
| `KILL` Reliable process-tree termination | PARTIAL | 9 | 6 | 2 | Stop a child and its descendants after a deadline |
| `AFF` CPU affinity and child resource usage | MISSING | 5 | 2 | 1 | Read allowed CPUs; read child CPU usage |
| `SIGH` Cleanup on SIGTERM | PARTIAL | 4 | 3 | 0 | Run owned cleanup when a harness is terminated |
| `PTY` Pseudoterminal | MISSING | 3 | 1 | 0 | Test harnesses only |
| `GETPASS` Hidden terminal input | MISSING | 1 | 1 | 1 | Read one secret without echo |

`FFI` (3 affected) marks `ctypes` or `sqlite3` use inside a Python harness, and `3RD` (2) marks Playwright. Neither is a Protos library gap by itself.

Evidence at `protos` `59a2ddf3`:

- **EXIT.** [`docs/guide/tools/cli.md`](https://github.com/protoslang/protos/blob/59a2ddf377170e8124e38d7e4ae494b3d603e44f/docs/guide/tools/cli.md) gives direct execution statuses 0, 1, 2 and 70; `PROCESS_IO.md` §28.1 adds 130 for interruption. None is selected by the program. Failure is an uncaught Error, which gives status 1 and prints a runtime error. No command started by Protos can change the status of the Protos program itself. The 26 scripts return 2, 3, 130 or a child's status explicitly. Another 59 candidates use `argparse`, whose usage errors return 2. Section 7.2 shows who depends on these values.
- **KILL.** `EXTERNAL_PROCESS.md` §7 makes `terminate()` best-effort and §10 excludes force-kill and process groups. `timeout -k` can enforce a deadline on a command, but does not guarantee that every descendant ends. The 30 candidates that use subprocess timeouts are counted as adaptation.
- **SIGH.** `--cooperative-interrupt` handles SIGINT, not SIGTERM.
- **AFF.** `nproc`, `taskset` and GNU `time` may cover part of this. They were not assessed against the benchmark measurement contract, so it stays classified as blocking.

`PTY` and most `KILL` uses are in test harnesses. They do not justify a public API by themselves.

### 3.2 Covered by an external command

Protos has no library operation with the required contract for these, but `std:io/commands` can start the usual tool. The Issue asks to separate a legitimate command from a workaround that hides a missing reusable capability. For internal automation on Linux this audit treats them as legitimate. `dist/install.sh` already uses `unzip` to list, test, read and extract the same distribution archives.

| Capability | Affected | Used directly | Command | Conditions |
|---|---:|---:|---|---|
| `ZIP-R` ZIP reading | 24 | 17 | `unzip -Z1`, `-Z -l`, `-tqq`, `-p`, `-q -d` | Validate member names before extraction; escape `*`, `?` and `[` in member names; a JAR inside a ZIP needs a temporary file |
| `ZIP-W` ZIP writing | 11 | 9 | `zip -X` | Reproducible output needs fixed file times, fixed time zone, sorted names and a prepared directory; not tested |
| `MODE` Permission bits | 16 | 11 | `chmod`, `stat` | |
| `LINK` No-clobber publication and links | 8 | 3 | `ln`, `ln -s` | `ln` without `-f` fails if the target exists; use `-T` so a directory is not used as a container |
| `GZIP` gzip | 3 | 3 | `gzip -n`, `gzip -dc` | Compressed bytes may differ from the checked-in files produced by Python |
| `SHA1` SHA-1 | 3 | 3 | `git hash-object`, `sha1sum` | Not a security use |
| `LOCK` Advisory file lock | 3 | 3 | `flock -n` as a wrapper | The lock must cover the whole operation, so the script starts under `flock` |

General conditions:

- The script gains a tool dependency. `unzip` is installed by the devcontainer and several benchmark images. `zip` was found in only one image definition, `protos-benchmarks/harness/igv-analyzer/Containerfile`. GitHub runner images were not checked.
- The program needs the execution capability, which gives no filesystem confinement to the child.
- Host paths passed to a command are native strings, separate from Protos `Path` values.
- A program that must work without these tools, for example on Windows, would still need a library. No current script shows that need.

[INC008 #1267](https://github.com/protoslang/protos/issues/1267) already tracks permissions. `publishBytes` also offers no-clobber publication, but needs the reinforced Linux Filesystem mode and a host assurance.

### 3.3 Available or composable

| Operation | Status | Protos mechanism | Condition |
|---|---|---|---|
| Whole files, directories, walk, glob, copy, tree removal | AVAILABLE | `std:io/files`, `std:io/paths` | Inside the granted directory |
| Paths outside the launch directory | BLOCKED | none | [D310 #1660](https://github.com/protoslang/protos/issues/1660); includes system `/tmp` |
| Temporary files (41 candidates) | COMPOSABLE | `createTemporaryDirectory` with `ensure` and `removeTree` | Needs Entropy; no automatic cleanup |
| Arguments and subcommands (75) | AVAILABLE | `std:cli/command_line` | Usage-error status differs, see `EXIT` |
| Child processes with captured output (68) | COMPOSABLE | `std:io/commands` with an in-memory byte sink | Complete environment must be passed explicitly |
| Child timeout (30) | PARTIAL | `timing.observeUntil` and `run.stop()` | No guaranteed kill |
| JSON (79) | AVAILABLE | `std:json/json` | Output is compact; sorted keys and indentation need a helper |
| XML (30) | AVAILABLE | `std:xml/xml` | DTDs are excluded by contract |
| Regular expressions (78) | AVAILABLE | `std:regex/regex` | No look-around or backreferences; up to 20 candidates may need rewritten patterns |
| Text splitting, trimming, prefixes, case (97) | COMPOSABLE | `String` has only `size`, `at`, `each`, `concat`; use regex or local helpers | See section 6 |
| HTTPS requests (9) | AVAILABLE | `std:http/url_client`, `Trust.javaCacerts()` | No redirects; body limit defaults to 32 MiB; timeout composed with Timing |
| HTTP serving (1) | AVAILABLE | `std:http/host` | |
| SHA-256 (41) | AVAILABLE | `std:crypto/sha256`; `sha256sum` for large files | Whole-value only; speed risk below |
| Big-endian integers (5) | COMPOSABLE | `Bytes` and `Integer` bit operations | |
| Concurrency (15) | AVAILABLE | Futures, Actors, isolated parallel execution | Redesign, not a thread translation |
| Dates, CSV, URI, Base64 | AVAILABLE | `std:datetime`, `std:csv`, `std:uri`, `std:text/base64url` | Standard padded Base64 is not provided |
| Loading a sibling script (9) | AVAILABLE | MODULE import | |
| `unittest` (83 test files) | COMPOSABLE | Test Tool, `std:test` | `unittest.mock` patching (9 files) needs injected dependencies |

**SHA-256 speed is an open risk for 22 candidates that hash archives or jars.** PERF052 recorded about 2.1 s for 1,550,857 bytes on Native. PERF075 later reduced the work, but its record states that no matched measurement was made. A distribution archive could still take minutes. `sha256sum` avoids the risk where it is acceptable; otherwise measure first.

**Child launch on Native has conflicting evidence.** The CLI guide says it is not yet verified, while `scripts/native-test.sh` has launch, stream, exit-status and pipeline cases for the Native executable. The guide may be out of date.

### 3.4 The ZIP example

`tools/generate_unicode17_data.py` needs three named members from an archive of known origin. After saving the download, `unzip -p archive.zip UnicodeData.txt` gives each one. Its HTTP download, argument parsing and big-endian output already have a Protos route, so it has no hard blocker.

Across all consumers, reading needs listing, named reads, CRC verification, sizes and Unix modes. Extraction to disk must reject absolute, parent and link members. Nothing uses tar, encryption or ZIP append. `java_build.py`, `build_portable.py` and `build_native.py` need reproducible writing, which is the least certain use of the command.

A Protos ZIP library would remove the tool dependency and the temporary files. It is an optional improvement, not a condition for migration.

## 4. Bootstrap and independent validation

| Boundary | Candidates | Meaning |
|---|---:|---|
| `released` | 46 | Outside `protos`; can use a published runtime |
| `none` | 25 | In `protos`, with no build-order dependency found |
| `pre-runtime` | 20 | Builds Protos, or inspects compiler output before a runtime is accepted |
| `candidate` | 17 | Tests the candidate build from outside |
| `gate` | 10 | Selects or accepts CI evidence, or writes integration metadata |

Rules that follow from the current order:

- `make check` runs `verify_toolchain.py` and the bytecode guards before any runtime is accepted. A clean checkout has no Protos to run them.
- The gates decide whether a candidate may merge. Running them on that candidate would make it its own only verifier.
- A pinned earlier release or retained Python would both avoid this. Choosing between them is outside this audit.
- `protos-website` and `protos-vscode-extension` use Python to install or select their Protos runtime. Those steps have the same constraint.

## 5. Retained in Python

| Group | Reason |
|---|---|
| 31 programs in `protos-benchmarks/cases` | Python is the measured subject |
| Terminal and clipboard observers in `dist`, `tools/ci_interop` and `protos-tools` | Independent evidence about Protos; need PTYs, ioctl or descriptor passing |
| `xml_test_projection.py`, `cldr_data_projection.py` | Independent oracle or input that needs a DTD-capable parser, which `std:xml` excludes |
| `verify_toolchain.py` | Runs before a runtime exists |
| Finished experiment scripts | Historical evidence |
| Package marker files | No behaviour |

These repositories will therefore not become Python-free.

## 6. Proposed roadmap

The order favours reuse and low risk. Each design item needs the owner's approval through its own D Issue.

| Step | Work | Route | Blocked scripts cleared, cumulative |
|---:|---|---|---:|
| 1 | Program-selected exit status | D, then I | 21 of 36 |
| 2 | Process-tree termination and SIGTERM cleanup | D; only if harness migration is wanted | 27 |
| 3 | CPU affinity and child usage | Assess `taskset` and GNU `time` first | 30 |

The other 6 need hidden input (1), PTYs and FFI (3) or Playwright (2). They do not justify new capabilities now.

### 6.1 Why add a selectable exit status

- 26 scripts already use statuses that a Protos program cannot produce. Choosing the status is a basic need of command-line tools.
- Several guards separate "problem found" (1) from "could not check" (2). With a single failure status, that difference is lost.
- Failing through an uncaught Error prints `Runtime error:` on stderr even when the failure is an expected result.
- With the capability, ported scripts keep their contract and their unit tests keep the same expected values.

What the scripts need: choose 0, 1, 2 or 3, or pass on the status of a child, after pending output is written and owned cleanup has run. How this relates to statuses 70 and 130, which the launcher sets, is a design question. The API is not proposed here.

**Temporary alternative.** A script may return 1 for every failure until the capability exists. This would unblock 16 scripts at once and 4 more after changing their unit tests. `dist/publish_d064_oci.py` would still need its documented status 3. It is not recommended as the final result, because it adapts the scripts to hide a missing reusable capability.

### 6.2 Other work

Optional libraries, only if the owner prefers fewer external tools: ZIP with DEFLATE, gzip sharing it, permission bits and SHA-1.

Work already open that this roadmap depends on:

- [I219 #1662](https://github.com/protoslang/protos/issues/1662): default grants for local programs. Without it every ported script needs several `--allow-*` options.
- [D310 #1660](https://github.com/protoslang/protos/issues/1660): host paths. It matters early, because nine VS Code validators receive fixed `/tmp` paths.
- [D309 #1659](https://github.com/protoslang/protos/issues/1659): interpreter line. Useful, not a blocker.

Three further questions for the owner:

- **Exit status.** Approve opening a D Issue for a program-selected exit status (section 6.1).
- **Text helpers.** 97 of 118 candidates split, trim or test text. The Package Tool, Test Tool and `std:i18n` already carry private splitting helpers. This is not a hard blocker, but a small shared text module would affect more scripts than any other item here. I recommend deciding it alongside step 1.
- **External tools.** Confirm that `zip`, `unzip`, `gzip`, `flock` and coreutils are acceptable dependencies for internal automation.

### 6.3 Suggested pilots

These are proposals only; no migration is authorized. The first two do not need step 1.

1. `tools/unicode/generate_grapheme_unicode17_data.py`: no blocker, and its output can be compared byte for byte with the checked-in files.
2. `tools/generate_unicode17_data.py`: no blocker using `unzip`, with the same kind of comparison.
3. `scripts/legacy_execution_guard.py`: exit status, Git and text processing, after step 1. Rated M, with existing unit tests.

## 7. Contracts, callers and effort

[`AUD027_CONTRACTS_2026_12_24.csv`](AUD027_CONTRACTS_2026_12_24.csv) has one row for each of the 108 candidates in public repositories: purpose, inputs, outputs, exit contract, who depends on the status, external programs, authority, callers, concurrency and platform notes, test strategy, existing tests and effort. Appendix B shows the main columns.

### 7.1 Callers

| Situation | Candidates |
|---|---:|
| Named in a Makefile, workflow, package script, shell script or acceptance script | 62 |
| Reached only through another Python script | 33 |
| No automated caller found | 23 |

The 23 are manual release commands, data generators, smoke tests and investigations. They have the least integration risk. Some may no longer be needed; for example, no reference was found to the two `i101_literal_one_compilation` scripts. Confirm that before porting them.

### 7.2 Who depends on the exit status

| Dependency | The 26 `EXIT` scripts | Those with no other blocker (21) |
|---|---:|---:|
| Callers need only zero or non-zero | 17 | 16 |
| Unit tests expect a specific value; no other caller does | 8 | 4 |
| Documented for the operator | 1 | 1 |

make, npm, workflow steps, `test_acceptance.js` and `publication_validation.py` only test for a non-zero status. `benchmark.py`, `publication_validation.py` and `java_slow_test_guard.py run` pass on a child's status, but no automated consumer of the exact value was found.

### 7.3 Effort

Effort is a relative size for porting the script itself. It is not a time estimate.

| Size | Rule | Candidates | Lines |
|---|---|---:|---:|
| S | Under 150 lines | 25 | 1,939 |
| M | 150 to 499 | 41 | 12,482 |
| L | 500 to 1,499 | 29 | 14,542 |
| XL | 1,500 or more | 23 | 31,889 |

A script moves up one size when it has two or more of these factors: a blocker other than exit status, a bootstrap or gate role, concurrency, child timeouts, regular expressions that may need rewriting, HTTP serving, reproducible ZIP output, or three or more local dependencies. The counts above include that adjustment. Building a missing capability and porting the tests are excluded.

### 7.4 Tests

74 candidates have tests that import or run them, in 73 files with 40,734 lines, and 2 more have a built-in `--self-test`. The other 42 have none: 22 are in `protos-vscode-extension`, where the acceptance run exercises most of them. For those 42, record reference results from the Python version before porting.

The strategy depends on the kind of script:

- Generators and builders: compare output byte for byte.
- Validators and gates: run both versions on the same accepted and rejected inputs.
- Scripts that change GitHub or a registry: replay recorded requests against a local fake, never the live service.
- Test harnesses: also run them against an executable with a planted fault, so that a harness that always passes is detected.

## 8. Limits of this audit

- The external commands in section 3.2 were chosen by reading, not by running them against these scripts.
- Readiness comes from syntax-tree analysis of each file's imports and calls, plus local imports. Selected scripts were also read by hand. Not every script was read line by line.
- In [`AUD027_CONTRACTS_2026_12_24.csv`](AUD027_CONTRACTS_2026_12_24.csv), arguments, environment, exit codes and callers were extracted by program and then reviewed. Purposes, outputs, external programs and exit dependencies were written by hand from docstrings, messages and selected code. Subcommands built from variables may be missing from the inputs.
- Callers were searched in the pinned `main` snapshots. Use from a maintainer's shell, another machine or an unlisted repository would not appear.
- Full contracts cover the 118 candidates. Test modules and retained scripts have only the readiness data in [`AUD027_SCRIPTS_2026_12_24.csv`](AUD027_SCRIPTS_2026_12_24.csv).
- Effort sizes follow a mechanical rule and have not been checked against a real port.
- The regular-expression count is a pattern search and may include false positives.
- No JVM or Native comparison of startup, memory or speed was made. The Issue requires representative measurements, and project rules reserve running programs for the maintainer.
- Existing work was searched by Issue title, plus the bodies of the Issues linked here. A matching proposal inside another body could have been missed.

The project owner accepted this last omission on 2026-12-24: the JVM and Native measurements move to the first migration pilot, where the Python and Protos versions of the same script can be compared. They have not been made, and no pilot is allocated or authorized yet.

The capability gaps continue as separate design decisions, all unresolved: D312 [#1673](https://github.com/protoslang/protos/issues/1673) (exit status), D313 [#1674](https://github.com/protoslang/protos/issues/1674) (process trees), D314 [#1675](https://github.com/protoslang/protos/issues/1675) (termination requests), D315 [#1676](https://github.com/protoslang/protos/issues/1676) (CPU affinity and usage), D316 [#1677](https://github.com/protoslang/protos/issues/1677) (hidden input), D317 [#1678](https://github.com/protoslang/protos/issues/1678) (pseudoterminals) and D318 [#1679](https://github.com/protoslang/protos/issues/1679) (text operations).

## Appendix A. Per-script readiness

Tests, package markers and benchmark subjects are omitted here and included in [`AUD027_SCRIPTS_2026_12_24.csv`](AUD027_SCRIPTS_2026_12_24.csv). `READY` has no known adaptation, `ADAPT` has no hard blocker, `BLOCKED` has at least one, and `RETAIN` should stay. "External command" lists capabilities from section 3.2, including inherited ones.

| Script | Lines | Readiness | Blockers (inherited in italics) | External command | Boundary |
|---|---:|---|---|---|---|
| `protos-benchmarks` `benchmark.py` | 1000 | BLOCKED | EXIT | - | released |
| `protos-benchmarks` `harness/bytecode_size_runtime.py` | 344 | BLOCKED | *AFF* | - | released |
| `protos-benchmarks` `harness/case_index.py` | 202 | ADAPT | - | GZIP | released |
| `protos-benchmarks` `harness/compiler_trace.py` | 319 | ADAPT | - | - | released |
| `protos-benchmarks` `harness/graph_evidence.py` | 2053 | ADAPT | - | - | released |
| `protos-benchmarks` `harness/jit_timeline.py` | 325 | ADAPT | - | - | released |
| `protos-benchmarks` `harness/measure_diagnostics.py` | 382 | ADAPT | - | - | released |
| `protos-benchmarks` `harness/measure_graphs.py` | 4446 | BLOCKED | EXIT, *AFF* | GZIP | released |
| `protos-benchmarks` `harness/measure_protos.py` | 2462 | BLOCKED | AFF, EXIT | - | released |
| `protos-benchmarks` `harness/measurement_support.py` | 317 | ADAPT | - | - | released |
| `protos-benchmarks` `harness/retained_results.py` | 565 | ADAPT | - | GZIP | released |
| `protos-benchmarks` `harness/workload_catalog.py` | 192 | ADAPT | - | - | released |
| `protos-benchmarks` `results/experiments/cold-first-call-2026-12-21/analyze_cold_samples.py` | 83 | RETAIN | retained one-off evidence for a finished experiment | - | released |
| `protos-realworld-example-app@archive_i153-h1-protos-journal` `src/tests/restart-integration.py` | 393 | BLOCKED | KILL | - | released |
| `protos-tools` `applications/editor/acceptance/editor_pty.py` | 4886 | RETAIN | independent PTY/Wayland observer of Protos terminal or clipboard behaviour | - | released |
| `protos-tools` `applications/editor/acceptance/replay_terminal_evidence.py` | 192 | RETAIN | independent PTY/Wayland observer of Protos terminal or clipboard behaviour | - | released |
| `protos-tools` `applications/editor/acceptance/terminal_observation.py` | 297 | RETAIN | independent PTY/Wayland observer of Protos terminal or clipboard behaviour | - | released |
| `protos-vscode-extension` `scripts/install_locked_protos_runtime.py` | 274 | ADAPT | - | MODE, ZIP-R | released |
| `protos-vscode-extension` `test/ci002_diagnostics_validate.py` | 110 | ADAPT | - | - | released |
| `protos-vscode-extension` `test/ci002_named_format_validate.py` | 53 | ADAPT | - | - | released |
| `protos-vscode-extension` `test/ci002_named_signature_validate.py` | 76 | ADAPT | - | - | released |
| `protos-vscode-extension` `test/ci002_run_validate.py` | 38 | ADAPT | - | - | released |
| `protos-vscode-extension` `test/clean_install_make_vsix.py` | 48 | ADAPT | - | ZIP-W | released |
| `protos-vscode-extension` `test/clean_install_validate.py` | 34 | ADAPT | - | - | released |
| `protos-vscode-extension` `test/clean_run_make_vsix.py` | 44 | ADAPT | - | ZIP-W | released |
| `protos-vscode-extension` `test/clean_run_validate.py` | 35 | ADAPT | - | - | released |
| `protos-vscode-extension` `test/debug_harness_make_vsix.py` | 41 | ADAPT | - | ZIP-W | released |
| `protos-vscode-extension` `test/debug_harness_validate.py` | 50 | ADAPT | - | - | released |
| `protos-vscode-extension` `test/formatting_fake_server.py` | 245 | BLOCKED | EXIT | - | released |
| `protos-vscode-extension` `test/formatting_harness_make_vsix.py` | 66 | ADAPT | - | ZIP-W | released |
| `protos-vscode-extension` `test/formatting_harness_validate.py` | 96 | ADAPT | - | - | released |
| `protos-vscode-extension` `test/formatting_real_harness_validate.py` | 83 | ADAPT | - | - | released |
| `protos-vscode-extension` `test/released_formatter_acceptance.py` | 364 | ADAPT | - | - | released |
| `protos-vscode-extension` `test/validate_extension.py` | 550 | BLOCKED | EXIT | - | released |
| `protos-vscode-extension` `test/validate_grammar.py` | 262 | BLOCKED | EXIT | - | released |
| `protos-vscode-extension` `test/validate_packaging.py` | 193 | BLOCKED | EXIT | - | released |
| `protos-vscode-extension` `test/validate_release_version.py` | 134 | BLOCKED | EXIT | - | released |
| `protos-vscode-extension` `test/validate_reproducibility.py` | 111 | BLOCKED | EXIT | ZIP-R | released |
| `protos-vscode-extension` `test/validate_vsix.py` | 122 | BLOCKED | EXIT | ZIP-R | released |
| `protos-website` `scripts/smoke-production.py` | 564 | ADAPT | - | - | released |
| `protos` `dist/build_artifact_set.py` | 509 | ADAPT | - | ZIP-R | pre-runtime |
| `protos` `dist/build_ffm_provider.py` | 229 | ADAPT | - | ZIP-R, ZIP-W | pre-runtime |
| `protos` `dist/build_native.py` | 815 | ADAPT | - | MODE, ZIP-R, ZIP-W | pre-runtime |
| `protos` `dist/build_portable.py` | 547 | ADAPT | - | MODE, ZIP-R, ZIP-W | pre-runtime |
| `protos` `dist/clipboard_tests/clipboard_wayland.py` | 1083 | RETAIN | independent PTY/Wayland observer of Protos terminal or clipboard behaviour | - | none |
| `protos` `dist/clipboard_tests/clipboard_wayland_compositor.py` | 181 | RETAIN | independent PTY/Wayland observer of Protos terminal or clipboard behaviour | - | none |
| `protos` `dist/commit_release_candidate.py` | 307 | ADAPT | - | - | none |
| `protos` `dist/consolidate_changelog.py` | 253 | ADAPT | - | MODE | none |
| `protos` `dist/materialize_release_candidate.py` | 296 | ADAPT | - | - | none |
| `protos` `dist/native_elf.py` | 351 | ADAPT | - | - | pre-runtime |
| `protos` `dist/prepare_release.py` | 343 | ADAPT | - | ZIP-R | none |
| `protos` `dist/prepare_release_candidate_worktree.py` | 349 | ADAPT | - | - | none |
| `protos` `dist/prepare_release_metadata.py` | 367 | ADAPT | - | ZIP-R | none |
| `protos` `dist/publish_d064_oci.py` | 580 | BLOCKED | EXIT | LOCK, ZIP-R | none |
| `protos` `dist/publish_release.py` | 1035 | ADAPT | - | ZIP-R | none |
| `protos` `dist/release_asset_envelope.py` | 1016 | ADAPT | - | ZIP-R | none |
| `protos` `dist/release_identity.py` | 215 | ADAPT | - | - | none |
| `protos` `dist/terminal_screen_pty.py` | 4442 | RETAIN | independent PTY/Wayland observer of Protos terminal or clipboard behaviour | - | none |
| `protos` `dist/test_external_foreign_providers.py` | 1903 | BLOCKED | FFI, KILL, *PTY* | MODE, ZIP-R, ZIP-W | candidate |
| `protos` `dist/transition_release_candidate_version.py` | 279 | ADAPT | - | - | none |
| `protos` `dist/validate_native.py` | 2970 | BLOCKED | AFF, PTY, *FFI*, *KILL* | LINK, MODE, ZIP-R, ZIP-W | candidate |
| `protos` `dist/validate_release_candidate.py` | 329 | ADAPT | - | ZIP-R | candidate |
| `protos` `dist/verify_candidate_archive_identity.py` | 498 | ADAPT | - | ZIP-R | candidate |
| `protos` `dist/verify_portable.py` | 298 | ADAPT | - | ZIP-R | candidate |
| `protos` `dist/verify_release_candidate_lineage.py` | 400 | ADAPT | - | - | candidate |
| `protos` `dist/verify_release_metadata.py` | 243 | ADAPT | - | ZIP-R | candidate |
| `protos` `scripts/directory_file_limit.py` | 334 | BLOCKED | EXIT | - | none |
| `protos` `scripts/i154-cli-service-http-smoke.py` | 157 | ADAPT | - | - | candidate |
| `protos` `scripts/i157-entropy-smoke.py` | 263 | ADAPT | - | - | candidate |
| `protos` `scripts/i163-clock-smoke.py` | 110 | ADAPT | - | - | candidate |
| `protos` `scripts/i180-cli-module-reference-http-smoke.py` | 148 | ADAPT | - | - | candidate |
| `protos` `scripts/i185-source-lexer-conformance.py` | 571 | ADAPT | - | ZIP-R | candidate |
| `protos` `scripts/i185-source-lexer-native-smoke.py` | 178 | ADAPT | - | - | candidate |
| `protos` `scripts/i189-source-parser-native-smoke.py` | 145 | ADAPT | - | - | candidate |
| `protos` `scripts/i190-a.py` | 668 | BLOCKED | KILL | - | candidate |
| `protos` `scripts/issue_intake.py` | 1296 | BLOCKED | EXIT | - | none |
| `protos` `scripts/legacy_execution_guard.py` | 434 | BLOCKED | EXIT | - | none |
| `protos` `scripts/maven_local_repository_harness.py` | 339 | BLOCKED | EXIT, *KILL*, *SIGH* | SHA1 | none |
| `protos` `scripts/native-test-dap-stacktrace.py` | 264 | ADAPT | - | - | candidate |
| `protos` `scripts/native-test-lsp-workspace-symbols.py` | 378 | ADAPT | - | - | candidate |
| `protos` `scripts/project_status_sync.py` | 1964 | BLOCKED | EXIT | - | none |
| `protos` `scripts/publication_race_harness.py` | 449 | BLOCKED | EXIT, KILL, SIGH | - | none |
| `protos` `scripts/publication_validation.py` | 541 | BLOCKED | EXIT, KILL, SIGH | - | gate |
| `protos` `scripts/source_style_guard.py` | 392 | BLOCKED | EXIT | - | none |
| `protos` `scripts/validation_impact.py` | 541 | ADAPT | - | - | gate |
| `protos` `tools/ci_interop/artifacts.py` | 993 | BLOCKED | *AFF*, *FFI*, *KILL*, *PTY* | LINK, MODE, ZIP-R, ZIP-W | gate |
| `protos` `tools/ci_interop/java_build.py` | 382 | ADAPT | - | MODE, ZIP-R, ZIP-W | gate |
| `protos` `tools/ci_interop/wayland.py` | 196 | RETAIN | independent PTY/Wayland observer of Protos terminal or clipboard behaviour | - | none |
| `protos` `tools/ci_java_test_shards.py` | 265 | ADAPT | - | - | gate |
| `protos` `tools/ci_protos_test_shards.py` | 251 | ADAPT | - | - | gate |
| `protos` `tools/ci_validation_aggregate.py` | 716 | ADAPT | - | MODE | gate |
| `protos` `tools/diagnostics/i091_boundary_review.py` | 504 | ADAPT | - | - | none |
| `protos` `tools/diagnostics/numeric_dependency_census.py` | 286 | ADAPT | - | - | none |
| `protos` `tools/generate_unicode17_data.py` | 401 | ADAPT | - | ZIP-R | none |
| `protos` `tools/i101_literal_one_compilation.py` | 202 | ADAPT | - | - | pre-runtime |
| `protos` `tools/i101_literal_one_compilation_tiers.py` | 257 | ADAPT | - | - | pre-runtime |
| `protos` `tools/i101_local_binding_graph.py` | 251 | ADAPT | - | - | pre-runtime |
| `protos` `tools/i18n/cldr_data_projection.py` | 722 | RETAIN | reference oracle: needs an independent DTD-capable parser that std:xml excludes by contract | - | none |
| `protos` `tools/java_bytecode_api_pe_guard.py` | 958 | BLOCKED | EXIT | - | pre-runtime |
| `protos` `tools/java_generated_bytecode_bci_compilation_check.py` | 227 | ADAPT | - | - | pre-runtime |
| `protos` `tools/java_generated_bytecode_bci_pe_guard.py` | 1080 | BLOCKED | EXIT | - | pre-runtime |
| `protos` `tools/java_local_accessor_pe_guard.py` | 838 | BLOCKED | EXIT | - | pre-runtime |
| `protos` `tools/java_local_range_operand_pe_guard.py` | 790 | BLOCKED | EXIT | - | pre-runtime |
| `protos` `tools/java_local_range_pe_guard.py` | 2935 | BLOCKED | EXIT | - | pre-runtime |
| `protos` `tools/java_slow_test_guard.py` | 539 | BLOCKED | EXIT | - | pre-runtime |
| `protos` `tools/java_slow_test_policy.py` | 358 | ADAPT | - | - | pre-runtime |
| `protos` `tools/markdown_data_projection.py` | 488 | ADAPT | - | SHA1 | none |
| `protos` `tools/merge_metadata/coordinate.py` | 531 | ADAPT | - | MODE, ZIP-R | gate |
| `protos` `tools/merge_metadata/evidence.py` | 702 | ADAPT | - | MODE, ZIP-R | gate |
| `protos` `tools/merge_metadata/finalize.py` | 862 | ADAPT | - | MODE | gate |
| `protos` `tools/native_runtime_compilation_gate.py` | 1777 | BLOCKED | EXIT | - | pre-runtime |
| `protos` `tools/toml_test_projection.py` | 669 | ADAPT | - | SHA1 | none |
| `protos` `tools/truffle_compilation_gate.py` | 530 | ADAPT | - | - | pre-runtime |
| `protos` `tools/truffle_jvm_launch.py` | 160 | ADAPT | - | - | pre-runtime |
| `protos` `tools/truffle_root_diagnostic.py` | 800 | ADAPT | - | - | pre-runtime |
| `protos` `tools/unicode/generate_grapheme_unicode17_data.py` | 170 | READY | - | - | none |
| `protos` `tools/verify_toolchain.py` | 2342 | RETAIN | runs before any Protos runtime is built or installed | - | pre-runtime |
| `protos` `tools/xml/xml_projection_programs.py` | 348 | ADAPT | - | - | none |
| `protos` `tools/xml/xml_test_projection.py` | 632 | RETAIN | reference oracle: needs an independent DTD-capable parser that std:xml excludes by contract | - | none |
| `protos@plat084-phase1-evidence` `src/test/fixtures/plat084-phase1/materialize.py` | 144 | RETAIN | branch-only experiment evidence | - | none |
| `protos@plat084-phase1-evidence` `src/test/fixtures/plat084-phase1/run.py` | 349 | RETAIN | branch-only experiment evidence | - | none |

The 10 `protos-adoption` candidates are omitted: 4 are blocked and 6 need adaptation. All are in the `released` boundary.

## Appendix B. Per-script purpose, callers and effort

Candidates only. "Existing tests" counts test files that import or run the script. The remaining fields are in [`AUD027_CONTRACTS_2026_12_24.csv`](AUD027_CONTRACTS_2026_12_24.csv). Callers with a line number are direct invocations. The 10 `protos-adoption` candidates are omitted.

| Script | Purpose | Callers | Exit contract | Existing tests | Effort |
|---|---|---|---|---:|---|
| `protos-benchmarks` `benchmark.py` | Single entry point: validate the catalogue, prepare, measure and report | Makefile (all targets, through HARNESS) | 0; 1 invalid; 2 usage; 3 missing image; or the status of a child | 3 | L |
| `protos-benchmarks` `harness/bytecode_size_runtime.py` | Prepare and compile the bytecode-size instrument | named or run by benchmark.py; imported by harness/measure_graphs.py | 0 success; 1 on any failure; 2 usage | 1 | L |
| `protos-benchmarks` `harness/case_index.py` | Build or check the index of retained results | Makefile:76,79 | 0 success; 1 on any failure; 2 usage | 1 | M |
| `protos-benchmarks` `harness/compiler_trace.py` | Split and parse compiler trace records | imported by harness/graph_evidence.py | Raises an exception to its caller | 1 | M |
| `protos-benchmarks` `harness/graph_evidence.py` | Derive graph structure from retained trace and graph data | imported by harness/retained_results.py harness/measure_graphs.py | Raises an exception to its caller | 3 | XL |
| `protos-benchmarks` `harness/jit_timeline.py` | Relate JFR events to benchmark sample windows | imported by harness/measure_protos.py | Raises an exception to its caller | 1 | M |
| `protos-benchmarks` `harness/measure_diagnostics.py` | Analyse a JVM measurement log | imported by harness/measure_protos.py | 0 success; 1 on any failure; 2 usage | 1 | M |
| `protos-benchmarks` `harness/measure_graphs.py` | Capture and compare compiled graphs across languages | named or run by benchmark.py | 0; 1 invalid; 2 usage; 3 unsupported surface | 4 | XL |
| `protos-benchmarks` `harness/measure_protos.py` | Measure one Protos checkout or a peer language | named or run by benchmark.py; imported by harness/measure_graphs.py harness/bytecode_size_runtime.py | 0; 1 invalid; 2 usage; 3 unsupported surface | 4 | XL |
| `protos-benchmarks` `harness/measurement_support.py` | Metadata collection and timing statistics | imported by harness/measure_protos.py | Raises an exception to its caller | 1 | M |
| `protos-benchmarks` `harness/retained_results.py` | Reduce benchmark artifacts to retained summaries | imported by harness/case_index.py | 0 success; 1 on any failure; 2 usage | 1 | L |
| `protos-benchmarks` `harness/workload_catalog.py` | Load and validate the workload catalogue | imported by benchmark.py harness/measure_protos.py harness/measure_graphs.py | Raises an exception to its caller | 2 | M |
| `protos-realworld-example-app@archive_i153-h1-protos-journal` `src/tests/restart-integration.py` | Test server restart, crash recovery and corruption refusal | Makefile:67 | 0 success; 1 on any failure | 0 | L |
| `protos-vscode-extension` `scripts/install_locked_protos_runtime.py` | Download, verify and extract the locked Protos runtime | scripts/test_acceptance.js:845 | 0 success; 1 on any failure | 0 | M |
| `protos-vscode-extension` `test/ci002_diagnostics_validate.py` | Check the diagnostics result captured from VS Code | scripts/test_acceptance.js:904,1022,1105,1203 | 0 success; 1 on any failure | 0 | S |
| `protos-vscode-extension` `test/ci002_named_format_validate.py` | Check the named-argument formatting result | scripts/test_acceptance.js:1134 | 0 success; 1 on any failure | 0 | S |
| `protos-vscode-extension` `test/ci002_named_signature_validate.py` | Check the signature-help result | scripts/test_acceptance.js:1120 | 0 success; 1 on any failure | 0 | S |
| `protos-vscode-extension` `test/ci002_run_validate.py` | Check the run-command result | scripts/test_acceptance.js:1068,1164,1218 | 0 success; 1 on any failure | 0 | S |
| `protos-vscode-extension` `test/clean_install_make_vsix.py` | Build the clean-install test VSIX | scripts/test_acceptance.js:919 | 0 success; 1 on any failure | 0 | S |
| `protos-vscode-extension` `test/clean_install_validate.py` | Check the clean-install result | scripts/test_acceptance.js:921 | 0 success; 1 on any failure | 0 | S |
| `protos-vscode-extension` `test/clean_run_make_vsix.py` | Build the run-command test VSIX | scripts/test_acceptance.js:936,1067,1163,1217 | 0 success; 1 on any failure | 0 | S |
| `protos-vscode-extension` `test/clean_run_validate.py` | Check the real-run result | scripts/test_acceptance.js:938 | 0 success; 1 on any failure | 0 | S |
| `protos-vscode-extension` `test/debug_harness_make_vsix.py` | Build the debugger test VSIX | scripts/test_acceptance.js:953,1086,1184,1236 | 0 success; 1 on any failure | 0 | S |
| `protos-vscode-extension` `test/debug_harness_validate.py` | Check the debugger result | scripts/test_acceptance.js:955,1087,1185,1237 | 0 success; 1 on any failure | 0 | S |
| `protos-vscode-extension` `test/formatting_fake_server.py` | Act as a fake `protos` language server for formatter tests | scripts/test_acceptance.js:415 | 0; 2 wrong arguments | 0 | M |
| `protos-vscode-extension` `test/formatting_harness_make_vsix.py` | Build the formatting test VSIX | scripts/test_acceptance.js:903,972,991,1021… | 0 success; 1 on any failure | 0 | S |
| `protos-vscode-extension` `test/formatting_harness_validate.py` | Check the fake-server formatting result | scripts/test_acceptance.js:974 | 0 success; 1 on any failure | 0 | S |
| `protos-vscode-extension` `test/formatting_real_harness_validate.py` | Check the real-server formatting result | scripts/test_acceptance.js:993,1037,1253 | 0 success; 1 on any failure | 0 | S |
| `protos-vscode-extension` `test/released_formatter_acceptance.py` | Run the released formatter over its corpus | scripts/test_acceptance.js:870 | 0 success; 1 on any failure | 0 | M |
| `protos-vscode-extension` `test/validate_extension.py` | Check the structure and CI contract of the extension | package.json:135 | 0; 2 on any failure | 0 | L |
| `protos-vscode-extension` `test/validate_grammar.py` | Check the TextMate grammar and fixtures | package.json:134 | 0; 2 on any failure | 0 | M |
| `protos-vscode-extension` `test/validate_packaging.py` | Check packaging metadata and commands | package.json:136 | 0; 2 on any failure | 0 | M |
| `protos-vscode-extension` `test/validate_release_version.py` | Check that the version agrees with its release tag | package.json:137 | 0; 2 on any failure | 0 | S |
| `protos-vscode-extension` `test/validate_reproducibility.py` | Build the VSIX again and compare it | package.json:145; scripts/test_acceptance.js:807 | 0; 2 on any failure | 0 | S |
| `protos-vscode-extension` `test/validate_vsix.py` | Check the contents of a built VSIX | package.json:145; scripts/test_acceptance.js:769 | 0; 2 on any failure | 0 | S |
| `protos-website` `scripts/smoke-production.py` | Test a running website over HTTP | Makefile:137,140 | 0 success; 1 on any failure; 2 usage | 0 | L |
| `protos` `dist/build_artifact_set.py` | Build or verify the native, portable and D064 artifact set | Makefile:974,977; imported by tools/ci_interop/artifacts.py dist/publish_d064_oci.py | 0 success; 1 on any failure; 2 usage | 2 | L |
| `protos` `dist/build_ffm_provider.py` | Package the optional FFM provider as a JAR | imported by tools/ci_interop/artifacts.py dist/test_external_foreign_providers.py | 0 success; 1 on any failure; 2 usage | 1 | L |
| `protos` `dist/build_native.py` | Assemble the native distribution archive | protos-website:.github/workflows/publish-image.yml:161; named or run by dist/prepare_release.py dist/build_artifact_set.py; imported by tools/ci_interop/artifacts.py | 0 success; 1 on any failure; 2 usage | 3 | XL |
| `protos` `dist/build_portable.py` | Assemble the portable JVM distribution archive | Makefile:916,985; named or run by dist/prepare_release.py dist/build_artifact_set.py; imported by tools/ci_interop/artifacts.py | 0 success; 1 on any failure; 2 usage | 2 | XL |
| `protos` `dist/commit_release_candidate.py` | Commit the release version change in a detached worktree | imported by dist/materialize_release_candidate.py | 0 success; 1 on any failure; 2 usage | 2 | M |
| `protos` `dist/consolidate_changelog.py` | Fold pending changelog fragments into the changelog | imported by tools/merge_metadata/finalize.py | 0 success; 1 on any failure; 2 usage | 1 | M |
| `protos` `dist/materialize_release_candidate.py` | Create or resume one detached release candidate | imported by dist/prepare_release.py | 0 success; 1 on any failure; 2 usage | 1 | M |
| `protos` `dist/native_elf.py` | Inspect ELF dependencies and symbol versions | imported by tools/ci_interop/artifacts.py dist/validate_native.py dist/release_asset_envelope.py dist/build_native.py | Raises an exception to its caller | 1 | M |
| `protos` `dist/prepare_release.py` | Prepare and validate a whole release candidate | no automated caller found; manual | 0 success; 1 on any failure; 2 usage | 1 | M |
| `protos` `dist/prepare_release_candidate_worktree.py` | Create the detached candidate worktree | imported by dist/transition_release_candidate_version.py dist/prepare_release.py dist/materialize_release_candidate.py dist/commit_release_candidate.py | 0 success; 1 on any failure; 2 usage | 4 | M |
| `protos` `dist/prepare_release_metadata.py` | Write release notes, checksums and manifest | named or run by dist/prepare_release.py; imported by dist/verify_release_metadata.py dist/validate_release_candidate.py dist/release_asset_envelope.py | 0 success; 1 on any failure; 2 usage | 3 | M |
| `protos` `dist/publish_d064_oci.py` | Publish the D064 artifact to GHCR | Makefile:982 | 0; 1 failure; 3 published but not public | 1 | L |
| `protos` `dist/publish_release.py` | Publish an authorized release | no automated caller found; manual | 0 success; 1 on any failure; 2 usage | 1 | L |
| `protos` `dist/release_asset_envelope.py` | Build and verify a multi-asset release envelope | imported by dist/verify_release_metadata.py dist/prepare_release_metadata.py dist/prepare_release.py | Raises an exception to its caller | 1 | L |
| `protos` `dist/release_identity.py` | Resolve the version and source identity of a checkout | imported by tools/merge_metadata/finalize.py tools/ci_interop/artifacts.py dist/verify_portable.py dist/consolidate_changelog.py dist/build_portable.py dist/build_native.py dist/build_artifact_set.py | Raises an exception to its caller | 2 | M |
| `protos` `dist/test_external_foreign_providers.py` | Test external providers against a built distribution | Makefile:914,917; imported by tools/ci_interop/artifacts.py dist/validate_native.py | 0 success; 1 on any failure; 2 usage | 3 | XL |
| `protos` `dist/transition_release_candidate_version.py` | Change only the version in the candidate `pom.xml` | imported by tools/merge_metadata/finalize.py dist/materialize_release_candidate.py dist/commit_release_candidate.py | 0 success; 1 on any failure; 2 usage | 3 | M |
| `protos` `dist/validate_native.py` | Validate an extracted native distribution end to end | imported by tools/ci_interop/wayland.py tools/ci_interop/artifacts.py | 0 success; 1 on any failure; 2 usage | 5 | XL |
| `protos` `dist/validate_release_candidate.py` | Check a release candidate, its envelope and audit | imported by dist/publish_release.py dist/prepare_release.py | 0 success; 1 on any failure; 2 usage | 1 | M |
| `protos` `dist/verify_candidate_archive_identity.py` | Check the identity of the stored candidate archive | no automated caller found; manual | 0 success; 1 on any failure; 2 usage | 1 | M |
| `protos` `dist/verify_portable.py` | Check archive identity and checksums without running it | dist/validate_portable.sh:79,84,98; imported by tools/ci_interop/artifacts.py | 0 success; 1 on any failure; 2 usage | 2 | M |
| `protos` `dist/verify_release_candidate_lineage.py` | Check the ancestry of the release candidate | no automated caller found; manual | 0 success; 1 on any failure; 2 usage | 1 | M |
| `protos` `dist/verify_release_metadata.py` | Check a release envelope against its archive | named or run by dist/publish_release.py dist/prepare_release.py; imported by dist/validate_release_candidate.py | 0 success; 1 on any failure; 2 usage | 2 | M |
| `protos` `scripts/directory_file_limit.py` | Enforce the limit of files per directory | Makefile:994,997,1006,1009 | 0; 1 over the limit; 2 cannot inspect | 1 | M |
| `protos` `scripts/i154-cli-service-http-smoke.py` | Test a CLI service over TCP and HTTP | no automated caller found; manual | 0 success; 1 on any failure | 0 | M |
| `protos` `scripts/i157-entropy-smoke.py` | Test Entropy permissions and generation | no automated caller found; manual | 0 success; 1 on any failure; 2 usage | 0 | M |
| `protos` `scripts/i163-clock-smoke.py` | Test Clock behaviour | no automated caller found; manual | 0 success; 1 on any failure; 2 usage | 0 | S |
| `protos` `scripts/i180-cli-module-reference-http-smoke.py` | Test HTTP services started by module reference | no automated caller found; manual | 0 success; 1 on any failure | 0 | S |
| `protos` `scripts/i185-source-lexer-conformance.py` | Run the Unicode and source-lexer corpus | no automated caller found; manual | 0 success; 1 on any failure; 2 usage | 0 | L |
| `protos` `scripts/i185-source-lexer-native-smoke.py` | Smoke-test the installed source lexer | no automated caller found; manual | 0 success; 1 on any failure; 2 usage | 0 | M |
| `protos` `scripts/i189-source-parser-native-smoke.py` | Smoke-test the source parser and compare JVM with Native | no automated caller found; manual | 0 success; 1 on any failure; 2 usage | 0 | S |
| `protos` `scripts/i190-a.py` | Generate the bootstrap seed and run its acceptance phases | no automated caller found; manual | 0 success; 1 on any failure; 2 usage | 0 | XL |
| `protos` `scripts/issue_intake.py` | Reconcile the family label and native parent of Issues | .github/workflows/project-status-sync.yml:41,49,90; .github/workflows/issue-intake.yml:35,47,55 | 0; 2 on any failure | self-test | L |
| `protos` `scripts/legacy_execution_guard.py` | Reject growth of legacy execution dependencies | named or run by scripts/publication_validation.py | 0; 2 violation or error | 2 | M |
| `protos` `scripts/maven_local_repository_harness.py` | Reproduce Maven local-repository concurrency | no automated caller found; manual | 0; 2 Maven not found | 1 | L |
| `protos` `scripts/native-test-dap-stacktrace.py` | Test the debug adapter stack trace on Native | scripts/native-test.sh:260 | 0 success; 1 on any failure | 0 | L |
| `protos` `scripts/native-test-lsp-workspace-symbols.py` | Test workspace symbols on Native and JVM | scripts/native-test.sh:265 | 0 success; 1 on any failure | 0 | L |
| `protos` `scripts/project_status_sync.py` | Synchronize Issue labels, assignees and Project status | .github/workflows/project-status-sync.yml:38,71,79,98 | 0; 2 on any failure | self-test | XL |
| `protos` `scripts/publication_race_harness.py` | Reproduce publication races on a local repository | no automated caller found; manual | 0; 2 usage; 130 interrupted | 1 | L |
| `protos` `scripts/publication_validation.py` | Select and run validation for one commit | no automated caller found; manual | 0; 2 refused; 128+signal; or the status of the validation command | 1 | XL |
| `protos` `scripts/source_style_guard.py` | Reject new source-style violations | named or run by scripts/publication_validation.py | 0; 2 violation or error | 2 | M |
| `protos` `scripts/validation_impact.py` | Select which validation a change needs | .github/workflows/tests.yml:218; named or run by scripts/publication_validation.py | 0 success; 1 on any failure; 2 usage | 4 | L |
| `protos` `tools/ci_interop/artifacts.py` | Prepare, transfer and verify interoperability artifacts | Makefile:502,930; .github/workflows/tests.yml:204,289,1019; .github/workflows/interop.yml:97,111,112,123…; imported by tools/ci_validation_aggregate.py tools/ci_interop/wayland.py tools/ci_interop/java_build.py | 0 success; 1 on any failure; 2 usage | 3 | XL |
| `protos` `tools/ci_interop/java_build.py` | Pack and restore the JVM build between CI jobs | Makefile:638; .github/workflows/tests.yml:279 | 0 success; 1 on any failure; 2 usage | 4 | L |
| `protos` `tools/ci_java_test_shards.py` | Plan Java test shards and verify their reports | Makefile:76; .github/workflows/tests.yml:232; imported by tools/ci_validation_aggregate.py tools/ci_protos_test_shards.py | 0 success; 1 on any failure; 2 usage | 3 | M |
| `protos` `tools/ci_protos_test_shards.py` | Verify that Protos test shards cover every case | .github/workflows/tests.yml:687,808; imported by tools/ci_validation_aggregate.py tools/merge_metadata/evidence.py | 0 success; 1 on any failure; 2 usage | 4 | M |
| `protos` `tools/ci_validation_aggregate.py` | Accept or reject the complete CI evidence | .github/workflows/tests.yml:1213; imported by tools/merge_metadata/evidence.py | 0 success; 1 on any failure; 2 usage | 3 | XL |
| `protos` `tools/diagnostics/i091_boundary_review.py` | List Java numeric references for review | no automated caller found; manual | 0 success; 1 on any failure | 0 | L |
| `protos` `tools/diagnostics/numeric_dependency_census.py` | Count numeric dependencies in production Java | imported by tools/diagnostics/i091_boundary_review.py | 0 success; 1 on any failure | 0 | M |
| `protos` `tools/generate_unicode17_data.py` | Generate Unicode 17 tables | no automated caller found; manual | 0 success; 1 on any failure; 2 usage | 0 | M |
| `protos` `tools/i101_literal_one_compilation.py` | Inspect the compiled graph of a one-literal closure | no automated caller found; manual | 0 success; 1 on any failure; 2 usage | 0 | L |
| `protos` `tools/i101_literal_one_compilation_tiers.py` | Do the same for both compilation tiers | no automated caller found; manual | 0 success; 1 on any failure; 2 usage | 0 | L |
| `protos` `tools/i101_local_binding_graph.py` | Capture graphs for local binding | no automated caller found; manual | 0 success; 1 on any failure; 2 usage | 1 | L |
| `protos` `tools/java_bytecode_api_pe_guard.py` | Check arguments of Bytecode API calls in Java source | Makefile:782 | 0; 1 findings; 2 error | 1 | XL |
| `protos` `tools/java_generated_bytecode_bci_compilation_check.py` | Check generated dispatch under real compilation | Makefile:803; imported by tools/truffle_root_diagnostic.py | 0 success; 1 on any failure; 2 usage | 2 | L |
| `protos` `tools/java_generated_bytecode_bci_pe_guard.py` | Check generated dispatch code statically | Makefile:798 | 0; 1 findings; 2 error | 1 | XL |
| `protos` `tools/java_local_accessor_pe_guard.py` | Check LocalAccessor use in Java source | Makefile:775 | 0; 1 findings; 2 error | 1 | XL |
| `protos` `tools/java_local_range_operand_pe_guard.py` | Check LocalRangeAccessor receivers | Makefile:768; imported by tools/java_local_accessor_pe_guard.py tools/java_bytecode_api_pe_guard.py | 0; 1 findings; 2 error | 1 | XL |
| `protos` `tools/java_local_range_pe_guard.py` | Check LocalRangeAccessor indexes and reachability | Makefile:760; imported by tools/java_local_range_operand_pe_guard.py tools/java_local_accessor_pe_guard.py tools/java_bytecode_api_pe_guard.py | 0; 1 findings; 2 error | 1 | XL |
| `protos` `tools/java_slow_test_guard.py` | Run Java tests and report new slow tests | Makefile:225; imported by tools/java_slow_test_guard_selftest.py | 0; 1 slow test; 2 usage or error; `run` returns the status of its child | 1 | XL |
| `protos` `tools/java_slow_test_policy.py` | Decide which tests count as slow | imported by tools/java_slow_test_guard_selftest.py tools/java_slow_test_guard.py | Raises an exception to its caller | 1 | M |
| `protos` `tools/markdown_data_projection.py` | Generate or check Markdown data and conformance files | no automated caller found; manual | 0 success; 1 on any failure; 2 usage | 0 | M |
| `protos` `tools/merge_metadata/coordinate.py` | Advance the pull-request integration queue | .github/workflows/auto-rebase.yml:113 | 0 success; 1 on any failure | 1 | L |
| `protos` `tools/merge_metadata/evidence.py` | Verify validation evidence for a revision | .github/workflows/tests.yml:116; imported by tools/merge_metadata/coordinate.py | 0 success; 1 on any failure; 2 usage | 3 | XL |
| `protos` `tools/merge_metadata/finalize.py` | Create or check the integration metadata commit | .github/workflows/tests.yml:85; .github/actions/validated-revision/action.yml:39; imported by tools/ci_validation_aggregate.py tools/merge_metadata/evidence.py tools/merge_metadata/coordinate.py | 0 success; 1 on any failure; 2 usage | 5 | XL |
| `protos` `tools/native_runtime_compilation_gate.py` | Run Native Image analysis and check its findings | Makefile:477,820 | 0; 1 findings; 2 error | 2 | XL |
| `protos` `tools/toml_test_projection.py` | Generate, check or import the TOML corpus | no automated caller found; manual | 0 success; 1 on any failure; 2 usage | 1 | L |
| `protos` `tools/truffle_compilation_gate.py` | Run the test corpus and reject compiler problems | Makefile:831,841; imported by tools/truffle_root_diagnostic.py | 0 success; 1 on any failure; 2 usage | 2 | XL |
| `protos` `tools/truffle_jvm_launch.py` | Launch the packaged JVM and parse compiler traces | imported by tools/truffle_root_diagnostic.py tools/truffle_compilation_gate.py tools/java_generated_bytecode_bci_compilation_check.py tools/i101_literal_one_compilation_tiers.py tools/i101_literal_one_compilation.py | Raises an exception to its caller | 2 | L |
| `protos` `tools/truffle_root_diagnostic.py` | Diagnose the compilation of one root | Makefile:852,860; imported by tools/i101_local_binding_graph.py tools/i101_literal_one_compilation_tiers.py tools/i101_literal_one_compilation.py | 0 success; 1 on any failure; 2 usage | 1 | XL |
| `protos` `tools/unicode/generate_grapheme_unicode17_data.py` | Generate grapheme and width tables | no automated caller found; manual | 0 success; 1 on any failure | 0 | M |
| `protos` `tools/xml/xml_projection_programs.py` | Write the XML conformance suite | imported by tools/xml/xml_test_projection.py | Raises an exception to its caller | 1 | M |
