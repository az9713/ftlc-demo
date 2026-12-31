# Test 3: DuckDB

**Result: mixed.** After two small changes, FTLC compiled DuckDB correctly and 10.6 times faster than Clang on one thread. The finished program ran 1.64 times *slower*. I traced most of that slowdown to one weakness in FTLC's generated code.

Measured on 30 December 2026 with FTLC 0.5.9 and Apple Clang 21 on an Apple M6 Mac. [How the tests were run](../benchmarks/method.md) lists the full conditions.

## What it is

DuckDB is an analytical database engine written in modern C++. Its release includes the whole engine as one C++ file, `duckdb.cpp`, with 657,037 lines (25.8 MB), plus a header of 63,075 lines. The test adds a short program that creates a table of 20 million rows in memory and runs three queries.

Version: DuckDB 1.5.6.

## What it tests

1. **Difficult C++.** DuckDB uses templates heavily, and earlier users [reported failures](https://github.com/rysana-os/ftlc/issues/38) with an older FTLC.
2. **Compile speed on one huge file.**
3. **Speed of the finished program** on tight loops over columns of numbers, where the quality of generated code matters a lot.

## Is it a good test?

| Strength | Weakness |
|---|---|
| Hard for a compiler: one enormous file full of templates | Needed two changes, so it is not DuckDB exactly as published |
| Tight numeric loops expose weak generated code, and here they did | Only one table and three queries. DuckDB's own tests were not run |
| Clang cannot split one file over cores, so the one-thread comparison is simple | The queries take a fraction of a second, and the first step dominates the total |

It turned out to be the most informative of the four tests, because it found a weakness that SQLite did not.

## Results

### Did it build?

| Attempt | Outcome |
|---|---|
| Source as published | Failed after about 1 s with two errors |
| With both changes | Built |

The errors were an unsupported ARM assembly instruction and the missing macOS name `MADV_FREE_REUSABLE`. **Neither has anything to do with templates.** [Common issues](../troubleshooting/common-issues.md) shows both fixes.

### Is the output correct?

All results were identical to Clang's, including the join count of `200595` that the plan required.

### How long does the build take?

![Bar chart of DuckDB build time: Clang 161.6 seconds, FTLC on one thread 15.3 seconds, FTLC on all cores 5.0 seconds](../assets/duckdb-build.svg)

| Build at `-O3` | Median | Range | Runs | Peak memory |
|---|---|---|---|---|
| Clang | 161.6 s | 160.9–162.3 s | 2 | 7.1 GB |
| FTLC, 1 thread | 15.3 s | 15.2–15.5 s | 3 | 5.1 GB |
| FTLC, 2 threads | 10.4 s | 10.4–10.4 s | 3 | 5.2 GB |
| FTLC, 6 threads | 5.89 s | 5.83–5.90 s | 3 | 5.3 GB |
| FTLC, all cores | 5.00 s | 5.00–5.09 s | 5 | 5.4 GB |
| Clang, check only | 11.2 s | 11.2–11.3 s | 2 | 3.0 GB |

### How fast is the finished program?

![Bar chart of DuckDB query time: built by Clang 0.211 seconds, built by FTLC 0.346 seconds](../assets/duckdb-run.svg)

| Finished program | Median | Range | Instructions |
|---|---|---|---|
| Built by Clang | 0.211 s | 0.207–0.221 s | 8.3 billion |
| Built by FTLC | 0.346 s | 0.341–0.409 s | 11.7 billion |

Each program ran 20 times, 10 in each order. The ranges do not overlap.

## Did it meet expectations?

| Expectation | Outcome |
|---|---|
| It might fail on difficult templates | Better than expected: no template errors |
| It builds as published | Not met: two macOS gaps |
| A large build speedup | Met: 10.6× on one thread, 32× when FTLC uses all cores and Clang its one |
| A faster finished program, as the FTLC site claims on average | **Not met: 1.64× slower** |

### Why the finished program is slower

I investigated this in four steps.

**1. Which step is slow?** Nearly all the extra time is in `CREATE TABLE`, not in the queries. Times are in milliseconds, with DuckDB limited to one thread:

| Step | Clang | FTLC | FTLC ÷ Clang |
|---|---|---|---|
| Create the table | 158 | 307 | 1.9× |
| Query 1: count, min, max, distinct | 65 | 81 | 1.2× |
| Query 2: group and sort | 33 | 39 | 1.2× |
| Query 3: join | 27 | 34 | 1.3× |

**2. Which function?** A profiler showed that FTLC's build spent the most time in `HyperLogLog::Update`, which estimates the number of distinct values as data is stored. It was a minor cost in Clang's build.

**3. What is different in the machine code?** For each value, DuckDB counts trailing zero bits with a 64-entry lookup table declared inside the function:

```cpp
constexpr uint64_t index64lsb[] = {63, 0, 58, 1, /* ... 64 entries */};
```

Clang replaces the whole calculation with two instructions, `rbit` and `clz`. FTLC copies all 512 bytes of the table onto the stack **for every value**, then looks up one entry.

**4. Does that cause the slowdown?** I added the word `static` to this table and a similar one beside it, so there is nothing to copy. Nothing else changed:

| Program | Median, 10 runs | Range |
|---|---|---|
| Clang | 0.213 s | 0.209–0.217 s |
| FTLC, `static` tables | 0.270 s | 0.268–0.286 s |
| FTLC, original | 0.355 s | 0.340–0.366 s |

**This one problem accounts for about 60% of the slowdown.**

### What I ruled out, and what is still unknown

- **Vectorization is not the main cause.** FTLC users [report](https://github.com/rysana-os/ftlc/issues/800) that it does not vectorize some integer loops on ARM, so I suspected this first. But building DuckDB with Clang's vectorizer turned off slowed table creation by only about 6%.
- **The remaining 40% is unexplained.** The simplest query, `SELECT max(i)`, still takes 23 ms with FTLC against 6 ms with Clang, or 9 ms with Clang's vectorizer off. FTLC's code for these basic loops is slower for some other reason that I did not find.

### Why the build is faster

Clang needs 11.2 s to read and check the source, then 150 s to optimize it and generate code. FTLC needs about 2.6 s and 13.3 s. Most of the gain is therefore in optimization and code generation, as with SQLite.

Some of that speed may come from doing less. The table copy above is a case where Clang did work that FTLC did not. I cannot say how much of the time difference this explains.

### Why 12 threads give only 3.1×

Parsing takes about 2.4 s with any number of threads, almost half of the 5-second build. Only the later phases run in parallel.
