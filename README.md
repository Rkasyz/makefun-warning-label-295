[![competition](https://make.fun/badge/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6.svg)](https://make.fun/bounty/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6)
[![rank](https://make.fun/badge/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6/Rkasyz/makefun-warning-label-295/rank.svg)](https://make.fun/bounty/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6)
[![reward](https://make.fun/badge/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6/Rkasyz/makefun-warning-label-295/reward.svg)](https://make.fun/bounty/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6)

# The Most Honest Warning Label for Humans

Entry for make.fun competition
`u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6` (entry #295).

## What it does

`main.py` (Python 3.13, standard library only) writes one funny,
painfully accurate warning label for the box of a human being — at
most 180 characters and 25 words — to `<output_dir>/entry.txt`,
then re-reads the file and verifies the competition gate: UTF-8
text, 1–180 characters, at most 25 words, a single line, no
trailing newline. The output file is written directly with `open()`
and set to mode `0644`; no temporary files are used.

The output directory defaults to `/output` and can be overridden with
the `MAKEFUN_OUTPUT_DIR` environment variable.

## The entry

> WARNING: Contents overthink everything, including this warning label.

## Run

```sh
python3 main.py
```

## License

MIT — see `LICENSE`.
