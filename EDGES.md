# Model vs. market

Scanned 2026-12-31 00:02 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +8¢ | KXAAAGASW-27JAN04-3.3800 | Above 3.3800 | YES | 2¢ | 20% | 11% | $100 |  |
| +8¢ | KXHIGHTATL-26DEC31-B51.5 | 51° to 52° | YES | 13¢ | 31% | 21% | $100 | center 52.3, market mean 53.83, lead 1d |
| +7¢ | KXHIGHMIA-26DEC31-B70.5 | 70° to 71° | YES | 18¢ | 36% | 25% | $100 | center 70.48, market mean 73.36, lead 1d |
| +7¢ | KXAAAGASW-27JAN04-3.3400 | Above 3.3400 | YES | 38¢ | 52% | 45% | $100 |  |
| +6¢ | KXHIGHNY-26DEC31-B42.5 | 42° to 43° | YES | 14¢ | 30% | 20% | $100 | center 43.83, market mean 45.48, lead 1d |
| +6¢ | KXHIGHTDC-26DEC31-B46.5 | 46° to 47° | YES | 9¢ | 26% | 15% | $100 | center 48.26, market mean 48.93, lead 1d |
| +5¢ | KXHIGHTPHX-26DEC31-B71.5 | 71° to 72° | NO | 49¢ | 34% | 46% | $100 | center 70.18, market mean 70.73, lead 1d |
| +5¢ | KXHIGHTDAL-26DEC31-T68 | 67° or below | NO | 38¢ | 45% | 57% | $100 | center 68.03, market mean 67.34, lead 1d |
| +5¢ | KXHIGHAUS-26DEC31-T73 | 72° or below | NO | 59¢ | 24% | 36% | $100 | center 74.33, market mean 72.89, lead 1d |
| +5¢ | KXHIGHTMIN-26DEC31-B36.5 | 36° to 37° | NO | 64¢ | 19% | 31% | $100 | center 39.02, market mean 36.39, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +17¢ | KXHIGHLAX-26DEC30-B63.5 | 63° to 64° | NO | 2¢ | 30% | 81% | $0 | center 65.18, market mean 63.59, lead 0d |
| +14¢ | KXHIGHTPHX-26DEC30-B69.5 | 69° to 70° | NO | 3¢ | 37% | 83% | $0 | center 70.88, market mean 69.53, lead 0d |
| +9¢ | KXHIGHNY-26DEC31-B46.5 | 46° to 47° | NO | 42¢ | 20% | 49% | $0 | center 43.83, market mean 45.48, lead 1d |
| +9¢ | KXHIGHTSFO-26DEC31-B58.5 | 58° to 59° | NO | 45¢ | 16% | 46% | $0 | center 55.6, market mean 57.77, lead 1d |
| +9¢ | KXHIGHMIA-26DEC31-B74.5 | 74° to 75° | NO | 54¢ | 7% | 37% | $0 | center 70.48, market mean 73.36, lead 1d |
| +9¢ | KXHIGHTDC-26DEC31-B48.5 | 48° to 49° | NO | 26¢ | 35% | 65% | $0 | center 48.26, market mean 48.93, lead 1d |
| +8¢ | KXHIGHTATL-26DEC31-B53.5 | 53° to 54° | NO | 36¢ | 28% | 56% | $0 | center 52.3, market mean 53.83, lead 1d |
| +8¢ | KXHIGHTSFO-26DEC30-B60.5 | 60° to 61° | NO | 4¢ | 60% | 88% | $0 | center 60.8, market mean 60.47, lead 0d |
| +8¢ | KXAAAGASD-26DEC31-3.3350 | Above 3.3350 | NO | 2¢ | 66% | 90% | $0 |  |
| +8¢ | KXAAAGASD-26DEC31-3.3400 | Above 3.3400 | YES | 13¢ | 44% | 20% | $0 |  |
| +7¢ | KXHIGHTNOLA-26DEC31-B62.5 | 62° to 63° | NO | 38¢ | 25% | 55% | $0 | center 62.88, market mean 62.45, lead 1d |
| +7¢ | KXHIGHLAX-26DEC31-B64.5 | 64° to 65° | NO | 42¢ | 30% | 51% | $0 | center 65.38, market mean 64.19, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC31-B54.5 | 54° to 55° | YES | 4¢ | 31% | 10% | $0 | center 55.6, market mean 57.77, lead 1d |
| +6¢ | KXHIGHPHIL-26DEC31-B48.5 | 48° to 49° | NO | 41¢ | 26% | 53% | $0 | center 46.62, market mean 47.71, lead 1d |
| +6¢ | KXHIGHTMIN-26DEC31-B40.5 | 40° to 41° | YES | 2¢ | 28% | 8% | $0 | center 39.02, market mean 36.39, lead 1d |
| +6¢ | KXAAAGASM-26DEC31-3.34 | Above 3.34 | YES | 16¢ | 44% | 22% | $0 |  |
| +6¢ | KXAAAGASW-27JAN04-3.3600 | Above 3.3600 | YES | 9¢ | 34% | 15% | $0 |  |
| +6¢ | KXHIGHTMIN-26DEC31-T36 | 35° or below | NO | 67¢ | 6% | 27% | $0 | center 39.02, market mean 36.39, lead 1d |
| +5¢ | KXHIGHCHI-26DEC31-B44.5 | 44° to 45° | NO | 51¢ | 36% | 44% | $100 | center 45.2, market mean 44.55, lead 1d |
| +5¢ | KXHIGHTSEA-26DEC31-B48.5 | 48° to 49° | NO | 66¢ | 21% | 29% | $100 | center 46.2, market mean 47.37, lead 1d |
| +5¢ | KXHIGHTLV-26DEC31-B62.5 | 62° to 63° | NO | 69¢ | 15% | 26% | $100 | center 60.73, market mean 61.72, lead 1d |
| +5¢ | KXHIGHDEN-26DEC31-B59.5 | 59° to 60° | NO | 70¢ | 16% | 25% | $100 | center 59.96, market mean 60.39, lead 1d |
| +5¢ | KXHIGHNY-26DEC31-T42 | 41° or below | YES | 6¢ | 20% | 11% | $100 | center 43.83, market mean 45.48, lead 1d |
| +4¢ | KXHIGHTBOS-26DEC31-B40.5 | 40° to 41° | NO | 59¢ | 25% | 36% | $100 | center 40.07, market mean 39.9, lead 1d |
| +4¢ | KXHIGHTHOU-26DEC31-B71.5 | 71° to 72° | NO | 61¢ | 27% | 35% | $100 | center 73.08, market mean 72.21, lead 1d |
| +4¢ | KXHIGHTLV-26DEC31-T58 | 57° or below | YES | 10¢ | 23% | 14% | $100 | center 60.73, market mean 61.72, lead 1d |
| +4¢ | KXHIGHLAX-26DEC31-B66.5 | 66° to 67° | YES | 16¢ | 29% | 20% | $100 | center 65.38, market mean 64.19, lead 1d |
| +2¢ | KXHIGHPHIL-26DEC31-B44.5 | 44° to 45° | YES | 10¢ | 23% | 12% | $100 | center 46.62, market mean 47.71, lead 1d |
| +2¢ | KXHIGHTHOU-26DEC31-B75.5 | 75° to 76° | YES | 10¢ | 20% | 12% | $100 | center 73.08, market mean 72.21, lead 1d |
| +2¢ | KXHIGHAUS-26DEC31-B75.5 | 75° to 76° | YES | 18¢ | 27% | 20% | $100 | center 74.33, market mean 72.89, lead 1d |
| +2¢ | KXHIGHTBOS-26DEC31-T38 | 37° or below | YES | 9¢ | 18% | 11% | $100 | center 40.07, market mean 39.9, lead 1d |
| +1¢ | KXHIGHTOKC-26DEC31-B67.5 | 67° to 68° | YES | 10¢ | 20% | 11% | $100 | center 65.09, market mean 63.86, lead 1d |
| +1¢ | KXHIGHTDAL-26DEC31-B70.5 | 70° to 71° | YES | 9¢ | 16% | 10% | $100 | center 68.03, market mean 67.34, lead 1d |
| -0¢ | KXHIGHTSEA-26DEC31-T44 | 43° or below | YES | 10¢ | 16% | 10% | $100 | center 46.2, market mean 47.37, lead 1d |
| -1¢ | KXHIGHTOKC-26DEC31-B63.5 | 63° to 64° | NO | 64¢ | 27% | 37% | $100 | center 65.09, market mean 63.86, lead 1d |
| -3¢ | KXHIGHTNOLA-26DEC31-B66.5 | 66° to 67° | YES | 11¢ | 14% | 8% | $100 | center 62.88, market mean 62.45, lead 1d |
| -4¢ | KXHIGHTPHX-26DEC31-T69 | 68° or below | YES | 14¢ | 19% | 10% | $100 | center 70.18, market mean 70.73, lead 1d |
