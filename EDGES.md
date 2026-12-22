# Model vs. market

Scanned 2026-12-22 22:59 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXAAAGASW-26DEC28-3.3200 | Above 3.3200 | NO | 5¢ | 73% | 85% | $100 |  |
| +9¢ | KXAAAGASW-26DEC28-3.3600 | Above 3.3600 | NO | 34¢ | 47% | 57% | $100 |  |
| +9¢ | KXHIGHDEN-26DEC23-B22.5 | 22° to 23° | NO | 60¢ | 19% | 31% | $100 | center 25.08, market mean 22.99, lead 1d |
| +8¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 8¢ | 75% | 84% | $100 |  |
| +7¢ | KXHIGHTATL-26DEC23-B65.5 | 65° to 66° | NO | 61¢ | 23% | 32% | $100 | center 67.61, market mean 65.47, lead 1d |
| +6¢ | KXHIGHAUS-26DEC23-B63.5 | 63° to 64° | NO | 65¢ | 17% | 29% | $100 | center 62.14, market mean 62.91, lead 1d |
| +6¢ | KXAAAGASW-26DEC28-3.4000 | Above 3.4000 | YES | 10¢ | 22% | 16% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +17¢ | KXHIGHCHI-26DEC22-B57.5 | 57° to 58° | NO | 3¢ | 28% | 80% | $0 | center 59.38, market mean 57.49, lead 0d |
| +15¢ | KXAAAGASD-26DEC23-3.3550 | Above 3.3550 | NO | 2¢ | 38% | 83% | $0 |  |
| +14¢ | KXHIGHDEN-26DEC22-T32 | 31° or below | NO | 4¢ | 34% | 82% | $0 | center 32.53, market mean 30.67, lead 0d |
| +11¢ | KXHIGHTSEA-26DEC22-B37.5 | 37° to 38° | NO | 5¢ | 45% | 84% | $0 | center 37.4, market mean 37.51, lead 0d |
| +10¢ | KXHIGHTSATX-26DEC22-T72 | 71° or below | NO | 23¢ | 15% | 67% | $0 | center 72.46, market mean 70.91, lead 0d |
| +9¢ | KXHIGHMIA-26DEC23-B83.5 | 83° to 84° | NO | 28¢ | 35% | 63% | $0 | center 82.63, market mean 83.13, lead 1d |
| +8¢ | KXHIGHTOKC-26DEC23-T48 | 47° or below | NO | 32¢ | 27% | 60% | $0 | center 51.13, market mean 47.42, lead 1d |
| +8¢ | KXHIGHTLV-26DEC23-B46.5 | 46° to 47° | NO | 27¢ | 38% | 65% | $0 | center 46.42, market mean 46.28, lead 1d |
| +8¢ | KXHIGHCHI-26DEC22-B59.5 | 59° to 60° | YES | 2¢ | 34% | 10% | $0 | center 59.38, market mean 57.49, lead 0d |
| +7¢ | KXHIGHTDAL-26DEC23-B60.5 | 60° to 61° | NO | 59¢ | 13% | 34% | $0 | center 60.87, market mean 60.91, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC23-B54.5 | 54° to 55° | NO | 41¢ | 30% | 53% | $0 | center 53.39, market mean 54.18, lead 1d |
| +6¢ | KXHIGHTHOU-26DEC23-B72.5 | 72° to 73° | NO | 53¢ | 18% | 41% | $0 | center 70.0, market mean 72.27, lead 1d |
| +6¢ | KXHIGHLAX-26DEC23-B62.5 | 62° to 63° | NO | 38¢ | 37% | 56% | $0 | center 62.89, market mean 63.25, lead 1d |
| +6¢ | KXHIGHTSEA-26DEC22-B39.5 | 39° to 40° | YES | 3¢ | 29% | 9% | $0 | center 37.4, market mean 37.51, lead 0d |
| +6¢ | KXHIGHTLV-26DEC22-B50.5 | 50° to 51° | NO | 10¢ | 56% | 84% | $0 | center 50.77, market mean 50.66, lead 0d |
| +6¢ | KXHIGHTSATX-26DEC23-B62.5 | 62° to 63° | NO | 43¢ | 28% | 51% | $0 | center 62.31, market mean 62.59, lead 1d |
| +6¢ | KXAAAGASW-26DEC28-3.3400 | Above 3.3400 | NO | 15¢ | 60% | 79% | $0 |  |
| +6¢ | KXHIGHTMIN-26DEC23-B33.5 | 33° to 34° | NO | 44¢ | 27% | 50% | $0 | center 33.37, market mean 33.11, lead 1d |
| +5¢ | KXHIGHDEN-26DEC23-B26.5 | 26° to 27° | YES | 11¢ | 28% | 16% | $100 | center 25.08, market mean 22.99, lead 1d |
| +5¢ | KXAAAGASD-26DEC23-3.3600 | Above 3.3600 | NO | 65¢ | 20% | 30% | $100 |  |
| +5¢ | KXHIGHTNOLA-26DEC23-B75.5 | 75° to 76° | NO | 71¢ | 15% | 24% | $100 | center 73.71, market mean 74.75, lead 1d |
| +4¢ | KXHIGHTDAL-26DEC23-T58 | 57° or below | YES | 14¢ | 30% | 18% | $100 | center 60.87, market mean 60.91, lead 1d |
| +4¢ | KXHIGHLAX-26DEC23-T62 | 61° or below | YES | 10¢ | 25% | 14% | $100 | center 62.89, market mean 63.25, lead 1d |
| +4¢ | KXHIGHCHI-26DEC23-B56.5 | 56° to 57° | NO | 62¢ | 25% | 34% | $100 | center 58.63, market mean 57.86, lead 1d |
| +4¢ | KXHIGHPHIL-26DEC23-B67.5 | 67° to 68° | NO | 67¢ | 18% | 29% | $100 | center 64.78, market mean 66.9, lead 1d |
| +4¢ | KXHIGHTBOS-26DEC23-T51 | 50° or below | NO | 83¢ | 6% | 13% | $100 | center 53.83, market mean 52.32, lead 1d |
| +3¢ | KXHIGHTPHX-26DEC23-B56.5 | 56° to 57° | YES | 12¢ | 26% | 15% | $100 | center 54.59, market mean 53.8, lead 1d |
| +3¢ | KXHIGHTATL-26DEC23-T65 | 64° or below | NO | 75¢ | 10% | 22% | $100 | center 67.61, market mean 65.47, lead 1d |
| +3¢ | KXHIGHTSFO-26DEC23-T52 | 51° or below | YES | 8¢ | 20% | 11% | $100 | center 53.39, market mean 54.18, lead 1d |
| +3¢ | KXHIGHTATL-26DEC23-B69.5 | 69° to 70° | YES | 10¢ | 23% | 13% | $100 | center 67.61, market mean 65.47, lead 1d |
| +3¢ | KXHIGHTBOS-26DEC23-B55.5 | 55° to 56° | YES | 16¢ | 27% | 19% | $100 | center 53.83, market mean 52.32, lead 1d |
| +2¢ | KXHIGHDEN-26DEC23-T22 | 21° or below | NO | 86¢ | 5% | 12% | $100 | center 25.08, market mean 22.99, lead 1d |
| +2¢ | KXHIGHPHIL-26DEC23-B63.5 | 63° to 64° | YES | 12¢ | 25% | 14% | $100 | center 64.78, market mean 66.9, lead 1d |
| +2¢ | KXHIGHTLV-26DEC23-B48.5 | 48° to 49° | YES | 12¢ | 23% | 14% | $100 | center 46.42, market mean 46.28, lead 1d |
| +1¢ | KXHIGHNY-26DEC23-B58.5 | 58° to 59° | YES | 11¢ | 18% | 12% | $100 | center 61.1, market mean 61.5, lead 1d |
| +1¢ | KXHIGHTDAL-26DEC23-B62.5 | 62° to 63° | NO | 81¢ | 12% | 18% | $100 | center 60.87, market mean 60.91, lead 1d |
| +1¢ | KXHIGHTHOU-26DEC23-B68.5 | 68° to 69° | YES | 11¢ | 22% | 12% | $100 | center 70.0, market mean 72.27, lead 1d |
| +0¢ | KXHIGHAUS-26DEC23-B61.5 | 61° to 62° | NO | 73¢ | 18% | 27% | $100 | center 62.14, market mean 62.91, lead 1d |
| +0¢ | KXHIGHAUS-26DEC23-T66 | 67° or above | YES | 9¢ | 16% | 9% | $100 | center 62.14, market mean 62.91, lead 1d |
| +0¢ | KXHIGHTPHX-26DEC23-T54 | 53° or below | NO | 63¢ | 28% | 37% | $100 | center 54.59, market mean 53.8, lead 1d |
