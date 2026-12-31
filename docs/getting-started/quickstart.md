# Quickstart

Compile and run a program with FTLC on an Apple silicon Mac in about two minutes, without changing your system. Everything goes in a temporary folder that you delete at the end.

You need macOS 11 or later on Apple silicon, and `curl`. FTLC needs no Xcode tools of its own.

1. Make a temporary folder and keep FTLC's cache inside it.

   ```bash
   T=$(mktemp -d)
   export FTLC_CACHE_DIR=$T/cache
   ```

2. Download the installer, read it, then run it. It uses no `sudo` and checks the download's SHA-256.

   ```bash
   curl -fsSL https://ftlc.sh -o $T/install.sh
   less $T/install.sh
   FTLC_INSTALL=$T/ftlc bash $T/install.sh
   ```

   The output starts with a line like this:

   ```
   ftlc 0.5.9 installed: /var/folders/.../ftlc/bin/ftlc
   ```

3. Write a small C++ program.

   ```bash
   cat > $T/hello.cpp <<'EOF'
   #include <iostream>
   #include <map>
   #include <string>
   int main() {
       std::map<std::string, int> m;
       for (auto s : {"a", "b", "a"}) ++m[s];
       for (auto& [k, v] : m) std::cout << k << v << "\n";
   }
   EOF
   ```

4. Compile it and show the time spent in each phase.

   ```bash
   $T/ftlc/bin/ftlc --time $T/hello.cpp -o $T/hello
   ```

   You see a table with five phases and a total of several milliseconds.

5. Run it.

   ```bash
   $T/hello
   ```

   ```
   a2
   b1
   ```

6. Delete everything.

   ```bash
   rm -rf "$T"; unset FTLC_CACHE_DIR
   ```

## What happened

FTLC parsed your file, loaded only the library parts it needed, optimized at `-O3` (the default), and wrote a signed macOS executable without starting an assembler or a linker.

## Next steps

- [Why FTLC is fast](../concepts/why-ftlc-is-fast.md)
- [Command-line reference](../reference/command-line.md)
- [Run benchmarks without leaving files behind](../guides/run-benchmarks-without-leftovers.md)
