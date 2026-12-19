# Model vs. market

Scanned 2026-12-19 21:12 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +9¢ | KXAAAGASW-26DEC21-3.3500 | Above 3.3500 | YES | 2¢ | 21% | 11% | $100 |  |
| +7¢ | KXHIGHCHI-26DEC20-B47.5 | 47° to 48° | NO | 53¢ | 29% | 40% | $100 | center 46.53, market mean 47.26, lead 1d |
| +6¢ | KXHIGHTDC-26DEC20-B50.5 | 50° to 51° | NO | 52¢ | 31% | 42% | $100 | center 49.36, market mean 50.62, lead 1d |
| +6¢ | KXHIGHTMIN-26DEC20-B40.5 | 40° to 41° | YES | 18¢ | 36% | 24% | $100 | center 40.75, market mean 43.21, lead 1d |
| +6¢ | KXAAAGASM-26DEC31-3.20 | Above 3.20 | NO | 2¢ | 86% | 92% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 32¢ | 56% | 62% | $100 |  |
| +6¢ | KXHIGHTNOLA-26DEC20-B58.5 | 58° to 59° | NO | 70¢ | 14% | 24% | $100 | center 61.54, market mean 58.05, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +17¢ | KXHIGHTHOU-26DEC19-B62.5 | 62° to 63° | NO | 5¢ | 25% | 78% | $0 | center 64.44, market mean 62.6, lead 0d |
| +16¢ | KXHIGHDEN-26DEC19-B61.5 | 61° to 62° | NO | 11¢ | 22% | 73% | $0 | center 62.6, market mean 61.68, lead 0d |
| +14¢ | KXHIGHLAX-26DEC19-B76.5 | 76° to 77° | NO | 2¢ | 39% | 84% | $0 | center 77.02, market mean 76.54, lead 0d |
| +14¢ | KXHIGHTNOLA-26DEC19-B55.5 | 55° to 56° | NO | 3¢ | 37% | 83% | $0 | center 56.09, market mean 55.53, lead 0d |
| +14¢ | KXHIGHNY-26DEC19-B40.5 | 40° to 41° | NO | 2¢ | 41% | 84% | $0 | center 41.67, market mean 40.59, lead 0d |
| +12¢ | KXHIGHAUS-26DEC19-B66.5 | 66° to 67° | NO | 6¢ | 41% | 82% | $0 | center 66.37, market mean 66.47, lead 0d |
| +11¢ | KXHIGHTMIN-26DEC19-B42.5 | 42° to 43° | NO | 9¢ | 40% | 80% | $0 | center 43.45, market mean 42.61, lead 0d |
| +11¢ | KXAAAGASD-26DEC20-3.3400 | Above 3.3400 | NO | 3¢ | 52% | 86% | $0 |  |
| +10¢ | KXHIGHTDAL-26DEC19-B63.5 | 63° to 64° | YES | 8¢ | 30% | 18% | $0 | center 61.71, market mean 61.6, lead 0d |
| +10¢ | KXHIGHAUS-26DEC19-T67 | 68° or above | YES | 4¢ | 25% | 14% | $0 | center 66.37, market mean 66.47, lead 0d |
| +10¢ | KXHIGHTATL-26DEC19-B49.5 | 49° to 50° | NO | 3¢ | 55% | 87% | $0 | center 48.9, market mean 49.5, lead 0d |
| +10¢ | KXHIGHTMIN-26DEC20-T43 | 44° or above | NO | 48¢ | 10% | 42% | $0 | center 40.75, market mean 43.21, lead 1d |
| +9¢ | KXHIGHTDAL-26DEC19-B61.5 | 61° to 62° | NO | 6¢ | 53% | 85% | $0 | center 61.71, market mean 61.6, lead 0d |
| +9¢ | KXHIGHTNOLA-26DEC20-T58 | 57° or below | NO | 58¢ | 3% | 33% | $0 | center 61.54, market mean 58.05, lead 1d |
| +9¢ | KXHIGHMIA-26DEC20-B74.5 | 74° to 75° | NO | 44¢ | 18% | 47% | $0 | center 71.89, market mean 73.98, lead 1d |
| +9¢ | KXHIGHTATL-26DEC20-B57.5 | 57° to 58° | NO | 34¢ | 29% | 57% | $0 | center 56.43, market mean 57.43, lead 1d |
| +9¢ | KXHIGHTSATX-26DEC19-B65.5 | 65° to 66° | NO | 14¢ | 42% | 77% | $0 | center 66.14, market mean 65.61, lead 0d |
| +9¢ | KXHIGHTHOU-26DEC19-B64.5 | 64° to 65° | YES | 6¢ | 47% | 15% | $0 | center 64.44, market mean 62.6, lead 0d |
| +9¢ | KXHIGHDEN-26DEC19-B63.5 | 63° to 64° | YES | 12¢ | 48% | 21% | $0 | center 62.6, market mean 61.68, lead 0d |
| +8¢ | KXHIGHLAX-26DEC20-B70.5 | 70° to 71° | NO | 39¢ | 26% | 53% | $0 | center 72.22, market mean 70.59, lead 1d |
| +8¢ | KXHIGHNY-26DEC20-B43.5 | 43° to 44° | NO | 30¢ | 35% | 62% | $0 | center 43.67, market mean 43.95, lead 1d |
| +8¢ | KXHIGHCHI-26DEC19-B38.5 | 38° to 39° | NO | 31¢ | 31% | 61% | $0 | center 40.03, market mean 39.04, lead 0d |
| +7¢ | KXAAAGASD-26DEC20-3.3450 | Above 3.3450 | YES | 2¢ | 32% | 9% | $0 |  |
| +7¢ | KXHIGHTSATX-26DEC19-B67.5 | 67° to 68° | YES | 11¢ | 28% | 18% | $0 | center 66.14, market mean 65.61, lead 0d |
| +7¢ | KXHIGHTNOLA-26DEC20-B62.5 | 62° to 63° | YES | 3¢ | 32% | 10% | $0 | center 61.54, market mean 58.05, lead 1d |
| +7¢ | KXHIGHTPHX-26DEC20-B73.5 | 73° to 74° | NO | 44¢ | 26% | 49% | $0 | center 74.37, market mean 74.36, lead 1d |
| +7¢ | KXHIGHTLV-26DEC20-B62.5 | 62° to 63° | NO | 51¢ | 21% | 42% | $0 | center 64.3, market mean 62.96, lead 1d |
| +6¢ | KXHIGHTSEA-26DEC20-B39.5 | 39° to 40° | NO | 36¢ | 31% | 58% | $0 | center 40.04, market mean 39.91, lead 1d |
| +6¢ | KXHIGHTDAL-26DEC20-B69.5 | 69° to 70° | NO | 45¢ | 28% | 49% | $0 | center 68.06, market mean 68.88, lead 1d |
| +6¢ | KXHIGHDEN-26DEC20-T63 | 64° or above | NO | 23¢ | 50% | 71% | $0 | center 63.11, market mean 63.91, lead 1d |
| +6¢ | KXHIGHTPHX-26DEC19-B72.5 | 72° to 73° | NO | 38¢ | 35% | 56% | $0 | center 73.22, market mean 73.23, lead 0d |
| +6¢ | KXHIGHPHIL-26DEC20-B47.5 | 47° to 48° | NO | 34¢ | 38% | 60% | $0 | center 46.78, market mean 46.92, lead 1d |
| +6¢ | KXHIGHMIA-26DEC20-B70.5 | 70° to 71° | YES | 3¢ | 28% | 9% | $0 | center 71.89, market mean 73.98, lead 1d |
| +6¢ | KXHIGHTMIN-26DEC19-B44.5 | 44° to 45° | YES | 9¢ | 39% | 15% | $0 | center 43.45, market mean 42.61, lead 0d |
| +5¢ | KXHIGHTOKC-26DEC20-B63.5 | 63° to 64° | NO | 42¢ | 32% | 53% | $0 | center 62.47, market mean 63.07, lead 1d |
| +4¢ | KXHIGHLAX-26DEC20-B74.5 | 74° to 75° | YES | 7¢ | 21% | 11% | $100 | center 72.22, market mean 70.59, lead 1d |
| +4¢ | KXHIGHLAX-26DEC20-B72.5 | 72° to 73° | YES | 20¢ | 33% | 24% | $100 | center 72.22, market mean 70.59, lead 1d |
| +4¢ | KXHIGHTPHX-26DEC20-T73 | 72° or below | YES | 11¢ | 27% | 15% | $100 | center 74.37, market mean 74.36, lead 1d |
| +4¢ | KXHIGHAUS-26DEC20-B64.5 | 64° to 65° | NO | 71¢ | 16% | 25% | $100 | center 65.87, market mean 65.38, lead 1d |
| +4¢ | KXHIGHTHOU-26DEC20-B62.5 | 62° to 63° | NO | 66¢ | 19% | 30% | $100 | center 64.54, market mean 62.81, lead 1d |
