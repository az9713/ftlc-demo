# FTLC documentation and test results

FTLC is a new C and C++ compiler that builds a whole program in one process. These pages explain why it is fast and report four tests against Apple Clang on a Mac, run on 30 December 2026 with FTLC 0.5.9.

![Bar chart of build speedup over Clang on one thread each: SQLite 9.3 times, DuckDB 10.6 times, RocksDB 34 times](assets/speedup.svg)

## The tests

| Test | Result |
|---|---|
| [SQLite](tests/sqlite.md) | Pass. Built 9.3× faster, and the program ran 1.11× faster |
| [RocksDB](tests/rocksdb.md) | Pass after source changes. Built 34× faster on one thread |
| [DuckDB](tests/duckdb.md) | Pass after two changes. Built 10.6× faster, but the program ran 1.64× slower |
| [PostgreSQL](tests/postgresql.md) | Does not build on macOS, as expected |
| [Results at a glance](benchmarks/results.md) | All four compared, with what remains uncertain |
| [How the tests were run](benchmarks/method.md) | Machine, rules, source changes, and limits |

## Understand FTLC

| Page | Read it to learn |
|---|---|
| [Why FTLC is fast](concepts/why-ftlc-is-fast.md) | The tricks, and the evidence for each |
| [What is FTLC?](overview/what-is-ftlc.md) | What it is, what it is not, and how a build flows |
| [The compilation pipeline](concepts/compilation-pipeline.md) | Each stage from source to program |
| [Key concepts](overview/key-concepts.md) | The terms used in these pages |

## Use FTLC

| Page | Read it to |
|---|---|
| [Quickstart](getting-started/quickstart.md) | Compile a program in two minutes, then remove everything |
| [Run benchmarks without leaving files behind](guides/run-benchmarks-without-leftovers.md) | Repeat the SQLite test safely |
| [Command-line reference](reference/command-line.md) | Look up options, variables, and exit codes |
| [Common issues](troubleshooting/common-issues.md) | Fix the errors met in these tests |
| [Original test plan](https://az9713.github.io/ftlc-demo/test-plan.html) | See the plan written before the tests |

## Maintaining these pages

The `.html` files are generated from the `.md` files beside them. Do not edit the HTML. Change the Markdown, then regenerate the HTML in the same commit. The generator, `md_to_html.py`, is a separate tool and is not part of this repository.

| Section | Update it when |
|---|---|
| `tests/`, `benchmarks/` | The tests are run again. Update `timings.csv` in the same change |
| `concepts/`, `reference/`, `overview/` | You move to a newer FTLC. These pages describe 0.5.9 |
| `troubleshooting/` | FTLC adds a missing macOS feature |

This site is not affiliated with FTLC, Rysana, or the tested projects.
