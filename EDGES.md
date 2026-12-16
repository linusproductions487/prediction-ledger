# Model vs. market

Scanned 2026-12-16 05:53 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +8¢ | KXAAAGASW-26DEC21-3.4200 | Above 3.4200 | YES | 2¢ | 18% | 10% | $100 |  |
| +7¢ | KXHIGHLAX-26DEC16-B75.5 | 75° to 76° | NO | 47¢ | 36% | 46% | $100 | center 75.22, market mean 76.03, lead 1d |
| +7¢ | KXHIGHLAX-26DEC16-B73.5 | 73° to 74° | YES | 11¢ | 27% | 18% | $100 | center 75.22, market mean 76.03, lead 1d |
| +6¢ | KXAAAGASW-26DEC21-3.3000 | Above 3.3000 | YES | 69¢ | 82% | 75% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.20 | Above 3.20 | YES | 72¢ | 86% | 78% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.50 | Above 3.50 | YES | 3¢ | 15% | 9% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +16¢ | KXHIGHNY-26DEC16-B57.5 | 57° to 58° | NO | 17¢ | 15% | 67% | $0 | center 54.28, market mean 57.35, lead 0d |
| +14¢ | KXHIGHNY-26DEC16-T57 | 56° or below | YES | 14¢ | 72% | 28% | $0 | center 54.28, market mean 57.35, lead 0d |
| +11¢ | KXHIGHAUS-26DEC16-B67.5 | 67° to 68° | NO | 25¢ | 28% | 64% | $0 | center 66.16, market mean 67.32, lead 1d |
| +11¢ | KXHIGHPHIL-26DEC16-B54.5 | 54° to 55° | YES | 4¢ | 27% | 15% | $0 | center 52.25, market mean 51.2, lead 0d |
| +11¢ | KXAAAGASW-26DEC21-3.3600 | Above 3.3600 | YES | 5¢ | 50% | 16% | $0 |  |
| +11¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | YES | 19¢ | 64% | 30% | $0 |  |
| +10¢ | KXAAAGASW-26DEC21-3.3400 | Above 3.3400 | YES | 16¢ | 62% | 26% | $0 |  |
| +10¢ | KXHIGHTLV-26DEC16-B58.5 | 58° to 59° | NO | 21¢ | 37% | 69% | $0 | center 58.48, market mean 58.91, lead 1d |
| +10¢ | KXHIGHPHIL-26DEC16-T52 | 51° or below | NO | 31¢ | 17% | 59% | $0 | center 52.25, market mean 51.2, lead 0d |
| +9¢ | KXHIGHTPHX-26DEC16-B69.5 | 69° to 70° | NO | 33¢ | 28% | 58% | $0 | center 68.88, market mean 69.0, lead 1d |
| +9¢ | KXHIGHMIA-26DEC16-B69.5 | 69° to 70° | NO | 50¢ | 30% | 41% | $0 | center 71.03, market mean 70.5, lead 0d |
| +9¢ | KXAAAGASW-26DEC21-3.3200 | Above 3.3200 | YES | 36¢ | 73% | 45% | $0 |  |
| +9¢ | KXAAAGASW-26DEC21-3.3800 | Above 3.3800 | YES | 2¢ | 38% | 11% | $0 |  |
| +9¢ | KXHIGHTOKC-26DEC16-B54.5 | 54° to 55° | NO | 41¢ | 23% | 50% | $0 | center 52.78, market mean 54.02, lead 1d |
| +8¢ | KXHIGHCHI-26DEC16-B33.5 | 33° to 34° | NO | 29¢ | 36% | 63% | $0 | center 33.12, market mean 33.16, lead 1d |
| +8¢ | KXHIGHDEN-26DEC16-B39.5 | 39° to 40° | NO | 30¢ | 35% | 62% | $0 | center 39.6, market mean 39.51, lead 1d |
| +8¢ | KXHIGHTDAL-26DEC16-B65.5 | 65° to 66° | NO | 36¢ | 30% | 56% | $0 | center 65.9, market mean 65.84, lead 1d |
| +8¢ | KXHIGHTHOU-26DEC16-B66.5 | 66° to 67° | NO | 30¢ | 34% | 62% | $0 | center 66.43, market mean 67.11, lead 1d |
| +8¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 4¢ | 37% | 12% | $0 |  |
| +7¢ | KXHIGHTLV-26DEC16-T58 | 57° or below | YES | 2¢ | 32% | 9% | $0 | center 58.48, market mean 58.91, lead 1d |
| +6¢ | KXHIGHTSATX-26DEC16-B63.5 | 63° to 64° | YES | 5¢ | 32% | 11% | $0 | center 64.54, market mean 66.3, lead 1d |
| +6¢ | KXHIGHTATL-26DEC16-B48.5 | 48° to 49° | NO | 37¢ | 31% | 57% | $0 | center 47.07, market mean 48.74, lead 0d |
| +6¢ | KXHIGHTSEA-26DEC16-B46.5 | 46° to 47° | NO | 45¢ | 28% | 49% | $0 | center 45.52, market mean 46.5, lead 1d |
| +6¢ | KXAAAGASW-26DEC21-3.4000 | Above 3.4000 | YES | 2¢ | 27% | 8% | $0 |  |
| +5¢ | KXHIGHTOKC-26DEC16-T52 | 51° or below | YES | 4¢ | 28% | 9% | $0 | center 52.78, market mean 54.02, lead 1d |
| +5¢ | KXHIGHTATL-26DEC16-B46.5 | 46° to 47° | YES | 12¢ | 37% | 17% | $0 | center 47.07, market mean 48.74, lead 0d |
| +5¢ | KXHIGHTATL-26DEC16-B50.5 | 50° to 51° | NO | 79¢ | 10% | 16% | $0 | center 47.07, market mean 48.74, lead 0d |
| +2¢ | KXHIGHAUS-26DEC16-T65 | 64° or below | YES | 10¢ | 24% | 13% | $100 | center 66.16, market mean 67.32, lead 1d |
| +2¢ | KXHIGHTDAL-26DEC16-T68 | 69° or above | YES | 6¢ | 15% | 8% | $100 | center 65.9, market mean 65.84, lead 1d |
| +2¢ | KXHIGHTPHX-26DEC16-T67 | 66° or below | YES | 8¢ | 18% | 10% | $100 | center 68.88, market mean 69.0, lead 1d |
| +2¢ | KXHIGHDEN-26DEC16-T39 | 38° or below | YES | 23¢ | 31% | 25% | $100 | center 39.6, market mean 39.51, lead 1d |
| +0¢ | KXHIGHTNOLA-26DEC16-B58.5 | 58° to 59° | NO | 54¢ | 35% | 46% | $100 | center 58.61, market mean 59.09, lead 1d |
| +0¢ | KXHIGHAUS-26DEC16-B65.5 | 65° to 66° | YES | 24¢ | 33% | 24% | $100 | center 66.16, market mean 67.32, lead 1d |
| -1¢ | KXHIGHCHI-26DEC16-B35.5 | 35° to 36° | YES | 14¢ | 20% | 13% | $100 | center 33.12, market mean 33.16, lead 1d |
| -1¢ | KXHIGHTSATX-26DEC16-B65.5 | 65° to 66° | NO | 60¢ | 31% | 41% | $100 | center 64.54, market mean 66.3, lead 1d |
| -1¢ | KXHIGHTPHX-26DEC16-B71.5 | 71° to 72° | YES | 13¢ | 19% | 12% | $100 | center 68.88, market mean 69.0, lead 1d |
| -2¢ | KXHIGHTHOU-26DEC16-B64.5 | 64° to 65° | YES | 15¢ | 25% | 13% | $100 | center 66.43, market mean 67.11, lead 1d |
| -2¢ | KXHIGHTNOLA-26DEC16-B56.5 | 56° to 57° | YES | 17¢ | 23% | 15% | $100 | center 58.61, market mean 59.09, lead 1d |
| -3¢ | KXHIGHTSATX-26DEC16-T63 | 62° or below | YES | 13¢ | 18% | 10% | $100 | center 64.54, market mean 66.3, lead 1d |
| -4¢ | KXHIGHTSFO-26DEC16-B61.5 | 61° to 62° | YES | 17¢ | 20% | 13% | $100 | center 59.04, market mean 58.25, lead 1d |
