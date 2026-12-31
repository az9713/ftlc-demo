# Common issues

Problems seen while building SQLite, RocksDB, DuckDB, and PostgreSQL with FTLC 0.5.9 on macOS, on 30 December 2026. FTLC changes daily, so try the newest version first.

## `'arm_neon.h' file not found`

**Cause:** FTLC 0.5.9 has no NEON intrinsics header ([issue #3](https://github.com/rysana-os/ftlc/issues/3)). Many projects include it whenever they see an arm64 CPU.

**Fix:** Use the project's portable code path. RocksDB's bundled xxHash includes the header even when you select the scalar version, so guard the `#include` as well and build with `-DXXH_VECTOR=0`.

**If that doesn't work:** Build that project on x86-64 Linux, where FTLC supports the Intel intrinsics.

## `inline assembly for target a64-macos is not supported by FTLC yet`

**Cause:** FTLC does not recognize that assembly instruction. In DuckDB it is one line that reads a thread register (`tpidrro_el0`).

**Fix:** Replace the line with portable code. DuckDB already falls back to a hash of the thread ID on other systems:

```cpp
c = (uintptr_t)std::hash<std::thread::id>()(std::this_thread::get_id());
```

## `use of undeclared identifier 'MADV_FREE_REUSABLE'`

**Cause:** FTLC supplies its own system headers on macOS, and some Apple-only names are missing.

**Fix:** Define the constant on the command line with the value from Apple's SDK:

```bash
ftlc -DMADV_FREE_REUSABLE=7 -std=c++17 -o app main.cpp duckdb.cpp
```

RocksDB hits the same kind of gap with `mach/clock.h`, `radvisory`, and `st_gen`.

## `'shmat' is not available on a64-macos`

**Cause:** The message says macOS has no such call. macOS does have it; FTLC's macOS library does not. `shmdt` and `semop` are the same.

**Fix:** There is no workaround for a program that depends on System V shared memory, such as the PostgreSQL server.

## `'libf.a(#1)' is not an object file produced by ftlc -c`

**Cause:** Apple's `ar` writes a symbol table and long file names in the BSD style, which FTLC does not read ([issue #345](https://github.com/rysana-os/ftlc/issues/345)).

**Fix:** Pass all sources in one `ftlc` command, which needs no archive. For CMake projects, set `CMAKE_AR` to a tool that writes GNU-style archives, such as `llvm-ar --format=gnu`. The issue reports that `llvm-ar --format=darwin` fails in the same way as Apple's `ar`.

## A library passed with `-l` is rejected

**Cause:** FTLC links only code it compiled itself.

**Fix:** Add the library's source files to the command. Only `-lm`, `-lpthread`, `-ldl`, and `-lstdc++` are accepted without sources, because FTLC includes what they provide.

## The program gives different results at `-O3`

**Cause:** Usually undefined behavior in the program, and sometimes an FTLC bug.

**Fix:** Compare the two levels, then check for undefined behavior:

```bash
ftlc --diff-opt prog.c
ftlc -fsanitize=undefined prog.c -o prog && ./prog
```

**If that doesn't work:** Report it at [rysana.com/ftlc/issues](https://rysana.com/ftlc/issues) with the output of `ftlc --version` and the smallest source that shows the problem.
