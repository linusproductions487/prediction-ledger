# Model vs. market

Scanned 2026-12-17 12:54 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXAAAGASW-26DEC21-3.3200 | Above 3.3200 | NO | 12¢ | 67% | 78% | $100 |  |
| +8¢ | KXAAAGASW-26DEC21-3.3600 | Above 3.3600 | YES | 14¢ | 30% | 22% | $100 |  |
| +6¢ | KXAAAGASW-26DEC21-3.3800 | Above 3.3800 | YES | 4¢ | 16% | 10% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXHIGHTBOS-26DEC17-B40.5 | 40° to 41° | YES | 2¢ | 25% | 13% | $0 | center 42.69, market mean 43.06, lead 0d |
| +10¢ | KXHIGHTDAL-26DEC17-B55.5 | 55° to 56° | YES | 11¢ | 34% | 21% | $0 | center 56.69, market mean 57.6, lead 0d |
| +10¢ | KXHIGHTNOLA-26DEC17-B65.5 | 65° to 66° | NO | 37¢ | 19% | 53% | $0 | center 63.65, market mean 64.97, lead 0d |
| +10¢ | KXHIGHTHOU-26DEC17-B61.5 | 61° to 62° | YES | 7¢ | 26% | 16% | $0 | center 63.5, market mean 64.08, lead 0d |
| +9¢ | KXHIGHTSATX-26DEC17-B63.5 | 63° to 64° | NO | 26¢ | 37% | 65% | $0 | center 62.77, market mean 63.65, lead 0d |
| +9¢ | KXHIGHTDAL-26DEC17-B57.5 | 57° to 58° | NO | 29¢ | 34% | 62% | $0 | center 56.69, market mean 57.6, lead 0d |
| +9¢ | KXHIGHTLV-26DEC17-B59.5 | 59° to 60° | NO | 29¢ | 34% | 62% | $0 | center 58.45, market mean 59.1, lead 0d |
| +9¢ | KXHIGHTSATX-26DEC17-B61.5 | 61° to 62° | YES | 12¢ | 32% | 21% | $0 | center 62.77, market mean 63.65, lead 0d |
| +8¢ | KXHIGHTPHX-26DEC17-B73.5 | 73° to 74° | NO | 50¢ | 15% | 42% | $0 | center 72.7, market mean 72.55, lead 0d |
| +8¢ | KXHIGHMIA-26DEC17-B74.5 | 74° to 75° | NO | 26¢ | 41% | 66% | $0 | center 75.12, market mean 74.99, lead 0d |
| +8¢ | KXHIGHTPHX-26DEC17-B71.5 | 71° to 72° | NO | 53¢ | 12% | 39% | $0 | center 72.7, market mean 72.55, lead 0d |
| +8¢ | KXHIGHNY-26DEC17-B43.5 | 43° to 44° | NO | 30¢ | 38% | 62% | $0 | center 43.57, market mean 43.83, lead 0d |
| +8¢ | KXHIGHTSFO-26DEC17-B61.5 | 61° to 62° | YES | 7¢ | 23% | 15% | $0 | center 58.74, market mean 58.33, lead 0d |
| +8¢ | KXHIGHAUS-26DEC17-B61.5 | 61° to 62° | NO | 30¢ | 39% | 63% | $0 | center 61.4, market mean 61.76, lead 0d |
| +7¢ | KXHIGHAUS-26DEC17-B59.5 | 59° to 60° | YES | 11¢ | 26% | 18% | $0 | center 61.4, market mean 61.76, lead 0d |
| +7¢ | KXHIGHTPHX-26DEC17-B75.5 | 75° to 76° | YES | 4¢ | 19% | 11% | $0 | center 72.7, market mean 72.55, lead 0d |
| +7¢ | KXHIGHNY-26DEC17-B41.5 | 41° to 42° | YES | 10¢ | 25% | 17% | $0 | center 43.57, market mean 43.83, lead 0d |
| +7¢ | KXHIGHLAX-26DEC17-B74.5 | 74° to 75° | NO | 32¢ | 37% | 61% | $0 | center 75.14, market mean 74.75, lead 0d |
| +7¢ | KXHIGHTHOU-26DEC17-B63.5 | 63° to 64° | NO | 46¢ | 39% | 47% | $0 | center 63.5, market mean 64.08, lead 0d |
| +7¢ | KXHIGHTSFO-26DEC17-B59.5 | 59° to 60° | NO | 66¢ | 19% | 27% | $0 | center 58.74, market mean 58.33, lead 0d |
| +7¢ | KXHIGHCHI-26DEC17-B36.5 | 36° to 37° | NO | 48¢ | 38% | 45% | $0 | center 35.72, market mean 35.82, lead 0d |
| +7¢ | KXHIGHTDC-26DEC17-B48.5 | 48° to 49° | YES | 10¢ | 25% | 17% | $0 | center 46.55, market mean 46.33, lead 0d |
| +7¢ | KXHIGHTBOS-26DEC17-B42.5 | 42° to 43° | NO | 33¢ | 38% | 60% | $0 | center 42.69, market mean 43.06, lead 0d |
| +7¢ | KXHIGHTSFO-26DEC17-B57.5 | 57° to 58° | NO | 50¢ | 36% | 43% | $0 | center 58.74, market mean 58.33, lead 0d |
| +6¢ | KXHIGHTDC-26DEC17-B46.5 | 46° to 47° | NO | 28¢ | 38% | 65% | $0 | center 46.55, market mean 46.33, lead 0d |
| +6¢ | KXHIGHMIA-26DEC17-B76.5 | 76° to 77° | YES | 20¢ | 34% | 26% | $0 | center 75.12, market mean 74.99, lead 0d |
| +6¢ | KXHIGHTHOU-26DEC17-B65.5 | 65° to 66° | NO | 65¢ | 21% | 29% | $0 | center 63.5, market mean 64.08, lead 0d |
| +6¢ | KXHIGHTNOLA-26DEC17-B61.5 | 61° to 62° | YES | 3¢ | 29% | 9% | $0 | center 63.65, market mean 64.97, lead 0d |
| +6¢ | KXHIGHTMIN-26DEC17-B34.5 | 34° to 35° | NO | 46¢ | 41% | 48% | $0 | center 34.86, market mean 34.87, lead 0d |
| +6¢ | KXHIGHTSEA-26DEC17-B49.5 | 49° to 50° | NO | 37¢ | 37% | 57% | $0 | center 49.93, market mean 49.89, lead 0d |
| +6¢ | KXHIGHPHIL-26DEC17-B45.5 | 45° to 46° | NO | 44¢ | 30% | 50% | $0 | center 44.05, market mean 44.77, lead 0d |
| +5¢ | KXHIGHTOKC-26DEC17-B55.5 | 55° to 56° | YES | 2¢ | 13% | 7% | $0 | center 52.46, market mean 52.24, lead 0d |
| +5¢ | KXHIGHTPHX-26DEC17-B69.5 | 69° to 70° | YES | 3¢ | 14% | 8% | $0 | center 72.7, market mean 72.55, lead 0d |
| +5¢ | KXHIGHCHI-26DEC17-B38.5 | 38° to 39° | YES | 6¢ | 17% | 11% | $0 | center 35.72, market mean 35.82, lead 0d |
