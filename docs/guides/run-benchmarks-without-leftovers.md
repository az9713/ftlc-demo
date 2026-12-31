# Run benchmarks without leaving files behind

Compare FTLC with Clang and keep only the timings. Use this whenever you want numbers without a compiler, source trees, or test databases left on the disk.

The method is one temporary folder that holds everything, a `trap` that deletes it even when a step fails, and one results file written outside it.

## Prerequisites

- An Apple silicon Mac with Xcode's command-line tools (`clang --version` prints a version)
- `curl`, `unzip`, and `python3`, all present once those tools are installed
- About 1 GB of free disk space during the SQLite run

## Steps

1. Save this script as `bench.sh`. It tests SQLite, the quickest of the four projects.

   ```bash
   #!/bin/bash
   set -euo pipefail
   RESULTS="$PWD/ftlc-timings.txt"            # the only file that remains
   T=$(mktemp -d); trap 'rm -rf "$T"' EXIT    # everything else is deleted, even after an error
   export HOME="$T/home" TMPDIR="$T" FTLC_CACHE_DIR="$T/cache"; mkdir -p "$HOME"
   cd "$T"

   curl -fsSL https://ftlc.sh -o install.sh
   FTLC_INSTALL="$T/ftlc" bash install.sh > /dev/null
   curl -fsSL https://sqlite.org/2026/sqlite-amalgamation-3550000.zip -o s.zip && unzip -qj s.zip
   curl -fsSLO https://raw.githubusercontent.com/sqlite/sqlite/version-3.55.0/test/speedtest1.c

   CLANG="clang -O3 -I. -o speed-clang speedtest1.c sqlite3.c"
   FTLC="$T/ftlc/bin/ftlc --cache=off -O3 -I. -o speed-ftlc speedtest1.c sqlite3.c"
   $CLANG; $FTLC
   A=$(./speed-clang --memdb --size 100 --verify | grep Hash)
   B=$(./speed-ftlc  --memdb --size 100 --verify | grep Hash)
   [ "$A" = "$B" ] || { echo "OUTPUT DIFFERS" | tee "$RESULTS"; exit 1; }

   python3 - "$CLANG" "$FTLC -j1" "$FTLC" "./speed-clang --memdb --size 100" \
       "./speed-ftlc --memdb --size 100" > "$RESULTS" <<'EOF'
   import shlex, statistics, subprocess, sys, time
   names = ["build: clang", "build: ftlc, 1 thread", "build: ftlc, all cores", "run: clang", "run: ftlc"]
   for name, cmd in zip(names, sys.argv[1:]):
       times = []
       for i in range(6):
           start = time.perf_counter()
           subprocess.run(shlex.split(cmd), check=True, stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL)
           times.append(time.perf_counter() - start)
       times = times[1:]                      # the first run is a warm-up
       print(f"{name:24} median {statistics.median(times):7.3f} s   range {min(times):.3f}-{max(times):.3f}")
   EOF
   cat "$RESULTS"
   ```

2. Quiet the Mac: close large apps, connect power, and turn off Low Power Mode.

3. Run it. It takes about two minutes, and prints a table like this one from an Apple M6.

   ```bash
   bash bench.sh
   ```

   ```
   build: clang             median   6.105 s   range 6.089-6.127
   build: ftlc, 1 thread    median   0.653 s   range 0.649-0.657
   build: ftlc, all cores   median   0.151 s   range 0.148-0.152
   run: clang               median   1.538 s   range 1.531-1.545
   run: ftlc                median   1.383 s   range 1.381-1.388
   ```

## Verification

`ftlc-timings.txt` is the only new file besides `bench.sh`. This command should print `No such file or directory` twice, unless you had already installed FTLC:

```bash
ls -d ~/.ftlc ~/.cache/ftlc
```

## Troubleshooting

**The script was killed with `kill -9` or the Mac lost power.** A `trap` cannot run then. Look for leftovers in your temporary folder, which macOS also clears by itself:

```bash
ls -dt "$TMPDIR"tmp.* | head
```

**It prints `OUTPUT DIFFERS`.** Do not use the timings. A fast build of a wrong program has no value. See [common issues](../troubleshooting/common-issues.md).

**Timings vary by more than a few percent.** Something else is using the processor. Do not declare a winner when the two ranges overlap.
