# wibiv

Use wibiv when you want alloc audit on monetary amounts to fail loudly in CI instead of quietly in production.

Alloc audit checks for monetary amounts (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about alloc audit
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/wibiv/releases) and [wiki](https://github.com/tahuq/wibiv/wiki)

## The problem

What goes wrong in practice: floating-point arithmetic cannot represent most decimal cents exactly; and separately, a symbol like $ is shared by many currencies.

## Quick start

```sh
python -m wibiv sample.money
```

From code:

```python
from main import run

code = run(["--stop", "sample.money"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Rounding rules (half-even vs half-up) change totals.
- Splitting an amount three ways must place the leftover cent somewhere.
- Currencies have different minor units: JPY has none, KWD has three.

## Setup

```sh
pip install git+https://github.com/tahuq/wibiv
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--first N` | check only the first N amounts |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest amount that shows the problem.

## Reference

Floating-point arithmetic cannot represent most decimal cents exactly. A symbol like $ is shared by many currencies. Rounding rules (half-even vs half-up) change totals. Splitting an amount three ways must place the leftover cent somewhere. Currencies have different minor units: JPY has none, KWD has three. ISO 4217 codes change when currencies are redenominated.

## Example run

```
[OK] wibiv amount=1 floating-point arithmetic cannot represent most decimal cent
[WARN] wibiv amount=2 a symbol like $ is shared by many currencies
[FIXABLE] wibiv amount=3 rounding rules (half-even vs half-up) change totals
[WARN] wibiv amount=4 splitting an amount three ways must place the leftover cent 
[FIXABLE] wibiv amount=5 currencies have different minor units: JPY has none, KWD has
[FIXABLE] wibiv amount=6 ISO 4217 codes change when currencies are redenominated
[FIXABLE] wibiv amount=7 floating-point arithmetic cannot represent most decimal cent
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
