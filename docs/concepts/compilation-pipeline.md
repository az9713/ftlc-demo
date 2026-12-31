# The compilation pipeline

FTLC runs every stage of a build, from reading source to writing a signed executable, inside one process that shares one set of data structures. This page follows a program through those stages. For which of them save time, and how much, see [why FTLC is fast](why-ftlc-is-fast.md).

File names refer to the [FTLC 0.5.9 source](https://github.com/rysana-os/ftlc/tree/0.5.9/src).

## The stages

`ftlc --time` prints five phases, which match the main function in `driver/main.cpp`:

| Phase in `--time` | What happens | Main source |
|---|---|---|
| lex + preprocess | Read files, expand includes and macros, produce tokens | `front/include_expand.cpp`, `front/lexer.cpp`, `front/libimage.cpp` |
| parse + sema | Parse, resolve overloads, instantiate templates | `front/parser.cpp`, `front/sema_*.cpp` |
| lower to IR | Convert functions reachable from `main` to IR | `ir/lower.cpp` |
| optimize + codegen | Inline, optimize, allocate registers, encode instructions | `ir/pipeline.cpp`, `backend/`, `arch/` |
| write object | Lay out, relocate, sign, and write the executable | `os/macos/macho.cpp` |

The last label is misleading: on a normal build that phase writes the final program, not an object file.

## Reading source

FTLC joins all source files of the command into one text with a map back to the original lines. Headers that several files share go in once. Macros and file-local names must still behave as if each file were separate, and much of the complexity of `include_expand.cpp` and `preprocess.cpp` is about keeping that illusion.

Large inputs are cut into chunks and tokenized on several threads. Byte searches look at 16 bytes at a time with SSE on x86-64 and 8 bytes at a time with integer arithmetic on arm64.

## Loading the library

When FTLC is built, `tools/mkimage.cpp` tokenizes its whole standard library and embeds the result in the compiler. At run time FTLC picks the sections your includes ask for, then loads individual declarations when a name is used.

## Parsing and semantic analysis

The parser and semantic analysis are one pass. Library function bodies stay as unparsed token ranges (`LazyBody`) until something needs them.

This phase runs almost entirely on one thread. In large C++ builds it becomes the bottleneck, as [the results](../benchmarks/results.md) show.

## Lowering

Lowering begins with `main` and works outward in waves: lower a function, note what it calls, then lower those. A function nothing reaches is never converted, optimized, or encoded. Each wave runs in parallel.

## Optimizing and generating code

First come whole-program steps: inlining across all files, constant-argument propagation, and choosing which values travel in registers between functions.

Then each function goes through the remaining passes independently, largest functions first, spread over all threads. When a function is finished, the same thread immediately allocates its registers, encodes its instructions, and releases its IR.

## Writing the program

The code for each function is appended to one buffer, addresses are patched, and the file is written. On macOS the code signature's page hashes are calculated in parallel. No assembler, `ld`, or `codesign` process runs.

## What `-c` does

```bash
ftlc -c a.cpp        # checks a.cpp, then stores its source text in a.o
ftlc a.o b.o -o app  # parses the source again and compiles the whole program
```

The first command parses and checks the file but generates no machine code. This keeps CMake and Make working, at the cost of parsing twice.

> **Warning:** FTLC `.o` files contain your source text, absolute paths, and `-D` values. Treat them as source code when you share them.

## Common gotchas

- **`-O1`, `-O2`, and `-Ofast` all mean `-O3`.** The real levels are `-O0`, `-Os`, and `-O3`.
- **Changing one file recompiles the whole program.** There are no reusable native objects. `--cache` reuses only unchanged compiles.
- **Function pointers hold small numbers, not addresses.** Ordinary C and C++ code does not notice, but hand-written assembly and some JIT techniques do.
