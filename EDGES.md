# Model vs. market

Scanned 2026-12-19 05:00 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +8¢ | KXHIGHTSFO-26DEC19-T60 | 59° or below | NO | 62¢ | 18% | 30% | $100 | center 62.39, market mean 60.2, lead 1d |
| +8¢ | KXHIGHTMIN-26DEC19-T45 | 46° or above | NO | 75¢ | 9% | 17% | $100 | center 42.74, market mean 44.19, lead 1d |
| +6¢ | KXHIGHTOKC-26DEC19-B55.5 | 55° to 56° | YES | 7¢ | 24% | 13% | $100 | center 57.48, market mean 58.95, lead 1d |
| +6¢ | KXHIGHTPHX-26DEC19-B72.5 | 72° to 73° | NO | 59¢ | 26% | 35% | $100 | center 72.72, market mean 73.69, lead 1d |
| +5¢ | KXHIGHCHI-26DEC19-T38 | 37° or below | YES | 6¢ | 21% | 11% | $100 | center 39.2, market mean 40.33, lead 1d |
| +5¢ | KXHIGHTMIN-26DEC19-B44.5 | 44° to 45° | NO | 58¢ | 27% | 37% | $100 | center 42.74, market mean 44.19, lead 1d |
| +5¢ | KXAAAGASM-26DEC31-3.20 | Above 3.20 | NO | 2¢ | 87% | 93% | $100 |  |
| +5¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 28¢ | 61% | 67% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXHIGHTOKC-26DEC19-B59.5 | 59° to 60° | NO | 33¢ | 24% | 57% | $0 | center 57.48, market mean 58.95, lead 1d |
| +9¢ | KXHIGHTSEA-26DEC19-B44.5 | 44° to 45° | NO | 29¢ | 31% | 62% | $0 | center 44.55, market mean 44.51, lead 1d |
| +9¢ | KXHIGHTLV-26DEC19-B64.5 | 64° to 65° | NO | 30¢ | 33% | 61% | $0 | center 64.86, market mean 64.91, lead 1d |
| +9¢ | KXHIGHTDC-26DEC19-B43.5 | 43° to 44° | NO | 43¢ | 38% | 48% | $0 | center 43.91, market mean 43.06, lead 0d |
| +9¢ | KXHIGHPHIL-26DEC19-B44.5 | 44° to 45° | YES | 3¢ | 21% | 12% | $0 | center 42.15, market mean 41.88, lead 0d |
| +8¢ | KXAAAGASW-26DEC21-3.3500 | Above 3.3500 | YES | 5¢ | 40% | 14% | $0 |  |
| +8¢ | KXHIGHNY-26DEC19-B40.5 | 40° to 41° | NO | 33¢ | 34% | 59% | $0 | center 41.47, market mean 41.13, lead 0d |
| +8¢ | KXHIGHTBOS-26DEC19-B40.5 | 40° to 41° | NO | 31¢ | 37% | 61% | $0 | center 41.03, market mean 40.95, lead 0d |
| +7¢ | KXHIGHTATL-26DEC19-B49.5 | 49° to 50° | NO | 48¢ | 21% | 45% | $0 | center 47.37, market mean 48.75, lead 0d |
| +7¢ | KXHIGHTPHX-26DEC19-B74.5 | 74° to 75° | NO | 48¢ | 21% | 45% | $0 | center 72.72, market mean 73.69, lead 1d |
| +7¢ | KXHIGHTDAL-26DEC19-B61.5 | 61° to 62° | NO | 40¢ | 32% | 53% | $0 | center 61.38, market mean 61.92, lead 1d |
| +6¢ | KXHIGHNY-26DEC19-T40 | 39° or below | YES | 3¢ | 16% | 9% | $0 | center 41.47, market mean 41.13, lead 0d |
| +6¢ | KXHIGHTBOS-26DEC19-B38.5 | 38° to 39° | YES | 5¢ | 18% | 11% | $0 | center 41.03, market mean 40.95, lead 0d |
| +6¢ | KXHIGHTDC-26DEC19-B45.5 | 45° to 46° | YES | 13¢ | 29% | 19% | $0 | center 43.91, market mean 43.06, lead 0d |
| +6¢ | KXHIGHCHI-26DEC19-B40.5 | 40° to 41° | NO | 43¢ | 30% | 51% | $0 | center 39.2, market mean 40.33, lead 1d |
| +6¢ | KXHIGHMIA-26DEC19-B71.5 | 71° to 72° | NO | 53¢ | 33% | 41% | $0 | center 72.54, market mean 72.41, lead 0d |
| +6¢ | KXHIGHTATL-26DEC19-B45.5 | 45° to 46° | YES | 2¢ | 28% | 8% | $0 | center 47.37, market mean 48.75, lead 0d |
| +6¢ | KXHIGHLAX-26DEC19-B76.5 | 76° to 77° | NO | 46¢ | 28% | 48% | $0 | center 78.11, market mean 76.9, lead 1d |
| +6¢ | KXHIGHPHIL-26DEC19-B42.5 | 42° to 43° | NO | 37¢ | 38% | 57% | $0 | center 42.15, market mean 41.88, lead 0d |
| +5¢ | KXHIGHNY-26DEC19-B44.5 | 44° to 45° | YES | 2¢ | 13% | 7% | $0 | center 41.47, market mean 41.13, lead 0d |
| +5¢ | KXHIGHDEN-26DEC19-B61.5 | 61° to 62° | NO | 54¢ | 30% | 41% | $100 | center 60.18, market mean 61.16, lead 1d |
| +3¢ | KXHIGHTSATX-26DEC19-B65.5 | 65° to 66° | NO | 54¢ | 31% | 43% | $100 | center 64.68, market mean 65.55, lead 1d |
| +3¢ | KXHIGHLAX-26DEC19-B80.5 | 80° to 81° | YES | 9¢ | 20% | 12% | $100 | center 78.11, market mean 76.9, lead 1d |
| +2¢ | KXHIGHTHOU-26DEC19-B62.5 | 62° to 63° | NO | 60¢ | 30% | 38% | $100 | center 63.83, market mean 63.5, lead 1d |
| +2¢ | KXHIGHTHOU-26DEC19-B64.5 | 64° to 65° | NO | 57¢ | 33% | 41% | $100 | center 63.83, market mean 63.5, lead 1d |
| +2¢ | KXHIGHTPHX-26DEC19-B70.5 | 70° to 71° | YES | 10¢ | 22% | 12% | $100 | center 72.72, market mean 73.69, lead 1d |
| +2¢ | KXHIGHDEN-26DEC19-B57.5 | 57° to 58° | YES | 8¢ | 18% | 10% | $100 | center 60.18, market mean 61.16, lead 1d |
| +2¢ | KXHIGHTMIN-26DEC19-B42.5 | 42° to 43° | YES | 27¢ | 36% | 29% | $100 | center 42.74, market mean 44.19, lead 1d |
| +1¢ | KXHIGHTLV-26DEC19-B62.5 | 62° to 63° | YES | 12¢ | 21% | 13% | $100 | center 64.86, market mean 64.91, lead 1d |
| +1¢ | KXHIGHTDAL-26DEC19-B59.5 | 59° to 60° | YES | 15¢ | 24% | 16% | $100 | center 61.38, market mean 61.92, lead 1d |
| +1¢ | KXHIGHTMIN-26DEC19-B40.5 | 40° to 41° | YES | 13¢ | 21% | 14% | $100 | center 42.74, market mean 44.19, lead 1d |
| -0¢ | KXHIGHTHOU-26DEC19-B66.5 | 66° to 67° | YES | 10¢ | 17% | 10% | $100 | center 63.83, market mean 63.5, lead 1d |
| -0¢ | KXHIGHAUS-26DEC19-B64.5 | 64° to 65° | NO | 55¢ | 38% | 45% | $100 | center 64.97, market mean 65.01, lead 1d |
| -0¢ | KXHIGHTSFO-26DEC19-B64.5 | 64° to 65° | YES | 9¢ | 16% | 9% | $100 | center 62.39, market mean 60.2, lead 1d |
| -4¢ | KXHIGHTSATX-26DEC19-B61.5 | 61° to 62° | YES | 11¢ | 13% | 7% | $100 | center 64.68, market mean 65.55, lead 1d |
