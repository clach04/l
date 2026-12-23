# l.py

ls/dir-like directory lister with fd-style usability. One stdlib-only file; Python 2.7 and 3 or c99.

Default output is **like** (not the same) `ls -altr` / `dir /od`: oldest first, newest at the bottom.

```
2026-11-16 08:48  1468 AGENTS.md
```

## Usage

```
l.py [options] [TARGET ...]
```

A TARGET is:

  * a directory, only with a trailing slash (`src/`), or `.`, `..`, or a
    drive root: its entries are listed
  * an existing file: that file is listed
  * a wildcard (`*`, `?`, `[...]`): matched against names, not recursive
    unless `-R`
  * anything else: fd-style substring match, so `l.py foo` means `*foo*`
    (`src/foo` means `src/*foo*`)
  * omitted: the current directory

A bare name is always a pattern, even when it is also a directory:
`l.py foo` shows `foo/` as one line (plus `foo.txt` etc.) and does not list
inside it. Use `l.py foo/` to list the directory. An existing file still
wins over a substring match.

Examples:

```
l.py                  # current directory
l.py -h src/          # human sizes
l.py -R .py -E .pyc   # .py files below, without .pyc
l.py imp              # substring: names containing imp
l.py "imp*"           # prefix: names starting with imp (one extra char)
l.py "*.py"           # suffix: names ending in .py, this directory only
l.py -R "*.py"        # suffix: names ending in .py, all below, flat relative paths
l.py --by-dir         # like -R, entries of a directory kept together
l.py --names -R | xargs ...
```

## Options

| Option                      | Meaning                                                     |
|-----------------------------|-------------------------------------------------------------|
| `-R`, `--recursive`         | Recurse. Flat list of relative paths, sorted across tree    |
| `--by-dir`                  | Like `-R`; each directory's entries stay together           |
| `-r`, `--reverse`           | Reverse sort                                                |
| `--sort time\|name\|size`   | Sort key, default `time`. Name is the tie-break             |
| `--group-directories-first` | Directories first (ignored by flat `-R`)                    |
| `-h`                        | Human sizes like `ls -lh` (`1.5K`)                          |
| `--commas`                  | Comma-group digits in the size column (`-h` wins)           |
| `-i`, `--ignore-case`       | Case-insensitive wildcards                                  |
| `--case-sensitive`          | Case-sensitive wildcards (default is platform native)       |
| `--no-hidden`               | Hide dotfiles and Windows hidden entries                    |
| `--hidden`                  | Show hidden entries (default); undoes `--no-hidden`         |
| `-E`, `--exclude=PATTERN`   | Hide matching files and dirs; repeatable (see below)        |
| `--no-exclude`              | Clear excludes given so far (e.g. from `L_OPTS`)            |
| `--skip=A,B`                | Dirs only: `-R` lists but does not enter; replaces defaults |
| `--skip-also=A,B`           | Add names to the skip list                                  |
| `--color=WHEN`              | `auto` (tty only), `always`, `never`. Uses `LS_COLORS`      |
| `-s`, `--summary`           | Always print summary (default: only on a tty)               |
| `--names`                   | Filenames only, one per line; no size or time               |
| `--files-only`              | With `-R`: leave directories out of the listing             |
| `-q`, `--quote`             | Quote names for copy/paste (`sh`; `c` on Windows)           |
| `--quote-style=sh\|c`       | `sh`: `'a b'`. `c`: `"a b"`. Implies `--quote`              |
| `--absolute`, `--abs`       | Print absolute paths (`..` folded, links not resolved)      |
| `--posix`                   | Unix-style `/` directory separator in names (Windows)       |
| `--utf8`                    | Force UTF-8 output                                          |
| `--help`                    | Help (`-h` is human sizes)                                  |

`L_OPTS` holds default options, e.g. `L_OPTS=-h`. Command-line options win.
It is how to keep standing excludes, e.g. `L_OPTS=-E .pyc -E __pycache__`
(`--no-exclude` on the command line clears them for one run).

## Behavior

  * Hidden entries are shown. `.` and `..` are not. `--no-hidden` hides
    dotfiles and, on Windows (Python 3), entries with the hidden attribute.
    Under `-R` hidden directories are not entered either.
  * Under `-R`, directories on the skip list are listed but not entered
    (`.git/` is shown, its contents are not). Default list: `.git`, `.hg`,
    `.svn`, `.bzr`, `CVS`, `__pycache__`, `.pytest_cache`, `.mypy_cache`,
    `.ruff_cache`, `.tox`, `.venv`, `node_modules`. `--skip=a,b` replaces
    it (`--skip=` disables), `--skip-also=a,b` adds to it. Names may use
    wildcards, with the platform case rule. Name a skipped directory as the
    Target to look inside, e.g. `l.py -R .git`.
  * `--exclude` hides files and directories by name, and an excluded
    directory is not entered under `-R`. It uses the Target rule: a pattern
    with no wildcard is a substring (`-E .pyc` hides `a.pyc` and
    `a.pyc.bak`), a pattern with a wildcard must match the whole name
    (`-E "*.pyc"`). Case follows `-i` / `--case-sensitive`. Unlike `--skip`,
    it applies to files, and what it matches is not shown. It never applies
    to a Target itself: `l.py -E sub sub/` still lists `sub/`.
  * Directory names end with a path separator (`sub/`).
  * A directory Target is a prefix of the names as typed: `l.py sub/` shows
    `sub/deep.py`, so names can be used from any directory. The current
    directory (`.`, or no Target) adds no prefix.
  * Links show as `name -> target` and are never followed.
  * Color has three zones: timestamp (`da`, grey), size number
    (`sn`, yellow), `<DIR>` marker (`dm`, blue), then the name. `LS_COLORS`
    is read for `di`, `ln`, `ex`, `fi`, `*.ext`, plus `da`, `sn` (eza keys)
    and `dm` (ours) over a built-in default (dirs bold blue, links cyan,
    executables green; on Windows "executable" means an extension in
    `PATHEXT`). An empty value (`sn=`) turns a zone off. Padding is
    never colored. `auto` needs a tty and honors `NO_COLOR`.
    `--color=always` ignores `NO_COLOR`. On Windows, `colorama` is used if
    installed.
  * `--quote` quotes the name only (not `-> target`), and only when needed.
    `sh`: single quotes, `$'..'` escapes for control or undecodable bytes.
    `c`: double quotes with C escapes. On Windows `\` is the path separator
    and stays literal in `c` style.
  * Times are local modification time. Bad times show `????-??-?? ??:??`.
  * Unprintable characters print as `\xe9` style escapes. A closing note on
    stderr counts such names. Use `--utf8` for copy/paste-safe output.
  * Errors go to stderr, with a closing `N errors` line. Exit code: 1 for no
    wildcard match, 2 for other errors.

## l for fd users

`l` borrows `fd`'s habits (substring matching, `-R` flat lists, skipping
junk directories). Details checked against the `fd` and GNU `ls` man pages.

| You want                  | `fd`                   | `l`                             |
|---------------------------|------------------------|---------------------------------|
| Match part of a name      | `fd foo` (regex)       | `l foo` (substring, `*foo*`)    |
| Search below this dir     | always                 | only with `-R`                  |
| Exact wildcard            | `fd -g "*.py"`         | `l "*.py"` (whole name)         |
| Hide by pattern           | `-E GLOB` (repeatable) | `-E PATTERN` (repeatable)       |
| Show hidden files         | `-H`                   | shown by default; `--no-hidden` |
| Ignore `.gitignore` rules | `-I`                   | not read; see skip list below   |
| Everything                | `-u` (`-H -I`)         | `--skip= --no-exclude`          |

Differences worth knowing:

  * `fd` hides hidden and gitignored files by default. `l` shows hidden
    files, and its default skip list only stops `-R` from entering junk
    directories such as `.git` (the directory is still listed). `l` does not
    read `.gitignore` or any ignore file.
  * `fd -E` overrides `fd`'s other ignore logic, and `-I` does not undo it.
    In `l`, `--no-exclude` clears every exclude given so far, including ones
    from `L_OPTS`, and excludes added after it still apply.
  * `fd` takes a regex; `l` takes a substring or a shell wildcard, with no
    regex. In `l`, `-E` follows the same rule, so `-E .pyc` is a substring
    and `-E "*.pyc"` matches names ending in `.pyc`; `fd -E` always takes a
    glob.
  * `-I` means opposite things: `fd -I` is `--no-ignore`, GNU `ls -I` is
    `--ignore=PATTERN` (hide matching names, close to `l -E`). `l` has no
    `-I`. GNU `ls` has no `-E`.
  * A bare directory name is a pattern in `l` (see Usage). In `fd` the
    first argument is always a pattern too, and the search path is a
    separate second argument; `l` has no such split, so use `l dir/`.

## Aliases

Unix shell

    alias l="py -3 l.py"
    export L_OPTS="--color always"


Windows CMD.exe

    doskey l=py -3 l.py $*
    doskey l=py -3 C:\full\path\l.py $*
    set PATHEXT=%PATHEXT%;.py

## C version

`l.c` is a single-file C99 port of the core, for fast startup (about 40 ms
on Windows against about 110 ms for Python; mostly process start). No
libraries beyond the OS.

```bash
make                 # gcc -std=c99 -O2 -o l l.c  (l.exe on Windows)
make test            # runs test_l.py against the C build (L_BIN=...)
```

Same options and output as `l.py` for: targets, sorting, `-R`, `--by-dir`,
`-h`, `--commas`, hidden and skip list, `--exclude`, `--names`, `--files-only`,
`--posix`, `--quote`,
links, footer, color (`LS_COLORS`, `PATHEXT`; no `colorama` needed, a Windows
console is switched to ANSI mode directly), `L_OPTS`, errors and exit codes.
Differences: output is always
UTF-8 (`--utf8` is accepted and does nothing); `-i` and the Windows case
rule fold ASCII letters only; whole-second mtime ordering except on Linux.

## Tests

```bash
py -3 test_l.py
py -2 test_l.py
```

See [TODO.md](TODO.md) for known gaps and [CONTEXT.md](CONTEXT.md) for the
glossary. The agreed spec is in `docs/plans_done/initial_plan.md`.

## Other Related Tools

https://github.com/eza-community/eza
https://eza.rocks/

https://en.wikipedia.org/wiki/Exa_(command-line_utility)
https://github.com/ogham/exa
https://github.com/ogham/exa/issues/1243
