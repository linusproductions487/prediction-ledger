# Model vs. market

Scanned 2026-12-29 01:48 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXAAAGASW-27JAN04-3.3400 | Above 3.3400 | YES | 19¢ | 41% | 30% | $100 |  |
| +10¢ | KXAAAGASW-27JAN04-3.3600 | Above 3.3600 | YES | 8¢ | 29% | 18% | $100 |  |
| +9¢ | KXAAAGASM-26DEC31-3.35 | Above 3.35 | YES | 3¢ | 22% | 12% | $100 |  |
| +7¢ | KXAAAGASW-27JAN04-3.3800 | Above 3.3800 | YES | 4¢ | 19% | 11% | $100 |  |
| +6¢ | KXHIGHTSEA-26DEC29-B51.5 | 51° to 52° | NO | 52¢ | 30% | 42% | $100 | center 50.83, market mean 51.42, lead 1d |
| +6¢ | KXHIGHPHIL-26DEC29-B48.5 | 48° to 49° | NO | 44¢ | 39% | 50% | $100 | center 48.68, market mean 48.24, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC29-B58.5 | 58° to 59° | NO | 50¢ | 33% | 44% | $100 | center 57.72, market mean 58.7, lead 1d |
| +5¢ | KXAAAGASW-27JAN04-3.3200 | Above 3.3200 | YES | 43¢ | 54% | 48% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +19¢ | KXHIGHTSFO-26DEC28-B55.5 | 55° to 56° | NO | 2¢ | 21% | 79% | $0 | center 57.62, market mean 55.61, lead 0d |
| +14¢ | KXAAAGASD-26DEC29-3.3300 | Above 3.3300 | YES | 3¢ | 59% | 17% | $0 |  |
| +12¢ | KXAAAGASD-26DEC29-3.3250 | Above 3.3250 | YES | 30¢ | 79% | 42% | $0 |  |
| +12¢ | KXHIGHTSFO-26DEC28-B57.5 | 57° to 58° | YES | 2¢ | 50% | 14% | $0 | center 57.62, market mean 55.61, lead 0d |
| +9¢ | KXHIGHTHOU-26DEC29-B61.5 | 61° to 62° | NO | 27¢ | 30% | 64% | $0 | center 61.52, market mean 61.74, lead 1d |
| +8¢ | KXHIGHTDAL-26DEC29-B57.5 | 57° to 58° | NO | 34¢ | 30% | 57% | $0 | center 58.42, market mean 57.9, lead 1d |
| +8¢ | KXAAAGASM-26DEC31-3.32 | Above 3.32 | YES | 26¢ | 63% | 34% | $0 |  |
| +8¢ | KXAAAGASM-26DEC31-3.33 | Above 3.33 | YES | 13¢ | 48% | 21% | $0 |  |
| +8¢ | KXHIGHTLV-26DEC29-B59.5 | 59° to 60° | NO | 44¢ | 23% | 48% | $0 | center 57.89, market mean 59.53, lead 1d |
| +7¢ | KXHIGHTOKC-26DEC29-B55.5 | 55° to 56° | NO | 36¢ | 33% | 57% | $0 | center 56.24, market mean 55.55, lead 1d |
| +7¢ | KXHIGHTBOS-26DEC29-T50 | 49° or below | NO | 41¢ | 27% | 52% | $0 | center 50.64, market mean 49.44, lead 1d |
| +7¢ | KXHIGHTNOLA-26DEC29-B60.5 | 60° to 61° | NO | 41¢ | 30% | 52% | $0 | center 59.66, market mean 61.0, lead 1d |
| +6¢ | KXHIGHTPHX-26DEC29-B67.5 | 67° to 68° | NO | 31¢ | 41% | 63% | $0 | center 67.63, market mean 67.84, lead 1d |
| +6¢ | KXAAAGASM-26DEC31-3.34 | Above 3.34 | YES | 6¢ | 34% | 12% | $0 |  |
| +6¢ | KXHIGHTATL-26DEC29-B47.5 | 47° to 48° | NO | 48¢ | 24% | 46% | $0 | center 49.02, market mean 48.09, lead 1d |
| +6¢ | KXHIGHLAX-26DEC29-B62.5 | 62° to 63° | NO | 45¢ | 26% | 49% | $0 | center 64.28, market mean 63.22, lead 1d |
| +6¢ | KXHIGHTBOS-26DEC29-B52.5 | 52° to 53° | YES | 4¢ | 30% | 10% | $0 | center 50.64, market mean 49.44, lead 1d |
| +6¢ | KXHIGHTNOLA-26DEC29-B58.5 | 58° to 59° | YES | 8¢ | 33% | 14% | $0 | center 59.66, market mean 61.0, lead 1d |
| +6¢ | KXHIGHCHI-26DEC29-B42.5 | 42° to 43° | NO | 33¢ | 37% | 61% | $0 | center 42.59, market mean 42.74, lead 1d |
| +6¢ | KXHIGHTDC-26DEC29-B49.5 | 49° to 50° | NO | 41¢ | 34% | 53% | $0 | center 48.65, market mean 49.7, lead 1d |
| +6¢ | KXHIGHTMIN-26DEC29-B34.5 | 34° to 35° | NO | 40¢ | 35% | 55% | $0 | center 34.76, market mean 34.08, lead 1d |
| +5¢ | KXHIGHTHOU-26DEC29-B59.5 | 59° to 60° | YES | 9¢ | 35% | 14% | $0 | center 61.52, market mean 61.74, lead 1d |
| +4¢ | KXHIGHTNOLA-26DEC29-B62.5 | 62° to 63° | NO | 71¢ | 15% | 25% | $100 | center 59.66, market mean 61.0, lead 1d |
| +4¢ | KXHIGHDEN-26DEC29-B44.5 | 44° to 45° | NO | 59¢ | 29% | 37% | $100 | center 45.94, market mean 44.36, lead 1d |
| +4¢ | KXHIGHLAX-26DEC29-B66.5 | 66° to 67° | YES | 9¢ | 22% | 13% | $100 | center 64.28, market mean 63.22, lead 1d |
| +3¢ | KXHIGHDEN-26DEC29-B42.5 | 42° to 43° | NO | 79¢ | 12% | 18% | $100 | center 45.94, market mean 44.36, lead 1d |
| +3¢ | KXHIGHTATL-26DEC29-B51.5 | 51° to 52° | YES | 9¢ | 20% | 12% | $100 | center 49.02, market mean 48.09, lead 1d |
| +3¢ | KXHIGHNY-26DEC29-B48.5 | 48° to 49° | YES | 13¢ | 23% | 16% | $100 | center 46.48, market mean 46.01, lead 1d |
| +2¢ | KXHIGHTMIN-26DEC29-B36.5 | 36° to 37° | YES | 16¢ | 29% | 18% | $100 | center 34.76, market mean 34.08, lead 1d |
| +2¢ | KXHIGHAUS-26DEC29-B62.5 | 62° to 63° | YES | 15¢ | 23% | 17% | $100 | center 60.6, market mean 60.17, lead 1d |
| +2¢ | KXHIGHCHI-26DEC29-B40.5 | 40° to 41° | YES | 14¢ | 23% | 16% | $100 | center 42.59, market mean 42.74, lead 1d |
| +2¢ | KXHIGHPHIL-26DEC29-B50.5 | 50° to 51° | YES | 19¢ | 26% | 20% | $100 | center 48.68, market mean 48.24, lead 1d |
| +1¢ | KXHIGHTPHX-26DEC29-B65.5 | 65° to 66° | YES | 14¢ | 22% | 15% | $100 | center 67.63, market mean 67.84, lead 1d |
| -0¢ | KXHIGHTOKC-26DEC29-B57.5 | 57° to 58° | YES | 24¢ | 31% | 24% | $100 | center 56.24, market mean 55.55, lead 1d |
| -1¢ | KXHIGHDEN-26DEC29-B48.5 | 48° to 49° | YES | 11¢ | 18% | 10% | $100 | center 45.94, market mean 44.36, lead 1d |
| -1¢ | KXHIGHTDAL-26DEC29-B61.5 | 61° to 62° | YES | 10¢ | 15% | 9% | $100 | center 58.42, market mean 57.9, lead 1d |
| -5¢ | KXHIGHTSATX-26DEC29-B63.5 | 63° to 64° | YES | 17¢ | 18% | 12% | $100 | center 61.23, market mean 60.48, lead 1d |
| -6¢ | KXHIGHTSFO-26DEC29-T56 | 55° or below | YES | 14¢ | 16% | 9% | $100 | center 57.72, market mean 58.7, lead 1d |
| -6¢ | KXHIGHTSEA-26DEC29-B47.5 | 47° to 48° | YES | 14¢ | 14% | 8% | $100 | center 50.83, market mean 51.42, lead 1d |
| -8¢ | KXHIGHTLV-26DEC29-B55.5 | 55° to 56° | YES | 16¢ | 14% | 8% | $100 | center 57.89, market mean 59.53, lead 1d |
