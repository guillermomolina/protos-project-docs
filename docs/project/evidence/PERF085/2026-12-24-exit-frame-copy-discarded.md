# PERF085: copying the frame when an escaped Closure exits — discarded experiment

**Date:** 2026-12-24

**Disposition:** not integrated. The change fixed the on-stack replacement (OSR) code it targeted, but made steady Markdown parsing 4.2 % slower, beyond the limit fixed before measuring. [PERF085 #1576](https://github.com/protoslang/protos/issues/1576) stays open. This record is evidence, not approval.

## 1. Identity

| Item | Value |
|---|---|
| Baseline | [`da0b27dd5`](https://github.com/protoslang/protos/commit/da0b27dd5), `0.4.357-SNAPSHOT` |
| Candidate | the diff in section 3, applied to the baseline; local commit `e70dca8b5`, never pushed |
| Baseline JAR SHA-256 | `cf39f95002031c4aeab695a81fe34e47fa65703cdb79df720015ba08a6c2728f` |
| Candidate JAR SHA-256 | `be3bd432b79263e07501c7e738d1c8dcdc4297a3b6696669de4dc0e76bbfaea5` |
| Environment | GraalVM CE 25.6.5.1 on JDK 25.0.5.1, JVM mode, Linux, AMD Ryzen 7 3700X |

There is no Pull Request and no CI run.

## 2. The problem

On `main`, the normal compilations of the three large Markdown functions that failed on 2026-12-22 now succeed. OSR compilations, which replace a loop while it runs, were still much larger than normal ones, and the one of `Blocks` failed with `code is too large`.

The cause is in how Truffle compiles these loops:

1. When a Closure exits and its lexical scope has escaped, the root materializes its frame to keep the bindings alive.
2. Truffle records permanently that a frame with that descriptor was materialized.
3. From then on, OSR of that root runs directly on the frame in memory instead of on a virtual copy, so writes to locals and stack slots stay in the compiled code.

Evidence, on `dfb658658`:

- A debugger trace of a small workload recorded 54 functions. All were first marked by `retainEscapedClosureFrame`, called on return. They include the large functions of the JSON parser, the lexer and Markdown.
- The initial OSR graph had 35,252 nodes against 19,605 for the normal compilation in JSON, and 28,900 against 15,521 in the lexer. Most of the difference was frame writes.
- 0.4.349 and 0.4.356 behaved alike in JSON, so it is not a recent regression.

## 3. The change

At exit, the root stored a copy of the frame instead of materializing the original. If a view of the original already existed, nothing was copied.

Spec impact: none intended. No class or operation was added.

Precedent, from GraalPy: `MaterializeFrameNode.SyncFrameValuesNode.doSync` stores a copied frame when only the values of the locals are needed.

```diff
diff --git a/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java b/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java
index 6fed99f4a..c46427fea 100644
--- a/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java
+++ b/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java
@@ -1398,7 +1398,7 @@ abstract class ProtosBytecodeRootNode extends RootNode implements BytecodeRootNo
 
     /**
      * The lexical scope of a published Closure activation can outlive its
-     * physical root. Preserve its live frame on normal or exceptional
+     * physical root. Preserve a copy of its frame on normal or exceptional
      * departure only when that scope has escaped: an activation published
      * just to carry this invocation's state to a callee leaves no reader of
      * its bindings, so its frame stays unmaterialized, like a compact call's.
@@ -1423,13 +1423,26 @@ abstract class ProtosBytecodeRootNode extends RootNode implements BytecodeRootNo
         }
     }
 
+    /*
+     * The root no longer reads or writes its locals here, so without a view
+     * already bound to the original frame a copy is their only owner. The
+     * original is not materialized: that would make every later on-stack
+     * replacement of this root run on a materialized frame.
+     */
     @InliningCutoff
     private void retainEscapedClosureFrame(
             VirtualFrame frame,
             BytecodeNode bytecode,
             int bytecodeIndex,
             ProtosActivation activation) {
-        ensureLexicalFrameView(frame, bytecode, bytecodeIndex, activation);
+        if (activation.publishedClosureLexicalAuthorityForRuntime() != null) {
+            return;
+        }
+        FrameDescriptor descriptor = frame.getFrameDescriptor();
+        MaterializedFrame copy =
+                Truffle.getRuntime().createMaterializedFrame(frame.getArguments(), descriptor);
+        frame.copyTo(0, copy, 0, descriptor.getNumberOfSlots());
+        installLexicalFrameView(copy, bytecode, bytecodeIndex, activation, lexicalFrameLayout);
     }
 
     @TruffleBoundary
```

The candidate also changed comments in `ProtosBytecodeLexicalFrameView` and added a changelog fragment.

## 4. Compiled code

One process per version, both running at once. "Normal" is the largest Tier 2 compilation that is not OSR.

| Function | OSR before | OSR after | Normal before | Normal after |
|---|---:|---:|---:|---:|
| Markdown `Blocks` (`2866+19156`) | failed after 24.0 s | 344,218 B in 19.9 s | 310,993 B | 354,626 B |
| JSON `TreeParser` (`1796+10996`) | 565,608 B | 186,186 B | 200,121 B | 226,849 B |
| Lexer `Scanner` (`2548+9554`) | 486,784 B | 149,497 B | 161,600 B | 157,394 B |
| Markdown `Inlines` (`8118+12513`) | none | none | 189,415 B | 226,082 B |

The `Blocks` failure went away with this change alone, which confirms the cause in section 2.

## 5. Times

Eight pairs per program, one process at a time, alternating which version goes first. Each round parses 50 small documents and a large one. "Steady" is the median of the last 10 rounds; "warm-up" is the time to finish the first 15. `p` comes from an exact two-sided sign-flip test over the pairs, not adjusted for the six comparisons.

| Program | Measure | Before | After | Change | p |
|---|---|---:|---:|---:|---:|
| JSON | steady | 87.0 ms | 85.0 ms | −2.3 % | 0.375 |
| JSON | warm-up | 6,652 ms | 6,448 ms | −3.1 % | 0.148 |
| Lexer | steady | 201.4 ms | 196.6 ms | −2.3 % | 0.492 |
| Lexer | warm-up | 5,897 ms | 6,045 ms | +2.5 % | 0.531 |
| Markdown | steady | 481.7 ms | 502.1 ms | **+4.2 %** | **0.008** |
| Markdown | warm-up | 16,419 ms | 16,122 ms | −1.8 % | 0.078 |

All 48 processes finished without errors. Markdown was slower in steady state in all eight pairs.

## 6. Decision

Rule fixed before the timing run: discard the change if any program gets more than 2 % slower with p < 0.05. Steady Markdown meets that condition, so the change was discarded.

The larger normal code of `Blocks` and `Inlines` is the likely reason for the slowdown. This was not proven.

## 7. Local validation

| Check | Result |
|---|---|
| Focal classes for escaped contexts, callbacks, continuations and the debugger | 237 tests, 0 failures |
| `make check-all` | not run, because the change was discarded |

## 8. Limitations

- Three programs on one machine. A program that spends most of its time in one long loop could benefit more from smaller OSR code.
- Not measured: Native Image, interpreter throughput and memory use.
- The large `Unicode` function was not exercised by these programs.
- Variants, such as copying only the declared bindings, were not tried.

## 9. Lifecycle

`main` keeps materializing the original frame at exit, and the OSR compilation of `Blocks` can still fail. PERF085 stays OPEN / Ready. No new decision, dependency, priority or milestone.
