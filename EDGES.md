# Model vs. market

Scanned 2027-01-01 06:43 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +9¢ | KXHIGHDEN-27JAN01-B59.5 | 59° to 60° | NO | 71¢ | 10% | 20% | $100 | center 60.45, market mean 60.94, lead 1d |
| +8¢ | KXAAAGASM-27JAN31-3.50 | Above $3.50 | NO | 68¢ | 16% | 24% | $100 |  |
| +8¢ | KXAAAGASM-27JAN31-3.60 | Above $3.60 | NO | 79¢ | 5% | 13% | $100 |  |
| +7¢ | KXAAAGASM-27JAN31-3.40 | Above $3.40 | NO | 51¢ | 35% | 42% | $100 |  |
| +6¢ | KXHIGHDEN-27JAN01-T57 | 56° or below | YES | 9¢ | 26% | 15% | $100 | center 60.45, market mean 60.94, lead 1d |
| +6¢ | KXHIGHTSEA-27JAN01-B49.5 | 49° to 50° | NO | 68¢ | 18% | 26% | $100 | center 46.83, market mean 47.81, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXHIGHTMIN-27JAN01-T36 | 35° or below | NO | 9¢ | 41% | 79% | $0 | center 35.97, market mean 34.9, lead 0d |
| +11¢ | KXHIGHTDC-27JAN01-B51.5 | 51° to 52° | YES | 4¢ | 27% | 15% | $0 | center 49.68, market mean 49.02, lead 0d |
| +11¢ | KXHIGHTBOS-27JAN01-B41.5 | 41° to 42° | NO | 38¢ | 39% | 51% | $0 | center 42.36, market mean 41.62, lead 0d |
| +11¢ | KXHIGHTDAL-27JAN01-B79.5 | 79° to 80° | YES | 2¢ | 25% | 13% | $0 | center 77.48, market mean 75.94, lead 0d |
| +10¢ | KXHIGHCHI-27JAN01-B45.5 | 45° to 46° | NO | 48¢ | 32% | 42% | $0 | center 44.32, market mean 44.72, lead 0d |
| +9¢ | KXHIGHTHOU-27JAN01-B74.5 | 74° to 75° | YES | 5¢ | 24% | 14% | $0 | center 76.36, market mean 77.62, lead 0d |
| +9¢ | KXHIGHLAX-27JAN01-B63.5 | 63° to 64° | NO | 29¢ | 30% | 62% | $0 | center 63.61, market mean 63.87, lead 1d |
| +9¢ | KXHIGHNY-27JAN01-B44.5 | 44° to 45° | NO | 32¢ | 30% | 59% | $0 | center 43.75, market mean 44.17, lead 0d |
| +9¢ | KXHIGHPHIL-27JAN01-B49.5 | 49° to 50° | YES | 4¢ | 22% | 13% | $0 | center 47.28, market mean 47.02, lead 0d |
| +9¢ | KXHIGHTDAL-27JAN01-B75.5 | 75° to 76° | NO | 57¢ | 24% | 34% | $0 | center 77.48, market mean 75.94, lead 0d |
| +8¢ | KXHIGHTPHX-27JAN01-B76.5 | 76° to 77° | NO | 35¢ | 29% | 56% | $0 | center 74.84, market mean 76.27, lead 1d |
| +8¢ | KXHIGHMIA-27JAN01-B74.5 | 74° to 75° | NO | 31¢ | 34% | 61% | $0 | center 73.5, market mean 74.82, lead 0d |
| +8¢ | KXHIGHTATL-27JAN01-B54.5 | 54° to 55° | YES | 7¢ | 24% | 15% | $0 | center 56.45, market mean 57.33, lead 0d |
| +8¢ | KXHIGHTOKC-27JAN01-T65 | 64° or below | NO | 48¢ | 34% | 44% | $0 | center 65.55, market mean 65.23, lead 0d |
| +7¢ | KXHIGHCHI-27JAN01-T43 | 42° or below | YES | 3¢ | 18% | 10% | $0 | center 44.32, market mean 44.72, lead 0d |
| +7¢ | KXHIGHTMIN-27JAN01-B36.5 | 36° to 37° | YES | 6¢ | 37% | 13% | $0 | center 35.97, market mean 34.9, lead 0d |
| +7¢ | KXHIGHPHIL-27JAN01-B47.5 | 47° to 48° | NO | 32¢ | 38% | 61% | $0 | center 47.28, market mean 47.02, lead 0d |
| +7¢ | KXAAAGASW-27JAN04-3.3200 | Above 3.3200 | NO | 2¢ | 68% | 91% | $0 |  |
| +7¢ | KXHIGHTMIN-27JAN01-B38.5 | 38° to 39° | YES | 5¢ | 19% | 12% | $0 | center 35.97, market mean 34.9, lead 0d |
| +7¢ | KXHIGHTATL-27JAN01-B58.5 | 58° to 59° | NO | 61¢ | 24% | 32% | $0 | center 56.45, market mean 57.33, lead 0d |
| +7¢ | KXAAAGASW-27JAN04-3.3300 | Above 3.3300 | NO | 13¢ | 58% | 80% | $0 |  |
| +6¢ | KXHIGHMIA-27JAN01-B72.5 | 72° to 73° | YES | 8¢ | 34% | 14% | $0 | center 73.5, market mean 74.82, lead 0d |
| +5¢ | KXHIGHTHOU-27JAN01-B78.5 | 78° to 79° | NO | 53¢ | 22% | 42% | $0 | center 76.36, market mean 77.62, lead 0d |
| +5¢ | KXHIGHAUS-27JAN01-B78.5 | 78° to 79° | NO | 54¢ | 20% | 41% | $0 | center 79.66, market mean 78.1, lead 0d |
| +5¢ | KXHIGHTDC-27JAN01-B49.5 | 49° to 50° | NO | 34¢ | 38% | 61% | $0 | center 49.68, market mean 49.02, lead 0d |
| +5¢ | KXHIGHAUS-27JAN01-B76.5 | 76° to 77° | NO | 74¢ | 15% | 21% | $0 | center 79.66, market mean 78.1, lead 0d |
| +5¢ | KXAAAGASW-27JAN04-3.3700 | Above 3.3700 | YES | 6¢ | 17% | 11% | $100 |  |
| +3¢ | KXHIGHLAX-27JAN01-B61.5 | 61° to 62° | YES | 11¢ | 23% | 14% | $100 | center 63.61, market mean 63.87, lead 1d |
| +3¢ | KXHIGHTSFO-27JAN01-B53.5 | 53° to 54° | NO | 53¢ | 35% | 44% | $100 | center 52.95, market mean 53.7, lead 1d |
| +2¢ | KXHIGHTSEA-27JAN01-B47.5 | 47° to 48° | NO | 59¢ | 30% | 39% | $100 | center 46.83, market mean 47.81, lead 1d |
| +2¢ | KXHIGHTSFO-27JAN01-T51 | 50° or below | YES | 6¢ | 15% | 8% | $100 | center 52.95, market mean 53.7, lead 1d |
| +2¢ | KXHIGHDEN-27JAN01-T64 | 65° or above | YES | 12¢ | 24% | 14% | $100 | center 60.45, market mean 60.94, lead 1d |
| +1¢ | KXHIGHTSEA-27JAN01-B45.5 | 45° to 46° | YES | 21¢ | 28% | 22% | $100 | center 46.83, market mean 47.81, lead 1d |
| -1¢ | KXHIGHTSEA-27JAN01-B43.5 | 43° to 44° | YES | 8¢ | 13% | 7% | $100 | center 46.83, market mean 47.81, lead 1d |
| -1¢ | KXHIGHTLV-27JAN01-B57.5 | 57° to 58° | YES | 14¢ | 23% | 13% | $100 | center 60.16, market mean 61.37, lead 1d |
