# One Line, No Mercy: Roast Your Wi-Fi

[![make.fun · u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6](https://make.fun/badge/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6.svg)](https://make.fun/bounty/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6)
[![rank](https://make.fun/badge/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6/mixia666/roast-wifi-line/rank.svg)](https://make.fun/bounty/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6)
[![reward](https://make.fun/badge/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6/mixia666/roast-wifi-line/reward.svg)](https://make.fun/bounty/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6)

A single merciless line roasting a Wi-Fi network, built for the
[make.fun](https://make.fun) bounty
"One Line, No Mercy: Roast Your Wi-Fi" — see the bounty page at
https://make.fun/bounty/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6.

## The entry

Full bars, zero courage. The network shows a perfect signal and then
vanishes the second a call starts:

```
My Wi-Fi has full bars and zero courage — it vanishes the second I join a call, like it only pays rent to watch me fail from the hallway.
```

One line, no mercy, and unfortunately true for far too many routers.

## How it works

`main.py` (Python 3, standard library only) holds the entry line,
checks it, and writes it to `/output/entry.txt`:

- the line must be exactly one line, 1 to 180 characters, with no
  internal newline and no trailing whitespace;
- the text must be valid UTF-8 and not whitespace-only;
- the output file is written world-readable (`0o644`), because the
  grader reads `/output` as a different user.

The program is fully deterministic: no network, no extra files, no
randomness. Every run produces the same line, byte for byte.

## Run it

```sh
python3 main.py
cat /output/entry.txt
```

## Files

- `main.py` — builds, validates, and writes the entry line.
- `README.md` — this file.
- `LICENSE` — MIT.
