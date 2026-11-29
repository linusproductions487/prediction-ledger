# Model vs. market

Scanned 2026-11-29 21:38 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXHIGHAUS-26NOV30-B66.5 | 66° to 67° | NO | 67¢ | 11% | 23% | $100 | center 63.47, market mean 65.16, lead 1d |
| +7¢ | KXHIGHNY-26NOV30-B59.5 | 59° to 60° | NO | 46¢ | 35% | 47% | $100 | center 59.81, market mean 59.63, lead 1d |
| +5¢ | KXHIGHTPHX-26NOV30-B76.5 | 76° to 77° | NO | 51¢ | 32% | 44% | $100 | center 75.1, market mean 75.82, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +17¢ | KXAAAGASD-26NOV30-3.5050 | Above 3.5050 | NO | 3¢ | 27% | 80% | $0 |  |
| +16¢ | KXHIGHTNOLA-26NOV29-B75.5 | 75° to 76° | NO | 5¢ | 23% | 78% | $0 | center 75.2, market mean 75.54, lead 0d |
| +15¢ | KXHIGHLAX-26NOV29-B72.5 | 72° to 73° | NO | 2¢ | 35% | 83% | $0 | center 72.68, market mean 72.53, lead 0d |
| +13¢ | KXHIGHTPHX-26NOV29-B77.5 | 77° to 78° | NO | 8¢ | 35% | 79% | $0 | center 77.55, market mean 77.73, lead 0d |
| +11¢ | KXHIGHDEN-26NOV29-B50.5 | 50° to 51° | NO | 5¢ | 51% | 84% | $0 | center 50.3, market mean 50.47, lead 0d |
| +10¢ | KXHIGHTSEA-26NOV29-B49.5 | 49° to 50° | NO | 9¢ | 45% | 81% | $0 | center 49.35, market mean 49.64, lead 0d |
| +10¢ | KXHIGHTATL-26NOV29-T63 | 62° or below | NO | 5¢ | 50% | 85% | $0 | center 62.51, market mean 61.67, lead 0d |
| +10¢ | KXHIGHAUS-26NOV30-B62.5 | 62° to 63° | YES | 3¢ | 43% | 13% | $0 | center 63.47, market mean 65.16, lead 1d |
| +9¢ | KXHIGHTLV-26NOV29-T64 | 63° or below | NO | 34¢ | 21% | 57% | $0 | center 65.03, market mean 63.21, lead 0d |
| +8¢ | KXHIGHTSEA-26NOV29-B51.5 | 51° to 52° | YES | 8¢ | 27% | 17% | $0 | center 49.35, market mean 49.64, lead 0d |
| +8¢ | KXHIGHTNOLA-26NOV30-B57.5 | 57° to 58° | NO | 56¢ | 11% | 36% | $0 | center 56.8, market mean 58.44, lead 1d |
| +8¢ | KXHIGHTATL-26NOV29-B63.5 | 63° to 64° | YES | 2¢ | 34% | 10% | $0 | center 62.51, market mean 61.67, lead 0d |
| +8¢ | KXHIGHAUS-26NOV30-B64.5 | 64° to 65° | NO | 37¢ | 31% | 55% | $0 | center 63.47, market mean 65.16, lead 1d |
| +8¢ | KXHIGHTDC-26NOV30-B62.5 | 62° to 63° | NO | 43¢ | 26% | 50% | $0 | center 61.13, market mean 62.09, lead 1d |
| +7¢ | KXHIGHTOKC-26NOV29-B51.5 | 51° to 52° | NO | 9¢ | 57% | 84% | $0 | center 52.12, market mean 51.66, lead 0d |
| +7¢ | KXHIGHTMIN-26NOV30-B38.5 | 38° to 39° | NO | 41¢ | 29% | 52% | $0 | center 39.67, market mean 38.85, lead 1d |
| +7¢ | KXHIGHMIA-26NOV30-B85.5 | 85° to 86° | NO | 53¢ | 15% | 40% | $0 | center 82.69, market mean 84.74, lead 1d |
| +6¢ | KXHIGHTPHX-26NOV29-B79.5 | 79° to 80° | YES | 10¢ | 25% | 16% | $0 | center 77.55, market mean 77.73, lead 0d |
| +6¢ | KXHIGHTNOLA-26NOV30-B59.5 | 59° to 60° | NO | 56¢ | 10% | 37% | $0 | center 56.8, market mean 58.44, lead 1d |
| +6¢ | KXHIGHTOKC-26NOV29-B53.5 | 53° to 54° | YES | 8¢ | 36% | 14% | $0 | center 52.12, market mean 51.66, lead 0d |
| +6¢ | KXHIGHTBOS-26NOV30-B59.5 | 59° to 60° | NO | 47¢ | 26% | 47% | $0 | center 58.31, market mean 59.45, lead 1d |
| +6¢ | KXHIGHTOKC-26NOV30-B55.5 | 55° to 56° | YES | 5¢ | 31% | 11% | $0 | center 56.47, market mean 58.19, lead 1d |
| +6¢ | KXHIGHTOKC-26NOV30-B57.5 | 57° to 58° | NO | 44¢ | 31% | 50% | $0 | center 56.47, market mean 58.19, lead 1d |
| +6¢ | KXHIGHTNOLA-26NOV30-B55.5 | 55° to 56° | YES | 8¢ | 35% | 14% | $0 | center 56.8, market mean 58.44, lead 1d |
| +6¢ | KXHIGHTSEA-26NOV30-B53.5 | 53° to 54° | NO | 50¢ | 23% | 44% | $0 | center 52.4, market mean 52.85, lead 1d |
| +6¢ | KXHIGHMIA-26NOV30-B81.5 | 81° to 82° | YES | 6¢ | 32% | 11% | $0 | center 82.69, market mean 84.74, lead 1d |
| +6¢ | KXHIGHTNOLA-26NOV29-B77.5 | 77° to 78° | YES | 6¢ | 19% | 11% | $0 | center 75.2, market mean 75.54, lead 0d |
| +5¢ | KXHIGHTDAL-26NOV30-B62.5 | 62° to 63° | NO | 40¢ | 31% | 55% | $0 | center 61.02, market mean 61.97, lead 1d |
| +5¢ | KXHIGHTATL-26NOV30-B58.5 | 58° to 59° | NO | 54¢ | 21% | 41% | $0 | center 56.26, market mean 58.08, lead 1d |
| +5¢ | KXHIGHTLV-26NOV30-B68.5 | 68° to 69° | NO | 53¢ | 18% | 42% | $0 | center 66.58, market mean 68.65, lead 1d |
| +5¢ | KXHIGHCHI-26NOV30-B39.5 | 39° to 40° | YES | 13¢ | 27% | 18% | $100 | center 41.28, market mean 41.98, lead 1d |
| +4¢ | KXHIGHTSATX-26NOV30-B65.5 | 65° to 66° | NO | 63¢ | 22% | 33% | $100 | center 63.52, market mean 64.34, lead 1d |
| +4¢ | KXHIGHTOKC-26NOV30-B59.5 | 59° to 60° | NO | 70¢ | 15% | 26% | $100 | center 56.47, market mean 58.19, lead 1d |
| +4¢ | KXHIGHTBOS-26NOV30-T57 | 56° or below | YES | 9¢ | 24% | 13% | $100 | center 58.31, market mean 59.45, lead 1d |
| +4¢ | KXHIGHCHI-26NOV30-B41.5 | 41° to 42° | NO | 47¢ | 40% | 49% | $100 | center 41.28, market mean 41.98, lead 1d |
| +3¢ | KXHIGHLAX-26NOV30-B69.5 | 69° to 70° | NO | 51¢ | 38% | 46% | $100 | center 68.93, market mean 68.99, lead 1d |
| +2¢ | KXHIGHTOKC-26NOV30-T55 | 54° or below | YES | 8¢ | 20% | 11% | $100 | center 56.47, market mean 58.19, lead 1d |
| +2¢ | KXHIGHTNOLA-26NOV30-T55 | 54° or below | YES | 11¢ | 25% | 13% | $100 | center 56.8, market mean 58.44, lead 1d |
| +2¢ | KXHIGHTATL-26NOV30-B54.5 | 54° to 55° | YES | 11¢ | 24% | 13% | $100 | center 56.26, market mean 58.08, lead 1d |
| +1¢ | KXHIGHTSATX-26NOV30-B61.5 | 61° to 62° | YES | 12¢ | 25% | 13% | $100 | center 63.52, market mean 64.34, lead 1d |
