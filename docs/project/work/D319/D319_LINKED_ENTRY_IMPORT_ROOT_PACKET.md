# D319 — Import root of a linked direct entry file: decision packet

Durable non-normative decision packet for [D319 #1696](https://github.com/protoslang/protos/issues/1696), prepared 2026-12-24 under GITHUB010/GITHUB021. **The owner approved candidate B1 on 2026-12-24**; see the [ratification record](../../decisions/tooling/D319_B1_LINKED_ENTRY_IMPORT_ROOT_RATIFIED_2026_12_24.md). The packet was presented in the active interaction before approval and is published here afterwards. Source revision: [`9c532f2ec`](https://github.com/protoslang/protos/commit/9c532f2ecd97888d7f7b6fa711f47482a7bdcc7d). Findings come from reading, except the run in section 3.

## 1. Decision

When the file given to `protos <file>` is a symbolic link, which directory is the root of its `./` and `../` imports: the one with the link, or the one with the real file?

## 2. Constraints

- [D137 #545](https://github.com/protoslang/protos/issues/545) sets the root to the directory of the selected entry and rejects links in imports. Its approved packet says that the launcher "may canonicalize that selected entry before establishing the local-source root". The durable D137 record does not include that sentence.
- [D065 #323](https://github.com/protoslang/protos/issues/323) makes tools show the selected path, without resolving links only for presentation.
- [MODULES.md](https://github.com/protoslang/protos/blob/9c532f2ecd97888d7f7b6fa711f47482a7bdcc7d/spec/semantics/MODULES.md#L308) uses the "physical location" of the importer without defining it for a linked entry.

## 3. Current behavior

**Wrong directory, reproduced.** The owner ran this on 2026-12-24 with an existing Linux checkout build. The exact build revision was not recorded.

```text
bin/myscript -> ../project/main.protos
project/main.protos     imports "./util.protos"
project/util.protos

protos bin/myscript           Error at bin/myscript:1:7
protos project/main.protos    ok
```

**Duplicate identity, from reading only.** The [entry key](https://github.com/protoslang/protos/blob/9c532f2ecd97888d7f7b6fa711f47482a7bdcc7d/src/main/java/com/guillermomolina/protos/execution/modules/ProtosDirectFileModuleResolver.java#L90) uses the name of the link. With `alias.protos -> main.protos` in one directory, a helper that imports `./main.protos` would run the entry again as another module.

## 4. Prior art

| System | Linked entry | Source |
|---|---|---|
| Node.js | Real path; `--preserve-symlinks-main` opts out | [`run_main.js`](https://github.com/nodejs/node/blob/v24.0.0/lib/internal/modules/run_main.js) |
| Python | `sys.path[0]` is the directory after following the link | [`pathconfig.c`](https://github.com/python/cpython/blob/v3.14.0/Python/pathconfig.c#L346) |
| Ruby | `require_relative` starts from the real path | [`load.c`](https://github.com/ruby/ruby/blob/v3_4_0/load.c#L1042), [`ruby.c`](https://github.com/ruby/ruby/blob/v3_4_0/ruby.c#L2596) |
| PHP | `__FILE__` has links resolved | [Manual source](https://github.com/php/doc-en/blob/master/language/constants.xml) |
| Perl | `FindBin` offers both `$Bin` and `$RealBin` | [`FindBin`](https://perldoc.perl.org/FindBin) |
| Java source launcher | Directory of the link; the path is only normalized | [`ProgramDescriptor.java`](https://github.com/openjdk/jdk/blob/master/src/jdk.compiler/share/classes/com/sun/tools/javac/launcher/ProgramDescriptor.java) |
| Deno | Directory of the link; open as a bug | [Issue 35545](https://github.com/denoland/deno/issues/35545) |
| Dart | Resolves links for assets; relative imports not confirmed | [`main_impl.cc`](https://github.com/dart-lang/sdk/blob/main/runtime/bin/main_impl.cc) |

In the Deno discussion a team member wrote "we are an outlier here". The main objection was startup cost, measured at about 2 to 3.5 ms when every entry is resolved. The sources were read on 2026-12-24; some links follow moving branches.

## 5. Candidates

- **A.** Keep the directory of the link and document it. Deferring the decision has the same effect.
- **B1.** Follow the link only when the last component of the entry path is a link. Tools keep showing the selected path.
- **B2.** Always resolve the full path and show it.
- **C.** Reject a linked entry.

An explicit `--source-root` option was left out: it can be added later and does not fix the case without options.

## 6. Scores (1–5)

Confidence is high, except medium for portability: Windows was not reviewed in depth.

| | A | B1 | B2 | C | Main reason |
|---|---|---|---|---|---|
| Correctness / invariants | 2 | 5 | 2 | 3 | A duplicates identity; B2 conflicts with D065 |
| Protos alignment | 3 | 4 | 3 | 2 | B1 adds one rule |
| Pay for what you need | 3 | 5 | 3 | 3 | B1 acts only when there is a link |
| Grow as you need | 3 | 5 | 4 | 4 | `--source-root` remains possible |
| Future options | 3 | 4 | 3 | 5 | C commits to nothing |
| Scalability | 5 | 5 | 5 | 5 | Not a differentiator |
| Conceptual simplicity | 4 | 4 | 4 | 5 | B1 separates the root from the displayed path |
| Portability | 4 | 4 | 3 | 4 | B2 changes paths on systems with linked directories |
| Runtime cost | 5 | 5 | 4 | 5 | B1 adds one check |
| Failure / operability | 2 | 4 | 3 | 4 | A looks in an unexpected place |
| Deferral / reversibility | 3 | 3 | 2 | 5 | Changing the root later breaks programs |
| Evidence maturity | 3 | 5 | 3 | 2 | Node.js, Python and Ruby support B |

Totals are omitted because they do not decide.

**Eliminated:** A keeps both defects. B2 could stop breakpoints from matching in a workspace opened through a linked directory. C also breaks linked scripts that have no imports and work today.

## 7. Recommendation: B1

The exact contract and the text for `MODULES.md` are in the [ratification record](../../decisions/tooling/D319_B1_LINKED_ENTRY_IMPORT_ROOT_RATIFIED_2026_12_24.md#selected-contract). The module guide and tests also change. `PROCESS_IO.md` and `FILESYSTEM.md` do not.

## 8. Incremental design and stress test

- **Smallest sufficient solution:** B1. It adds no option, registry or API.
- **Can more be added later?** Yes. `--source-root` and links in imports would be compatible extensions.
- **Cost of deferring B1:** more programs could come to depend on the directory of the link.
- **What we would regret building now:** a source-root option with no current user.
- **Layouts where the entry and its neighbors are links into one real directory**, such as Kubernetes ConfigMap mounts: the neighbors are rejected today and are found with B1.
- **Tasks, Actors, distribution and other runtimes:** no effect. The rule acts only when the entry is selected.
- **Requirement that would make us regret B1:** one script linked from several directories, each with its own `settings.protos`. The escape path is `--source-root`, or passing the configuration as an argument.

**Strongest argument against B1.** In that last layout the program stops finding its file, or loads another file with the same name from the real directory without a warning.

## 9. Findings outside D319

- `protos link/../x.protos` is normalized as text and can open a different file from the one the operating system would open. From reading only.
- On a file system that ignores case, `protos Main.protos` could duplicate the identity of `main.protos`. From reading only.
- In the run of section 3 the failed import was reported as `Error: Object {}`, without the missing file.

## 10. Coverage

The module loading, identity and resolution sections of `MODULES.md`, the D137 and D065 records, the direct-file resolver and its callers were read. Other specification documents were searched for entry-file and link rules.
