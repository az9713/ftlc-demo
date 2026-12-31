# How the tests were run

All tests ran on one Mac on 30 December 2026, one at a time, inside one temporary folder that was deleted afterward. This page gives the conditions, the source changes, and the limits of the method.

## Machine and tools

| Item | Value |
|---|---|
| Computer | Mac with Apple M6, 12 cores of three speeds (2 + 4 + 6), 32 GB memory |
| System | macOS 27.3 |
| FTLC | 0.5.9 for macOS, a target its developers call experimental |
| Reference compiler | Apple Clang 21.0.0 |
| Timing tool | hyperfine 2.0.0 |
| Build tools | CMake 4.5.2, Ninja 1.13.2 |
| Power | Battery at 100% when testing began, Low Power Mode off |

The FTLC download's SHA-256 matched the value published in its repository.

## Rules

- **One job at a time.** No timed run overlapped another build or test. Light work, such as editing text, continued.
- **Same options for both compilers:** `-O3`, and the same source, including the changes below.
- **No FTLC cache.** Every FTLC build used `--cache=off`.
- **Warm file cache.** Source files were already in memory for most runs. This favors neither compiler, but a first build after a restart would be slower.
- **Both orders** for the finished programs and for the SQLite builds: A then B, then B then A.
- **Median and range.** Where ranges overlap, no winner is named.
- **Correctness first.** A program's speed counts only if its output matched Clang's.

## Number of runs

| Measurement | Runs |
|---|---|
| SQLite builds at `-O3` | 10 each |
| SQLite finished program | 20 each |
| RocksDB with FTLC, one command | 10 |
| RocksDB with CMake | 3 each |
| RocksDB with Clang on one thread, full build and check only | 1 each |
| DuckDB with FTLC | 5 |
| DuckDB with Clang | 2 |
| DuckDB finished program | 20 each |
| RocksDB and DuckDB with FTLC on 1, 2, and 6 threads | 3 each |
| DuckDB with the lookup-table change | 10 each |

The slow Clang builds have few runs because each takes minutes. The differences there are many times larger than any variation seen between runs, so more runs would not change the conclusions. Treat the exact values as approximate.

## Source changes

SQLite and PostgreSQL were not changed. RocksDB and DuckDB do not compile with FTLC on a Mac as published, so I changed the lines below. **Both compilers built the same changed source**, except where the table says otherwise.

| Project | Change | Reason |
|---|---|---|
| DuckDB | One assembly instruction that reads a thread register, replaced with a thread-ID hash | FTLC does not support the instruction |
| DuckDB | `-DMADV_FREE_REUSABLE=7` on the command line | FTLC's macOS headers lack this name |
| RocksDB | Removed the option `-fno-builtin-memcmp` | FTLC rejects it. CMake adds it for FTLC only |
| RocksDB | Turned off the ARM vector version of the xxHash checksum | FTLC has no `arm_neon.h` |
| RocksDB | Bypassed `mach/clock.h`, `radvisory`, `st_gen`, and `prctl` code | Missing from FTLC's macOS library |
| RocksDB | A small script in place of `ar`, writing GNU-style archives, for the FTLC CMake build only | FTLC cannot read archives from Apple's `ar` |

The changes remove Mac-specific paths, so the RocksDB and DuckDB programs tested here are not exactly what those projects ship.

## Limits

- **One computer and one FTLC version.** FTLC released several versions that same day.
- **The three kinds of core differ in speed.** A speedup from 1 to 12 threads therefore cannot reach 12, even for perfectly parallel work.
- **Battery power.** Low Power Mode was off, but I cannot rule out small effects.
- **Apple Clang is not GCC.** The FTLC site compares with GCC 16 and Clang 23, which I did not test.
- **Program sizes are not compared as a result.** FTLC programs contain their own C and C++ libraries, while Clang programs use the system's.
- **Matching output is not proof of a correct compiler.** It shows only that these programs gave the same answers on these inputs.

## Test files

Every download, source tree, build, database, and compiler lived in one temporary folder. It was deleted after the timings were recorded. The raw timings of the main runs are in [timings.csv](timings.csv). Peak memory is that of the largest single process.
