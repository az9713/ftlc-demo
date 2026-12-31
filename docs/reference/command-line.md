# Command-line reference

The FTLC 0.5.9 options most useful for building and measuring programs. Option spelling follows GCC. `ftlc help all` prints the compiler's own list.

## Commands

| Command | Result |
|---|---|
| `ftlc [options] <files>...` | Compile and link a program (`a.out` by default) |
| `ftlc run <file> [args]...` | Compile and run; an unchanged file is not compiled again |
| `ftlc upgrade [<version>]` | Install the newest release, or the named one |
| `ftlc install <tool>` | Add a tool, such as `ts` (a TypeScript compiler) |
| `ftlc help [<topic>]` | Show options for a topic, or `all` |

## Output

| Option | Result |
|---|---|
| `-o <file>` | Name the output |
| `-c` | Check a file and store its source in a `.o` for a later `ftlc` link |
| `-E` | Preprocess only |
| `-fsyntax-only` | Check only, write nothing |
| `-S` | Write an assembly listing (not available on macOS) |
| `-g` | Add debug information; also selects `-O0` unless you give an `-O` level |

## Speed and optimization

| Option | Result |
|---|---|
| `-O3` | Full optimization. The default; `-O1`, `-O2`, `-Ofast`, and `-Og` mean the same |
| `-O0` | No optimization: the fastest build |
| `-Os`, `-Oz` | Smaller code |
| `-j <n>` | Use `n` threads. Default: one per core |
| `--cache`, `--cache=off` | Turn the compile cache on or off. Off by default |
| `--time` | Print the time spent in each phase |
| `--diff-opt <file>` | Build at `-O0` and `-O3`, run both, and compare the output |
| `--facts=<file>` | Write the optimizer's decisions as JSON |

## Language

| Option | Result |
|---|---|
| `-std=c17`, `-std=gnu23` | C standard. Default: `gnu23` |
| `-std=c++<year>` | Any value below `c++26` compiles as C++23 |
| `-std=c++26` | C++23 plus contracts and pack indexing (experimental) |
| `-fsanitize=undefined` | Check for undefined behavior at run time. The only sanitizer |

An unknown `-f` option is an error, not a warning.

## Environment variables

| Variable | Result |
|---|---|
| `FTLC_INSTALL` | Installer only: install into this folder instead of `~/.ftlc` |
| `FTLC_CACHE=1` | Use the cache for every compile |
| `FTLC_CACHE_DIR` | Cache folder. Default: `~/.cache/ftlc`, or under `$XDG_CACHE_HOME` |
| `FTLC_CACHE_SIZE` | Largest cache size. Default: `2G` |
| `FTLC_JOBS` | Default thread count, as `-j` |
| `TMPDIR` | Folder for temporary files |

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success; warnings are allowed |
| 1 | Errors in the program |
| 2 | Wrong command line; nothing was compiled |
| 4 | Internal compiler error: report it |

`ftlc run` returns the program's own exit code.
