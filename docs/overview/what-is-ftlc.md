# What is FTLC?

FTLC ("Faster Than Light Compiler") is a C23 and C++23 compiler, written from scratch by Rysana, that turns a whole program's source into a finished executable in one process.

This page describes version 0.5.9, released on 30 December 2026. The first public release, 0.4.22, came out on 25 December 2026, so the project is days old and changes daily.

## The problem it targets

A normal C++ build runs the compiler once per source file. Each run re-reads the same headers, re-parses the same templates, writes an object file, and leaves a linker to throw away the duplicates. On a large project most of that work is repeated work.

FTLC removes the repetition instead of only speeding up each step.

## The mental model

Think of a traditional build as many cooks who each unpack the full pantry, cook one ingredient, and pass a box to someone who assembles the meal. FTLC is one kitchen: the pantry is unpacked once, only the dishes on the order are cooked, and they go straight to the plate.

```
Traditional build                          FTLC

a.cpp -> preprocess -> parse -> optimize -> a.o \
b.cpp -> preprocess -> parse -> optimize -> b.o  > linker -> app     a.cpp \
c.cpp -> preprocess -> parse -> optimize -> c.o /                    b.cpp  > one process -> app
         (headers read three times)                                  c.cpp /
                                                                     (headers read once)
```

## What is in the box

| Part | What it does |
|---|---|
| Front end | Its own preprocessor, lexer, parser, and C++ semantic analysis |
| Optimizer | Its own intermediate representation (IR), inliner, loop passes, and vectorizer |
| Back end | Its own register allocator and machine-code encoder, with no assembler |
| Linker | Its own ELF, Mach-O, PE, and WebAssembly writer |
| Libraries | Its own C and C++ standard libraries, embedded in the compiler binary |

There is no LLVM or GCC code generator underneath. The compiler is about 205,000 lines, and its runtime library about 77,000 more. On macOS it is one 24.5 MB file.

## How a build flows

1. You run `ftlc -o app a.cpp b.cpp`.
2. FTLC joins the sources into one stream and reads each shared header once.
3. It loads the parts of the standard library you use from an image that was tokenized when FTLC itself was built.
4. It parses everything, then starts at `main` and converts only reachable functions to IR.
5. It optimizes functions in parallel. The thread that optimizes a function also generates its machine code.
6. It writes the signed executable directly.

[The compilation pipeline](../concepts/compilation-pipeline.md) covers each step. [Why FTLC is fast](../concepts/why-ftlc-is-fast.md) explains which steps save the time.

## What FTLC is not

- **Not a drop-in linker partner.** It cannot link `.o`, `.a`, `.so`, or `.dylib` files made by other compilers, and it cannot create shared libraries. You compile dependencies from source.
- **Not mature on macOS.** x86-64 Linux is the stable target. The macOS build is labelled experimental, and its library lacks some system headers and names. See [common issues](../troubleshooting/common-issues.md).
- **Not a sanitizer or debugging platform.** It has no AddressSanitizer or ThreadSanitizer, and on macOS `-g` writes no line information yet.
- **Not proven by its own claims.** The vendor's figures compare FTLC with GCC running on one thread. See [the measured results](../benchmarks/results.md) for a comparison on equal terms.
