# ftlc-demo

Tests and documentation for [FTLC](https://github.com/rysana-os/ftlc), a new C and C++ compiler, compared with Apple Clang on an Apple M6 Mac.

**[Open the website](https://az9713.github.io/ftlc-demo/)**

| Test | Result with FTLC 0.5.9 |
|---|---|
| [SQLite](https://az9713.github.io/ftlc-demo/docs/tests/sqlite.html) | Pass. Built 9.3× faster on one thread, and the program ran 1.11× faster |
| [RocksDB](https://az9713.github.io/ftlc-demo/docs/tests/rocksdb.html) | Pass after source changes. Built 34× faster on one thread |
| [DuckDB](https://az9713.github.io/ftlc-demo/docs/tests/duckdb.html) | Pass after two changes. Built 10.6× faster on one thread, but the program ran 1.64× slower |
| [PostgreSQL](https://az9713.github.io/ftlc-demo/docs/tests/postgresql.html) | Does not build on macOS, as expected |

**Status:** The tests were run on 30 December 2026.

- [Results at a glance](https://az9713.github.io/ftlc-demo/docs/benchmarks/results.html) and [how the tests were run](https://az9713.github.io/ftlc-demo/docs/benchmarks/method.html)
- [Why FTLC is fast](https://az9713.github.io/ftlc-demo/docs/concepts/why-ftlc-is-fast.html)
- [Original test plan](https://az9713.github.io/ftlc-demo/test-plan.html)

The HTML in `docs/` is generated from the Markdown files beside it.

## Sources

- Video: [AI Agents Just Got Faster (New FTLC Compiler Explained)](https://www.youtube.com/watch?v=j_ONdkc7dRM) by Igor Kudryk
- Compiler: [rysana-os/ftlc](https://github.com/rysana-os/ftlc)

This repository is not affiliated with FTLC, Rysana or the video's author.
