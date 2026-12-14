# Model vs. market

Scanned 2026-12-14 21:37 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXAAAGASW-26DEC21-3.3200 | Above 3.3200 | YES | 65¢ | 87% | 76% | $100 |  |
| +10¢ | KXAAAGASM-26DEC31-3.50 | Above 3.50 | YES | 3¢ | 23% | 13% | $100 |  |
| +9¢ | KXHIGHTATL-26DEC15-B60.5 | 60° to 61° | NO | 64¢ | 16% | 27% | $100 | center 60.66, market mean 61.67, lead 1d |
| +8¢ | KXHIGHLAX-26DEC15-B74.5 | 74° to 75° | NO | 44¢ | 36% | 48% | $100 | center 74.16, market mean 74.07, lead 1d |
| +7¢ | KXHIGHNY-26DEC15-B64.5 | 64° to 65° | NO | 50¢ | 35% | 43% | $100 | center 63.82, market mean 63.91, lead 1d |
| +6¢ | KXHIGHDEN-26DEC15-B50.5 | 50° to 51° | YES | 18¢ | 36% | 24% | $100 | center 50.43, market mean 52.74, lead 1d |
| +6¢ | KXAAAGASM-26DEC31-3.20 | Above 3.20 | YES | 79¢ | 92% | 85% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +20¢ | KXAAAGASD-26DEC15-3.4000 | Above 3.4000 | YES | 6¢ | 87% | 26% | $0 |  |
| +19¢ | KXHIGHTBOS-26DEC14-B59.5 | 59° to 60° | NO | 7¢ | 13% | 74% | $0 | center 61.98, market mean 59.63, lead 0d |
| +15¢ | KXHIGHTATL-26DEC14-B66.5 | 66° to 67° | NO | 4¢ | 33% | 81% | $0 | center 67.7, market mean 66.55, lead 0d |
| +13¢ | KXAAAGASW-26DEC21-3.3600 | Above 3.3600 | YES | 16¢ | 71% | 29% | $0 |  |
| +13¢ | KXHIGHTHOU-26DEC15-B57.5 | 57° to 58° | NO | 24¢ | 23% | 63% | $0 | center 55.66, market mean 57.7, lead 1d |
| +12¢ | KXHIGHLAX-26DEC14-B72.5 | 72° to 73° | NO | 3¢ | 45% | 84% | $0 | center 73.16, market mean 72.57, lead 0d |
| +12¢ | KXHIGHTLV-26DEC14-B57.5 | 57° to 58° | NO | 11¢ | 32% | 77% | $0 | center 57.83, market mean 57.75, lead 0d |
| +12¢ | KXAAAGASW-26DEC21-3.3800 | Above 3.3800 | YES | 10¢ | 61% | 22% | $0 |  |
| +12¢ | KXHIGHTDAL-26DEC14-B50.5 | 50° to 51° | NO | 12¢ | 29% | 76% | $0 | center 51.8, market mean 50.69, lead 0d |
| +12¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | YES | 27¢ | 76% | 39% | $0 |  |
| +12¢ | KXHIGHAUS-26DEC14-B54.5 | 54° to 55° | NO | 3¢ | 47% | 85% | $0 | center 55.38, market mean 54.53, lead 0d |
| +12¢ | KXHIGHTBOS-26DEC14-B61.5 | 61° to 62° | YES | 3¢ | 51% | 15% | $0 | center 61.98, market mean 59.63, lead 0d |
| +11¢ | KXHIGHDEN-26DEC14-B34.5 | 34° to 35° | NO | 3¢ | 50% | 86% | $0 | center 35.18, market mean 34.61, lead 0d |
| +11¢ | KXAAAGASW-26DEC21-3.3400 | Above 3.3400 | YES | 33¢ | 80% | 44% | $0 |  |
| +11¢ | KXHIGHTOKC-26DEC14-B47.5 | 47° to 48° | NO | 4¢ | 47% | 85% | $0 | center 48.45, market mean 47.55, lead 0d |
| +11¢ | KXHIGHTDC-26DEC14-B65.5 | 65° to 66° | YES | 2¢ | 25% | 13% | $0 | center 63.4, market mean 62.5, lead 0d |
| +11¢ | KXHIGHTSATX-26DEC15-B59.5 | 59° to 60° | NO | 23¢ | 30% | 66% | $0 | center 58.36, market mean 59.42, lead 1d |
| +11¢ | KXHIGHTDAL-26DEC14-B52.5 | 52° to 53° | YES | 11¢ | 62% | 22% | $0 | center 51.8, market mean 50.69, lead 0d |
| +11¢ | KXHIGHTPHX-26DEC15-B67.5 | 67° to 68° | NO | 29¢ | 26% | 60% | $0 | center 67.75, market mean 67.15, lead 1d |
| +10¢ | KXHIGHTPHX-26DEC14-B63.5 | 63° to 64° | YES | 3¢ | 24% | 13% | $0 | center 61.4, market mean 61.35, lead 0d |
| +10¢ | KXHIGHPHIL-26DEC14-B66.5 | 66° to 67° | YES | 2¢ | 23% | 12% | $0 | center 64.48, market mean 63.54, lead 0d |
| +10¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 7¢ | 49% | 17% | $0 |  |
| +10¢ | KXHIGHTMIN-26DEC14-B33.5 | 33° to 34° | NO | 2¢ | 57% | 88% | $0 | center 33.8, market mean 33.47, lead 0d |
| +10¢ | KXHIGHTLV-26DEC15-B59.5 | 59° to 60° | NO | 29¢ | 30% | 61% | $0 | center 59.28, market mean 59.54, lead 1d |
| +10¢ | KXAAAGASW-26DEC21-3.4000 | Above 3.4000 | YES | 7¢ | 50% | 17% | $0 |  |
| +10¢ | KXHIGHTSATX-26DEC14-B56.5 | 56° to 57° | NO | 3¢ | 55% | 87% | $0 | center 57.2, market mean 56.55, lead 0d |
| +10¢ | KXHIGHTOKC-26DEC14-B49.5 | 49° to 50° | YES | 2¢ | 42% | 12% | $0 | center 48.45, market mean 47.55, lead 0d |
| +9¢ | KXHIGHTOKC-26DEC15-B53.5 | 53° to 54° | NO | 30¢ | 27% | 61% | $0 | center 52.0, market mean 53.08, lead 1d |
| +9¢ | KXHIGHAUS-26DEC15-B58.5 | 58° to 59° | NO | 29¢ | 33% | 62% | $0 | center 58.43, market mean 59.04, lead 1d |
| +9¢ | KXHIGHDEN-26DEC14-B36.5 | 36° to 37° | YES | 2¢ | 39% | 11% | $0 | center 35.18, market mean 34.61, lead 0d |
| +9¢ | KXHIGHLAX-26DEC14-B74.5 | 74° to 75° | YES | 3¢ | 39% | 12% | $0 | center 73.16, market mean 72.57, lead 0d |
| +9¢ | KXAAAGASW-26DEC21-3.4200 | Above 3.4200 | YES | 2¢ | 38% | 11% | $0 |  |
| +9¢ | KXHIGHTPHX-26DEC14-B61.5 | 61° to 62° | NO | 19¢ | 39% | 72% | $0 | center 61.4, market mean 61.35, lead 0d |
| +9¢ | KXHIGHTSATX-26DEC14-B58.5 | 58° to 59° | YES | 2¢ | 38% | 11% | $0 | center 57.2, market mean 56.55, lead 0d |
| +8¢ | KXHIGHCHI-26DEC15-B35.5 | 35° to 36° | NO | 48¢ | 17% | 44% | $0 | center 34.67, market mean 35.23, lead 1d |
| +8¢ | KXHIGHTDAL-26DEC15-B56.5 | 56° to 57° | NO | 36¢ | 31% | 56% | $0 | center 56.65, market mean 57.13, lead 1d |
| +8¢ | KXHIGHTATL-26DEC15-B62.5 | 62° to 63° | NO | 50¢ | 15% | 42% | $0 | center 60.66, market mean 61.67, lead 1d |
| +8¢ | KXHIGHTSFO-26DEC14-B63.5 | 63° to 64° | YES | 2¢ | 18% | 10% | $0 | center 60.86, market mean 60.93, lead 0d |
| +8¢ | KXHIGHTNOLA-26DEC15-B54.5 | 54° to 55° | NO | 37¢ | 28% | 55% | $0 | center 52.99, market mean 54.54, lead 1d |
| +7¢ | KXHIGHNY-26DEC14-B65.5 | 65° to 66° | NO | 64¢ | 21% | 29% | $0 | center 63.42, market mean 63.76, lead 0d |
