# D318 — Standard Library text operations: decision packet

Durable non-normative decision packet for [D318 #1679](https://github.com/protoslang/protos/issues/1679), prepared 2026-12-24 under GITHUB010/GITHUB021. **The owner approved candidate E on 2026-12-24**; see the [ratification record](../../decisions/language/D318_E_STANDARD_TEXT_OPERATIONS_RATIFIED_2026_12_24.md) for the exact contract. The packet was presented in the active interaction in Spanish; this is its English record.

Source revision: [`0eec12f03`](https://github.com/protoslang/protos/commit/0eec12f0355c042f9e41501452efc30e04ae91d7). Statements about Protos behavior come from reading source and specification. No build, test, benchmark or Protos program was run.

## 1. Decision

Which common text operations should Protos offer once for everyone, and where?

`String` has `size`, `at`, `each`, `+` and `concat`. [AUD027](../AUD027/AUD027_PYTHON_AUTOMATION_AND_CAPABILITY_AUDIT_2026_12_24.md) found that 97 of 118 migration candidates split, trim or test text. It classified none as blocked by this.

### Real use

Text search over the 72 candidates of `protos` `main` that were present in the checkout. The counts are upper bounds: some calls work on bytes or on collections.

| Python operation | Calls | Files |
|---|---:|---:|
| Slicing by position | 346 | 56 |
| `join` | 245 | 56 |
| `strip()` | 232 | 54 |
| `startswith` | 187 | 54 |
| `splitlines()` | 111 | 44 |
| Cut at the first separator (`split(x, 1)`, `partition`, `rpartition`) | 74 | 40 |
| `endswith` | 59 | 25 |
| `lower()` | 44 | 22 |
| `replace` with a literal | 32 | 14 |
| `upper()` | 32 | 13 |
| `split()` on whitespace | 28 | 18 |

Slicing and cutting at the first separator were not in the Issue's candidate list. Without slicing, a search that answers positions is of little use.

### Finding in existing helpers

`splitFields` in the Test Tool, and `splitPath`, `documentLines` and `headerLines` in the Package Tool, decode each field with `Encoding.UTF8.decode`. TEXT_IO §15.4 makes that decoder consume an initial U+FEFF, so a field that starts with U+FEFF appears to lose it. `std:regex/regex` avoids this explicitly. This is a conclusion from reading; it was not reproduced.

## 2. Constraints

- **D157:** Core indexes by Unicode scalar; richer text operations belong to the library.
- **D141:** `concat` is strict; collection joining was deferred.
- **D187:** no regex convenience methods were added to `String`.
- **D213:** collection helpers are module functions with strict indexes and fresh results.
- **TEXT_IO §16:** a line ends in LF, CR or CRLF.
- **VALUES_AND_COLLECTIONS:** no implicit conversion, normalization or locale dependence.

## 3. Prior art

| System | Design | Contribution |
|---|---|---|
| [Go](https://github.com/golang/go/blob/master/src/strings/strings.go) | Functions in the `strings` package | Closest model. `Cut` divides at the first separator. An empty separator splits after each UTF-8 sequence |
| [Python](https://docs.python.org/3/builtins/stdtypes.html) | Methods | An [empty separator is an error](https://github.com/python/cpython/blob/main/Objects/stringlib/split.h). `splitlines` has more boundaries than Protos `readLine` |
| [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split) | Methods | An empty separator splits UTF-16 code units and breaks surrogate pairs |
| [Rust](https://github.com/rust-lang/rust/blob/master/library/core/src/str/mod.rs) | Methods and iterators | `lines` adds no final empty line, but a bare CR does not end a line. `trim` uses `White_Space` |
| [Ruby](https://ruby-doc.org/core-2.4.5/String.html) | Methods | `split` drops trailing empty fields and treats `" "` specially. Both rules hide data |
| [Elixir](https://github.com/elixir-lang/elixir/blob/main/lib/elixir/lib/string.ex) | Functions in a module | Keeps empty fields by default. An empty pattern splits graphemes with empty ends |
| [Pharo](https://github.com/pharo-project/pharo/blob/Pharo13/src/Collections-Strings/String.class.st) | Messages | `lines` accepts CR, LF and CRLF; `trimBoth` trims both ends |

Sources were read on 2026-12-24, from development branches where the link is to a repository. These systems disagree about empty separators, trailing empty fields and line endings, so Protos must state its own rules.

## 4. Candidates and scores (1–5)

- **A.** No change.
- **B.** A broad `std:text`, with case, padding, replacement and reverse search.
- **C.** The nine operations as messages of `String`.
- **D.** Only what regular expressions express poorly: `slice`, `join`, `startsWith` and `endsWith`.
- **E.** `std:text` with the nine operations that real use justifies. **Selected.**

A public builder and lazy views were discarded: they add state or new kinds of value without a present need.

Confidence is high, except for runtime cost, which is medium because nothing was measured.

| Criterion | A | B | C | D | E |
|---|---|---|---|---|---|
| Correctness | 2 copies with a likely U+FEFF defect | 4 one contract, more rules | 4 one contract | 3 splitting still by hand | 5 one tested contract |
| Protos alignment | 3 unchanged | 2 collection of features | 3 larger Core | 4 ordinary functions | 5 ordinary functions, Core unchanged |
| Pay for what you need | 3 need unmet | 2 rarely used operations | 3 every String carries it | 4 small | 5 justified by use |
| Grow as you need | 3 more private copies | 3 hard to reduce | 3 additive in Core | 4 additive | 5 additive |
| Future options | 4 open | 3 fixes many names | 2 fixes names on every String | 4 open | 4 fixes nine names |
| Scalability | 2 some helpers copy quadratically | 4 linear is possible | 4 linear is possible | 3 depends on callers | 4 linear is possible |
| Simplicity | 3 many private rules | 2 large surface | 4 direct | 3 two modules for one task | 4 one module |
| Portability | 4 unchanged | 3 case needs Unicode data | 4 host independent | 4 host independent | 5 host and locale independent |
| Runtime cost | 2 repeated slow helpers | 3 paid on import | 4 easy to make native | 3 regex for literals | 3 paid on import |
| Operability | 2 errors differ | 4 uniform | 4 uniform | 3 mixed | 5 uniform and strict |
| Reversibility | 5 nothing adopted | 3 many names to keep | 1 removal breaks programs | 4 additive | 4 additive |
| Evidence | 3 current practice | 4 Python, Ruby | 5 most object languages | 3 no direct precedent | 5 Go, Elixir and measured use |
| Total | 36 | 37 | 41 | 42 | **54** |

**Red flags:** B is overengineered. A and D are underengineered, although extending them later would break nothing.

## 5. Incremental design

- **Smallest sufficient solution:** D would be enough in theory. `indexOf`, `split`, `splitFirst`, `lines` and `trim` are justified by their use and by edge cases that are easy to get wrong by hand.
- **Pay for what you need:** only programs that import the module pay for it.
- **Grow as you need:** a module function can be added without changing existing ones.
- **Cost of deferral:** no redesign. Script migration would keep producing private helpers.
- **Complexity to regret:** case conversion or a builder added now would bring Unicode data, locale questions or mutable state before any need.

| Left out | Present alternative |
|---|---|
| Literal replacement | `join(split(text, old), new)` for a non-empty `old` |
| `contains` | `indexOf(text, sought) !== null` |
| Splitting on whitespace runs | Regex `\s+` after `trim` |
| Search from the end | `std:io/paths` for paths; a local helper otherwise |
| One-sided or custom trimming | Regex |
| Traversal without an Array | `indexOf` with `from`, or `readLine()` |
| Case conversion | None; it needs its own decision |

## 6. Stress and failure

- **Large text:** building every field may be too expensive. The escape path is to add `eachLine` or `eachField`.
- **Tasks, Actors, Processes, distribution and persistence:** the functions are pure and share no state, so nothing changes.
- **Cancellation and unwind:** the functions do not suspend and hold no resource.
- **Other hosts and runtimes:** the contract depends on no host text facility.
- **Security:** strict parsers (JWT, HTTP, TOML) must keep their own rules. `trim` removes more than those formats allow.
- **Regret case:** if most programs need these operations, module functions are less convenient than messages. Messages could be added later over the same contract.

## 7. Implementation consequences

- A first version in Protos source, as for D213. It must accumulate in blocks: `Array(...lines, line)` in a loop is quadratic. Moving work to Java needs a JVM and Native measurement first.
- Expected cost is linear for `slice`, `lines`, `trim`, `join` and `split` on one scalar. A simple literal search costs at most text size times pattern size.

| Existing helpers | Action |
|---|---|
| `hasPrefix`, `substringFrom`, `containsNewline`, `joinComponents`, `joinNames` | Replace |
| `splitFields`, `splitPath`, `documentLines`, `headerLines` | Replace the splitting and keep their validation. The U+FEFF case would change |
| JWT, HTTP, TOML and `std:i18n` tags | Keep: strict parsers, or code that works on bytes or scalar Arrays |

## 8. Strongest argument against E

`text.trim()` is shorter and easier to discover than `Text.trim(text)`, and most object languages do it that way. E is still preferred because adding messages later is possible, while removing them from Core would break programs.
