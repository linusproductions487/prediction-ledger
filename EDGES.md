# Model vs. market

Scanned 2026-12-16 21:37 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXAAAGASW-26DEC21-3.3800 | Above 3.3800 | YES | 3¢ | 26% | 14% | $100 |  |
| +10¢ | KXHIGHLAX-26DEC17-B74.5 | 74° to 75° | NO | 41¢ | 37% | 49% | $100 | center 74.49, market mean 74.78, lead 1d |
| +9¢ | KXAAAGASD-26DEC17-3.3600 | Above 3.3600 | NO | 2¢ | 79% | 89% | $100 |  |
| +8¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 13¢ | 32% | 21% | $100 |  |
| +8¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | YES | 44¢ | 60% | 51% | $100 |  |
| +7¢ | KXHIGHNY-26DEC17-B41.5 | 41° to 42° | YES | 12¢ | 29% | 19% | $100 | center 43.17, market mean 43.8, lead 1d |
| +7¢ | KXHIGHCHI-26DEC17-B34.5 | 34° to 35° | NO | 52¢ | 29% | 41% | $100 | center 36.07, market mean 35.52, lead 1d |
| +6¢ | KXHIGHTPHX-26DEC17-B71.5 | 71° to 72° | NO | 70¢ | 15% | 24% | $100 | center 71.7, market mean 72.74, lead 1d |
| +6¢ | KXAAAGASW-26DEC21-3.3000 | Above 3.3000 | NO | 8¢ | 80% | 86% | $100 |  |
| +6¢ | KXHIGHAUS-26DEC17-B59.5 | 59° to 60° | YES | 12¢ | 30% | 18% | $100 | center 60.95, market mean 61.73, lead 1d |
| +6¢ | KXAAAGASW-26DEC21-3.3200 | Above 3.3200 | YES | 56¢ | 68% | 62% | $100 |  |
| +5¢ | KXHIGHPHIL-26DEC17-B45.5 | 45° to 46° | NO | 52¢ | 31% | 43% | $100 | center 44.1, market mean 44.71, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +15¢ | KXHIGHAUS-26DEC16-B69.5 | 69° to 70° | NO | 2¢ | 38% | 83% | $0 | center 68.0, market mean 69.47, lead 0d |
| +13¢ | KXHIGHTDAL-26DEC16-B67.5 | 67° to 68° | NO | 2¢ | 44% | 85% | $0 | center 66.2, market mean 67.41, lead 0d |
| +12¢ | KXHIGHCHI-26DEC16-B31.5 | 31° to 32° | NO | 5¢ | 41% | 83% | $0 | center 32.57, market mean 31.63, lead 0d |
| +12¢ | KXHIGHTSFO-26DEC16-B57.5 | 57° to 58° | NO | 43¢ | 33% | 45% | $0 | center 58.69, market mean 58.43, lead 0d |
| +12¢ | KXHIGHTSATX-26DEC16-B67.5 | 67° to 68° | NO | 2¢ | 51% | 87% | $0 | center 68.0, market mean 67.5, lead 0d |
| +11¢ | KXHIGHCHI-26DEC16-B33.5 | 33° to 34° | YES | 3¢ | 49% | 14% | $0 | center 32.57, market mean 31.63, lead 0d |
| +11¢ | KXHIGHAUS-26DEC17-B61.5 | 61° to 62° | NO | 22¢ | 32% | 67% | $0 | center 60.95, market mean 61.73, lead 1d |
| +10¢ | KXHIGHTDAL-26DEC17-B57.5 | 57° to 58° | NO | 26¢ | 30% | 63% | $0 | center 56.94, market mean 57.7, lead 1d |
| +10¢ | KXHIGHNY-26DEC16-B57.5 | 57° to 58° | NO | 19¢ | 34% | 71% | $0 | center 57.0, market mean 57.22, lead 0d |
| +10¢ | KXHIGHTSEA-26DEC16-B44.5 | 44° to 45° | NO | 16¢ | 37% | 74% | $0 | center 45.28, market mean 44.78, lead 0d |
| +10¢ | KXHIGHTSEA-26DEC16-B46.5 | 46° to 47° | YES | 12¢ | 34% | 22% | $0 | center 45.28, market mean 44.78, lead 0d |
| +10¢ | KXHIGHTNOLA-26DEC16-B58.5 | 58° to 59° | NO | 2¢ | 57% | 88% | $0 | center 59.0, market mean 58.51, lead 0d |
| +10¢ | KXHIGHTATL-26DEC16-B50.5 | 50° to 51° | YES | 2¢ | 22% | 12% | $0 | center 48.2, market mean 48.49, lead 0d |
| +10¢ | KXHIGHTHOU-26DEC16-B66.5 | 66° to 67° | NO | 6¢ | 50% | 85% | $0 | center 67.05, market mean 66.57, lead 0d |
| +8¢ | KXHIGHTHOU-26DEC17-B63.5 | 63° to 64° | NO | 40¢ | 21% | 51% | $0 | center 62.45, market mean 63.92, lead 1d |
| +8¢ | KXHIGHTHOU-26DEC16-B68.5 | 68° to 69° | YES | 3¢ | 38% | 11% | $0 | center 67.05, market mean 66.57, lead 0d |
| +8¢ | KXHIGHTPHX-26DEC16-B67.5 | 67° to 68° | NO | 23¢ | 33% | 69% | $0 | center 68.05, market mean 67.94, lead 0d |
| +8¢ | KXAAAGASD-26DEC17-3.3650 | Above 3.3650 | YES | 29¢ | 62% | 37% | $0 |  |
| +8¢ | KXHIGHNY-26DEC17-B43.5 | 43° to 44° | NO | 31¢ | 36% | 61% | $0 | center 43.17, market mean 43.8, lead 1d |
| +8¢ | KXHIGHTSATX-26DEC17-B63.5 | 63° to 64° | NO | 31¢ | 30% | 61% | $0 | center 62.47, market mean 63.49, lead 1d |
| +8¢ | KXHIGHTMIN-26DEC16-B31.5 | 31° to 32° | YES | 21¢ | 38% | 29% | $0 | center 30.51, market mean 29.77, lead 0d |
| +7¢ | KXHIGHTSATX-26DEC16-B69.5 | 69° to 70° | YES | 3¢ | 36% | 10% | $0 | center 68.0, market mean 67.5, lead 0d |
| +7¢ | KXHIGHTNOLA-26DEC16-B60.5 | 60° to 61° | YES | 3¢ | 34% | 10% | $0 | center 59.0, market mean 58.51, lead 0d |
| +7¢ | KXAAAGASW-26DEC21-3.3600 | Above 3.3600 | YES | 9¢ | 39% | 16% | $0 |  |
| +7¢ | KXHIGHMIA-26DEC16-B71.5 | 71° to 72° | NO | 45¢ | 39% | 48% | $0 | center 70.97, market mean 70.54, lead 0d |
| +7¢ | KXAAAGASW-26DEC21-3.3400 | Above 3.3400 | YES | 24¢ | 54% | 31% | $0 |  |
| +7¢ | KXHIGHTPHX-26DEC17-B73.5 | 73° to 74° | NO | 50¢ | 18% | 43% | $0 | center 71.7, market mean 72.74, lead 1d |
| +6¢ | KXHIGHTHOU-26DEC17-B61.5 | 61° to 62° | YES | 10¢ | 37% | 16% | $0 | center 62.45, market mean 63.92, lead 1d |
| +6¢ | KXHIGHTNOLA-26DEC17-B61.5 | 61° to 62° | YES | 3¢ | 30% | 9% | $0 | center 62.35, market mean 65.01, lead 1d |
| +6¢ | KXHIGHTNOLA-26DEC17-B65.5 | 65° to 66° | NO | 49¢ | 12% | 45% | $0 | center 62.35, market mean 65.01, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC16-B61.5 | 61° to 62° | YES | 3¢ | 16% | 9% | $0 | center 58.69, market mean 58.43, lead 0d |
| +6¢ | KXHIGHTLV-26DEC17-B59.5 | 59° to 60° | NO | 38¢ | 27% | 56% | $0 | center 58.4, market mean 59.09, lead 1d |
| +6¢ | KXHIGHTBOS-26DEC17-B42.5 | 42° to 43° | NO | 39¢ | 36% | 55% | $0 | center 43.04, market mean 42.86, lead 1d |
| +6¢ | KXHIGHTMIN-26DEC16-B29.5 | 29° to 30° | NO | 31¢ | 37% | 63% | $0 | center 30.51, market mean 29.77, lead 0d |
| +6¢ | KXHIGHTSFO-26DEC16-T57 | 56° or below | YES | 2¢ | 14% | 8% | $0 | center 58.69, market mean 58.43, lead 0d |
| +4¢ | KXHIGHTNOLA-26DEC17-B59.5 | 59° to 60° | YES | 8¢ | 23% | 12% | $100 | center 62.35, market mean 65.01, lead 1d |
| +4¢ | KXHIGHCHI-26DEC17-B38.5 | 38° to 39° | YES | 7¢ | 18% | 11% | $100 | center 36.07, market mean 35.52, lead 1d |
| +4¢ | KXHIGHTATL-26DEC17-T50 | 49° or below | YES | 14¢ | 28% | 18% | $100 | center 51.2, market mean 52.89, lead 1d |
| +4¢ | KXHIGHTHOU-26DEC17-B65.5 | 65° to 66° | NO | 76¢ | 12% | 20% | $100 | center 62.45, market mean 63.92, lead 1d |
| +3¢ | KXHIGHTDAL-26DEC17-B55.5 | 55° to 56° | YES | 14¢ | 27% | 17% | $100 | center 56.94, market mean 57.7, lead 1d |
