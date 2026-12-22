# make.fun entry

This is a Python 3.13, standard-library-only program that writes one short bounty entry.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

`MAKEFUN_OUTPUT_DIR` selects the destination directory. When it is unset, `OUTPUT_DIR` is used if present; otherwise the destination is `/output`. The program creates the directory and prints the character count to stderr.

The resulting `out/entry.txt` contains the entry encoded as UTF-8 bytes. No trailing newline or other bytes are added, so the file ends immediately after the final character.

## Badges

[![make.fun · u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b](https://make.fun/badge/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b.svg)](https://make.fun/bounty/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b)
[![rank](https://make.fun/badge/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b/AARenor/mf_u_caizhaoqing1028_hash_your_ph_2_0433/rank.svg)](https://make.fun/bounty/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b/leaderboard)
[![reward](https://make.fun/badge/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b/AARenor/mf_u_caizhaoqing1028_hash_your_ph_2_0433/reward.svg)](https://make.fun/bounty/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b)
