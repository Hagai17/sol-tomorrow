[![rank](https://make.fun/badge/u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882/Hagai17/sol-tomorrow/rank.svg)](https://make.fun/bounty/u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882)
[![reward](https://make.fun/badge/u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882/Hagai17/sol-tomorrow/reward.svg)](https://make.fun/bounty/u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882)
[![entry](https://make.fun/badge/u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882.svg)](https://make.fun/bounty/u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882)

# SOL Tomorrow: The Sharpest Call Wins

My entry for the [SOL Tomorrow: The Sharpest Call Wins](https://make.fun/bounty/u-hamsyh-sol-tomorrow-the-sharpest-call-wins-7941f882) bounty on make.fun: one 285-character forecast — a specific SOL/USD price for the 5 December 2026 close, the thesis behind it, and the invalidation level.

## The call

> $69.30 at the 5 Dec 2026 close. SOL $66.93 at 09:40 UTC wicked to $62.35 for the second straight day, held it, and reclaimed the $67 pivot with daily RSI at 30 after a 29% month; exhausted flushes retrace 61.8% of the drop: $62.35 + $6.98 = $69.33. Wrong on a daily close below $62.35.

## How the number is built

- **Live anchor (4 Dec 2026, 09:40 UTC):** SOL $66.93 on Binance (Finnhub), day range $62.35–$70.90, after a −29% month; daily RSI ~30 (oversold), price far below its 50-day (~$82) and 200-day averages.
- **The floor:** $62.35 was the low on both 3 Dec and 4 Dec — defended twice. The 7-day range is $64.45–$73.65 (AltVerdict levels, feed at 3 Dec 23:55 UTC).
- **The drop:** $73.65 (7-day high) → $62.35 (flush low) = $11.30.
- **The path:** an exhausted flush retraces 61.8% of that drop: $62.35 + 0.618 × $11.30 = $62.35 + $6.98 = $69.33 ≈ **$69.30**.
- **Risk:** the call is wrong on a daily close below $62.35 — if the twice-defended floor breaks, the bounce case is dead.

## Run it

```sh
python3 main.py   # writes entry.txt (285 chars, UTF-8) to $MAKEFUN_OUTPUT_DIR or /output
```

`main.py` is deterministic and needs no network: the forecast is baked in from the live market data above, so the program writes the same text on every run.
