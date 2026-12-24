# Model vs. market

Scanned 2026-12-24 13:43 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXAAAGASD-26DEC25-3.3550 | Above 3.3550 | YES | 13¢ | 36% | 23% | $100 |  |
| +7¢ | KXAAAGASD-26DEC25-3.3450 | Above 3.3450 | YES | 59¢ | 76% | 66% | $100 |  |
| +5¢ | KXAAAGASW-26DEC28-3.3100 | Above 3.3100 | NO | 4¢ | 84% | 91% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +18¢ | KXHIGHTATL-26DEC24-B63.5 | 63° to 64° | NO | 6¢ | 18% | 76% | $0 | center 64.97, market mean 63.65, lead 0d |
| +15¢ | KXHIGHTSEA-26DEC24-B48.5 | 48° to 49° | NO | 4¢ | 33% | 81% | $0 | center 46.65, market mean 48.49, lead 0d |
| +13¢ | KXHIGHTMIN-26DEC24-T17 | 16° or below | NO | 16¢ | 27% | 71% | $0 | center 17.39, market mean 15.88, lead 0d |
| +12¢ | KXHIGHTDAL-26DEC24-B49.5 | 49° to 50° | YES | 2¢ | 26% | 14% | $0 | center 47.68, market mean 46.21, lead 0d |
| +11¢ | KXHIGHPHIL-26DEC24-B69.5 | 69° to 70° | YES | 3¢ | 25% | 14% | $0 | center 67.65, market mean 66.72, lead 0d |
| +11¢ | KXAAAGASW-26DEC28-3.3500 | Above 3.3500 | YES | 3¢ | 47% | 14% | $0 |  |
| +10¢ | KXHIGHCHI-26DEC24-T30 | 29° or below | NO | 2¢ | 78% | 88% | $0 | center 27.79, market mean 28.67, lead 0d |
| +10¢ | KXHIGHTDC-26DEC24-B66.5 | 66° to 67° | NO | 57¢ | 23% | 33% | $0 | center 68.66, market mean 67.71, lead 0d |
| +10¢ | KXHIGHTDAL-26DEC24-T47 | 46° or below | NO | 29¢ | 28% | 61% | $0 | center 47.68, market mean 46.21, lead 0d |
| +9¢ | KXHIGHLAX-26DEC24-B64.5 | 64° to 65° | NO | 54¢ | 27% | 37% | $0 | center 65.3, market mean 65.45, lead 0d |
| +9¢ | KXHIGHTSFO-26DEC24-B60.5 | 60° to 61° | YES | 6¢ | 25% | 15% | $0 | center 58.6, market mean 57.92, lead 0d |
| +9¢ | KXHIGHTSFO-26DEC24-B58.5 | 58° to 59° | NO | 42¢ | 38% | 49% | $0 | center 58.6, market mean 57.92, lead 0d |
| +9¢ | KXHIGHAUS-26DEC24-B58.5 | 58° to 59° | YES | 8¢ | 26% | 17% | $0 | center 56.5, market mean 55.18, lead 0d |
| +9¢ | KXHIGHPHIL-26DEC24-B65.5 | 65° to 66° | NO | 58¢ | 23% | 33% | $0 | center 67.65, market mean 66.72, lead 0d |
| +9¢ | KXHIGHNY-26DEC24-B66.5 | 66° to 67° | YES | 5¢ | 23% | 14% | $0 | center 64.27, market mean 63.56, lead 0d |
| +9¢ | KXHIGHTHOU-26DEC24-B51.5 | 51° to 52° | NO | 27¢ | 37% | 64% | $0 | center 51.44, market mean 51.48, lead 0d |
| +9¢ | KXHIGHLAX-26DEC24-T64 | 63° or below | YES | 6¢ | 24% | 15% | $0 | center 65.3, market mean 65.45, lead 0d |
| +8¢ | KXHIGHTBOS-26DEC24-B66.5 | 66° to 67° | YES | 3¢ | 20% | 11% | $0 | center 64.26, market mean 63.12, lead 0d |
| +8¢ | KXHIGHCHI-26DEC24-B30.5 | 30° to 31° | YES | 2¢ | 19% | 10% | $0 | center 27.79, market mean 28.67, lead 0d |
| +8¢ | KXHIGHTHOU-26DEC24-B49.5 | 49° to 50° | YES | 16¢ | 32% | 24% | $0 | center 51.44, market mean 51.48, lead 0d |
| +8¢ | KXHIGHTDC-26DEC24-B70.5 | 70° to 71° | YES | 8¢ | 25% | 16% | $0 | center 68.66, market mean 67.71, lead 0d |
| +8¢ | KXHIGHPHIL-26DEC24-B67.5 | 67° to 68° | NO | 50¢ | 32% | 42% | $0 | center 67.65, market mean 66.72, lead 0d |
| +8¢ | KXHIGHTPHX-26DEC24-B55.5 | 55° to 56° | NO | 40¢ | 25% | 52% | $0 | center 57.11, market mean 56.38, lead 0d |
| +7¢ | KXAAAGASW-26DEC28-3.3400 | Above 3.3400 | YES | 24¢ | 58% | 31% | $0 |  |
| +7¢ | KXHIGHMIA-26DEC24-B85.5 | 85° to 86° | NO | 32¢ | 37% | 61% | $0 | center 86.12, market mean 85.83, lead 0d |
| +7¢ | KXHIGHAUS-26DEC24-B54.5 | 54° to 55° | NO | 47¢ | 23% | 46% | $0 | center 56.5, market mean 55.18, lead 0d |
| +7¢ | KXHIGHTBOS-26DEC24-B62.5 | 62° to 63° | NO | 58¢ | 27% | 35% | $0 | center 64.26, market mean 63.12, lead 0d |
| +7¢ | KXHIGHTOKC-26DEC24-B44.5 | 44° to 45° | YES | 7¢ | 22% | 14% | $0 | center 42.28, market mean 41.86, lead 0d |
| +7¢ | KXHIGHTATL-26DEC24-B65.5 | 65° to 66° | YES | 4¢ | 18% | 11% | $0 | center 64.97, market mean 63.65, lead 0d |
| +7¢ | KXHIGHTSATX-26DEC24-B55.5 | 55° to 56° | NO | 54¢ | 31% | 39% | $0 | center 56.68, market mean 56.58, lead 0d |
| +7¢ | KXHIGHTSATX-26DEC24-B59.5 | 59° to 60° | YES | 2¢ | 16% | 9% | $0 | center 56.68, market mean 56.58, lead 0d |
| +7¢ | KXHIGHTNOLA-26DEC24-B48.5 | 48° to 49° | YES | 19¢ | 33% | 26% | $0 | center 49.8, market mean 50.32, lead 0d |
| +6¢ | KXHIGHLAX-26DEC24-B68.5 | 68° to 69° | YES | 2¢ | 16% | 9% | $0 | center 65.3, market mean 65.45, lead 0d |
| +6¢ | KXHIGHTLV-26DEC24-B46.5 | 46° to 47° | NO | 45¢ | 23% | 49% | $0 | center 48.28, market mean 46.67, lead 0d |
| +6¢ | KXHIGHTNOLA-26DEC24-B50.5 | 50° to 51° | NO | 33¢ | 38% | 60% | $0 | center 49.8, market mean 50.32, lead 0d |
| +6¢ | KXHIGHLAX-26DEC24-B66.5 | 66° to 67° | NO | 54¢ | 32% | 40% | $0 | center 65.3, market mean 65.45, lead 0d |
| +6¢ | KXHIGHNY-26DEC24-B62.5 | 62° to 63° | NO | 46¢ | 29% | 48% | $0 | center 64.27, market mean 63.56, lead 0d |
| +6¢ | KXHIGHTOKC-26DEC24-B42.5 | 42° to 43° | NO | 50¢ | 38% | 44% | $0 | center 42.28, market mean 41.86, lead 0d |
| +6¢ | KXHIGHTSATX-26DEC24-B57.5 | 57° to 58° | NO | 51¢ | 37% | 43% | $0 | center 56.68, market mean 56.58, lead 0d |
| +6¢ | KXHIGHTSATX-26DEC24-T55 | 54° or below | YES | 2¢ | 14% | 8% | $0 | center 56.68, market mean 56.58, lead 0d |
