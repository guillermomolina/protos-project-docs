# DOC033 — Learning materials coverage since DOC031

Date: 2026-12-26

- Owning issue: [DOC033 #1792](https://github.com/protoslang/protos/issues/1792).
- Prior coverage: [DOC031](../DOC031/DOC031_LEARNING_MATERIALS_COVERAGE.md).
- Period reviewed: after [`c44cc915`](https://github.com/protoslang/protos/commit/c44cc9153ab0fdb46a3c3462498114012c2f8160) (DOC031) through [`be4c73f5`](https://github.com/protoslang/protos/commit/be4c73f54fc2e5202acc8fba58b1733e50f4ce48) (PR #1790).
- Published result: [PR #1793](https://github.com/protoslang/protos/pull/1793), [main `ecf05ef6`](https://github.com/protoslang/protos/commit/ecf05ef67a532a18976da45be4062639f0143d63), 0.5.2-SNAPSHOT.
- Latest published prerelease at that date: 0.4.387.

Non-normative evidence. The specifications and public contracts remain authoritative.

## How to read the results

- **Covered**: the material that existed before DOC033 is enough.
- **Fixed**: DOC033 added or corrected material.
- **Not needed**: nothing to teach, with the reason.

Existing material was located by the files each change edited and by searching the guides, tutorials and examples. It was not all read again in full or executed again.

Paths are relative to `docs/guide/`, `protos/tutorials/` and `protos/examples/`.

## Starting points of the issue

| Change | Guide | Tutorial | Example | Result |
|---|---|---|---|---|
| `std:text` (I227) | `library/text.md` | `18-application-libraries/08-text-operations` | `data/csv-summary` | Fixed: new lesson |
| Host path locator (I222) | `library/io.md`, `tools/cli.md` | none | `filesystem/host-paths` | Fixed: the tutorial index points to the example, which is enough |
| Owned process groups (I224) | chapter 11, `tools/cli.md`, `embedding/java.md` | none | `io/external-execution` | Fixed: the tutorial index points to the example, which is enough |
| Program-selected exit status (I223) | chapter 11, `tools/cli.md` | `12-system-resources/13-exit-status` | `scripts/greet` | Fixed: new lesson and example |
| Cleanup on SIGTERM (I226) | chapter 8, `tools/cli.md` | none | `terminal/cooperative-interruption` | Covered: the program is the same for both signals |
| Initial interpreter line (I221) | `tools/cli.md`, `library/source.md` | none | `scripts/greet` | Fixed: new example |
| Imports of a linked entry (I225) | chapter 6 | none | none | Covered: a program needs no different code; the guide shows the layout |
| `print` in SOURCE services (BUG073) | `tools/cli.md` | none | none | Fixed: the guide says that it is only on `main` |
| Widget enablement and severity, overlay Buttons (LIB035) | `library/ui.md` | `19-terminal-and-ui/01-semantic-widgets` | none | Fixed: enablement and severity in the lesson. The rest is covered by the guide |
| Shifted vertical selection, Ctrl accelerators (LIB036) | `library/ui.md`, `library/terminal.md` | `19-terminal-and-ui/10-terminal-desktop` | `terminal/desktop`, `ui/managed-editor` | Fixed: Ctrl+N and Ctrl+Q. The managed editor already enables the selection keys |
| Host evaluations and host-entry rules (I220) | `embedding/java.md`, chapter 8 | none | none | Covered: for Java embedders; the guide has the migration |
| Failed standard writes (BUG068) | chapter 11, `tools/cli.md` | none | none | Covered: the guide has a runnable fragment |
| `--allow-execution` that cannot be provisioned (BUG071) | `tools/cli.md` | none | none | Fixed: exit status table |
| `protos format` checks its result (I177) | `tools/cli.md` | none | none | Fixed: behavior and exit status table |
| Cost of `slice`, `take`, `drop` (PERF092) and Regex searches (PERF091) | chapter 5, `library/regex.md` | none | none | Not needed: results do not change and no text described the old cost |

## Library modules without an example

| Module | Result |
|---|---|
| `std:crypto/sha256` | Fixed: `crypto/sha256-digest` |
| `std:io/buffered_reader`, `std:io/buffered_writer` | Fixed: `io/buffered-bytes` |
| `std:logging/colored_formatter`, `std:logging/log_event`, `std:logging/text_sink` | Fixed: `logging/console-log` |
| `std:network/resolvers` | Fixed: `io/resolver-only` handles `ResolutionError` |
| `std:text/latin1`, `std:text/utf16be` | Fixed: tutorial `18-application-libraries/05-text-encoding-and-style` |
| `std:interop` | Not needed: it works only on values of a foreign provider. The guide covers it, and the C examples use `std:ffi` |
| `std:sqlite/abi` | Not public: `abi.protos` is a private source of `std:sqlite`, not a `module.protos` initializer |

## Statements that could be outdated

| Statement | Result |
|---|---|
| Lexer and parser separate from execution | Fixed by [PR #1790](https://github.com/protoslang/protos/pull/1790) |
| Limits of `protos.CoreRoot` (I190) | Covered: `embedding/java.md` already stated them |
| Wording of some syntax errors (I190) | Not needed: no text that quotes the old wording was found by search |
| Availability notes naming 0.4.252 and 0.4.272 | Fixed in the library, HTML, XML and source guides and in the tutorial and example indexes |

## Other user-visible changes in the period

| Change | Material | Result |
|---|---|---|
| Interactive Test Tool (I202, I206, I209) | `tools/test-tool.md`, `20-interactive-tools/`, `test-tool-tui/` | Covered |
| Observables (I203) | `library/observable.md`, `21-observables/`, `observable/` | Covered |
| Internationalization (I204) | `library/i18n/`, `18-application-libraries/07-internationalization`, `i18n/` | Covered |
| Clipboard (I205, BUG056) | `library/clipboard/`, `19-terminal-and-ui/06-clipboard`, `clipboard/` | Covered |
| Safe publication and Filesystem modes (I207, I194, I210) | chapter 11, `library/io.md`, `12-system-resources/11` and `12`, `filesystem/` | Covered |
| Editor, desktop, colors, widgets, managed caret (I208, I209, I212–I216, BUG059, BUG072) | `library/ui.md`, `library/terminal.md`, `19-terminal-and-ui/07`–`17`, `terminal/`, `ui/` | Covered |
| Cooperative interruption (I211) | `tools/cli.md`, chapter 8, `terminal/cooperative-interruption` | Covered |
| REPL Futures (BUG057) | chapter 8, `tools/cli.md` | Covered |
| Portable JVM installer (DIST026) | `00-try-protos.md` | Covered |
| Default permissions (I219) and first use of the process provider (PERF087) | `tools/cli.md`, chapter 11, tutorial and example indexes | Covered |
| Parallel jobs in embeddings (BUG063, D308) | chapter 9, `embedding/java.md` | Covered |
| Suspended host entries (D299) | `embedding/java.md` | Covered |
| Hidden terminal input (DOC032) | chapter 11, `io/hidden-secret` | Covered |
| Closing and termination in embeddings (BUG065, BUG066, BUG067) | `embedding/java.md` | Not needed: repairs of the documented lifecycle |
| Comments accepted by the formatter (BUG064) | `tools/cli.md` | Not needed: more sources are formatted, with no option to learn |
| Permanent guest call-stack budget (BUG044) | none | Not needed: the value does not change |

## Changes with nothing to teach

- **Execution and performance:** PERF080, PERF081, PERF084, PERF085, PERF086, PERF090, PLAT084, PLAT088, BUG054, BUG055, BUG058, I217, I218 and I228. They do not change how a program is written.
- **Project infrastructure, tests, releases and governance:** GITHUB032 to GITHUB039, BUG053, BUG060, BUG061, BUG062, BUG069, BUG070, TEST014, TEST015, DIST030, DIST031, AUD026, D294, I230 and the link update `d74a8217`.

## Validation

- **By the maintainer, on the portable JVM built from the DOC033 working tree:** the eight new or extended programs that print, `greet` with an unknown option, and the Resolver example. The maintainer reported all as passing. The full output was compared with the documented one in a first run, whose build was probably older than the source; the run on the current build was reported without its output.
- **In a real terminal:** `terminal/desktop` and tutorial `19-terminal-and-ui/10-terminal-desktop`, reported as passing.
- **`make check-all`:** reported as passing before the rebase onto PR #1790.
- **[FULL CI](https://github.com/protoslang/protos/actions/runs/51975882182)** on `e5653aa7`: success. **[Acceptance](https://github.com/protoslang/protos/actions/runs/51977690887)** on the finalized head `65ba810c`: success.
- **Links:** 577 relative destinations in the changed Markdown files, none missing. External URLs and section anchors were not checked.

## Limits

- The new programs were not run by hand on the Native executable.
- The failure path of the Resolver example was not exercised: the lookup succeeded.
- `greet` was run with `bin/protos`, not as an executable file on the `PATH`.
