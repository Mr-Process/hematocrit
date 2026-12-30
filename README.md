<div align="center">

<img src="docs/banner.svg" alt="hematocrit — Throughput regressions, flagged per label." width="100%">

[![version](https://img.shields.io/badge/version-0.1.0-f97316?style=flat-square)](CHANGELOG.md)
[![license](https://img.shields.io/badge/license-MIT-f97316?style=flat-square)](LICENSE)
[![language](https://img.shields.io/badge/language-Blood-f97316?style=flat-square)](https://github.com/anomalyco/blood)
[![tests](https://img.shields.io/badge/tests-passing-2ea043?style=flat-square)](#tests)
[![site](https://img.shields.io/badge/site-novaterraventures.digital-f97316?style=flat-square)](https://novaterraventures.digital/hematocrit/)

**Throughput regressions, flagged per label.**

Site: https://novaterraventures.digital/hematocrit/

[What it does](#what-it-does) · [Build and run](#build-and-run) · [Usage](#usage) · [Tests](#tests) · [License](#license)

</div>

Reads benchmark TSV rows and reports every label whose candidate throughput is lower than the baseline.

![hematocrit running in a terminal](docs/screenshot.png)

## What it does

- `parse_tsv()` reads label, plain, coded, rate and crc columns from a compress-bench TSV.
- `regressions()` compares candidate rates against the baseline and returns the labels that fell.
- `main()` prints one line per regression, or `no regressions` when nothing dropped.

## Build and run

Requires Blood 0.0.26 or newer.

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
blood build
```

## Usage

```sh
$ ./blood_benchdiff base.tsv cand.tsv
zstd.decode: 95 -> 88 MB/s (regression)
```

## Tests

Run on 2026-12-30 with Blood 0.0.26 on macOS arm64:

```sh
$ blood check
ok: check
```

blood test: `ok listed=0 picked=2 executed=0 passed=2 failed=0 skipped=0 refused=0 cached=2`

## Originality

First Blood tool to diff benchmark TSVs by throughput per label instead of by exit status.

## Project layout

| Path | What it is |
| --- | --- |
| `main.blood` | Source |
| `package.blood` | Package manifest |
| `docs/screenshot.png` | Captured run |
| `docs/banner.svg` | Banner |
| `docs/logo.svg` | Mark |
| `VERSION` | Version |
| `CHANGELOG.md` | History |
| `LICENSE` | MIT licence |

## Getting help and contributing

- **Issues and questions:** open an [issue](https://github.com/Mr-Process/hematocrit/issues).
- **Contributing:** fork the repo, work on a branch, run `blood check` and `blood test`, and open a pull request.
- **Maintainer:** NovaTerra Ventures LLC ([Mr-Process](https://github.com/Mr-Process)).
- **Status:** v0.1.0, built on Blood 0.0.26. Blood is pre-alpha, so expect the language to move before 1.0.

## License

Copyright © 2026 NovaTerra Ventures LLC. Released under the [MIT License](LICENSE).

## About Blood

[Blood](https://github.com/anomalyco/blood) is a general-purpose language that compiles to native code and WebAssembly, with compile-time ownership checking, structured concurrency and built-in testing. Blood is early pre-alpha and changes before 1.0.

Install it, then check this project:

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood check
blood test
```
