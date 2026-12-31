# Key concepts

Terms used across these docs, in alphabetical order.

**Amalgamation** — A project shipped as one very large source file. Example: SQLite's `sqlite3.c` is 9.8 MB, and DuckDB's `duckdb.cpp` is 25.8 MB.

**Arena** — Memory handed out from large blocks and never freed piece by piece. Allocation is close to adding a number to a pointer. FTLC's arenas use 2 MB blocks.

**Closed world** — The assumption that the compiler sees the entire program, so nothing outside it can call in or be called unexpectedly. FTLC depends on it, and that is why it cannot link other compilers' objects.

**Codegen** — Turning optimized IR into machine instructions.

**CPU time** — Processor seconds summed over all cores. A build that keeps 10 cores busy for 5 seconds uses 50 seconds of CPU time. It measures work done, while wall time measures waiting.

**Front end** — The stages that read source: preprocessing, lexing, parsing, and semantic analysis.

**IR (intermediate representation)** — The compiler's internal form of a program, between source and machine code. Optimizations work on IR.

**Library image** — FTLC's standard library, stored inside the compiler binary as ready-made tokens instead of text.

**Linear scan** — A register allocation method that walks through values in program order. It is cheaper than methods that build a graph of every conflict between values.

**Lowering** — Converting the parsed program to IR.

**Middle and back end** — Optimization and codegen.

**One-command build** — Passing every source file to a single `ftlc` command. This is the form FTLC is designed for.

**Runtime memo** — Precompiled machine code for common library functions, stored in the compiler. It exists only in the x86-64 version, so it plays no part in the Mac results.

**Source object** — FTLC's `.o` file. It holds source text and options, not machine code. Code generation happens at the link step.

**Translation unit** — One source file plus every header it includes. A traditional compiler processes one at a time.

**Wall time** — Elapsed time on the clock: what you wait for.
