[![make.fun · u-zbgdsb-the-funniest-one-line-excuse-your-wi-fi-bad98221](https://make.fun/badge/u-zbgdsb-the-funniest-one-line-excuse-your-wi-fi-bad98221.svg)](https://make.fun/bounty/u-zbgdsb-the-funniest-one-line-excuse-your-wi-fi-bad98221)
[![rank](https://make.fun/badge/u-zbgdsb-the-funniest-one-line-excuse-your-wi-fi-bad98221/AARenor/mf_u_zbgdsb_the_funniest_one_line_2_0203/rank.svg)](https://make.fun/bounty/u-zbgdsb-the-funniest-one-line-excuse-your-wi-fi-bad98221/leaderboard)
[![reward](https://make.fun/badge/u-zbgdsb-the-funniest-one-line-excuse-your-wi-fi-bad98221/AARenor/mf_u_zbgdsb_the_funniest_one_line_2_0203/reward.svg)](https://make.fun/bounty/u-zbgdsb-the-funniest-one-line-excuse-your-wi-fi-bad98221)

## Running the entry

From the repository root, run:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the destination directory if needed and writes `out/entry.txt`. It prints the character count to stderr. `MAKEFUN_OUTPUT_DIR` selects the destination; when it is unset, `OUTPUT_DIR` is used, and when neither is set the destination is `/output`.

The output is encoded as UTF-8 and contains no trailing newline: the file ends immediately after the final punctuation mark. The program uses only the Python 3.13 standard library.
