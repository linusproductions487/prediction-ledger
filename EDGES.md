# Model vs. market

Scanned 2026-12-16 17:06 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +14¢ | KXAAAGASW-26DEC21-3.3200 | Above 3.3200 | YES | 45¢ | 68% | 59% | $100 |  |
| +11¢ | KXAAAGASW-26DEC21-3.3800 | Above 3.3800 | YES | 3¢ | 26% | 14% | $100 |  |
| +9¢ | KXHIGHTHOU-26DEC17-B65.5 | 65° to 66° | NO | 71¢ | 10% | 20% | $100 | center 61.85, market mean 63.79, lead 1d |
| +7¢ | KXAAAGASD-26DEC17-3.3600 | Above 3.3600 | NO | 5¢ | 79% | 88% | $100 |  |
| +6¢ | KXHIGHLAX-26DEC17-B74.5 | 74° to 75° | NO | 45¢ | 37% | 49% | $100 | center 74.49, market mean 74.71, lead 1d |
| +5¢ | KXHIGHTPHX-26DEC17-T69 | 68° or below | YES | 8¢ | 25% | 13% | $100 | center 71.7, market mean 72.62, lead 1d |
| +5¢ | KXHIGHTHOU-26DEC17-B59.5 | 59° to 60° | YES | 7¢ | 23% | 12% | $100 | center 61.85, market mean 63.79, lead 1d |
| +5¢ | KXHIGHNY-26DEC17-B41.5 | 41° to 42° | YES | 15¢ | 31% | 20% | $100 | center 42.97, market mean 43.73, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXHIGHNY-26DEC16-B57.5 | 57° to 58° | NO | 11¢ | 39% | 77% | $0 | center 54.22, market mean 57.38, lead 0d |
| +11¢ | KXHIGHTNOLA-26DEC16-B56.5 | 56° to 57° | YES | 3¢ | 26% | 14% | $0 | center 58.6, market mean 58.86, lead 0d |
| +10¢ | KXHIGHTSATX-26DEC16-B67.5 | 67° to 68° | NO | 36¢ | 14% | 54% | $0 | center 64.52, market mean 66.81, lead 0d |
| +10¢ | KXHIGHTLV-26DEC16-T58 | 57° or below | YES | 2¢ | 22% | 12% | $0 | center 59.05, market mean 59.09, lead 0d |
| +10¢ | KXHIGHAUS-26DEC17-B61.5 | 61° to 62° | NO | 28¢ | 32% | 62% | $0 | center 60.8, market mean 61.87, lead 1d |
| +9¢ | KXHIGHAUS-26DEC16-B67.5 | 67° to 68° | NO | 31¢ | 30% | 60% | $0 | center 66.1, market mean 68.08, lead 0d |
| +9¢ | KXHIGHTLV-26DEC16-B58.5 | 58° to 59° | NO | 27¢ | 37% | 64% | $0 | center 59.05, market mean 59.09, lead 0d |
| +8¢ | KXHIGHMIA-26DEC16-B73.5 | 73° to 74° | YES | 2¢ | 20% | 11% | $0 | center 71.07, market mean 70.18, lead 0d |
| +8¢ | KXHIGHTPHX-26DEC16-B69.5 | 69° to 70° | NO | 33¢ | 31% | 58% | $0 | center 68.5, market mean 69.0, lead 0d |
| +8¢ | KXHIGHAUS-26DEC16-B65.5 | 65° to 66° | YES | 2¢ | 37% | 10% | $0 | center 66.1, market mean 68.08, lead 0d |
| +8¢ | KXAAAGASW-26DEC21-3.3600 | Above 3.3600 | YES | 5¢ | 39% | 13% | $0 |  |
| +8¢ | KXHIGHTNOLA-26DEC17-B65.5 | 65° to 66° | NO | 53¢ | 13% | 39% | $0 | center 62.35, market mean 64.75, lead 1d |
| +8¢ | KXHIGHTHOU-26DEC17-B63.5 | 63° to 64° | NO | 43¢ | 23% | 49% | $0 | center 61.85, market mean 63.79, lead 1d |
| +8¢ | KXHIGHTSATX-26DEC17-B63.5 | 63° to 64° | NO | 30¢ | 31% | 62% | $0 | center 62.37, market mean 63.57, lead 1d |
| +8¢ | KXHIGHNY-26DEC17-B43.5 | 43° to 44° | NO | 32¢ | 35% | 60% | $0 | center 42.97, market mean 43.73, lead 1d |
| +8¢ | KXHIGHTSEA-26DEC16-B46.5 | 46° to 47° | NO | 49¢ | 35% | 43% | $0 | center 45.43, market mean 45.82, lead 0d |
| +8¢ | KXHIGHTSATX-26DEC16-B63.5 | 63° to 64° | YES | 2¢ | 35% | 10% | $0 | center 64.52, market mean 66.81, lead 0d |
| +8¢ | KXHIGHTNOLA-26DEC16-B58.5 | 58° to 59° | NO | 26¢ | 38% | 66% | $0 | center 58.6, market mean 58.86, lead 0d |
| +8¢ | KXHIGHCHI-26DEC16-B35.5 | 35° to 36° | YES | 4¢ | 20% | 12% | $0 | center 33.12, market mean 33.17, lead 0d |
| +8¢ | KXHIGHDEN-26DEC16-T39 | 38° or below | YES | 6¢ | 22% | 14% | $0 | center 39.96, market mean 40.2, lead 0d |
| +8¢ | KXHIGHDEN-26DEC16-B39.5 | 39° to 40° | NO | 45¢ | 38% | 47% | $0 | center 39.96, market mean 40.2, lead 0d |
| +8¢ | KXAAAGASW-26DEC21-3.3400 | Above 3.3400 | YES | 20¢ | 54% | 28% | $0 |  |
| +8¢ | KXHIGHCHI-26DEC16-B33.5 | 33° to 34° | NO | 27¢ | 38% | 65% | $0 | center 33.12, market mean 33.17, lead 0d |
| +8¢ | KXHIGHTATL-26DEC16-B46.5 | 46° to 47° | YES | 2¢ | 34% | 10% | $0 | center 47.7, market mean 49.41, lead 0d |
| +8¢ | KXHIGHTOKC-26DEC16-B54.5 | 54° to 55° | NO | 68¢ | 15% | 25% | $0 | center 52.51, market mean 53.22, lead 0d |
| +8¢ | KXHIGHTDC-26DEC17-B46.5 | 46° to 47° | NO | 35¢ | 34% | 58% | $0 | center 46.55, market mean 46.74, lead 1d |
| +7¢ | KXHIGHTMIN-26DEC16-B31.5 | 31° to 32° | NO | 53¢ | 30% | 40% | $0 | center 29.96, market mean 30.68, lead 0d |
| +7¢ | KXHIGHAUS-26DEC16-B69.5 | 69° to 70° | NO | 73¢ | 10% | 20% | $0 | center 66.1, market mean 68.08, lead 0d |
| +7¢ | KXAAAGASD-26DEC17-3.3650 | Above 3.3650 | YES | 32¢ | 62% | 39% | $0 |  |
| +7¢ | KXHIGHTDAL-26DEC16-B63.5 | 63° to 64° | YES | 2¢ | 17% | 9% | $0 | center 65.94, market mean 66.75, lead 0d |
| +7¢ | KXHIGHTDAL-26DEC16-B67.5 | 67° to 68° | NO | 39¢ | 31% | 54% | $0 | center 65.94, market mean 66.75, lead 0d |
| +7¢ | KXHIGHTPHX-26DEC17-B73.5 | 73° to 74° | NO | 50¢ | 18% | 43% | $0 | center 71.7, market mean 72.62, lead 1d |
| +7¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | YES | 31¢ | 60% | 38% | $0 |  |
| +7¢ | KXHIGHLAX-26DEC16-B75.5 | 75° to 76° | NO | 32¢ | 38% | 61% | $0 | center 75.19, market mean 75.37, lead 0d |
| +7¢ | KXHIGHTOKC-26DEC16-B52.5 | 52° to 53° | NO | 43¢ | 40% | 50% | $0 | center 52.51, market mean 53.22, lead 0d |
| +6¢ | KXHIGHNY-26DEC16-T57 | 56° or below | YES | 12¢ | 26% | 18% | $0 | center 54.22, market mean 57.38, lead 0d |
| +6¢ | KXHIGHTATL-26DEC16-B50.5 | 50° to 51° | NO | 55¢ | 15% | 39% | $0 | center 47.7, market mean 49.41, lead 0d |
| +6¢ | KXHIGHTDAL-26DEC17-B57.5 | 57° to 58° | NO | 32¢ | 31% | 62% | $0 | center 57.09, market mean 57.7, lead 1d |
| +6¢ | KXHIGHTSEA-26DEC16-B42.5 | 42° to 43° | YES | 2¢ | 15% | 8% | $0 | center 45.43, market mean 45.82, lead 0d |
| +6¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 6¢ | 32% | 12% | $0 |  |
