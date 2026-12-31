# Model vs. market

Scanned 2026-12-31 14:23 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +9¢ | KXAAAGASD-27JAN01-3.3350 | Above $3.3350 | NO | 18¢ | 61% | 73% | $100 |  |
| +7¢ | KXAAAGASD-27JAN01-3.3300 | Above $3.3300 | NO | 5¢ | 80% | 88% | $100 |  |
| +6¢ | KXAAAGASW-27JAN04-3.3600 | Above 3.3600 | YES | 13¢ | 26% | 19% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +13¢ | KXHIGHTSFO-26DEC31-B58.5 | 58° to 59° | NO | 13¢ | 33% | 74% | $0 | center 56.15, market mean 58.63, lead 0d |
| +12¢ | KXHIGHTBOS-26DEC31-T38 | 37° or below | YES | 2¢ | 25% | 13% | $0 | center 39.16, market mean 39.9, lead 0d |
| +11¢ | KXHIGHTPHX-26DEC31-B69.5 | 69° to 70° | NO | 48¢ | 29% | 41% | $0 | center 70.94, market mean 70.49, lead 0d |
| +11¢ | KXHIGHTNOLA-26DEC31-B60.5 | 60° to 61° | YES | 3¢ | 25% | 14% | $0 | center 63.45, market mean 63.16, lead 0d |
| +11¢ | KXHIGHTNOLA-26DEC31-B64.5 | 64° to 65° | NO | 65¢ | 13% | 24% | $0 | center 63.45, market mean 63.16, lead 0d |
| +10¢ | KXHIGHTSEA-26DEC31-B48.5 | 48° to 49° | NO | 51¢ | 28% | 39% | $0 | center 46.95, market mean 47.74, lead 0d |
| +10¢ | KXHIGHTDC-26DEC31-B48.5 | 48° to 49° | NO | 42¢ | 36% | 48% | $0 | center 47.78, market mean 49.29, lead 0d |
| +10¢ | KXHIGHDEN-26DEC31-B59.5 | 59° to 60° | NO | 60¢ | 19% | 30% | $0 | center 59.1, market mean 60.18, lead 0d |
| +10¢ | KXHIGHTOKC-26DEC31-B67.5 | 67° to 68° | YES | 2¢ | 23% | 12% | $0 | center 65.4, market mean 64.07, lead 0d |
| +10¢ | KXHIGHTDAL-26DEC31-B70.5 | 70° to 71° | YES | 5¢ | 26% | 15% | $0 | center 68.78, market mean 67.53, lead 0d |
| +10¢ | KXHIGHTATL-26DEC31-B53.5 | 53° to 54° | NO | 32¢ | 27% | 58% | $0 | center 51.9, market mean 53.67, lead 0d |
| +10¢ | KXHIGHMIA-26DEC31-B74.5 | 74° to 75° | NO | 39¢ | 21% | 51% | $0 | center 72.2, market mean 73.64, lead 0d |
| +10¢ | KXHIGHTNOLA-26DEC31-B62.5 | 62° to 63° | NO | 36¢ | 24% | 54% | $0 | center 63.45, market mean 63.16, lead 0d |
| +10¢ | KXHIGHTDC-26DEC31-B50.5 | 50° to 51° | NO | 62¢ | 16% | 28% | $0 | center 47.78, market mean 49.29, lead 0d |
| +9¢ | KXHIGHMIA-26DEC31-B70.5 | 70° to 71° | YES | 8¢ | 27% | 17% | $0 | center 72.2, market mean 73.64, lead 0d |
| +9¢ | KXHIGHPHIL-26DEC31-B44.5 | 44° to 45° | YES | 2¢ | 21% | 11% | $0 | center 46.73, market mean 47.9, lead 0d |
| +9¢ | KXHIGHTMIN-26DEC31-B38.5 | 38° to 39° | YES | 12¢ | 32% | 21% | $0 | center 37.42, market mean 35.76, lead 0d |
| +9¢ | KXHIGHPHIL-26DEC31-B48.5 | 48° to 49° | NO | 32¢ | 27% | 59% | $0 | center 46.73, market mean 47.9, lead 0d |
| +9¢ | KXHIGHLAX-26DEC31-B66.5 | 66° to 67° | YES | 12¢ | 30% | 21% | $0 | center 65.73, market mean 64.39, lead 0d |
| +9¢ | KXHIGHTOKC-26DEC31-B63.5 | 63° to 64° | NO | 56¢ | 25% | 35% | $0 | center 65.4, market mean 64.07, lead 0d |
| +9¢ | KXHIGHLAX-26DEC31-B64.5 | 64° to 65° | NO | 34¢ | 30% | 57% | $0 | center 65.73, market mean 64.39, lead 0d |
| +8¢ | KXHIGHTHOU-26DEC31-B75.5 | 75° to 76° | YES | 5¢ | 23% | 14% | $0 | center 73.46, market mean 72.63, lead 0d |
| +8¢ | KXHIGHTPHX-26DEC31-B73.5 | 73° to 74° | YES | 2¢ | 19% | 10% | $0 | center 70.94, market mean 70.49, lead 0d |
| +8¢ | KXHIGHNY-26DEC31-B46.5 | 46° to 47° | NO | 43¢ | 21% | 49% | $0 | center 44.3, market mean 46.01, lead 0d |
| +8¢ | KXHIGHTSEA-26DEC31-B44.5 | 44° to 45° | YES | 4¢ | 20% | 12% | $0 | center 46.95, market mean 47.74, lead 0d |
| +8¢ | KXHIGHTLV-26DEC31-B60.5 | 60° to 61° | NO | 73¢ | 12% | 20% | $0 | center 63.63, market mean 62.07, lead 0d |
| +8¢ | KXHIGHTLV-26DEC31-B62.5 | 62° to 63° | NO | 54¢ | 13% | 38% | $0 | center 63.63, market mean 62.07, lead 0d |
| +7¢ | KXHIGHTHOU-26DEC31-B73.5 | 73° to 74° | NO | 50¢ | 33% | 43% | $0 | center 73.46, market mean 72.63, lead 0d |
| +7¢ | KXHIGHNY-26DEC31-B42.5 | 42° to 43° | YES | 2¢ | 32% | 9% | $0 | center 44.3, market mean 46.01, lead 0d |
| +7¢ | KXHIGHTMIN-26DEC31-T36 | 35° or below | NO | 47¢ | 19% | 46% | $0 | center 37.42, market mean 35.76, lead 0d |
| +7¢ | KXHIGHTDC-26DEC31-B46.5 | 46° to 47° | YES | 2¢ | 31% | 9% | $0 | center 47.78, market mean 49.29, lead 0d |
| +7¢ | KXAAAGASW-27JAN04-3.3200 | Above 3.3200 | NO | 3¢ | 68% | 90% | $0 |  |
| +6¢ | KXHIGHTBOS-26DEC31-B40.5 | 40° to 41° | NO | 48¢ | 25% | 46% | $0 | center 39.16, market mean 39.9, lead 0d |
| +6¢ | KXHIGHTDAL-26DEC31-T68 | 67° or below | NO | 43¢ | 32% | 51% | $0 | center 68.78, market mean 67.53, lead 0d |
| +6¢ | KXHIGHTMIN-26DEC31-B40.5 | 40° to 41° | YES | 2¢ | 14% | 8% | $0 | center 37.42, market mean 35.76, lead 0d |
| +5¢ | KXHIGHTATL-26DEC31-B55.5 | 55° to 56° | NO | 80¢ | 9% | 15% | $0 | center 51.9, market mean 53.67, lead 0d |
