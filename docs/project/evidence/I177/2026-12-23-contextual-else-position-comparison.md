# I177 — Comparison of contextual `else` positions

**Integrated:** 2026-12-23. **Recorded:** 2026-12-24.

**Disposition:** integrated into `main` through [PR #1637](https://github.com/protoslang/protos/pull/1637). It is the first step of [I177 #1177](https://github.com/protoslang/protos/issues/1177), which stays open: whole-document formatting does not use the comparison yet.

## 1. Identity

| Item | PR #1637 |
|---|---|
| Integrated product | [`695e1a28`](https://github.com/protoslang/protos/commit/695e1a288cb4d5b770772bef4ca34bb248bcbc16), `0.4.342-SNAPSHOT` |
| Parent on `main` | `1222f14022052aa7096f233a5b0b3918b9a41cd6` |
| Local implementation commit | `a8ef2fb38`, on `906351f7ac887fd7b1176767ed8c51b5a78fed9b` |
| Substantive head, after the automatic rebase | `7b5980eac23b2295c3bbe5fc31693c147738b32f` |
| Finalized head | `2be3882c2cc3fe8f23d2f83b267765ff31a86532` |
| Finalized tree, equal to the integrated tree | `3ba394e86c7c296fb2b673653d1e354df0d0b846` |
| FULL validation of the substantive head | [CI 51406656106](https://github.com/protoslang/protos/actions/runs/51406656106): 33 of 33 jobs successful |
| CI of the finalized head | [CI 51410349521](https://github.com/protoslang/protos/actions/runs/51410349521): 2 jobs successful, 12 skipped |

Skipped jobs are not new test executions. `Preservation.protos` and the test class are byte-identical in the local implementation commit and in the integrated product.

## 2. Defect

`Preservation.protos` compares the original and the formatted source. For each contextual `else` it compared the index of that token in a list that includes `NEWLINE` tokens. The formatter can remove newlines before an `else`, so correct output was rejected:

```protos
if(a) {
    b
} else {
    c
}
```

becomes `if(a) { b } else { c }`, with the same meaning and a different index.

No user was affected, because production formatting does not call this comparison.

## 3. Integrated change

- Each index is now rebased onto the tokens that are not `NEWLINE`, the same tokens that the comparison already checks one by one.
- An index inside the list that selects a token other than `else` signals an Error.

The change is written in Protos. No production Java change. Spec impact: none.

## 4. Local validation

| Check | Revision | Result |
|---|---|---|
| New test without the fix | working tree on `906351f7` | Failed as expected, on the first reformatted `if` |
| `ProtosFormatterToolBootstrapTest`, first version of the fix | working tree on `906351f7` | 60 run, 12 failures |
| `ProtosFormatterToolBootstrapTest`, final version | working tree on `906351f7` | 60 run, 0 failures |
| `make check-all` | `906351f7` plus this change | PASS: 40 Java smoke tests, 1629/1629 Protos tests |
| `ProtosFormatterToolBootstrapTest` | after merging `main` with [#1635](https://github.com/protoslang/protos/pull/1635) | 60 run, 0 failures |

The first version of the fix grew an Array by indexed assignment, which standard Arrays do not allow. The final version uses a Map.

The new test covers three real reformattings that must be accepted, two changes that must be rejected, and an invalid index that must signal an Error.

## 5. Remaining work in I177

- Connect the comparison to `ProtosWholeDocumentFormatter`, with the [mechanism approved by the owner](https://github.com/protoslang/protos/issues/1177#issuecomment-8001808848).
- Measure the cost of starting the bundled tool a second time per format.

The comparison has not been run over a large body of real source, so other false rejections are possible.
