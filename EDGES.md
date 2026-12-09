# Model vs. market

Scanned 2026-12-09 21:37 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +6¢ | KXHIGHNY-26DEC10-B51.5 | 51° to 52° | NO | 49¢ | 35% | 45% | $100 | center 51.29, market mean 51.01, lead 1d |
| +6¢ | KXHIGHLAX-26DEC10-B77.5 | 77° to 78° | NO | 65¢ | 23% | 29% | $100 | center 76.24, market mean 78.63, lead 1d |
| +6¢ | KXHIGHDEN-26DEC10-B52.5 | 52° to 53° | YES | 12¢ | 30% | 17% | $100 | center 53.43, market mean 55.32, lead 1d |
| +5¢ | KXHIGHTSFO-26DEC10-B60.5 | 60° to 61° | YES | 25¢ | 39% | 30% | $100 | center 60.89, market mean 58.42, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +18¢ | KXHIGHTHOU-26DEC09-B57.5 | 57° to 58° | NO | 7¢ | 15% | 75% | $0 | center 60.84, market mean 57.63, lead 0d |
| +11¢ | KXHIGHTPHX-26DEC09-B69.5 | 69° to 70° | NO | 9¢ | 38% | 80% | $0 | center 68.98, market mean 69.36, lead 0d |
| +11¢ | KXHIGHTSFO-26DEC09-B64.5 | 64° to 65° | YES | 3¢ | 26% | 14% | $0 | center 62.54, market mean 60.57, lead 0d |
| +10¢ | KXHIGHTLV-26DEC09-B63.5 | 63° to 64° | NO | 31¢ | 27% | 59% | $0 | center 61.34, market mean 62.96, lead 0d |
| +9¢ | KXHIGHTDAL-26DEC10-B63.5 | 63° to 64° | NO | 31¢ | 30% | 60% | $0 | center 62.9, market mean 63.64, lead 1d |
| +9¢ | KXHIGHTPHX-26DEC10-B74.5 | 74° to 75° | NO | 37¢ | 22% | 54% | $0 | center 74.03, market mean 74.39, lead 1d |
| +9¢ | KXHIGHTSATX-26DEC10-B71.5 | 71° to 72° | NO | 47¢ | 15% | 44% | $0 | center 68.58, market mean 70.68, lead 1d |
| +8¢ | KXHIGHTBOS-26DEC10-B46.5 | 46° to 47° | NO | 34¢ | 30% | 58% | $0 | center 47.54, market mean 46.61, lead 1d |
| +8¢ | KXHIGHAUS-26DEC10-B68.5 | 68° to 69° | NO | 35¢ | 31% | 57% | $0 | center 67.82, market mean 69.04, lead 1d |
| +8¢ | KXHIGHTHOU-26DEC10-B65.5 | 65° to 66° | YES | 2¢ | 33% | 9% | $0 | center 65.99, market mean 68.32, lead 1d |
| +7¢ | KXHIGHMIA-26DEC10-B87.5 | 87° to 88° | NO | 34¢ | 35% | 59% | $0 | center 86.66, market mean 86.91, lead 1d |
| +7¢ | KXHIGHTSATX-26DEC10-B67.5 | 67° to 68° | YES | 2¢ | 33% | 9% | $0 | center 68.58, market mean 70.68, lead 1d |
| +7¢ | KXHIGHDEN-26DEC10-T55 | 56° or above | NO | 47¢ | 17% | 46% | $0 | center 53.43, market mean 55.32, lead 1d |
| +7¢ | KXHIGHTMIN-26DEC10-B40.5 | 40° to 41° | NO | 37¢ | 33% | 56% | $0 | center 40.56, market mean 40.36, lead 1d |
| +7¢ | KXHIGHTATL-26DEC09-B52.5 | 52° to 53° | NO | 44¢ | 10% | 49% | $0 | center 56.32, market mean 53.34, lead 0d |
| +7¢ | KXHIGHTATL-26DEC10-B58.5 | 58° to 59° | NO | 47¢ | 23% | 46% | $0 | center 56.47, market mean 57.82, lead 1d |
| +7¢ | KXHIGHTHOU-26DEC10-B69.5 | 69° to 70° | NO | 59¢ | 11% | 34% | $0 | center 65.99, market mean 68.32, lead 1d |
| +7¢ | KXHIGHLAX-26DEC09-B76.5 | 76° to 77° | NO | 43¢ | 29% | 50% | $0 | center 74.64, market mean 75.56, lead 0d |
| +7¢ | KXHIGHTSEA-26DEC09-B54.5 | 54° to 55° | NO | 22¢ | 45% | 71% | $0 | center 54.52, market mean 54.84, lead 0d |
| +7¢ | KXHIGHTSEA-26DEC10-B55.5 | 55° to 56° | NO | 37¢ | 27% | 56% | $0 | center 54.52, market mean 55.54, lead 1d |
| +6¢ | KXHIGHTHOU-26DEC10-B67.5 | 67° to 68° | NO | 47¢ | 24% | 46% | $0 | center 65.99, market mean 68.32, lead 1d |
| +6¢ | KXHIGHTSATX-26DEC09-B68.5 | 68° to 69° | YES | 3¢ | 32% | 9% | $0 | center 68.28, market mean 66.5, lead 0d |
| +6¢ | KXHIGHAUS-26DEC10-B66.5 | 66° to 67° | YES | 3¢ | 29% | 9% | $0 | center 67.82, market mean 69.04, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC10-B62.5 | 62° to 63° | YES | 3¢ | 29% | 9% | $0 | center 60.89, market mean 58.42, lead 1d |
| +6¢ | KXHIGHCHI-26DEC10-T40 | 39° or below | YES | 2¢ | 27% | 8% | $0 | center 41.0, market mean 42.1, lead 1d |
| +6¢ | KXHIGHCHI-26DEC10-B42.5 | 42° to 43° | NO | 48¢ | 27% | 46% | $0 | center 41.0, market mean 42.1, lead 1d |
| +6¢ | KXHIGHAUS-26DEC09-B67.5 | 67° to 68° | NO | 46¢ | 38% | 48% | $0 | center 67.37, market mean 66.62, lead 0d |
| +6¢ | KXHIGHLAX-26DEC10-B79.5 | 79° to 80° | NO | 60¢ | 15% | 34% | $0 | center 76.24, market mean 78.63, lead 1d |
| +6¢ | KXHIGHTOKC-26DEC10-B58.5 | 58° to 59° | NO | 46¢ | 29% | 48% | $0 | center 57.39, market mean 57.76, lead 1d |
| +6¢ | KXHIGHTLV-26DEC10-T61 | 60° or below | YES | 2¢ | 27% | 8% | $0 | center 61.79, market mean 62.32, lead 1d |
| +6¢ | KXHIGHTHOU-26DEC09-B59.5 | 59° to 60° | YES | 3¢ | 28% | 9% | $0 | center 60.84, market mean 57.63, lead 0d |
| +6¢ | KXHIGHTNOLA-26DEC10-B64.5 | 64° to 65° | NO | 39¢ | 30% | 55% | $0 | center 63.5, market mean 64.92, lead 1d |
| +6¢ | KXHIGHTLV-26DEC09-B61.5 | 61° to 62° | YES | 31¢ | 44% | 37% | $0 | center 61.34, market mean 62.96, lead 0d |
| +6¢ | KXHIGHTSFO-26DEC10-T58 | 57° or below | NO | 68¢ | 4% | 27% | $0 | center 60.89, market mean 58.42, lead 1d |
| +5¢ | KXHIGHTSFO-26DEC09-B60.5 | 60° to 61° | NO | 42¢ | 31% | 53% | $0 | center 62.54, market mean 60.57, lead 0d |
| +5¢ | KXHIGHTSFO-26DEC09-T60 | 59° or below | NO | 81¢ | 6% | 14% | $0 | center 62.54, market mean 60.57, lead 0d |
| +5¢ | KXHIGHLAX-26DEC09-B74.5 | 74° to 75° | NO | 56¢ | 33% | 39% | $0 | center 74.64, market mean 75.56, lead 0d |
| +5¢ | KXHIGHTDAL-26DEC10-B61.5 | 61° to 62° | YES | 13¢ | 27% | 18% | $100 | center 62.9, market mean 63.64, lead 1d |
| +4¢ | KXHIGHTNOLA-26DEC10-B66.5 | 66° to 67° | NO | 75¢ | 14% | 21% | $100 | center 63.5, market mean 64.92, lead 1d |
| +3¢ | KXHIGHTSFO-26DEC10-B58.5 | 58° to 59° | NO | 65¢ | 20% | 32% | $100 | center 60.89, market mean 58.42, lead 1d |
