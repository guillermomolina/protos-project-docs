# I221 — Native check of the initial interpreter line (2026-12-25)

Formal owner: [I221 #1691](https://github.com/protoslang/protos/issues/1691).
This record resolves the Native criterion left pending in the [publication record](I221_D309_B_PUBLICATION_AND_VALIDATION_2026_12_25.md), which is kept unchanged as evidence of its date.

## Subject

The unpacked Native Linux x86_64 and Portable JVM distributions of Protos `0.4.387`, both built from release candidate [06e9eab7b6d6c502698003b9532ece6e320e0264](https://github.com/protoslang/protos/commit/06e9eab7b6d6c502698003b9532ece6e320e0264). See the [DIST033 record](../DIST033/DIST033_PROTOS_0.4.387_PUBLIC_RELEASE_VERIFICATION_2026_12_25.md) for the release identity.

## Check

The maintainer ran one script against both distributions; its log was then inspected.

| Source | Native | JVM |
|---|---|---|
| Executable file `hello`, without extension, beginning with `#!/usr/bin/env protos`, run as `./hello first second` | Prints `hello` and `2` (its argument count); status 0 | Same |
| File `second`, with a second `#!` line | Lexical error for `#` at UTF-16 offset 22; status 1 | Same |

The complete error output of both distributions was byte-identical.

## Result

The criterion "JVM and Native behave the same" is met for these cases. This was a manual check: no permanent Native test was added.

The only remaining I221 item is the TextMate grammar in `protoslang/protos-vscode-extension`.

```text
WORK_ITEM=I221
PROTOS_REVISION=06e9eab7b6d6c502698003b9532ece6e320e0264
NATIVE_INTERPRETER_LINE=PASS
SAME_LEXICAL_ERROR=PASS
```
