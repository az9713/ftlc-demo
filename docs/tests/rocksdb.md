# Test 2: RocksDB

**Result: pass, but only after changing the source.** RocksDB did not compile as published. With small Mac-specific changes, FTLC built it correctly, and 34 times faster than Clang on one thread.

Measured on 30 December 2026 with FTLC 0.5.9 and Apple Clang 21 on an Apple M6 Mac. [How the tests were run](../benchmarks/method.md) lists the full conditions.

## What it is

RocksDB is a storage engine from Meta: a C++ library that keeps sorted keys and values on disk. The test builds `ldb`, its command-line tool, which pulls in most of the library.

Version: RocksDB 11.14.0. The FTLC single-command build passes 375 source files to one `ftlc` command.

## What it tests

1. **Build speed on a large project with many files**, where the same headers are included again and again. This is the case FTLC is designed for.
2. **Two ways of building:** all files in one FTLC command, and the usual CMake method with one compiler run per file.
3. **Correctness**, by writing a database of one million rows and reading it back.

It is also the project in the FTLC site's main speed claim.

## Is it a good test?

| Strength | Weakness |
|---|---|
| Real, large, and split over hundreds of files | FTLC's developers use it as their showcase, so FTLC may be tuned for it |
| Tests normal CMake use as well as FTLC's preferred method | Needed source changes, so it is not RocksDB exactly as published |
| Each program reads the other's database, a strong check | One million small rows cover a small part of the features. RocksDB's own tests were not run |
| | The speed of the finished program was not measured |

It is the best of the four tests for FTLC's main idea. It is a weak test of whether FTLC handles unfamiliar code.

## Results

### Did it build?

| Attempt | Outcome |
|---|---|
| Source as published | Failed: `arm_neon.h` not found |
| With changes, one command | Built |
| With changes, CMake | Built, using a replacement for Apple's `ar` |

Fixing `arm_neon.h` revealed four more gaps in turn: `mach/clock.h`, `prctl`, `st_gen`, and `radvisory`. The [method page](../benchmarks/method.md#source-changes) lists every change.

### Is the output correct?

| Check, one million rows | Result |
|---|---|
| Load, compact, `checkconsistency` | `OK` for all three programs |
| SHA-256 of a full scan | Identical for all three programs |
| Clang's program reads FTLC's database, and the reverse | Both work, with the same checksum |

### How long does the build take?

![Bar chart of RocksDB build time: Clang on one thread 289 seconds, Clang with 12 jobs 51.6 seconds, FTLC on one thread 8.5 seconds, FTLC through CMake with 12 jobs 6.9 seconds, FTLC in one command on all cores 4.9 seconds](../assets/rocksdb-build.svg)

| Build at `-O3` | Median | Range | Runs | CPU time |
|---|---|---|---|---|
| Clang, one job | 289.2 s | one run | 1 | 287 s |
| Clang, one job, check only | 203 s | one run | 1 | 201 s |
| Clang, 12 jobs | 51.6 s | 49.2–52.2 s | 3 | 546 s |
| FTLC, one command, 1 thread | 8.47 s | 8.40–8.49 s | 3 | 8.5 s |
| FTLC, one command, 2 threads | 5.44 s | 5.41–5.47 s | 3 | 9.2 s |
| FTLC, one command, 6 threads | 4.89 s | 4.86–4.90 s | 3 | 10.4 s |
| FTLC, one command, all cores | 4.89 s | 4.76–5.14 s | 10 | 11.9 s |
| FTLC through CMake, 12 jobs | 6.90 s | 6.83–7.02 s | 3 | 45.9 s |

| Comparison | Clang ÷ FTLC |
|---|---|
| One thread each | 34× |
| All cores each, FTLC in one command | 10.6× |
| All cores each, both through CMake | 7.5× |

## Did it meet expectations?

| Expectation | Outcome |
|---|---|
| It builds | Not met as published. Met after changes |
| The output is correct | Met |
| A large build speedup | Met |
| 1.98 s, as on the FTLC site | Not reproduced: 4.9 s here. The site does not give its computer, RocksDB version, or build target, so this neither confirms nor refutes the claim |

### Why the advantage is larger than for SQLite

On one thread the factor is 34× here and 9.3× for SQLite. The reason is repeated work: Clang handles every file separately and reads the shared headers again each time. I measured this in two ways:

- **Lines read.** The 375 files contain 257,657 lines. With headers included, Clang reads 32.3 million, about 125 times as many.
- **Time.** Clang took 203 s only to read and check the files, in one run without generating code. That is 70% of its 289 s build. FTLC's own timing shows about 1.1 s for the same stage.

In the remaining work, optimization and code generation, FTLC's advantage is about 11×, much the same as for SQLite and DuckDB.

### Why more cores help Clang more than FTLC

The gap narrows from 34× on one thread to 10.6× on all cores. Clang's work splits easily, because each file is independent. FTLC gained only 1.7× from 12 threads.

FTLC's own timing shows where: optimization fell only from 7.1 s to 3.5 s. Part of that phase must be waiting for a single thread. **I do not know which part**, and I did not investigate further.

### Why the CMake build is slower

Through CMake, FTLC used 45.9 s of CPU time instead of 11.9 s. This is expected from its design. With `-c`, FTLC checks each file and stores its *source* in the `.o` file. The link step then compiles everything again. The headers are therefore read once per file, as with a normal compiler.

### Why Clang used more CPU time with 12 jobs

Clang's CPU time rose from 287 s to 546 s for the same work. Ten of this Mac's 12 cores are slower than the fastest two, so the same work takes more seconds there. Competition for shared memory and lower clock speeds under load could add to this. I did not measure how much each contributes.
