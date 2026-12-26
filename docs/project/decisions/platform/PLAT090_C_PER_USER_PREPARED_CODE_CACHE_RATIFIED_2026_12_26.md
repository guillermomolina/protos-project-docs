# PLAT090 — Per-user disk cache of prepared code (RATIFIED — candidate C, 2026-12-26)

Issue: [PLAT090 #1795](https://github.com/protoslang/protos/issues/1795). Status: explicitly approved by the project owner on 2026-12-26 ([approval record](https://github.com/protoslang/protos/issues/1795#issuecomment-8098921639)). Implementation: [I231 #1801](https://github.com/protoslang/protos/issues/1801), published in [PR #1804](https://github.com/protoslang/protos/pull/1804) ([evidence](../../evidence/I231/I231_PUBLICATION_AND_VALIDATION_2026_12_26.md)). The auxiliary engine cache of GraalVM was measured and [rejected](../../evidence/PLAT090/2026-12-26-engine-cache-measurement-and-rejection.md) by the project owner on the same day ([approval record](https://github.com/protoslang/protos/issues/1795#issuecomment-8100388242)).

**Implementation note.** The build identity of point 2 also covers the library sources. The parser is written in Protos, so a change only to it would otherwise keep old code in use.

## 1. Decision

Protos keeps the prepared code of application sources in a private cache on disk, one per user. A later launch of the same source skips the parser.

1. **Place.** `$XDG_CACHE_HOME/protos/code`, or `~/.cache/protos/code`. A relative or missing base disables the cache. Other systems use their own user cache directory; Linux comes first.
2. **Name.** `<build identity>/<SHA-256 of the source>.bin`. The build identity covers the Protos classes, the Truffle version and the format version.
3. **Checks.** The directory belongs to the current user and is not writable by others. The entry is a regular file of the same user. The header, the source digest and a checksum of the whole content match. All of this happens before any code is restored.
4. **Failure.** Any problem is a miss: compile as before, with no message. The cache never makes a program fail.
5. **Writing.** After lowering and before the program runs: a temporary file in the same directory, then an atomic rename. No locks. Files are 0600 and directories 0700.
6. **Scope.** Program files and their imports, on Native and the JVM launcher. Not `-e`, the REPL, sources with errors, private compiler Contexts or embedded Protos.
7. **Limit.** 128 MB. A write that goes over it deletes the oldest files.
8. **Control.** On by default in the launcher. `PROTOS_CODE_CACHE=off` disables it. Deleting the directory is always safe.

## 2. Reason

Medians of 40 rounds on Native. The last column uses code already inside the executable, so it is a lower bound that excludes reading a file.

| Program | Without prepared code | With prepared code |
|---|---:|---:|
| 1 KB source | 53.0 ms | 18.3 ms |
| 32 KB source | 345.9 ms | 29.3 ms |

`hello-world` takes 54.4 ms, of which about 36 ms go to recognizing and lowering it. Core takes 9.4 ms.

## 3. Invariant check (GITHUB021)

| Invariant | Result |
|---|---|
| PLAT083-B: one Protos parser, no fallback, no second backend | Preserved: a miss uses the same parser |
| PLAT083-C-R1: private format, no user bytecode format or API | Preserved |
| PLAT083-C-R1: serialization of arbitrary programs deferred | **Reopened and extended** for this private, disposable cache only |
| PLAT083, 2026-12-26: Protos runs when the user cache is not writable | Preserved by point 4 |
| PLAT084-C: executable code belongs to one language instance | Preserved: files hold inert bytes |
| Normative semantics in `spec/` | Unchanged |

## 4. Precedents accepted by the owner

| Mechanism | Precedent |
|---|---|
| Read, validate, treat failure as a miss | GraalPy `LoadBytecodeFileNode`; GraalJS `BinarySnapshotProvider` |
| Atomic publication of a file from Java | Truffle framework `InternalResourceCache`. GraalPy does it in Python |
| Check of the file's owner | bootsnap (Ruby). None found in a Truffle language |

Any other production Java change still needs its own precedent.

## 5. Acceptance thresholds

Against the same executable with the cache off:

- `hello-world` with a cached file: median at least 15 ms lower.
- First launch, which writes the file: at most 10% slower.
- `bubble-sort`: at most 3% slower.
- Same results, errors, source positions and debugger behavior.
- Two processes lower the same application source to identical bytes.

## 6. Alternatives

- **Do nothing.** Every launch pays for the parser.
- **Auxiliary engine cache.** Not tested when candidate C was approved. Later measured, alone and on top of this cache, and [rejected](../../evidence/PLAT090/2026-12-26-engine-cache-measurement-and-rejection.md).
- **The same cache, opt-in.** Most users would keep the slow start.
- **Preinitialize Core in the executable.** At most about 9 ms. Independent, left for later.
- **Cache beside the source.** Rejected: a cloned repository could carry a forged file.

## 7. Limits

- The first launch, and the first one after each edit, still pay for the parser. A faster parser would help those too.
- A forged entry could run Protos code with the authority of a later program. The checksum detects damage, not forgery; protection is ownership and permissions.
- Constants written in a source are copied to the cache and may outlive the source.
- Hit and write costs and memory use were not measured before approval. The [implementation evidence](../../evidence/I231/I231_PUBLICATION_AND_VALIDATION_2026_12_26.md) has them.

[Full packet with prior art, scores and failure analysis](../../evidence/PLAT090/2026-12-26-startup-measurement-and-decision-packet.md).
