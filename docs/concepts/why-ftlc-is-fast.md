# Why FTLC is fast

FTLC is fast for three reasons: it does each piece of work once per program instead of once per file, it skips work whose result would be thrown away, and its optimizer and code generator are quick at the work that remains. Which reason matters most depends on the project. With many files, it is the first. With one large file, it is the third.

This page describes FTLC 0.5.9. Each trick is marked with the kind of evidence behind it:

- **Measured**: I ran an experiment that isolates it.
- **Source**: I read it in the [FTLC source](https://github.com/rysana-os/ftlc/tree/0.5.9/src), but did not measure its share of the speedup.

## Where the time goes

`ftlc --time` prints the time for each phase. These are single runs on one thread at `-O3`:

| Phase | SQLite (C) | RocksDB (C++, 375 files) | DuckDB (C++, one file) |
|---|---|---|---|
| Lex and preprocess | 0.03 s | 0.22 s | 0.15 s |
| Parse and check | 0.03 s | 0.84 s | 2.46 s |
| Lower to IR | 0.02 s | 0.39 s | 0.41 s |
| Optimize and generate code | 0.58 s | 7.07 s | 12.69 s |
| Write the program | 0.01 s | 0.06 s | 0.17 s |
| **Total** | **0.65 s** | **8.57 s** | **15.87 s** |

Clang can stop after checking the source (`-fsyntax-only`). That allows a rough split of the one-thread advantage into two parts:

| Project | Read and check: Clang / FTLC | Ratio | Everything after: Clang / FTLC | Ratio |
|---|---|---|---|---|
| SQLite, 2 files | 0.16 s / 0.06 s | 2.9× | 5.98 s / 0.60 s | 10× |
| DuckDB, 2 files | 11.2 s / 2.6 s | 4.3× | 150 s / 13.3 s | 11× |
| RocksDB, 375 files | 203 s / 1.1 s | **about 190×** | 86 s / 7.5 s | 11× |

Two patterns stand out:

- **After the source is read, FTLC is 10 to 11 times faster in all three projects.** This is the work of its optimizer and code generator (group 3), helped by skipping unneeded work (group 2).
- **Reading the source is where a many-file project gains far more.** With one large file, FTLC reads 3 to 4 times faster than Clang. With 375 files, it is about 190 times faster. The main difference is that it reads shared headers once (group 1). Having the standard library ready in advance (group 2) also helps.

The split is approximate, because the two compilers do not divide their work at exactly the same point. The phase times are single runs.

## Group 1: do the work once

### One process and no intermediate files

A normal build starts a compiler for each file, writes object files, and starts a linker to read them back. FTLC does everything in one process and writes the signed executable itself. *(Source: `driver/main.cpp`, `os/macos/macho.cpp`.)*

### Each header is read once

FTLC joins the source files of a command and includes each shared header once. *(Source: `front/include_expand.cpp`, `front/preprocess.cpp`. FTLC's own documentation states this too.)*

**Measured on RocksDB:** its 375 source files contain 257,657 lines. After headers are included, Clang has to read **32.3 million lines**, about 125 times as many. Doing that takes Clang about 203 s of its 289 s build. FTLC reads and checks the same program in about 1.1 s.

### Code shared by many files is optimized once

When 100 C++ files use `std::vector<int>`, a normal build compiles it up to 100 times and the linker discards 99 copies. FTLC sees one program with one copy. *(Source.)*

## Group 2: skip work

### The standard library is already tokenized

FTLC embeds its standard library as ready-made tokens, so `#include <iostream>` does not read a header file from disk.

**Measured:** I compiled a small program that uses `<iostream>`, `<map>`, and `<regex>`, with and without this image.

| Compiler | Total time |
|---|---|
| FTLC | 8–9 ms |
| FTLC with the image turned off | 22.5 ms |
| Clang | 280 ms |

The image saves about 14 ms per command. That is most of the time for a tiny program and almost nothing for a large one.

### Function bodies are parsed only when needed

Library function bodies stay as unread tokens until something uses them. *(Source: `Tok::LazyBody` and `parse_lazy` in `front/`.)*

**Partly measured:** forcing FTLC to load every library declaration raised the small program's time from 8–9 ms to 9.5 ms. This covers declarations, not function bodies.

### Only reachable code is compiled

FTLC starts at `main` and converts functions as it finds calls to them. A function nobody calls is never optimized. A normal compiler has to generate code for every external function, because another file might call it. *(Source: `ir/lower.cpp`.)*

### Passes run only when they can matter

Before an optimization pass runs on a function, FTLC often makes a cheap check first, such as "does this function contain a loop?". *(Source: the `GATED` macro in `ir/pipeline.cpp`.)*

## Group 3: do the remaining work quickly

### All cores work on one program

Clang compiles one file on one thread. FTLC spreads tokenizing, lowering, optimizing, and code generation over all cores, largest functions first.

**Measured**, as build time in seconds:

| Threads | SQLite | RocksDB | DuckDB |
|---|---|---|---|
| 1 | 0.66 | 8.47 | 15.26 |
| 2 | not measured | 5.44 | 10.37 |
| 6 | not measured | 4.89 | 5.89 |
| 12 | 0.15 | 4.89 | 5.00 |
| **Speedup, 1 to 12** | **4.3×** | **1.7×** | **3.1×** |

The gain is real but far from 12×, for reasons that differ by project:

- **DuckDB:** parsing took 2.5 s on one thread and 2.3 s on twelve. It does not run in parallel, so it sets a floor under the build time.
- **RocksDB:** optimization only halved, from 7.1 s to 3.5 s, and more than two threads helped little. Some part of that phase must be waiting on one thread. I did not find out which part.
- **This Mac's cores are not equal:** only 2 of the 12 are the fastest kind.

### Simple register allocation

Deciding which values live in processor registers is a costly step in most compilers. FTLC uses linear scan, which goes through the values once in order instead of building a graph of every conflict. *(Source: `backend/regalloc.cpp`.)*

### Machine code is written directly

There is no assembly text and no assembler. The thread that optimizes a function also encodes its instructions. *(Source: `arch/a64/codegen.cpp`.)*

### Memory is never freed piece by piece

FTLC takes memory in 2 MB blocks, hands it out by moving a pointer, and exits without cleaning up. *(Source: `support/support.cpp`.)* The price is memory use: FTLC needed about 3.4 GB for RocksDB, while the largest Clang process needed 0.8 GB.

## Two tricks the Mac version does not have

The x86-64 version also stores precompiled machine code for common library functions and reuses the code of identical functions. In 0.5.9 both are switched off for ARM processors, so they play no part in these results. FTLC on x86-64 Linux may have a larger advantage than the one measured here.

## What the speed does not come from

- **Not from a cache.** `--cache` is off by default, and every test here used `--cache=off`.
- **Not from skipping optimization in general.** SQLite built with FTLC ran 1.11× faster than with Clang. DuckDB ran slower, however, so the generated code is not always as good. See [the DuckDB test](../tests/duckdb.md).
- **Not only from using more cores.** On one thread FTLC was still 9 to 34 times faster than Clang.

## The price

The same design choices cause FTLC's limits:

| Choice | Consequence |
|---|---|
| Whole program at once | Changing one file recompiles everything |
| No native object files | Cannot link libraries built by other compilers |
| Closed world | Cannot produce shared libraries |
| Own headers and libraries | Missing pieces on macOS stopped three of the four test projects from building unmodified |
| Own code generator | Newer and less proven than LLVM or GCC |

## What the vendor claims

[FTLC's site](https://rysana.com/ftlc) says a RocksDB `-O3` build takes 1.98 s, against 19 min 7 s for GCC 16 and 15 min 57 s for Clang 23. A note says GCC and Clang ran on one thread. The page does not name the computer.

My comparison on equal thread counts gives smaller but still large factors. See [results at a glance](../benchmarks/results.md).
