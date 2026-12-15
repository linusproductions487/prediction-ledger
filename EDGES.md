# Model vs. market

Scanned 2026-12-15 21:37 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXHIGHTHOU-26DEC16-B68.5 | 68° to 69° | NO | 65¢ | 14% | 24% | $100 | center 65.43, market mean 67.1, lead 1d |
| +9¢ | KXHIGHLAX-26DEC16-B75.5 | 75° to 76° | NO | 45¢ | 35% | 46% | $100 | center 75.32, market mean 75.84, lead 1d |
| +8¢ | KXAAAGASM-26DEC31-3.20 | Above 3.20 | YES | 69¢ | 86% | 77% | $100 |  |
| +8¢ | KXAAAGASW-26DEC21-3.4200 | Above 3.4200 | YES | 2¢ | 18% | 10% | $100 |  |
| +7¢ | KXAAAGASD-26DEC16-3.3750 | Above 3.3750 | NO | 2¢ | 84% | 91% | $100 |  |
| +6¢ | KXAAAGASW-26DEC21-3.3000 | Above 3.3000 | YES | 67¢ | 82% | 73% | $100 |  |
| +6¢ | KXHIGHTNOLA-26DEC16-B60.5 | 60° to 61° | NO | 65¢ | 20% | 29% | $100 | center 58.21, market mean 59.11, lead 1d |
| +6¢ | KXAAAGASM-26DEC31-3.50 | Above 3.50 | YES | 3¢ | 15% | 9% | $100 |  |
| +5¢ | KXHIGHTATL-26DEC16-B50.5 | 50° to 51° | NO | 71¢ | 14% | 24% | $100 | center 47.32, market mean 49.0, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +15¢ | KXHIGHNY-26DEC16-B57.5 | 57° to 58° | NO | 27¢ | 13% | 58% | $0 | center 53.93, market mean 57.13, lead 1d |
| +14¢ | KXHIGHTMIN-26DEC15-B23.5 | 23° to 24° | NO | 7¢ | 29% | 79% | $0 | center 24.8, market mean 23.62, lead 0d |
| +14¢ | KXHIGHTPHX-26DEC15-B67.5 | 67° to 68° | NO | 6¢ | 33% | 80% | $0 | center 66.88, market mean 67.51, lead 0d |
| +13¢ | KXHIGHCHI-26DEC15-B33.5 | 33° to 34° | NO | 3¢ | 43% | 84% | $0 | center 34.62, market mean 33.55, lead 0d |
| +12¢ | KXHIGHTLV-26DEC15-B59.5 | 59° to 60° | NO | 2¢ | 46% | 86% | $0 | center 59.23, market mean 59.53, lead 0d |
| +12¢ | KXAAAGASD-26DEC16-3.3850 | Above 3.3850 | YES | 2¢ | 52% | 14% | $0 |  |
| +12¢ | KXHIGHTHOU-26DEC15-B57.5 | 57° to 58° | NO | 4¢ | 45% | 84% | $0 | center 57.2, market mean 57.49, lead 0d |
| +12¢ | KXAAAGASD-26DEC16-3.3800 | Above 3.3800 | YES | 21¢ | 70% | 33% | $0 |  |
| +12¢ | KXHIGHNY-26DEC15-B64.5 | 64° to 65° | NO | 4¢ | 48% | 84% | $0 | center 64.43, market mean 64.63, lead 0d |
| +12¢ | KXHIGHTDAL-26DEC15-B58.5 | 58° to 59° | NO | 6¢ | 40% | 82% | $0 | center 57.2, market mean 58.47, lead 0d |
| +12¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | YES | 16¢ | 64% | 28% | $0 |  |
| +12¢ | KXAAAGASW-26DEC21-3.3400 | Above 3.3400 | YES | 13¢ | 62% | 25% | $0 |  |
| +11¢ | KXHIGHTPHX-26DEC15-B65.5 | 65° to 66° | YES | 3¢ | 26% | 14% | $0 | center 66.88, market mean 67.51, lead 0d |
| +11¢ | KXAAAGASW-26DEC21-3.3600 | Above 3.3600 | YES | 5¢ | 50% | 16% | $0 |  |
| +11¢ | KXHIGHAUS-26DEC16-B67.5 | 67° to 68° | NO | 34¢ | 21% | 55% | $0 | center 65.31, market mean 67.16, lead 1d |
| +11¢ | KXHIGHNY-26DEC16-T57 | 56° or below | YES | 27¢ | 71% | 38% | $0 | center 53.93, market mean 57.13, lead 1d |
| +11¢ | KXAAAGASW-26DEC21-3.3200 | Above 3.3200 | YES | 28¢ | 73% | 39% | $0 |  |
| +10¢ | KXHIGHTHOU-26DEC15-B59.5 | 59° to 60° | YES | 2¢ | 23% | 12% | $0 | center 57.2, market mean 57.49, lead 0d |
| +10¢ | KXHIGHAUS-26DEC15-B60.5 | 60° to 61° | YES | 2¢ | 23% | 12% | $0 | center 58.61, market mean 58.55, lead 0d |
| +10¢ | KXHIGHTSEA-26DEC15-B49.5 | 49° to 50° | NO | 13¢ | 41% | 77% | $0 | center 48.52, market mean 49.31, lead 0d |
| +10¢ | KXHIGHCHI-26DEC15-B35.5 | 35° to 36° | YES | 2¢ | 43% | 12% | $0 | center 34.62, market mean 33.55, lead 0d |
| +10¢ | KXHIGHTPHX-26DEC16-B69.5 | 69° to 70° | NO | 35¢ | 24% | 55% | $0 | center 68.78, market mean 69.02, lead 1d |
| +10¢ | KXHIGHAUS-26DEC15-B58.5 | 58° to 59° | NO | 2¢ | 58% | 88% | $0 | center 58.61, market mean 58.55, lead 0d |
| +10¢ | KXHIGHTDAL-26DEC16-B65.5 | 65° to 66° | NO | 31¢ | 29% | 59% | $0 | center 64.45, market mean 65.56, lead 1d |
| +9¢ | KXHIGHTLV-26DEC16-T58 | 57° or below | YES | 2¢ | 39% | 11% | $0 | center 58.08, market mean 59.22, lead 1d |
| +9¢ | KXHIGHTSFO-26DEC15-B61.5 | 61° to 62° | YES | 2¢ | 20% | 11% | $0 | center 59.54, market mean 57.41, lead 0d |
| +9¢ | KXAAAGASW-26DEC21-3.3800 | Above 3.3800 | YES | 2¢ | 38% | 11% | $0 |  |
| +8¢ | KXHIGHTSATX-26DEC16-B65.5 | 65° to 66° | NO | 35¢ | 30% | 57% | $0 | center 64.39, market mean 65.93, lead 1d |
| +8¢ | KXHIGHMIA-26DEC15-B81.5 | 81° to 82° | YES | 3¢ | 38% | 11% | $0 | center 81.18, market mean 80.57, lead 0d |
| +8¢ | KXHIGHAUS-26DEC16-T65 | 64° or below | YES | 2¢ | 36% | 10% | $0 | center 65.31, market mean 67.16, lead 1d |
| +8¢ | KXHIGHLAX-26DEC15-B74.5 | 74° to 75° | NO | 5¢ | 60% | 87% | $0 | center 74.17, market mean 74.61, lead 0d |
| +8¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 4¢ | 37% | 12% | $0 |  |
| +8¢ | KXHIGHCHI-26DEC16-B33.5 | 33° to 34° | NO | 32¢ | 35% | 60% | $0 | center 33.17, market mean 33.34, lead 1d |
| +7¢ | KXHIGHTHOU-26DEC16-B66.5 | 66° to 67° | NO | 40¢ | 29% | 53% | $0 | center 65.43, market mean 67.1, lead 1d |
| +7¢ | KXHIGHMIA-26DEC15-B79.5 | 79° to 80° | NO | 32¢ | 28% | 61% | $0 | center 81.18, market mean 80.57, lead 0d |
| +7¢ | KXHIGHTMIN-26DEC15-B25.5 | 25° to 26° | YES | 6¢ | 38% | 13% | $0 | center 24.8, market mean 23.62, lead 0d |
| +7¢ | KXHIGHTOKC-26DEC15-B53.5 | 53° to 54° | NO | 6¢ | 62% | 87% | $0 | center 53.6, market mean 53.53, lead 0d |
| +7¢ | KXHIGHTOKC-26DEC15-B55.5 | 55° to 56° | YES | 4¢ | 32% | 11% | $0 | center 53.6, market mean 53.53, lead 0d |
| +7¢ | KXHIGHTPHX-26DEC15-B69.5 | 69° to 70° | YES | 2¢ | 30% | 9% | $0 | center 66.88, market mean 67.51, lead 0d |
| +6¢ | KXHIGHLAX-26DEC15-B76.5 | 76° to 77° | YES | 5¢ | 32% | 11% | $0 | center 74.17, market mean 74.61, lead 0d |
