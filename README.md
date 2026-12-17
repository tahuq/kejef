# kejef

Lint-style trailing summary checks for file paths, implemented in Python with zero dependencies.

Trailing summary checks for file paths (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about trailing summary
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/kejef/releases) and [wiki](https://github.com/tahuq/kejef/wiki)

## The problem

What goes wrong in practice: symlinks can make two different paths point to one file; and separately, case-insensitive file systems make Readme.md and README.md collide.

## Setup

```sh
pip install git+https://github.com/tahuq/kejef
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m kejef sample.path
```

From code:

```python
from main import run

code = run(["--apply", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--first N` | check only the first N paths |
| `--json` | emit a JSON array of findings |

## Checks

- Reserved names like CON and NUL cannot be files on Windows.
- Unicode file names may be stored in NFC or NFD depending on the OS.
- Path length limits differ between systems and APIs.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Large inputs?**
It reads paths incrementally, so memory use stays low.

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.


## Not supported

No automatic repair of broken paths; they are listed instead.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Symlinks can make two different paths point to one file. Case-insensitive file systems make Readme.md and README.md collide. Reserved names like CON and NUL cannot be files on Windows. Unicode file names may be stored in NFC or NFD depending on the OS. Path length limits differ between systems and APIs. Windows accepts both slashes but some APIs only one.

## Example run

```
[WARN] kejef path=1 symlinks can make two different paths point to one file
[OK] kejef path=2 case-insensitive file systems make Readme.md and README.md c
[WARN] kejef path=3 reserved names like CON and NUL cannot be files on Windows
[OK] kejef path=4 Unicode file names may be stored in NFC or NFD depending on 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.
