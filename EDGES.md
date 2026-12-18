# Model vs. market

Scanned 2026-12-18 05:11 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +9¢ | KXAAAGASW-26DEC21-3.3700 | Above 3.3700 | YES | 3¢ | 22% | 12% | $100 |  |
| +9¢ | KXAAAGASW-26DEC21-3.3500 | Above 3.3500 | YES | 20¢ | 39% | 29% | $100 |  |
| +7¢ | KXAAAGASM-26DEC31-3.20 | Above 3.20 | NO | 2¢ | 84% | 91% | $100 |  |
| +7¢ | KXAAAGASW-26DEC21-3.3400 | Above 3.3400 | NO | 38¢ | 48% | 55% | $100 |  |
| +6¢ | KXHIGHDEN-26DEC18-B50.5 | 50° to 51° | NO | 51¢ | 34% | 43% | $100 | center 50.01, market mean 50.38, lead 1d |
| +6¢ | KXHIGHAUS-26DEC18-B66.5 | 66° to 67° | NO | 51¢ | 34% | 43% | $100 | center 66.26, market mean 66.85, lead 1d |
| +5¢ | KXHIGHTPHX-26DEC18-T69 | 68° or below | YES | 7¢ | 23% | 12% | $100 | center 70.73, market mean 71.7, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXHIGHTDC-26DEC18-B49.5 | 49° to 50° | NO | 40¢ | 38% | 49% | $0 | center 49.83, market mean 49.91, lead 0d |
| +10¢ | KXAAAGASW-26DEC21-3.3300 | Above 3.3300 | NO | 3¢ | 58% | 88% | $0 |  |
| +9¢ | KXHIGHTPHX-26DEC18-B71.5 | 71° to 72° | NO | 37¢ | 25% | 54% | $0 | center 70.73, market mean 71.7, lead 1d |
| +9¢ | KXHIGHNY-26DEC18-B48.5 | 48° to 49° | YES | 14¢ | 32% | 23% | $0 | center 47.45, market mean 46.55, lead 0d |
| +9¢ | KXHIGHNY-26DEC18-B46.5 | 46° to 47° | NO | 28¢ | 35% | 63% | $0 | center 47.45, market mean 46.55, lead 0d |
| +8¢ | KXHIGHCHI-26DEC18-B34.5 | 34° to 35° | NO | 31¢ | 34% | 61% | $0 | center 33.79, market mean 34.25, lead 1d |
| +8¢ | KXHIGHTBOS-26DEC18-B44.5 | 44° to 45° | NO | 31¢ | 35% | 61% | $0 | center 45.48, market mean 44.9, lead 0d |
| +8¢ | KXHIGHTOKC-26DEC18-B50.5 | 50° to 51° | NO | 31¢ | 35% | 61% | $0 | center 50.44, market mean 50.85, lead 1d |
| +8¢ | KXHIGHTDAL-26DEC18-B60.5 | 60° to 61° | NO | 37¢ | 30% | 55% | $0 | center 59.78, market mean 60.38, lead 1d |
| +8¢ | KXHIGHTHOU-26DEC18-B63.5 | 63° to 64° | NO | 42¢ | 26% | 50% | $0 | center 62.52, market mean 63.74, lead 1d |
| +7¢ | KXHIGHTLV-26DEC18-B63.5 | 63° to 64° | NO | 37¢ | 30% | 56% | $0 | center 62.29, market mean 62.97, lead 1d |
| +6¢ | KXHIGHPHIL-26DEC18-B45.5 | 45° to 46° | YES | 4¢ | 17% | 10% | $0 | center 48.15, market mean 48.19, lead 0d |
| +6¢ | KXHIGHTMIN-26DEC18-B27.5 | 27° to 28° | NO | 46¢ | 28% | 48% | $0 | center 27.47, market mean 27.37, lead 1d |
| +6¢ | KXAAAGASW-26DEC21-3.3600 | Above 3.3600 | YES | 5¢ | 30% | 11% | $0 |  |
| +6¢ | KXHIGHMIA-26DEC18-T75 | 74° or below | YES | 6¢ | 18% | 12% | $0 | center 76.32, market mean 76.68, lead 0d |
| +6¢ | KXHIGHLAX-26DEC18-B77.5 | 77° to 78° | NO | 41¢ | 34% | 53% | $0 | center 77.21, market mean 77.55, lead 1d |
| +6¢ | KXHIGHTATL-26DEC18-B53.5 | 53° to 54° | NO | 55¢ | 32% | 40% | $0 | center 53.25, market mean 53.78, lead 0d |
| +6¢ | KXHIGHTBOS-26DEC18-B48.5 | 48° to 49° | YES | 2¢ | 13% | 7% | $0 | center 45.48, market mean 44.9, lead 0d |
| +5¢ | KXHIGHTDC-26DEC18-B47.5 | 47° to 48° | YES | 9¢ | 20% | 14% | $0 | center 49.83, market mean 49.91, lead 0d |
| +4¢ | KXHIGHTSATX-26DEC18-B66.5 | 66° to 67° | NO | 53¢ | 33% | 43% | $100 | center 65.82, market mean 66.35, lead 1d |
| +4¢ | KXHIGHTLV-26DEC18-T61 | 60° or below | YES | 8¢ | 22% | 12% | $100 | center 62.29, market mean 62.97, lead 1d |
| +2¢ | KXHIGHTSFO-26DEC18-B59.5 | 59° to 60° | NO | 63¢ | 28% | 35% | $100 | center 60.77, market mean 59.81, lead 1d |
| +1¢ | KXHIGHCHI-26DEC18-B32.5 | 32° to 33° | YES | 24¢ | 31% | 25% | $100 | center 33.79, market mean 34.25, lead 1d |
| +1¢ | KXHIGHAUS-26DEC18-B64.5 | 64° to 65° | YES | 16¢ | 25% | 17% | $100 | center 66.26, market mean 66.85, lead 1d |
| +1¢ | KXHIGHTSEA-26DEC18-B52.5 | 52° to 53° | YES | 13¢ | 21% | 14% | $100 | center 50.17, market mean 49.98, lead 1d |
| +1¢ | KXHIGHTOKC-26DEC18-B48.5 | 48° to 49° | YES | 14¢ | 26% | 15% | $100 | center 50.44, market mean 50.85, lead 1d |
| +1¢ | KXHIGHTNOLA-26DEC18-T63 | 64° or above | YES | 12¢ | 23% | 13% | $100 | center 61.05, market mean 61.0, lead 1d |
| -0¢ | KXHIGHTSFO-26DEC18-B63.5 | 63° to 64° | YES | 12¢ | 19% | 12% | $100 | center 60.77, market mean 59.81, lead 1d |
| -1¢ | KXHIGHTNOLA-26DEC18-B58.5 | 58° to 59° | YES | 20¢ | 27% | 19% | $100 | center 61.05, market mean 61.0, lead 1d |
| -2¢ | KXHIGHTNOLA-26DEC18-B60.5 | 60° to 61° | NO | 64¢ | 26% | 37% | $100 | center 61.05, market mean 61.0, lead 1d |
| -2¢ | KXHIGHTMIN-26DEC18-T30 | 31° or above | YES | 10¢ | 13% | 7% | $100 | center 27.47, market mean 27.37, lead 1d |
| -3¢ | KXHIGHTDAL-26DEC18-B56.5 | 56° to 57° | YES | 11¢ | 14% | 8% | $100 | center 59.78, market mean 60.38, lead 1d |
| -3¢ | KXHIGHTHOU-26DEC18-B59.5 | 59° to 60° | YES | 10¢ | 13% | 7% | $100 | center 62.52, market mean 63.74, lead 1d |
| -3¢ | KXHIGHTNOLA-26DEC18-B62.5 | 62° to 63° | NO | 78¢ | 15% | 25% | $100 | center 61.05, market mean 61.0, lead 1d |
