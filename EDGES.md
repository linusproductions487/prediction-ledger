# Model vs. market

Scanned 2026-12-19 16:57 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXAAAGASD-26DEC20-3.3450 | Above 3.3450 | YES | 9¢ | 32% | 20% | $100 |  |
| +8¢ | KXAAAGASW-26DEC21-3.3500 | Above 3.3500 | YES | 3¢ | 21% | 11% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.20 | Above 3.20 | NO | 2¢ | 86% | 92% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 31¢ | 56% | 63% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXHIGHTATL-26DEC19-B49.5 | 49° to 50° | NO | 32¢ | 14% | 56% | $0 | center 46.63, market mean 49.1, lead 0d |
| +12¢ | KXHIGHTLV-26DEC19-B64.5 | 64° to 65° | NO | 15¢ | 36% | 73% | $0 | center 65.3, market mean 64.76, lead 0d |
| +12¢ | KXHIGHPHIL-26DEC19-B44.5 | 44° to 45° | YES | 2¢ | 26% | 14% | $0 | center 42.63, market mean 42.15, lead 0d |
| +12¢ | KXHIGHTSEA-26DEC19-B44.5 | 44° to 45° | NO | 3¢ | 49% | 85% | $0 | center 44.94, market mean 44.59, lead 0d |
| +11¢ | KXHIGHNY-26DEC19-B40.5 | 40° to 41° | NO | 17¢ | 33% | 72% | $0 | center 41.67, market mean 40.81, lead 0d |
| +11¢ | KXHIGHTDAL-26DEC19-B61.5 | 61° to 62° | NO | 39¢ | 38% | 50% | $0 | center 61.51, market mean 62.23, lead 0d |
| +11¢ | KXHIGHTPHX-26DEC19-B74.5 | 74° to 75° | NO | 54¢ | 23% | 35% | $0 | center 73.22, market mean 73.45, lead 0d |
| +11¢ | KXHIGHTNOLA-26DEC19-B53.5 | 53° to 54° | YES | 7¢ | 30% | 18% | $0 | center 56.04, market mean 55.78, lead 0d |
| +11¢ | KXHIGHTMIN-26DEC20-T43 | 44° or above | NO | 49¢ | 7% | 40% | $0 | center 40.35, market mean 43.11, lead 1d |
| +11¢ | KXHIGHTDAL-26DEC19-B59.5 | 59° to 60° | YES | 2¢ | 24% | 13% | $0 | center 61.51, market mean 62.23, lead 0d |
| +10¢ | KXHIGHMIA-26DEC20-B74.5 | 74° to 75° | NO | 35¢ | 22% | 55% | $0 | center 72.44, market mean 73.98, lead 1d |
| +10¢ | KXHIGHTOKC-26DEC19-B55.5 | 55° to 56° | YES | 4¢ | 25% | 14% | $0 | center 57.42, market mean 58.79, lead 0d |
| +10¢ | KXAAAGASD-26DEC20-3.3400 | Above 3.3400 | NO | 7¢ | 52% | 83% | $0 |  |
| +10¢ | KXHIGHLAX-26DEC19-B78.5 | 78° to 79° | YES | 14¢ | 34% | 24% | $0 | center 77.42, market mean 76.32, lead 0d |
| +10¢ | KXAAAGASW-26DEC21-3.3300 | Above 3.3300 | NO | 2¢ | 58% | 88% | $0 |  |
| +9¢ | KXHIGHTATL-26DEC20-B57.5 | 57° to 58° | NO | 35¢ | 26% | 56% | $0 | center 55.88, market mean 57.42, lead 1d |
| +9¢ | KXHIGHTBOS-26DEC19-B42.5 | 42° to 43° | NO | 16¢ | 40% | 75% | $0 | center 41.44, market mean 42.27, lead 0d |
| +9¢ | KXHIGHAUS-26DEC19-B66.5 | 66° to 67° | NO | 47¢ | 33% | 44% | $0 | center 65.82, market mean 65.97, lead 0d |
| +9¢ | KXHIGHTPHX-26DEC19-B70.5 | 70° to 71° | YES | 3¢ | 22% | 12% | $0 | center 73.22, market mean 73.45, lead 0d |
| +9¢ | KXHIGHTSATX-26DEC19-B63.5 | 63° to 64° | YES | 7¢ | 27% | 16% | $0 | center 65.44, market mean 65.91, lead 0d |
| +8¢ | KXHIGHTSFO-26DEC19-B64.5 | 64° to 65° | YES | 3¢ | 20% | 11% | $0 | center 61.69, market mean 60.45, lead 0d |
| +8¢ | KXHIGHTOKC-26DEC19-B59.5 | 59° to 60° | NO | 36¢ | 23% | 56% | $0 | center 57.42, market mean 58.79, lead 0d |
| +8¢ | KXHIGHTLV-26DEC19-B66.5 | 66° to 67° | YES | 15¢ | 32% | 23% | $0 | center 65.3, market mean 64.76, lead 0d |
| +8¢ | KXHIGHTSEA-26DEC19-B46.5 | 46° to 47° | YES | 4¢ | 38% | 12% | $0 | center 44.94, market mean 44.59, lead 0d |
| +8¢ | KXHIGHTMIN-26DEC19-B40.5 | 40° to 41° | YES | 4¢ | 21% | 12% | $0 | center 42.8, market mean 44.27, lead 0d |
| +8¢ | KXHIGHTATL-26DEC19-B45.5 | 45° to 46° | YES | 2¢ | 35% | 10% | $0 | center 46.63, market mean 49.1, lead 0d |
| +8¢ | KXHIGHTPHX-26DEC19-B72.5 | 72° to 73° | NO | 52¢ | 32% | 40% | $0 | center 73.22, market mean 73.45, lead 0d |
| +8¢ | KXHIGHTMIN-26DEC19-B44.5 | 44° to 45° | NO | 58¢ | 25% | 34% | $0 | center 42.8, market mean 44.27, lead 0d |
| +8¢ | KXHIGHNY-26DEC20-B43.5 | 43° to 44° | NO | 33¢ | 36% | 60% | $0 | center 43.67, market mean 43.88, lead 1d |
| +8¢ | KXHIGHTHOU-26DEC19-B64.5 | 64° to 65° | NO | 25¢ | 39% | 67% | $0 | center 64.44, market mean 64.51, lead 0d |
| +7¢ | KXHIGHMIA-26DEC19-B71.5 | 71° to 72° | NO | 17¢ | 47% | 76% | $0 | center 71.94, market mean 71.77, lead 0d |
| +7¢ | KXHIGHTDC-26DEC19-B45.5 | 45° to 46° | YES | 18¢ | 35% | 25% | $0 | center 44.61, market mean 43.36, lead 0d |
| +7¢ | KXHIGHLAX-26DEC19-B76.5 | 76° to 77° | NO | 36¢ | 35% | 57% | $0 | center 77.42, market mean 76.32, lead 0d |
| +7¢ | KXHIGHPHIL-26DEC19-B42.5 | 42° to 43° | NO | 27¢ | 38% | 66% | $0 | center 42.63, market mean 42.15, lead 0d |
| +7¢ | KXHIGHTSATX-26DEC19-B65.5 | 65° to 66° | NO | 32¢ | 36% | 61% | $0 | center 65.44, market mean 65.91, lead 0d |
| +7¢ | KXHIGHNY-26DEC19-B44.5 | 44° to 45° | YES | 2¢ | 16% | 9% | $0 | center 41.67, market mean 40.81, lead 0d |
| +6¢ | KXHIGHTBOS-26DEC19-B44.5 | 44° to 45° | YES | 2¢ | 16% | 9% | $0 | center 41.44, market mean 42.27, lead 0d |
| +6¢ | KXHIGHLAX-26DEC20-B70.5 | 70° to 71° | NO | 44¢ | 27% | 50% | $0 | center 72.12, market mean 70.82, lead 1d |
| +6¢ | KXHIGHTLV-26DEC19-B62.5 | 62° to 63° | YES | 3¢ | 16% | 9% | $0 | center 65.3, market mean 64.76, lead 0d |
| +6¢ | KXHIGHTNOLA-26DEC20-B62.5 | 62° to 63° | YES | 5¢ | 30% | 11% | $0 | center 61.34, market mean 59.08, lead 1d |
