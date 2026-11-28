# Model vs. market

Scanned 2026-11-28 19:56 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +6¢ | KXHIGHPHIL-26NOV29-B57.5 | 57° to 58° | NO | 59¢ | 24% | 35% | $100 | center 55.46, market mean 58.16, lead 1d |
| +5¢ | KXHIGHTBOS-26NOV29-B53.5 | 53° to 54° | YES | 13¢ | 30% | 18% | $100 | center 54.4, market mean 56.41, lead 1d |
| +5¢ | KXHIGHCHI-26NOV29-B46.5 | 46° to 47° | NO | 40¢ | 45% | 55% | $100 | center 46.05, market mean 46.59, lead 1d |
| +5¢ | KXAAAGASD-26NOV29-3.5200 | Above 3.5200 | NO | 84¢ | 6% | 11% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +13¢ | KXHIGHMIA-26NOV28-B73.5 | 73° to 74° | NO | 4¢ | 41% | 83% | $0 | center 73.0, market mean 73.56, lead 0d |
| +12¢ | KXAAAGASD-26NOV29-3.5150 | Above 3.5150 | NO | 8¢ | 37% | 80% | $0 |  |
| +11¢ | KXHIGHMIA-26NOV28-B75.5 | 75° to 76° | YES | 3¢ | 26% | 14% | $0 | center 73.0, market mean 73.56, lead 0d |
| +10¢ | KXHIGHNY-26NOV28-B52.5 | 52° to 53° | NO | 18¢ | 39% | 72% | $0 | center 51.1, market mean 52.26, lead 0d |
| +10¢ | KXHIGHTMIN-26NOV29-B40.5 | 40° to 41° | NO | 43¢ | 14% | 47% | $0 | center 37.61, market mean 40.02, lead 1d |
| +10¢ | KXHIGHTATL-26NOV28-T63 | 64° or above | YES | 4¢ | 49% | 14% | $0 | center 62.6, market mean 62.45, lead 0d |
| +10¢ | KXHIGHTBOS-26NOV28-T51 | 50° or below | NO | 10¢ | 43% | 80% | $0 | center 50.4, market mean 49.77, lead 0d |
| +10¢ | KXHIGHTATL-26NOV28-B62.5 | 62° to 63° | NO | 5¢ | 51% | 85% | $0 | center 62.6, market mean 62.45, lead 0d |
| +10¢ | KXHIGHTHOU-26NOV28-B77.5 | 77° to 78° | NO | 4¢ | 53% | 86% | $0 | center 76.11, market mean 77.45, lead 0d |
| +10¢ | KXHIGHTHOU-26NOV28-T78 | 79° or above | YES | 4¢ | 47% | 14% | $0 | center 76.11, market mean 77.45, lead 0d |
| +10¢ | KXHIGHLAX-26NOV28-B77.5 | 77° to 78° | YES | 2¢ | 22% | 12% | $0 | center 75.14, market mean 73.07, lead 0d |
| +10¢ | KXHIGHNY-26NOV28-T52 | 51° or below | YES | 18¢ | 59% | 28% | $0 | center 51.1, market mean 52.26, lead 0d |
| +10¢ | KXHIGHNY-26NOV29-B57.5 | 57° to 58° | NO | 49¢ | 12% | 42% | $0 | center 54.09, market mean 56.47, lead 1d |
| +9¢ | KXHIGHTLV-26NOV28-B71.5 | 71° to 72° | YES | 5¢ | 24% | 14% | $0 | center 69.52, market mean 68.64, lead 0d |
| +9¢ | KXHIGHLAX-26NOV28-B75.5 | 75° to 76° | YES | 9¢ | 28% | 18% | $0 | center 75.14, market mean 73.07, lead 0d |
| +8¢ | KXHIGHTOKC-26NOV29-B53.5 | 53° to 54° | NO | 41¢ | 19% | 50% | $0 | center 52.03, market mean 53.62, lead 1d |
| +8¢ | KXHIGHTBOS-26NOV28-B51.5 | 51° to 52° | YES | 8¢ | 45% | 16% | $0 | center 50.4, market mean 49.77, lead 0d |
| +8¢ | KXHIGHPHIL-26NOV29-B59.5 | 59° to 60° | NO | 59¢ | 7% | 33% | $0 | center 55.46, market mean 58.16, lead 1d |
| +8¢ | KXHIGHTSEA-26NOV29-B49.5 | 49° to 50° | NO | 43¢ | 24% | 49% | $0 | center 49.48, market mean 49.79, lead 1d |
| +8¢ | KXHIGHTNOLA-26NOV29-T71 | 70° or below | YES | 7¢ | 40% | 15% | $0 | center 72.17, market mean 73.73, lead 1d |
| +8¢ | KXHIGHTDC-26NOV28-B60.5 | 60° to 61° | NO | 9¢ | 53% | 83% | $0 | center 61.0, market mean 60.6, lead 0d |
| +7¢ | KXHIGHLAX-26NOV28-T73 | 72° or below | NO | 66¢ | 16% | 27% | $0 | center 75.14, market mean 73.07, lead 0d |
| +7¢ | KXHIGHAUS-26NOV29-B62.5 | 62° to 63° | YES | 5¢ | 33% | 12% | $0 | center 64.19, market mean 65.37, lead 1d |
| +7¢ | KXHIGHTSEA-26NOV28-B48.5 | 48° to 49° | NO | 47¢ | 35% | 46% | $0 | center 49.48, market mean 49.24, lead 0d |
| +7¢ | KXHIGHTHOU-26NOV29-B71.5 | 71° to 72° | NO | 53¢ | 18% | 40% | $0 | center 68.66, market mean 70.49, lead 1d |
| +7¢ | KXHIGHTSFO-26NOV28-B64.5 | 64° to 65° | NO | 48¢ | 17% | 45% | $0 | center 65.38, market mean 64.42, lead 0d |
| +6¢ | KXHIGHNY-26NOV29-B53.5 | 53° to 54° | YES | 7¢ | 34% | 13% | $0 | center 54.09, market mean 56.47, lead 1d |
| +6¢ | KXHIGHTSATX-26NOV28-B70.5 | 70° to 71° | YES | 2¢ | 15% | 8% | $0 | center 72.94, market mean 73.36, lead 0d |
| +6¢ | KXHIGHTBOS-26NOV29-B57.5 | 57° to 58° | NO | 53¢ | 15% | 41% | $0 | center 54.4, market mean 56.41, lead 1d |
| +6¢ | KXHIGHTNOLA-26NOV29-B73.5 | 73° to 74° | NO | 61¢ | 13% | 33% | $0 | center 72.17, market mean 73.73, lead 1d |
| +6¢ | KXHIGHTMIN-26NOV29-B36.5 | 36° to 37° | YES | 5¢ | 34% | 11% | $0 | center 37.61, market mean 40.02, lead 1d |
| +6¢ | KXHIGHPHIL-26NOV29-B55.5 | 55° to 56° | YES | 9¢ | 34% | 15% | $0 | center 55.46, market mean 58.16, lead 1d |
| +6¢ | KXHIGHTDC-26NOV28-B62.5 | 62° to 63° | YES | 9¢ | 39% | 15% | $0 | center 61.0, market mean 60.6, lead 0d |
| +6¢ | KXHIGHLAX-26NOV29-B72.5 | 72° to 73° | NO | 44¢ | 31% | 50% | $0 | center 72.98, market mean 72.06, lead 1d |
| +6¢ | KXHIGHTDAL-26NOV29-T61 | 60° or below | YES | 5¢ | 34% | 11% | $0 | center 62.18, market mean 64.26, lead 1d |
| +6¢ | KXHIGHTPHX-26NOV28-B73.5 | 73° to 74° | YES | 7¢ | 19% | 13% | $0 | center 76.06, market mean 75.89, lead 0d |
| +6¢ | KXHIGHLAX-26NOV28-B73.5 | 73° to 74° | NO | 47¢ | 22% | 48% | $0 | center 75.14, market mean 73.07, lead 0d |
| +5¢ | KXHIGHTPHX-26NOV28-B75.5 | 75° to 76° | NO | 34¢ | 36% | 61% | $0 | center 76.06, market mean 75.89, lead 0d |
| +5¢ | KXHIGHTPHX-26NOV29-B77.5 | 77° to 78° | NO | 57¢ | 27% | 38% | $100 | center 78.71, market mean 78.58, lead 1d |
| +5¢ | KXHIGHNY-26NOV29-T53 | 52° or below | YES | 8¢ | 24% | 13% | $100 | center 54.09, market mean 56.47, lead 1d |
