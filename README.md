# ftlc-demo

A plan to test [FTLC](https://github.com/rysana-os/ftlc), a new C and C++ compiler, on an Apple silicon Mac.

**[Open the test plan](https://az9713.github.io/ftlc-demo/test-plan.html)**

The plan builds four large open-source projects with FTLC and with Apple Clang. It then compares the results.

| Test | Question |
|---|---|
| [SQLite](https://az9713.github.io/ftlc-demo/test-plan.html#sqlite) | Is the output correct, and is it faster? |
| [RocksDB](https://az9713.github.io/ftlc-demo/test-plan.html#rocksdb) | How large is the build speed gain on a big C++ project? |
| [DuckDB](https://az9713.github.io/ftlc-demo/test-plan.html#duckdb) | Can FTLC compile difficult C++ templates? |
| [PostgreSQL](https://az9713.github.io/ftlc-demo/test-plan.html#postgresql) | How much of a large C server compiles? A full build is not expected to work. |

**Status:** The plan is written. The tests have not been run on a Mac.

## Sources

- Video: [AI Agents Just Got Faster (New FTLC Compiler Explained)](https://www.youtube.com/watch?v=j_ONdkc7dRM) by Igor Kudryk
- Compiler: [rysana-os/ftlc](https://github.com/rysana-os/ftlc)

This repository is not affiliated with FTLC, Rysana or the video's author.
