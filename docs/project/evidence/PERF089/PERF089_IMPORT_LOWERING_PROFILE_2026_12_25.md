# PERF089 — Cost of lowering source during imports: final profile

Historical, non-normative evidence for [PERF089 #1722](https://github.com/protoslang/protos/issues/1722).

Lowering source to bytecode is still the largest single cost of importing the Protos parser, but its share fell from 73.8% to 42.6% of samples and no single method dominates it any more.

## 1. Identity

| Item | Value |
|---|---|
| Integrated change | [PR #1733](https://github.com/protoslang/protos/pull/1733), main [`4695bee2b5d05d98753f4ab158719824c3e97d10`](https://github.com/protoslang/protos/commit/4695bee2b5d05d98753f4ab158719824c3e97d10), 0.4.376-SNAPSHOT, together with I228 |
| Publication and validation of that change | [I228 record](../I228/I228_PLAT089_B_PUBLICATION_AND_VALIDATION_2026_12_25.md) |
| Product revision profiled here | main [`859fb3bc8984bd6454123894d99d6ea4da65ac6a`](https://github.com/protoslang/protos/commit/859fb3bc8984bd6454123894d99d6ea4da65ac6a), 0.4.386-SNAPSHOT |
| Profiled checkout | Local merge `662a3feb5` of that revision into the PERF088 branch, which adds only diagnostics, a benchmark and its changelog fragment |

## 2. Method

Run by the maintainer on 2026-12-25 on the JVM, after `make build`, with `tools/diagnostics/perf088_profile.py` from the branch of [PERF088 #1716](https://github.com/protoslang/protos/issues/1716). Six fresh processes imported the parser and parsed `protos/examples/collections/maps.protos` once, under JFR. The report covers the import window of each process.

The earlier profile used the same script with the first PERF089 change applied, before I228.

## 3. Import profile

| Activity | Share of 1,629 samples |
|---|---:|
| Lowering to bytecode | 42.6% |
| Protos code in the bytecode interpreter | 40.5% |
| Java lexer and parser | 11.8% |
| Java semantic processing | 3.9% |
| Class loading and linking | 1.1% |

| Measurement, six imports | Before I228 | Now |
|---|---:|---:|
| Lowering, share of samples | 73.8% | 42.6% |
| Sampled allocation | 631.9 MiB | 256.9 MiB |

Before any PERF089 change, sampled allocation was 1,224.7 MiB, and `DeclarationContext.equals` was the innermost Protos implementation method in 17.8% of samples. It is no longer among the 15 most frequent. The most frequent lowering method now has 1.2% of samples.

## 4. Import time

These medians were measured without JFR and come from the PERF088, I228 and PERF090 measurements, not from this profile.

| State | Parser import |
|---|---:|
| Original | 732 ms |
| First PERF089 change | 711 ms; the ranges overlap |
| With I228 | 352 ms |
| With PERF090 | 360 ms; no conclusive difference |

## 5. Further work

- No other isolated lowering change is proposed: the remaining cost is spread over many methods.
- Prepared code ([I190 #1249](https://github.com/protoslang/protos/issues/1249)) could avoid lowering, Java parsing and semantic processing, together about 58% of the import samples. At 360 ms, that would leave roughly 150 ms. This is an estimate from sample shares, not a measurement.
- The usability of the parser as the execution frontend is decided in PERF088.

## 6. Limits

- One machine, not isolated. JFR adds overhead, so only shares are used from the profile.
- Shares of samples are not predicted savings.
- Native and prepared code were not measured.
