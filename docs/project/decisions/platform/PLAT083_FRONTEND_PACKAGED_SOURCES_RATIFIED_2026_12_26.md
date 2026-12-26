# PLAT083 — The frontend reads its sources from the application (RATIFIED, 2026-12-26)

Issue: [PLAT083 #1241](https://github.com/protoslang/protos/issues/1241). Implementation: [I190 #1249](https://github.com/protoslang/protos/issues/1249). Status: explicitly approved by the project owner on 2026-12-26.

## Decision

The private compiler Context reads Core and the frontend modules directly from the resources inside the JAR or Native executable, in memory. It no longer uses the directory where Truffle unpacks the packaged Core.

## What changes in earlier decisions

[PLAT083-B](PLAT083_SELF_HOSTED_FRONTEND_RATIFIED_2026_12_03.md) selected "official Truffle extraction" for these sources. That now applies only to the Core of a standard Polyglot embedding with no `protos.CoreRoot` and no language home. The rest is unchanged: the frontend uses only the sources distributed with the application, never the selected Core, and there is no fallback.

## Reason

Truffle unpacks into the user cache. With the frontend in use, a Native `hello-world` failed with `Protos frontend resources unavailable` when that cache was not writable. The Native executable with the Java parser did not need the cache.

## Alternative

- **Keep the extraction and require a writable cache.** Every program would fail in containers and services without one.

## Limits

Startup time is a separate question. The same measurement gave a median of 89 ms for Native `hello-world` with the Protos parser and 25 ms with the Java parser.
