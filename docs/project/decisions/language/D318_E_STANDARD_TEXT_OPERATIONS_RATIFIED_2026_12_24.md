# D318-E — Standard Library text operations

Owner-selected and ratified design, 2026-12-24. Durable non-normative decision record. The normative text and the implementation were published on 2026-12-25 in [main `a2e05755`](https://github.com/protoslang/protos/commit/a2e0575589a1e40a713bcb8f71a5708f608f4220); see the [evidence record](../../evidence/I227/I227_D318_E_PUBLICATION_AND_VALIDATION_2026_12_25.md).

- Owning decision: [D318 #1679](https://github.com/protoslang/protos/issues/1679).
- Comparison and evidence: [decision packet](../../work/D318/D318_STANDARD_TEXT_OPERATIONS_PACKET.md), candidate E.
- Product baseline of the decision: [`0eec12f03`](https://github.com/protoslang/protos/commit/0eec12f0355c042f9e41501452efc30e04ae91d7).
- Normative owner: `spec/semantics/VALUES_AND_COLLECTIONS.md`, next to **Standard Library grapheme boundaries**.

## Approval

The candidates, the scores and the exact contract below were presented to the project owner in the active interaction of 2026-12-24. The owner was asked to approve the module `std:text`, its nine functions and their edge cases, with `join` named explicitly because D141 had deferred it. The owner answered "Apruebo D318-E con el contrato exacto, incluido join". This is agent-recorded approval provenance, not an owner-authored comment.

## Selected contract

```protos
Text: import("std:text")
```

`std:text` is an ordinary MODULE that exports exactly these nine functions. Core `String` does not change.

| Function | Result |
|---|---|
| `slice(text, start, end)` | The scalars `[start, end)`. Requires `0 <= start <= end <= text.size()` |
| `indexOf(text, sought, from: 0)` | The first position `>= from` where `sought` occurs, or `null`. Requires `0 <= from <= text.size()` |
| `startsWith(text, prefix)` | Boolean. An empty prefix always matches |
| `endsWith(text, suffix)` | Boolean. An empty suffix always matches |
| `split(text, separator)` | Array of every field between separators, including empty fields |
| `splitFirst(text, separator)` | Array `[before, after]` around the first separator, or `null` when it is absent |
| `lines(text)` | Array of the lines that successive `readLine()` calls would answer for the same text |
| `trim(text)` | The text without leading and trailing Unicode 17.0.0 `White_Space` scalars |
| `join(parts, separator)` | The Strings of `parts` in order, with `separator` between them. `parts` must be a standard Array of Strings |

### Common rules

1. Positions are Unicode scalar offsets, as in `String.at`.
2. Comparison is exact, scalar by scalar, from left to right. Matches do not overlap.
3. An argument of the wrong type or outside its range signals `Error`. There are no negative indexes and no conversions.
4. Every returned Array is a new open standard Array.
5. The functions run no user code and do not suspend. They perform no normalization and depend on no locale.

### Edge cases

| Expression | Result |
|---|---|
| `split("", ",")` | `[""]` |
| `split(",a,,", ",")` | `["", "a", "", ""]` |
| `split(x, "")` and `splitFirst(x, "")` | `Error` |
| `indexOf(x, "", from)` | `from` |
| `lines("")` | `[]` |
| `lines("a\n\n")` | `["a", ""]` |
| `join([], ",")` | `""` |

- A line ends in LF, CR or CRLF. `spec/io/TEXT_IO.md` §16 keeps ownership of that definition.
- `trim` uses the same set as `\s` in `std:regex/regex`. It removes U+00A0. It does not remove U+FEFF or U+200B.
- A result may divide a grapheme cluster, as `String.at` can. `std:text/graphemes` gives safe boundaries.

## GITHUB021 invariant and delta audit

| Earlier decision or rule | Result |
|---|---|
| D141: `COLLECTION_JOIN_CONCAT=DEFERRED` | **Partly resolved with explicit approval.** `join` is now selected as a library function. |
| D141: `concat` is strict; no builder, interpolation or conversion | Preserved. |
| D157: scalar indexing in Core; richer text operations in the library | Preserved. |
| D187: regular-expression contract; no regex methods on `String` | Preserved. |
| D213: strict indexes, fresh open Arrays, functions in a module | Followed. No Array function changes. |
| VALUES_AND_COLLECTIONS: Core does not standardize `uppercase()` or `replace(...)` | Preserved. |
| `String` immutability and exact scalar identity | Preserved. |
| TEXT_IO §16: line framing | Preserved and reused. |

## Publication

[I227 #1703](https://github.com/protoslang/protos/issues/1703) published the normative text, module, tests and documentation.

## Deferred

Literal replacement, `contains`, splitting on whitespace runs, search from the end, one-sided or custom trimming, traversal without an Array, and case conversion. All can be added later without changing this contract. Case conversion needs its own decision.
