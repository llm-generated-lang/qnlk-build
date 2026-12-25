# quenlark-builder

`qnlk-build` is the Quenlark build tool. It reads a manifest, optionally lists
targets, creates output directories, and invokes the Quenlark compiler
(`qnlk-compile`) once per selected target. It is written entirely in Quenlark.

```
qnlk-build [--list] [--manifest FILE] [--compiler PATH] [TARGET ...]
```

- `--manifest FILE` defaults to `quenlark.qbuild` in the current directory.
- `--compiler PATH` overrides the compiler from the manifest. The override is
  used as given (a relative value is relative to the current directory).
- With no `TARGET` arguments, every manifest target is built. With targets,
  those targets and their `NEEDS` dependencies are built, in manifest order.
- `--list` prints each target name, one per line, and runs no compiler.
- Exit status is 0 on success and 1 on any usage, manifest, directory,
  compiler, or compiler-report error. Errors go to standard error.

## Manifest format (`quenlark.qbuild`)

The manifest is UTF-8 text, one directive per line. `#` begins a comment that
runs to the end of the line. Blank lines are ignored. Fields are separated by
whitespace; paths cannot contain spaces.

```
project NAME
compiler PATH          # optional; default: qnlk-compile from PATH
out DIR                # optional; default: build
target NAME SOURCE     # buildable target
target NAME SOURCE NEEDS dep1,dep2
```

- `project` is required and names the build. `compiler` and `out` may appear
  once (a later occurrence replaces the earlier value). `out` defaults to
  `build`.
- A target's output is `OUT/NAME.qnlk`. `NAME` may contain letters, digits,
  `_`, `-`, and `.`; it cannot be `.` or `..`. A `/` in a name is not allowed
  (the grammar above lists the allowed characters), but `OUT` may be nested and
  every missing output directory is created.
- `SOURCE`, a manifest `compiler` path, and `out` are resolved relative to the
  directory containing the manifest. Absolute paths stay absolute.
- Dependencies come after the keyword `NEEDS` as a comma-separated list with no
  spaces. A dependency must name a target defined **earlier** in the manifest.
  This makes manifest order a valid build order and gives deterministic output.
  Use dependencies only to make a selected target pull in earlier targets;
  building all targets already builds everything in manifest order.
- Duplicate target names, unknown directives, malformed directives, unknown
  dependencies, and a manifest with no targets are errors with a line number
  where applicable.

Example:

```
project quenlark-examples
compiler subprojects/compiler/qnlk-compile
out build/examples
target hello examples/hello.qnlk
target fizzbuzz examples/fizzbuzz.qnlk
target bundle examples/hello.qnlk NEEDS hello,fizzbuzz
```

For each selected target the builder:

1. creates `OUT` and any missing parent directories with `make_dir`;
2. runs `[COMPILER, "-o", OUT/NAME.qnlk, SOURCE]` with `run` (an argv list,
   never a shell);
3. stops at the first failure and reports the compiler's captured stdout and
   stderr in the error;
4. on success prints `Built NAME -> OUTPUT` for each built target.

If a target fails, later targets are not invoked. There is no incremental
build cache, timestamp comparison, clean command, or parallel build; every
selected target is recompiled. `--list` is the discovery surface for editors
and scripts. The manifest itself is not Quenlark source, so the language
constraints do not apply to manifest text; the tool that reads it is pure
Quenlark and uses only folds, `drive`, and `Result`.

## Launcher

`./qnlk-build` uses the repository's `qnlk` launcher when present, or `qnlk`
on `PATH`; set `QNLK=/path/to/qnlk` to override it.
