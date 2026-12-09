# Model vs. market

Scanned 2026-12-09 20:45 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXHIGHTSFO-26DEC10-T58 | 57° or below | NO | 72¢ | 4% | 17% | $100 | center 60.89, market mean 58.55, lead 1d |
| +8¢ | KXHIGHLAX-26DEC10-B79.5 | 79° to 80° | NO | 68¢ | 14% | 24% | $100 | center 76.14, market mean 78.62, lead 1d |
| +7¢ | KXHIGHNY-26DEC10-B51.5 | 51° to 52° | NO | 48¢ | 35% | 45% | $100 | center 51.29, market mean 51.07, lead 1d |
| +6¢ | KXHIGHCHI-26DEC10-B42.5 | 42° to 43° | NO | 55¢ | 27% | 39% | $100 | center 41.0, market mean 42.08, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +17¢ | KXHIGHTMIN-26DEC09-B42.5 | 42° to 43° | NO | 8¢ | 22% | 75% | $0 | center 44.71, market mean 42.73, lead 0d |
| +11¢ | KXHIGHTPHX-26DEC09-B69.5 | 69° to 70° | NO | 12¢ | 36% | 77% | $0 | center 68.98, market mean 69.46, lead 0d |
| +11¢ | KXHIGHDEN-26DEC10-T55 | 56° or above | NO | 33¢ | 17% | 56% | $0 | center 53.43, market mean 55.55, lead 1d |
| +11¢ | KXHIGHTSFO-26DEC09-B64.5 | 64° to 65° | YES | 4¢ | 26% | 15% | $0 | center 62.54, market mean 60.83, lead 0d |
| +10¢ | KXHIGHNY-26DEC09-B50.5 | 50° to 51° | NO | 3¢ | 54% | 87% | $0 | center 51.29, market mean 50.57, lead 0d |
| +10¢ | KXHIGHTATL-26DEC09-B52.5 | 52° to 53° | NO | 23¢ | 14% | 67% | $0 | center 56.32, market mean 52.82, lead 0d |
| +10¢ | KXHIGHTSFO-26DEC09-B60.5 | 60° to 61° | NO | 47¢ | 31% | 43% | $0 | center 62.54, market mean 60.83, lead 0d |
| +10¢ | KXHIGHNY-26DEC09-B52.5 | 52° to 53° | YES | 3¢ | 43% | 13% | $0 | center 51.29, market mean 50.57, lead 0d |
| +9¢ | KXHIGHTDAL-26DEC10-B63.5 | 63° to 64° | NO | 31¢ | 30% | 60% | $0 | center 62.9, market mean 63.69, lead 1d |
| +9¢ | KXHIGHTSEA-26DEC09-B54.5 | 54° to 55° | NO | 35¢ | 45% | 56% | $0 | center 54.52, market mean 55.01, lead 0d |
| +9¢ | KXHIGHTDAL-26DEC09-B66.5 | 66° to 67° | YES | 2¢ | 21% | 11% | $0 | center 64.4, market mean 64.49, lead 0d |
| +9¢ | KXHIGHTHOU-26DEC09-B57.5 | 57° to 58° | NO | 38¢ | 14% | 53% | $0 | center 61.09, market mean 58.25, lead 0d |
| +9¢ | KXHIGHLAX-26DEC09-T77 | 78° or above | YES | 2¢ | 38% | 11% | $0 | center 74.64, market mean 75.75, lead 0d |
| +9¢ | KXHIGHCHI-26DEC09-B45.5 | 45° to 46° | YES | 25¢ | 43% | 34% | $0 | center 46.65, market mean 47.04, lead 0d |
| +8¢ | KXHIGHTLV-26DEC09-T61 | 60° or below | YES | 2¢ | 19% | 10% | $0 | center 61.34, market mean 62.47, lead 0d |
| +8¢ | KXHIGHAUS-26DEC10-B68.5 | 68° to 69° | NO | 34¢ | 30% | 58% | $0 | center 67.62, market mean 69.01, lead 1d |
| +8¢ | KXHIGHTMIN-26DEC10-B40.5 | 40° to 41° | NO | 35¢ | 33% | 57% | $0 | center 40.56, market mean 40.39, lead 1d |
| +8¢ | KXHIGHTBOS-26DEC10-B46.5 | 46° to 47° | NO | 35¢ | 30% | 57% | $0 | center 47.54, market mean 46.6, lead 1d |
| +7¢ | KXHIGHMIA-26DEC10-B87.5 | 87° to 88° | NO | 34¢ | 35% | 59% | $0 | center 86.66, market mean 86.93, lead 1d |
| +7¢ | KXHIGHAUS-26DEC09-B65.5 | 65° to 66° | NO | 35¢ | 25% | 58% | $0 | center 67.37, market mean 66.06, lead 0d |
| +7¢ | KXHIGHTHOU-26DEC10-B65.5 | 65° to 66° | YES | 2¢ | 33% | 9% | $0 | center 65.89, market mean 68.32, lead 1d |
| +7¢ | KXHIGHTPHX-26DEC10-B74.5 | 74° to 75° | NO | 41¢ | 22% | 52% | $0 | center 73.98, market mean 74.45, lead 1d |
| +7¢ | KXHIGHTSATX-26DEC10-B67.5 | 67° to 68° | YES | 2¢ | 33% | 9% | $0 | center 68.58, market mean 70.76, lead 1d |
| +7¢ | KXHIGHTMIN-26DEC09-B44.5 | 44° to 45° | YES | 10¢ | 45% | 17% | $0 | center 44.71, market mean 42.73, lead 0d |
| +7¢ | KXHIGHPHIL-26DEC09-B52.5 | 52° to 53° | NO | 6¢ | 61% | 87% | $0 | center 52.72, market mean 52.47, lead 0d |
| +7¢ | KXHIGHTSATX-26DEC10-B71.5 | 71° to 72° | NO | 46¢ | 15% | 47% | $0 | center 68.58, market mean 70.76, lead 1d |
| +7¢ | KXHIGHTHOU-26DEC10-B69.5 | 69° to 70° | NO | 59¢ | 10% | 34% | $0 | center 65.89, market mean 68.32, lead 1d |
| +7¢ | KXHIGHTPHX-26DEC09-B71.5 | 71° to 72° | YES | 4¢ | 18% | 11% | $0 | center 68.98, market mean 69.46, lead 0d |
| +7¢ | KXHIGHTLV-26DEC09-B63.5 | 63° to 64° | NO | 56¢ | 27% | 37% | $0 | center 61.34, market mean 62.47, lead 0d |
| +7¢ | KXHIGHTHOU-26DEC10-B67.5 | 67° to 68° | NO | 47¢ | 23% | 46% | $0 | center 65.89, market mean 68.32, lead 1d |
| +7¢ | KXHIGHTSEA-26DEC09-B52.5 | 52° to 53° | YES | 4¢ | 18% | 11% | $0 | center 54.52, market mean 55.01, lead 0d |
| +6¢ | KXHIGHCHI-26DEC09-B47.5 | 47° to 48° | NO | 33¢ | 51% | 61% | $0 | center 46.65, market mean 47.04, lead 0d |
| +6¢ | KXHIGHTHOU-26DEC09-B61.5 | 61° to 62° | YES | 2¢ | 29% | 8% | $0 | center 61.09, market mean 58.25, lead 0d |
| +6¢ | KXHIGHDEN-26DEC09-B49.5 | 49° to 50° | YES | 3¢ | 29% | 9% | $0 | center 46.53, market mean 47.51, lead 0d |
| +6¢ | KXHIGHTSFO-26DEC10-B62.5 | 62° to 63° | YES | 3¢ | 29% | 9% | $0 | center 60.89, market mean 58.55, lead 1d |
| +6¢ | KXHIGHAUS-26DEC10-B66.5 | 66° to 67° | YES | 5¢ | 30% | 11% | $0 | center 67.62, market mean 69.01, lead 1d |
| +6¢ | KXHIGHCHI-26DEC10-T40 | 39° or below | YES | 2¢ | 27% | 8% | $0 | center 41.0, market mean 42.08, lead 1d |
| +6¢ | KXHIGHTLV-26DEC10-T61 | 60° or below | YES | 2¢ | 27% | 8% | $0 | center 61.79, market mean 62.35, lead 1d |
| +6¢ | KXHIGHDEN-26DEC10-B52.5 | 52° to 53° | YES | 5¢ | 30% | 11% | $0 | center 53.43, market mean 55.55, lead 1d |
| +6¢ | KXHIGHTPHX-26DEC09-B67.5 | 67° to 68° | YES | 5¢ | 31% | 11% | $0 | center 68.98, market mean 69.46, lead 0d |
