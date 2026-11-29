# Model vs. market

Scanned 2026-11-29 20:26 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXAAAGASM-26NOV30-3.50 | Above 3.50 | NO | 2¢ | 74% | 86% | $100 |  |
| +8¢ | KXHIGHCHI-26NOV30-B39.5 | 39° to 40° | YES | 14¢ | 34% | 22% | $100 | center 40.58, market mean 41.88, lead 1d |
| +6¢ | KXHIGHTHOU-26NOV30-B63.5 | 63° to 64° | NO | 49¢ | 33% | 45% | $100 | center 63.73, market mean 64.24, lead 1d |
| +6¢ | KXHIGHNY-26NOV30-B59.5 | 59° to 60° | NO | 48¢ | 36% | 46% | $100 | center 59.51, market mean 59.63, lead 1d |
| +6¢ | KXHIGHLAX-26NOV30-B69.5 | 69° to 70° | NO | 46¢ | 38% | 48% | $100 | center 68.93, market mean 69.04, lead 1d |
| +5¢ | KXHIGHTOKC-26NOV30-B59.5 | 59° to 60° | NO | 68¢ | 15% | 27% | $100 | center 56.47, market mean 58.27, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +16¢ | KXHIGHTSATX-26NOV29-B66.5 | 66° to 67° | NO | 7¢ | 24% | 77% | $0 | center 64.52, market mean 66.49, lead 0d |
| +15¢ | KXAAAGASD-26NOV30-3.5050 | Above 3.5050 | NO | 8¢ | 27% | 77% | $0 |  |
| +14¢ | KXHIGHLAX-26NOV29-B72.5 | 72° to 73° | NO | 9¢ | 35% | 77% | $0 | center 72.68, market mean 72.68, lead 0d |
| +13¢ | KXHIGHMIA-26NOV29-B79.5 | 79° to 80° | NO | 9¢ | 35% | 78% | $0 | center 80.6, market mean 79.65, lead 0d |
| +12¢ | KXHIGHMIA-26NOV29-B81.5 | 81° to 82° | YES | 7¢ | 58% | 19% | $0 | center 80.6, market mean 79.65, lead 0d |
| +12¢ | KXHIGHTDC-26NOV29-B63.5 | 63° to 64° | NO | 5¢ | 41% | 83% | $0 | center 62.6, market mean 63.44, lead 0d |
| +11¢ | KXHIGHNY-26NOV29-B57.5 | 57° to 58° | NO | 3¢ | 52% | 86% | $0 | center 57.0, market mean 57.52, lead 0d |
| +10¢ | KXHIGHTATL-26NOV29-T63 | 62° or below | NO | 5¢ | 50% | 84% | $0 | center 62.51, market mean 61.72, lead 0d |
| +10¢ | KXHIGHAUS-26NOV30-B62.5 | 62° to 63° | YES | 3¢ | 44% | 13% | $0 | center 63.37, market mean 65.18, lead 1d |
| +10¢ | KXHIGHAUS-26NOV29-B64.5 | 64° to 65° | NO | 7¢ | 52% | 83% | $0 | center 65.17, market mean 64.67, lead 0d |
| +10¢ | KXHIGHTHOU-26NOV29-B69.5 | 69° to 70° | NO | 3¢ | 56% | 87% | $0 | center 70.18, market mean 69.55, lead 0d |
| +10¢ | KXHIGHTSEA-26NOV29-B49.5 | 49° to 50° | NO | 19¢ | 40% | 71% | $0 | center 49.25, market mean 49.87, lead 0d |
| +10¢ | KXHIGHTLV-26NOV29-B66.5 | 66° to 67° | YES | 8¢ | 28% | 18% | $0 | center 64.93, market mean 64.14, lead 0d |
| +9¢ | KXHIGHTHOU-26NOV29-B71.5 | 71° to 72° | YES | 2¢ | 38% | 11% | $0 | center 70.18, market mean 69.55, lead 0d |
| +9¢ | KXHIGHTNOLA-26NOV29-B75.5 | 75° to 76° | NO | 41¢ | 17% | 50% | $0 | center 72.85, market mean 74.75, lead 0d |
| +8¢ | KXHIGHNY-26NOV29-B59.5 | 59° to 60° | YES | 4¢ | 22% | 12% | $0 | center 57.0, market mean 57.52, lead 0d |
| +8¢ | KXHIGHTDC-26NOV29-T64 | 65° or above | YES | 3¢ | 39% | 11% | $0 | center 62.6, market mean 63.44, lead 0d |
| +8¢ | KXHIGHTPHX-26NOV29-B79.5 | 79° to 80° | YES | 10¢ | 26% | 18% | $0 | center 77.8, market mean 77.32, lead 0d |
| +8¢ | KXHIGHTMIN-26NOV29-B40.5 | 40° to 41° | NO | 10¢ | 52% | 82% | $0 | center 40.77, market mean 40.28, lead 0d |
| +8¢ | KXHIGHAUS-26NOV30-B64.5 | 64° to 65° | NO | 38¢ | 30% | 54% | $0 | center 63.37, market mean 65.18, lead 1d |
| +7¢ | KXHIGHTDAL-26NOV30-B62.5 | 62° to 63° | NO | 37¢ | 32% | 56% | $0 | center 61.07, market mean 62.07, lead 1d |
| +7¢ | KXHIGHTOKC-26NOV29-B51.5 | 51° to 52° | NO | 8¢ | 57% | 85% | $0 | center 52.12, market mean 51.67, lead 0d |
| +7¢ | KXHIGHMIA-26NOV30-B85.5 | 85° to 86° | NO | 49¢ | 16% | 44% | $0 | center 82.79, market mean 84.67, lead 1d |
| +7¢ | KXHIGHDEN-26NOV29-B50.5 | 50° to 51° | NO | 29¢ | 38% | 64% | $0 | center 49.75, market mean 50.16, lead 0d |
| +7¢ | KXHIGHTDC-26NOV30-B62.5 | 62° to 63° | NO | 44¢ | 26% | 49% | $0 | center 61.13, market mean 62.1, lead 1d |
| +7¢ | KXHIGHTATL-26NOV29-B63.5 | 63° to 64° | YES | 5¢ | 33% | 12% | $0 | center 62.51, market mean 61.72, lead 0d |
| +7¢ | KXHIGHTMIN-26NOV30-B38.5 | 38° to 39° | NO | 42¢ | 30% | 51% | $0 | center 39.57, market mean 38.87, lead 1d |
| +6¢ | KXHIGHTPHX-26NOV29-B77.5 | 77° to 78° | NO | 34¢ | 34% | 60% | $0 | center 77.8, market mean 77.32, lead 0d |
| +6¢ | KXHIGHTPHX-26NOV30-B76.5 | 76° to 77° | NO | 40¢ | 32% | 53% | $0 | center 75.1, market mean 75.89, lead 1d |
| +6¢ | KXHIGHTNOLA-26NOV30-B57.5 | 57° to 58° | NO | 57¢ | 11% | 37% | $0 | center 56.8, market mean 58.43, lead 1d |
| +6¢ | KXHIGHTLV-26NOV30-B68.5 | 68° to 69° | NO | 51¢ | 18% | 43% | $0 | center 66.48, market mean 68.54, lead 1d |
| +6¢ | KXHIGHTNOLA-26NOV30-B55.5 | 55° to 56° | YES | 8¢ | 35% | 14% | $0 | center 56.8, market mean 58.43, lead 1d |
| +6¢ | KXHIGHAUS-26NOV30-B66.5 | 66° to 67° | NO | 64¢ | 11% | 30% | $0 | center 63.37, market mean 65.18, lead 1d |
| +6¢ | KXHIGHTNOLA-26NOV30-B59.5 | 59° to 60° | NO | 57¢ | 10% | 37% | $0 | center 56.8, market mean 58.43, lead 1d |
| +6¢ | KXHIGHAUS-26NOV29-B66.5 | 66° to 67° | YES | 9¢ | 35% | 15% | $0 | center 65.17, market mean 64.67, lead 0d |
| +6¢ | KXHIGHLAX-26NOV29-B74.5 | 74° to 75° | YES | 9¢ | 35% | 15% | $0 | center 72.68, market mean 72.68, lead 0d |
| +6¢ | KXHIGHPHIL-26NOV29-B57.5 | 57° to 58° | NO | 10¢ | 59% | 84% | $0 | center 57.2, market mean 57.63, lead 0d |
| +6¢ | KXHIGHTBOS-26NOV30-B59.5 | 59° to 60° | NO | 49¢ | 26% | 45% | $0 | center 58.31, market mean 59.58, lead 1d |
| +5¢ | KXHIGHDEN-26NOV29-B52.5 | 52° to 53° | YES | 5¢ | 17% | 10% | $0 | center 49.75, market mean 50.16, lead 0d |
| +5¢ | KXHIGHTOKC-26NOV30-B55.5 | 55° to 56° | YES | 5¢ | 31% | 10% | $0 | center 56.47, market mean 58.27, lead 1d |
