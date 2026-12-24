# Model vs. market

Scanned 2026-12-24 05:57 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +7¢ | KXHIGHTSEA-26DEC24-B46.5 | 46° to 47° | NO | 50¢ | 31% | 43% | $100 | center 46.55, market mean 46.85, lead 1d |
| +7¢ | KXHIGHLAX-26DEC24-T64 | 63° or below | YES | 8¢ | 24% | 15% | $100 | center 65.15, market mean 65.25, lead 1d |
| +6¢ | KXHIGHCHI-26DEC24-B30.5 | 30° to 31° | YES | 9¢ | 27% | 15% | $100 | center 28.81, market mean 28.69, lead 1d |
| +6¢ | KXHIGHAUS-26DEC24-B54.5 | 54° to 55° | NO | 65¢ | 18% | 29% | $100 | center 56.6, market mean 55.47, lead 1d |
| +5¢ | KXHIGHAUS-26DEC24-B58.5 | 58° to 59° | YES | 13¢ | 29% | 18% | $100 | center 56.6, market mean 55.47, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +13¢ | KXAAAGASW-26DEC28-3.3500 | Above 3.3500 | YES | 10¢ | 63% | 23% | $0 |  |
| +13¢ | KXHIGHTATL-26DEC24-B63.5 | 63° to 64° | NO | 20¢ | 19% | 67% | $0 | center 64.5, market mean 63.86, lead 0d |
| +12¢ | KXAAAGASW-26DEC28-3.3600 | Above 3.3600 | YES | 6¢ | 55% | 18% | $0 |  |
| +11¢ | KXAAAGASW-26DEC28-3.3400 | Above 3.3400 | YES | 26¢ | 71% | 37% | $0 |  |
| +11¢ | KXHIGHTLV-26DEC24-B46.5 | 46° to 47° | NO | 36¢ | 20% | 53% | $0 | center 48.28, market mean 46.6, lead 1d |
| +10¢ | KXAAAGASW-26DEC28-3.3700 | Above 3.3700 | YES | 3¢ | 46% | 13% | $0 |  |
| +9¢ | KXHIGHTPHX-26DEC24-B55.5 | 55° to 56° | NO | 34¢ | 28% | 57% | $0 | center 57.11, market mean 56.24, lead 1d |
| +9¢ | KXHIGHNY-26DEC24-B66.5 | 66° to 67° | YES | 5¢ | 23% | 14% | $0 | center 64.5, market mean 63.81, lead 0d |
| +9¢ | KXHIGHPHIL-26DEC24-B69.5 | 69° to 70° | YES | 6¢ | 24% | 15% | $0 | center 67.57, market mean 66.71, lead 0d |
| +9¢ | KXHIGHTMIN-26DEC24-T17 | 16° or below | NO | 29¢ | 35% | 62% | $0 | center 17.35, market mean 16.24, lead 1d |
| +9¢ | KXHIGHMIA-26DEC24-B85.5 | 85° to 86° | NO | 26¢ | 37% | 65% | $0 | center 86.11, market mean 85.69, lead 0d |
| +8¢ | KXHIGHTHOU-26DEC24-B51.5 | 51° to 52° | NO | 33¢ | 34% | 59% | $0 | center 51.44, market mean 52.07, lead 1d |
| +8¢ | KXHIGHTSATX-26DEC24-B57.5 | 57° to 58° | NO | 35¢ | 32% | 57% | $0 | center 56.73, market mean 56.98, lead 1d |
| +8¢ | KXHIGHTDC-26DEC24-B70.5 | 70° to 71° | YES | 11¢ | 28% | 19% | $0 | center 69.18, market mean 68.01, lead 0d |
| +8¢ | KXHIGHTBOS-26DEC24-B62.5 | 62° to 63° | NO | 50¢ | 34% | 42% | $0 | center 63.56, market mean 63.21, lead 0d |
| +7¢ | KXHIGHTDC-26DEC24-B68.5 | 68° to 69° | NO | 52¢ | 31% | 41% | $0 | center 69.18, market mean 68.01, lead 0d |
| +7¢ | KXHIGHCHI-26DEC24-T30 | 29° or below | NO | 5¢ | 63% | 88% | $0 | center 28.81, market mean 28.69, lead 1d |
| +7¢ | KXHIGHPHIL-26DEC24-B65.5 | 65° to 66° | NO | 59¢ | 23% | 34% | $0 | center 67.57, market mean 66.71, lead 0d |
| +7¢ | KXHIGHNY-26DEC24-B64.5 | 64° to 65° | NO | 47¢ | 39% | 46% | $0 | center 64.5, market mean 63.81, lead 0d |
| +7¢ | KXHIGHTDC-26DEC24-B66.5 | 66° to 67° | NO | 67¢ | 18% | 26% | $0 | center 69.18, market mean 68.01, lead 0d |
| +7¢ | KXHIGHLAX-26DEC24-B64.5 | 64° to 65° | NO | 42¢ | 30% | 51% | $0 | center 65.15, market mean 65.25, lead 1d |
| +6¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 5¢ | 33% | 12% | $0 |  |
| +6¢ | KXHIGHNY-26DEC24-B62.5 | 62° to 63° | NO | 61¢ | 25% | 33% | $0 | center 64.5, market mean 63.81, lead 0d |
| +6¢ | KXHIGHMIA-26DEC24-B87.5 | 87° to 88° | YES | 18¢ | 31% | 24% | $0 | center 86.11, market mean 85.69, lead 0d |
| +6¢ | KXHIGHTHOU-26DEC24-B49.5 | 49° to 50° | YES | 2¢ | 28% | 8% | $0 | center 51.44, market mean 52.07, lead 1d |
| +6¢ | KXHIGHTDAL-26DEC24-T47 | 46° or below | NO | 45¢ | 24% | 49% | $0 | center 48.17, market mean 46.58, lead 1d |
| +5¢ | KXHIGHPHIL-26DEC24-B67.5 | 67° to 68° | NO | 54¢ | 33% | 41% | $0 | center 67.57, market mean 66.71, lead 0d |
| +5¢ | KXHIGHTDC-26DEC24-B72.5 | 72° to 73° | YES | 2¢ | 13% | 7% | $0 | center 69.18, market mean 68.01, lead 0d |
| +3¢ | KXHIGHTOKC-26DEC24-B42.5 | 42° to 43° | NO | 50¢ | 34% | 47% | $100 | center 42.87, market mean 42.0, lead 1d |
| +3¢ | KXHIGHTDAL-26DEC24-B49.5 | 49° to 50° | YES | 14¢ | 28% | 17% | $100 | center 48.17, market mean 46.58, lead 1d |
| +3¢ | KXHIGHTLV-26DEC24-B50.5 | 50° to 51° | YES | 8¢ | 21% | 11% | $100 | center 48.28, market mean 46.6, lead 1d |
| +3¢ | KXHIGHTOKC-26DEC24-B44.5 | 44° to 45° | YES | 14¢ | 27% | 17% | $100 | center 42.87, market mean 42.0, lead 1d |
| +2¢ | KXHIGHTSFO-26DEC24-B60.5 | 60° to 61° | YES | 13¢ | 24% | 15% | $100 | center 58.5, market mean 57.98, lead 1d |
| +1¢ | KXHIGHTSATX-26DEC24-B59.5 | 59° to 60° | YES | 10¢ | 17% | 11% | $100 | center 56.73, market mean 56.98, lead 1d |
| -0¢ | KXAAAGASW-26DEC28-3.3300 | Above 3.3300 | YES | 69¢ | 77% | 69% | $100 |  |
| -0¢ | KXHIGHTMIN-26DEC24-B19.5 | 19° to 20° | YES | 14¢ | 22% | 14% | $100 | center 17.35, market mean 16.24, lead 1d |
| -2¢ | KXHIGHTPHX-26DEC24-B59.5 | 59° to 60° | YES | 13¢ | 21% | 11% | $100 | center 57.11, market mean 56.24, lead 1d |
| -4¢ | KXHIGHTSATX-26DEC24-T55 | 54° or below | YES | 13¢ | 17% | 9% | $100 | center 56.73, market mean 56.98, lead 1d |
| -8¢ | KXHIGHTNOLA-26DEC24-B48.5 | 48° to 49° | YES | 28¢ | 30% | 20% | $100 | center 49.74, market mean 50.59, lead 1d |
