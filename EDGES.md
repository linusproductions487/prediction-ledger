# Model vs. market

Scanned 2026-12-30 21:38 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXAAAGASD-26DEC31-3.3450 | Above 3.3450 | YES | 3¢ | 24% | 13% | $100 |  |
| +9¢ | KXHIGHNY-26DEC31-B46.5 | 46° to 47° | NO | 62¢ | 17% | 29% | $100 | center 43.83, market mean 45.13, lead 1d |
| +8¢ | KXAAAGASW-27JAN04-3.3800 | Above 3.3800 | YES | 2¢ | 20% | 11% | $100 |  |
| +7¢ | KXAAAGASW-27JAN04-3.3000 | Above 3.3000 | NO | 2¢ | 83% | 91% | $100 |  |
| +7¢ | KXHIGHAUS-26DEC31-T73 | 72° or below | NO | 57¢ | 24% | 36% | $100 | center 74.27, market mean 72.85, lead 1d |
| +6¢ | KXHIGHTATL-26DEC31-T51 | 50° or below | YES | 6¢ | 23% | 12% | $100 | center 52.3, market mean 53.88, lead 1d |
| +6¢ | KXHIGHNY-26DEC31-B44.5 | 44° to 45° | NO | 61¢ | 22% | 33% | $100 | center 43.83, market mean 45.13, lead 1d |
| +6¢ | KXHIGHTATL-26DEC31-B51.5 | 51° to 52° | YES | 15¢ | 32% | 21% | $100 | center 52.3, market mean 53.88, lead 1d |
| +6¢ | KXHIGHLAX-26DEC31-B66.5 | 66° to 67° | YES | 13¢ | 29% | 19% | $100 | center 65.38, market mean 64.2, lead 1d |
| +6¢ | KXHIGHTMIN-26DEC31-B36.5 | 36° to 37° | NO | 63¢ | 19% | 31% | $100 | center 39.02, market mean 36.21, lead 1d |
| +6¢ | KXHIGHDEN-26DEC31-B61.5 | 61° to 62° | NO | 65¢ | 22% | 29% | $100 | center 60.41, market mean 60.62, lead 1d |
| +6¢ | KXHIGHTPHX-26DEC31-B71.5 | 71° to 72° | NO | 50¢ | 34% | 44% | $100 | center 70.18, market mean 70.64, lead 1d |
| +5¢ | KXAAAGASW-27JAN04-3.3400 | Above 3.3400 | YES | 40¢ | 52% | 45% | $100 |  |
| +5¢ | KXAAAGASW-27JAN04-3.3200 | Above 3.3200 | NO | 20¢ | 69% | 75% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +19¢ | KXHIGHTNOLA-26DEC30-B60.5 | 60° to 61° | NO | 2¢ | 19% | 79% | $0 | center 59.0, market mean 60.47, lead 0d |
| +15¢ | KXHIGHDEN-26DEC30-B55.5 | 55° to 56° | NO | 6¢ | 26% | 79% | $0 | center 56.06, market mean 55.54, lead 0d |
| +14¢ | KXHIGHTHOU-26DEC30-B63.5 | 63° to 64° | NO | 4¢ | 37% | 82% | $0 | center 64.88, market mean 63.61, lead 0d |
| +14¢ | KXHIGHTSATX-26DEC30-B68.5 | 68° to 69° | NO | 3¢ | 41% | 83% | $0 | center 67.34, market mean 68.48, lead 0d |
| +13¢ | KXHIGHLAX-26DEC30-B63.5 | 63° to 64° | NO | 21¢ | 27% | 66% | $0 | center 65.13, market mean 63.93, lead 0d |
| +13¢ | KXHIGHTSEA-26DEC30-B49.5 | 49° to 50° | NO | 3¢ | 45% | 84% | $0 | center 47.95, market mean 49.49, lead 0d |
| +12¢ | KXHIGHTMIN-26DEC30-B32.5 | 32° to 33° | NO | 8¢ | 42% | 80% | $0 | center 33.37, market mean 32.7, lead 0d |
| +11¢ | KXHIGHMIA-26DEC31-B74.5 | 74° to 75° | NO | 45¢ | 7% | 44% | $0 | center 70.48, market mean 73.67, lead 1d |
| +11¢ | KXHIGHTHOU-26DEC30-B65.5 | 65° to 66° | YES | 2¢ | 47% | 13% | $0 | center 64.88, market mean 63.61, lead 0d |
| +11¢ | KXHIGHTLV-26DEC30-B64.5 | 64° to 65° | YES | 3¢ | 25% | 14% | $0 | center 63.58, market mean 61.78, lead 0d |
| +10¢ | KXHIGHTSEA-26DEC30-B51.5 | 51° to 52° | YES | 2¢ | 23% | 12% | $0 | center 47.95, market mean 49.49, lead 0d |
| +10¢ | KXHIGHLAX-26DEC30-B65.5 | 65° to 66° | YES | 18¢ | 39% | 28% | $0 | center 65.13, market mean 63.93, lead 0d |
| +10¢ | KXHIGHTDC-26DEC31-B48.5 | 48° to 49° | NO | 25¢ | 35% | 65% | $0 | center 48.26, market mean 48.87, lead 1d |
| +10¢ | KXHIGHMIA-26DEC30-T67 | 66° or below | NO | 2¢ | 59% | 89% | $0 | center 64.98, market mean 65.68, lead 0d |
| +10¢ | KXHIGHTPHX-26DEC30-B69.5 | 69° to 70° | NO | 32¢ | 49% | 59% | $0 | center 69.8, market mean 70.07, lead 0d |
| +9¢ | KXHIGHTSFO-26DEC30-B62.5 | 62° to 63° | YES | 2¢ | 21% | 11% | $0 | center 58.65, market mean 60.49, lead 0d |
| +9¢ | KXHIGHMIA-26DEC30-B67.5 | 67° to 68° | YES | 3¢ | 22% | 12% | $0 | center 64.98, market mean 65.68, lead 0d |
| +9¢ | KXHIGHTDAL-26DEC30-B63.5 | 63° to 64° | NO | 2¢ | 61% | 89% | $0 | center 62.67, market mean 63.47, lead 0d |
| +9¢ | KXHIGHTOKC-26DEC30-B58.5 | 58° to 59° | NO | 2¢ | 62% | 89% | $0 | center 57.9, market mean 58.48, lead 0d |
| +8¢ | KXHIGHCHI-26DEC30-B43.5 | 43° to 44° | NO | 3¢ | 60% | 88% | $0 | center 43.0, market mean 43.55, lead 0d |
| +8¢ | KXHIGHAUS-26DEC30-B69.5 | 69° to 70° | YES | 2¢ | 19% | 10% | $0 | center 67.12, market mean 67.55, lead 0d |
| +8¢ | KXHIGHTATL-26DEC31-B53.5 | 53° to 54° | NO | 39¢ | 27% | 53% | $0 | center 52.3, market mean 53.88, lead 1d |
| +8¢ | KXHIGHTSFO-26DEC31-B58.5 | 58° to 59° | NO | 46¢ | 17% | 46% | $0 | center 55.6, market mean 57.78, lead 1d |
| +8¢ | KXHIGHTSFO-26DEC30-B60.5 | 60° to 61° | NO | 6¢ | 77% | 86% | $0 | center 58.65, market mean 60.49, lead 0d |
| +8¢ | KXAAAGASD-26DEC31-3.3350 | Above 3.3350 | NO | 2¢ | 66% | 90% | $0 |  |
| +7¢ | KXHIGHTPHX-26DEC30-B71.5 | 71° to 72° | YES | 28¢ | 43% | 35% | $0 | center 69.8, market mean 70.07, lead 0d |
| +6¢ | KXHIGHLAX-26DEC31-B64.5 | 64° to 65° | NO | 42¢ | 31% | 52% | $0 | center 65.38, market mean 64.2, lead 1d |
| +6¢ | KXAAAGASW-27JAN04-3.3600 | Above 3.3600 | YES | 7¢ | 34% | 13% | $0 |  |
| +6¢ | KXHIGHTNOLA-26DEC31-B62.5 | 62° to 63° | NO | 42¢ | 31% | 52% | $0 | center 63.52, market mean 62.38, lead 1d |
| +6¢ | KXHIGHTMIN-26DEC31-B40.5 | 40° to 41° | YES | 2¢ | 28% | 8% | $0 | center 39.02, market mean 36.21, lead 1d |
| +6¢ | KXHIGHTDAL-26DEC31-T68 | 67° or below | NO | 30¢ | 45% | 64% | $0 | center 68.03, market mean 67.31, lead 1d |
| +6¢ | KXHIGHTHOU-26DEC31-B71.5 | 71° to 72° | NO | 49¢ | 26% | 45% | $0 | center 73.08, market mean 72.21, lead 1d |
| +6¢ | KXHIGHTBOS-26DEC31-B40.5 | 40° to 41° | NO | 50¢ | 22% | 44% | $0 | center 40.07, market mean 39.84, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC31-B54.5 | 54° to 55° | YES | 4¢ | 29% | 10% | $0 | center 55.6, market mean 57.78, lead 1d |
| +6¢ | KXHIGHMIA-26DEC31-B70.5 | 70° to 71° | YES | 9¢ | 36% | 15% | $0 | center 70.48, market mean 73.67, lead 1d |
| +6¢ | KXHIGHTMIN-26DEC30-B34.5 | 34° to 35° | YES | 9¢ | 40% | 15% | $0 | center 33.37, market mean 32.7, lead 0d |
| +6¢ | KXHIGHCHI-26DEC30-B45.5 | 45° to 46° | YES | 2¢ | 13% | 7% | $0 | center 43.0, market mean 43.55, lead 0d |
| +5¢ | KXHIGHTMIN-26DEC31-T36 | 35° or below | NO | 65¢ | 6% | 30% | $0 | center 39.02, market mean 36.21, lead 1d |
| +5¢ | KXHIGHDEN-26DEC30-B57.5 | 57° to 58° | YES | 6¢ | 32% | 11% | $0 | center 56.06, market mean 55.54, lead 0d |
| +5¢ | KXHIGHDEN-26DEC31-B59.5 | 59° to 60° | NO | 71¢ | 15% | 24% | $100 | center 60.41, market mean 60.62, lead 1d |
