# Test 4: PostgreSQL

**Result: does not build, as expected.** FTLC accepted 781 of the 788 server source files (99.1%). The other seven use system functions that FTLC's macOS library does not provide, so no server was produced.

Tested on 30 December 2026 with FTLC 0.5.9 and Apple Clang 21 on an Apple M6 Mac. [How the tests were run](../benchmarks/method.md) lists the full conditions.

## What it is

PostgreSQL is a large, long-established database server written in C. It runs as many cooperating processes, so it depends on the operating system more than the other three projects do: shared memory, semaphores, and signals.

Version: PostgreSQL 18.7, unmodified, configured without ICU, readline, and zlib.

## What it tests

1. **How complete FTLC's macOS system library is.** This is mostly a test of the library, not of the compiler's grasp of C.
2. **Whether FTLC works with a traditional `configure` and `make` build.**

It does not measure speed. A build that produces no program has no meaningful time.

## Is it a good test?

| Strength | Weakness |
|---|---|
| Uses system features the other projects do not | It could not succeed: the plan had already found two blocking gaps |
| Shows exactly which functions are missing | Says nothing about the speed or correctness of the result |
| Hundreds of separate C files, from a project not designed with FTLC in mind | The headline 99.1% sounds better than it is, for the reason below |

It is useful as a map of what is missing. It is a poor test of compiler quality. On Linux, where FTLC is more complete, the same test would tell you much more.

## Results

| Step | Clang | FTLC |
|---|---|---|
| `configure` | Passed | Passed |
| Server source files accepted | 788 of 788 | 781 of 788 |
| Server program produced | Yes | No |
| PostgreSQL's own regression tests | 235 of 235 passed | Not possible |

The Clang result shows that the Mac, the source, and the configuration were all sound.

### The seven files that failed

| File | Missing function |
|---|---|
| `pg_sema.c` | `semop` |
| `pg_shmem.c` | `shmdt` |
| `dsm_impl.c` | `shmat` |
| `pmsignal.c` | `prctl` |
| `waiteventset.c` | `epoll_pwait` |
| `pg_locale.c` | `strftime_l` |
| `assert.c` | `backtrace_symbols_fd` |

A support file outside the server, `chklocale.c`, also failed because `nl_langinfo_l` is missing.

> **Note:** 99.1% accepted does not mean 99.1% working. `ftlc -c` checks a file and stores its source. It generates machine code only in the final link, which never ran. Those 781 files were understood, but not compiled to machine code.

## Did it meet expectations?

| Expectation | Outcome |
|---|---|
| The full server cannot be built on macOS | Met |
| Shared memory is one obstacle | Met: three of the seven failures are System V shared memory and semaphores |
| No support for shared libraries is a second obstacle | Not reached. The build stopped earlier |

### Why it failed

**Some functions really are missing from FTLC's library.** macOS provides `semop`, `shmdt`, `shmat`, `strftime_l`, `nl_langinfo_l`, and `backtrace_symbols_fd`: Clang's build of the same source used the system's own headers and succeeded. For `semop`, FTLC's error message says that macOS has no such call, which is wrong.

**Two failures have a different cause.** `epoll_pwait` and `prctl` are Linux functions that macOS truly lacks, and the Clang build never uses them. FTLC's headers include `sys/epoll.h` and `sys/prctl.h` even on macOS. PostgreSQL's `configure` found them and selected Linux code. I confirmed this by comparing the generated `pg_config.h` files: both headers are marked present with FTLC and absent with Clang.

### Would it work on Linux?

Possibly. A user [reports](https://github.com/rysana-os/ftlc/issues/384) passing all 221 core regression tests on x86-64 Linux, but with an experimental patch to FTLC 0.4.25. That is not evidence about the released compiler, and I did not test it.
