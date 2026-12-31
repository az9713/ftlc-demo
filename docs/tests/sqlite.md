# Test 1: SQLite

**Result: pass.** FTLC built SQLite without any changes, its output matched Clang's, it compiled 9.3 times faster on one thread, and the finished program ran 1.11 times faster.

Measured on 30 December 2026 with FTLC 0.5.9 and Apple Clang 21 on an Apple M6 Mac. [How the tests were run](../benchmarks/method.md) lists the full conditions.

## What it is

SQLite is a database engine written in C and used in phones, browsers, and most operating systems. Its authors publish the whole engine as one C file, `sqlite3.c`, with 276,609 lines. The test adds `speedtest1.c`, SQLite's own benchmark, which runs a long series of inserts, queries, updates, and deletes.

Version: SQLite 3.55.0, unmodified.

## What it tests

1. **Correctness.** Do the two compilers' programs calculate the same answers?
2. **Compile speed for C**, with one large file and few headers.
3. **Speed of the finished program** in a single-threaded job that depends on the processor, not the disk.

## Is it a good test?

| Strength | Weakness |
|---|---|
| Needs no source changes, so nothing I edited can affect the result | SQLite is a popular program for testing compilers, so FTLC may already be tuned for it |
| `speedtest1 --verify` produces a check value over the results of its queries | One matching check value covers this workload, not all of SQLite. The project's full test suite was not run |
| Runs in memory, so disk speed plays no part | One file means it says nothing about sharing headers between files |
| Quick, so it can be repeated many times | C only: no templates, exceptions, or C++ library |

It is a good first test of correctness and of the optimizer. It is a poor test of FTLC's main idea, which is to avoid repeated work across many files.

## Results

![Bar chart of SQLite build time at -O3: Clang 6.14 seconds, FTLC on one thread 0.66 seconds, FTLC on all cores 0.15 seconds](../assets/sqlite-build.svg)

| Build | Median | Range | CPU time | Peak memory |
|---|---|---|---|---|
| Clang `-O3` | 6.14 s | 6.13–6.20 s | 6.15 s | 445 MB |
| FTLC `-O3 -j1` | 0.658 s | 0.655–0.660 s | 0.65 s | 200 MB |
| FTLC `-O3`, all cores | 0.153 s | 0.151–0.158 s | 1.04 s | 283 MB |
| Clang `-O0` | 0.554 s | 0.552–0.558 s | 0.57 s | 168 MB |
| FTLC `-O0 -j1` | 0.139 s | 0.138–0.139 s | 0.14 s | 163 MB |
| FTLC `-O0`, all cores | 0.070 s | 0.069–0.072 s | 0.26 s | 178 MB |
| Clang, check only (`-fsyntax-only`) | 0.159 s | 0.158–0.160 s | 0.16 s | 80 MB |

The `-O3` rows combine 10 runs, five in each order. The other rows are five runs.

![Bar chart of SQLite benchmark run time: Clang build 1.52 seconds, FTLC build 1.37 seconds](../assets/sqlite-run.svg)

| Finished program | Median | Range | Instructions | Peak memory |
|---|---|---|---|---|
| Built by Clang | 1.52 s | 1.50–1.54 s | 29.8 billion | 171 MB |
| Built by FTLC | 1.37 s | 1.36–1.38 s | 27.5 billion | 174 MB |

Each program ran 20 times, 10 in each order. The ranges do not overlap.

| Correctness check | Result |
|---|---|
| `speedtest1 --verify` check value | Identical |
| 100,000-row SQL script | Both print `100000\|00000001\|00100002\|5000050000`, as expected |
| `PRAGMA integrity_check` | `ok` for both |

## Did it meet expectations?

| Expectation | Outcome |
|---|---|
| It builds and the output is correct | Met |
| It builds much faster | Met: 9.3× on one thread, 40× when FTLC uses all cores and Clang uses its one |
| The finished program is 1.21× faster, as the FTLC site claims | Partly met: it is faster, but by 1.11×. The site's figure is an average over other programs and compares with GCC 16, so the two are not directly comparable |

### Why the build is faster

**What the numbers show.** Clang needs only 0.16 s to read and check the source. The other 6 s, about 97% of its build, is optimization and code generation. So the tricks that avoid repeated header work cannot explain this result. FTLC's advantage here has to come from its optimizer and code generator doing their job in less time.

**What is less certain.** The [design choices in the source](../concepts/why-ftlc-is-fast.md) that fit this are passes that are skipped when they cannot help, linear-scan register allocation, and memory that is never freed piece by piece. I did not switch these off one by one, so I cannot say how much each contributes.

### Why the program is faster

The FTLC program executes 8% fewer instructions. That is measured. Two causes are possible and this test does not separate them:

- FTLC generates better code for SQLite.
- FTLC includes its own C library, while the Clang program uses Apple's. Memory allocation and copying are therefore different code in the two programs.

### An unexplained difference

An [independent test on x86-64 Linux](https://github.com/rysana-os/ftlc/issues/384) reports 19.8× on one core for SQLite, about twice the 9.3× here. The processor, the FTLC version (0.4.25), and the Clang version (19) all differ. The x86-64 FTLC also has two shortcuts that the Mac version lacks. I do not know which of these matters most.
