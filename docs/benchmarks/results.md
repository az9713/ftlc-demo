# Results at a glance

On one Apple M6 Mac, FTLC 0.5.9 built large programs 9 to 34 times faster than Apple Clang on one thread. It also failed to build three of the four projects as published, and one finished program ran slower than Clang's.

Tests ran on 30 December 2026. See [how they were run](method.md), or download the [raw timings](timings.csv).

## Summary

| Test | Builds as published? | Builds with changes? | Output matches Clang's? | Build speedup, one thread | Finished program |
|---|---|---|---|---|---|
| [SQLite](../tests/sqlite.md) | Yes | Not needed | Yes | 9.3× | 1.11× faster |
| [RocksDB](../tests/rocksdb.md) | No | Yes | Yes | 34× | Not measured |
| [DuckDB](../tests/duckdb.md) | No | Yes | Yes | 10.6× | **1.64× slower** |
| [PostgreSQL](../tests/postgresql.md) | No | Not attempted | Not possible | Not measured | Not possible |

## Build time

![Bar chart of build speedup over Clang on one thread each: SQLite 9.3 times, DuckDB 10.6 times, RocksDB 34 times](../assets/speedup.svg)

| Project | Clang, one thread | FTLC, one thread | FTLC, all cores | Ratio, one thread each | Ratio, FTLC on all cores |
|---|---|---|---|---|---|
| SQLite | 6.14 s | 0.66 s | 0.15 s | 9.3× | 40× |
| RocksDB | 289.2 s | 8.47 s | 4.89 s | 34× | 59× |
| DuckDB | 161.6 s | 15.3 s | 5.00 s | 10.6× | 32× |

**Use the one-thread ratio to compare the compilers.** The last column gives FTLC 12 cores and Clang one. For SQLite and DuckDB that is also what you would experience, because Clang cannot split one large file. For RocksDB it is not: Clang with 12 jobs takes 51.6 s, so FTLC's real advantage on this Mac is 10.6× with one command, or 7.5× if you keep CMake.

## Finished programs

| Program | Built by Clang | Built by FTLC | FTLC compared with Clang |
|---|---|---|---|
| SQLite benchmark | 1.52 s | 1.37 s | 1.11× faster |
| DuckDB queries | 0.211 s | 0.346 s | 1.64× slower |

## What the results mean

- **The build speed is real.** It holds on one thread, without a cache, and for three different projects.
- **Projects with many files gain most.** Clang spends 70% of its RocksDB build reading and checking source, and nearly all of that text is headers repeated from file to file. FTLC reads each header once. [Why FTLC is fast](../concepts/why-ftlc-is-fast.md) has the breakdown.
- **The headline numbers need care.** FTLC's site compares FTLC with other compilers running on one thread. On equal terms the advantage is large, but much smaller than the site's figures.
- **Faster finished programs are not guaranteed.** One of two was faster and one was slower.
- **macOS support is the weak point.** Every build failure came from something missing in FTLC's Mac version, such as a header, a system call, or an instruction. None came from ordinary C or C++.
- **Nothing here shows wrong output.** Every program that was built gave the same answers as Clang's. That is good evidence for these inputs, not proof for others.

## What remains uncertain

- About 40% of the DuckDB slowdown. The other 60% has [a known cause](../tests/duckdb.md#why-the-finished-program-is-slower).
- Why FTLC gains so little from more than two threads on RocksDB.
- How much each speed trick contributes. Only a few were tested separately.
- Whether FTLC's own C library or its generated code makes SQLite faster.
- How FTLC compares with GCC 16 or Clang 23, the compilers named on its site.
- How any of this looks on x86-64 Linux, FTLC's main platform.
