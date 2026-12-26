# PLAT090: auxiliary engine cache measured and rejected (2026-12-26)

Historical, non-normative evidence for [PLAT090 #1795](https://github.com/protoslang/protos/issues/1795). The auxiliary engine cache of GraalVM works with Protos, but Protos does not adopt it. The project owner approved the [rejection](https://github.com/protoslang/protos/issues/1795#issuecomment-8100388242) on 2026-12-26. The adopted design is the [per-user cache of prepared code](../../decisions/platform/PLAT090_C_PER_USER_PREPARED_CODE_CACHE_RATIFIED_2026_12_26.md).

## 1. Test build

- GraalVM CE 25.6.5.1, Native, 16 processors. The machine was not idle.
- Options: `-H:+AuxiliaryEngineCache -H:ReservedAuxiliaryImageBytes=1073741824`.
- Images were stored with `-Dpolyglot.engine.CacheStore`, `CacheCompile` and `CachePreinitializeContext=false`, and loaded with `-Dpolyglot.engine.CacheLoad`.
- Sections 2 to 4 use `main` at 9acd9099c. Section 5 uses `main` at 25c14494a7c15c3b44a69ad0aa59089d5bfb2e64, which has the code cache of I231.
- Both include the unpublished change of section 7. Without it, a file launch opens three Engines, and the second one that tries to load an image fails.

All times are medians of launches in random order, unless noted.

## 2. One image per program

| Program | Normal executable | Its own image, `none` | `compiled` | `hot` | n |
|---|---:|---:|---:|---:|---:|
| `hello-world` | 55.6 ms | 13.0 ms | 13.3 ms | 13.3 ms | 25 |
| 32 KB source | 347.1 ms | 13.4 ms | 14.1 ms | 19.7 ms | 8 |
| Bubble sort, 2,000 rounds | 144.9 ms | 89.1 ms | 80.5 ms | 84.2 ms | 8 |

Launches that store an image, one run each:

| Program | `none` | `compiled` | `hot` |
|---|---:|---:|---:|
| `hello-world` | 111 ms, 3.7 MB | 119 ms, 3.7 MB | 209 ms, 3.8 MB |
| 32 KB source | 455 ms, 6.0 MB | 435 ms, 6.7 MB | 11,956 ms, 23.6 MB |
| Bubble sort | 192 ms, 4.0 MB | 189 ms, 4.1 MB | 2,260 ms, 5.4 MB |

Not recommended: the first launch of `hello-world` takes twice as long, and each program needs several MB.

## 3. One base image for every program

None of the measured programs was in the image. n is 25 for `hello-world` and 10 for the others.

| Program | No image | Small base | Base trained with the parser, `none` | `compiled` | `hot` |
|---|---:|---:|---:|---:|---:|
| `hello-world` | 51.4 ms | 23.4 ms | 25.3 ms | 27.6 ms | 38.7 ms |
| 28 KB source | 277.0 ms | 253.2 ms | 260.7 ms | 249.9 ms | 226.6 ms |
| Bubble sort | 137.4 ms | 119.2 ms | 146.0 ms | 163.3 ms | 152.8 ms |

The small base, created by running `print("")`, is the best one. It lowers the peak memory of `hello-world` from 110.5 to 88.9 MB.

## 4. Safety and other commands

| Case | Result |
|---|---|
| Empty file or text file as image | Ignored; the program runs |
| Image from another build | Rejected; the program runs |
| Truncated or altered image | **The process crashes** with a memory fault |
| Eight simultaneous launches with one image | 8 correct |
| Two images of the same program | Different bytes |
| `-e`, `lint`, `package` without arguments, three concurrency examples | Same exit code as without the image |
| REPL, `format` | Fail: a second Engine tries to load the image |
| `test --file` | Fails with an infrastructure error, probably for the same reason |
| `language-server` | No result: it did not exit within 60 s after its input ended, with or without an image |
| `run`, `debug`, `--service` | Not tested |

Reading the small image and computing its SHA-256 takes about 2 ms in Python. It was not measured in Protos.

## 5. The base image on top of the code cache

The criterion was written down before the measurement: prepare a proposal only if first launches **and** `-e` get at least 20 ms faster, and no cached launch gets more than 3% slower. n is 30 for `hello-world` and `-e`, and 12 for the others.

| Launch | No image | Small base | Change |
|---|---:|---:|---:|
| `-e` (does not use the code cache) | 48.4 ms | 22.3 ms | −26.1 ms |
| `hello-world`, code cache off | 49.3 ms | 23.3 ms | −26.0 ms |
| `hello-world`, first launch | 56.2 ms | 45.7 ms | −10.4 ms |
| `hello-world`, cached | 19.5 ms | 14.3 ms | −5.2 ms |
| 28 KB source, code cache off | 286.9 ms | 264.1 ms | −22.8 ms |
| 28 KB source, first launch | 284.9 ms | 295.0 ms | +10.2 ms |
| 28 KB source, cached | 22.3 ms | 17.7 ms | −4.6 ms |
| Bubble sort, code cache off | 141.2 ms | 117.0 ms | −24.3 ms |
| Bubble sort, first launch | 142.7 ms | 135.4 ms | −7.4 ms |
| Bubble sort, cached | 81.8 ms | 73.3 ms | −8.5 ms |

First launches do not meet the criterion.

**Not explained.** With the image, a first launch of `hello-world` takes about 22 ms more than with the code cache off; without it, about 7 ms. Writing the prepared code is the suspected step. The cause was not found.

## 6. Decision

Rejected, because:

- cached launches gain only 5 to 8 ms;
- the REPL, `format` and `test` need changes in how Engines are opened;
- an image needs a check before loading, because a damaged one crashes the process;
- the distribution grows by 3.7 MB.

**Reopen only if** faster `-e` and first launches become important. Start with the unexplained 22 ms. One untested idea is to give the image only to the main Engine instead of using a system property for the whole process.

## 7. Change used by the test build

Diagnostic only. It was never published in `protoslang/protos`. It applies to both revisions of section 1.

```diff
diff --git a/src/main/java/com/protoslang/protos/cli/ProtosCliPrintFacility.java b/src/main/java/com/protoslang/protos/cli/ProtosCliPrintFacility.java
index e7fa4c26f..c633e7519 100644
--- a/src/main/java/com/protoslang/protos/cli/ProtosCliPrintFacility.java
+++ b/src/main/java/com/protoslang/protos/cli/ProtosCliPrintFacility.java
@@ -224,7 +224,9 @@ final class ProtosCliPrintFacility {
                                 () ->
                                         new IllegalStateException(
                                                 "Core TextWriter binding is missing"));
-        return ProtosInvocation.invoke(factory, List.of(stdout, encoding), activation);
+        // In the Context of the Process, so this call opens no Engine of its own.
+        return process.callInExecutionHostForRuntime(
+                () -> ProtosInvocation.invoke(factory, List.of(stdout, encoding), activation));
     }
 
     private static ProtosSignalException ordinaryError(ProtosActivation activation) {
diff --git a/src/main/java/com/protoslang/protos/execution/host/embedding/ProtosCoreBootstrap.java b/src/main/java/com/protoslang/protos/execution/host/embedding/ProtosCoreBootstrap.java
index 5e64b177c..157251eb5 100644
--- a/src/main/java/com/protoslang/protos/execution/host/embedding/ProtosCoreBootstrap.java
+++ b/src/main/java/com/protoslang/protos/execution/host/embedding/ProtosCoreBootstrap.java
@@ -86,6 +86,31 @@ public final class ProtosCoreBootstrap {
     }
 
     public ProtosPrelude bootstrap(Path coreDirectory, ProtosModuleResolver moduleResolver) throws IOException {
+        return bootstrap(
+                coreDirectory,
+                moduleResolver,
+                () -> ProtosPolyglotExecutionContext.open(
+                        java.io.InputStream.nullInputStream(),
+                        java.io.OutputStream.nullOutputStream(),
+                        java.io.OutputStream.nullOutputStream()));
+    }
+
+    /**
+     * As above, in a private authority-free Context on the Engine of {@code runtimeHost}, so the
+     * code of Core belongs to the same Engine as the program that uses it.
+     */
+    ProtosPrelude bootstrap(
+            Path coreDirectory,
+            ProtosModuleResolver moduleResolver,
+            ProtosPolyglotRuntimeHost runtimeHost) throws IOException {
+        Objects.requireNonNull(runtimeHost, "runtimeHost");
+        return bootstrap(coreDirectory, moduleResolver, runtimeHost::openDiscoveryContext);
+    }
+
+    private ProtosPrelude bootstrap(
+            Path coreDirectory,
+            ProtosModuleResolver moduleResolver,
+            Supplier<ProtosPolyglotExecutionContext> bootstrapContexts) throws IOException {
         Objects.requireNonNull(coreDirectory, "coreDirectory");
         Objects.requireNonNull(moduleResolver, "moduleResolver");
 
@@ -97,7 +122,7 @@ public final class ProtosCoreBootstrap {
         }
 
         ProtosLanguageContext entered = ProtosLanguageContext.currentIfEnteredForRuntime();
-        ProtosPrelude prelude = bootstrapInHost(coreDirectory, moduleResolver);
+        ProtosPrelude prelude = bootstrapInHost(coreDirectory, moduleResolver, bootstrapContexts);
         if (entered != null) {
             entered.bindNumericFactoryPreludeForRuntime(prelude);
         }
@@ -105,12 +130,10 @@ public final class ProtosCoreBootstrap {
     }
 
     private ProtosPrelude bootstrapInHost(
-            Path coreDirectory, ProtosModuleResolver moduleResolver) throws IOException {
-        try (ProtosPolyglotExecutionContext bootstrapHost =
-                ProtosPolyglotExecutionContext.open(
-                        java.io.InputStream.nullInputStream(),
-                        java.io.OutputStream.nullOutputStream(),
-                        java.io.OutputStream.nullOutputStream())) {
+            Path coreDirectory,
+            ProtosModuleResolver moduleResolver,
+            Supplier<ProtosPolyglotExecutionContext> bootstrapContexts) throws IOException {
+        try (ProtosPolyglotExecutionContext bootstrapHost = bootstrapContexts.get()) {
             try {
                 return bootstrapHost.callEntered(
                         () -> {
diff --git a/src/main/java/com/protoslang/protos/execution/host/embedding/ProtosStandaloneHostedExecution.java b/src/main/java/com/protoslang/protos/execution/host/embedding/ProtosStandaloneHostedExecution.java
index f9a41da30..5dfe7d258 100644
--- a/src/main/java/com/protoslang/protos/execution/host/embedding/ProtosStandaloneHostedExecution.java
+++ b/src/main/java/com/protoslang/protos/execution/host/embedding/ProtosStandaloneHostedExecution.java
@@ -1012,7 +1012,8 @@ public final class ProtosStandaloneHostedExecution {
             FilesystemGrant filesystemGrant,
             ProtosPolyglotRuntimeHost runtimeHost)
             throws IOException {
-        ProtosPrelude prelude = new ProtosCoreBootstrap().bootstrap(coreRoot, moduleResolver);
+        ProtosPrelude prelude = new ProtosCoreBootstrap()
+                .bootstrap(coreRoot, moduleResolver, runtimeHost);
         ProtosEncodingValue utf8 = utf8(prelude);
         ProtosNetworkCapabilityValue network =
                 switch (networkGrant) {
```
