# Model vs. market

Scanned 2026-12-20 21:30 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +8¢ | KXHIGHLAX-26DEC21-B64.5 | 64° to 65° | NO | 43¢ | 36% | 48% | $100 | center 64.17, market mean 64.13, lead 1d |
| +7¢ | KXHIGHNY-26DEC21-B49.5 | 49° to 50° | YES | 13¢ | 32% | 20% | $100 | center 50.66, market mean 52.33, lead 1d |
| +6¢ | KXHIGHMIA-26DEC21-B76.5 | 76° to 77° | NO | 46¢ | 38% | 48% | $100 | center 76.05, market mean 77.01, lead 1d |
| +6¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 31¢ | 56% | 63% | $100 |  |
| +6¢ | KXHIGHPHIL-26DEC21-B54.5 | 54° to 55° | NO | 58¢ | 26% | 36% | $100 | center 52.59, market mean 55.07, lead 1d |
| +6¢ | KXHIGHTNOLA-26DEC21-B68.5 | 68° to 69° | NO | 51¢ | 31% | 43% | $100 | center 68.77, market mean 68.8, lead 1d |
| +6¢ | KXHIGHCHI-26DEC21-B44.5 | 44° to 45° | NO | 50¢ | 35% | 44% | $100 | center 45.58, market mean 45.33, lead 1d |
| +5¢ | KXHIGHAUS-26DEC21-T71 | 70° or below | NO | 51¢ | 33% | 44% | $100 | center 71.65, market mean 70.69, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +19¢ | KXHIGHTNOLA-26DEC20-B58.5 | 58° to 59° | NO | 2¢ | 20% | 79% | $0 | center 61.77, market mean 58.59, lead 0d |
| +16¢ | KXHIGHTBOS-26DEC20-B38.5 | 38° to 39° | NO | 2¢ | 33% | 82% | $0 | center 39.9, market mean 38.53, lead 0d |
| +16¢ | KXHIGHTSFO-26DEC20-B62.5 | 62° to 63° | NO | 4¢ | 28% | 80% | $0 | center 59.63, market mean 62.54, lead 0d |
| +15¢ | KXHIGHTDAL-26DEC20-B67.5 | 67° to 68° | NO | 4¢ | 30% | 81% | $0 | center 69.07, market mean 67.55, lead 0d |
| +15¢ | KXHIGHTSATX-26DEC20-B62.5 | 62° to 63° | NO | 14¢ | 20% | 71% | $0 | center 65.77, market mean 62.81, lead 0d |
| +14¢ | KXHIGHAUS-26DEC20-B64.5 | 64° to 65° | NO | 7¢ | 32% | 79% | $0 | center 65.65, market mean 64.65, lead 0d |
| +13¢ | KXHIGHTDC-26DEC20-B48.5 | 48° to 49° | NO | 3¢ | 44% | 84% | $0 | center 48.56, market mean 48.56, lead 0d |
| +12¢ | KXHIGHTOKC-26DEC20-B63.5 | 63° to 64° | NO | 2¢ | 48% | 86% | $0 | center 63.46, market mean 63.48, lead 0d |
| +12¢ | KXHIGHNY-26DEC20-B43.5 | 43° to 44° | NO | 4¢ | 46% | 84% | $0 | center 43.66, market mean 43.57, lead 0d |
| +12¢ | KXHIGHTHOU-26DEC20-T62 | 61° or below | NO | 34¢ | 7% | 54% | $0 | center 64.52, market mean 61.3, lead 0d |
| +12¢ | KXHIGHTATL-26DEC20-B57.5 | 57° to 58° | NO | 2¢ | 50% | 86% | $0 | center 57.2, market mean 57.49, lead 0d |
| +12¢ | KXHIGHNY-26DEC20-B45.5 | 45° to 46° | YES | 3¢ | 27% | 15% | $0 | center 43.66, market mean 43.57, lead 0d |
| +11¢ | KXHIGHTSEA-26DEC20-B39.5 | 39° to 40° | NO | 3¢ | 49% | 86% | $0 | center 38.51, market mean 39.55, lead 0d |
| +11¢ | KXAAAGASD-26DEC21-3.3350 | Above 3.3350 | NO | 2¢ | 52% | 87% | $0 |  |
| +11¢ | KXHIGHTATL-26DEC20-B59.5 | 59° to 60° | YES | 2¢ | 24% | 13% | $0 | center 57.2, market mean 57.49, lead 0d |
| +10¢ | KXHIGHTDAL-26DEC20-B69.5 | 69° to 70° | YES | 2¢ | 44% | 12% | $0 | center 69.07, market mean 67.55, lead 0d |
| +10¢ | KXHIGHTATL-26DEC21-B62.5 | 62° to 63° | NO | 36¢ | 24% | 54% | $0 | center 60.51, market mean 62.35, lead 1d |
| +9¢ | KXHIGHTDC-26DEC21-T59 | 60° or above | NO | 47¢ | 4% | 44% | $0 | center 55.56, market mean 59.38, lead 1d |
| +9¢ | KXHIGHTSEA-26DEC20-B41.5 | 41° to 42° | YES | 2¢ | 20% | 11% | $0 | center 38.51, market mean 39.55, lead 0d |
| +8¢ | KXHIGHNY-26DEC21-B53.5 | 53° to 54° | NO | 49¢ | 16% | 43% | $0 | center 50.66, market mean 52.33, lead 1d |
| +8¢ | KXHIGHTMIN-26DEC21-B37.5 | 37° to 38° | NO | 41¢ | 25% | 51% | $0 | center 39.51, market mean 37.65, lead 1d |
| +8¢ | KXHIGHPHIL-26DEC21-T55 | 56° or above | NO | 58¢ | 7% | 34% | $0 | center 52.59, market mean 55.07, lead 1d |
| +8¢ | KXHIGHPHIL-26DEC21-B52.5 | 52° to 53° | YES | 8¢ | 39% | 15% | $0 | center 52.59, market mean 55.07, lead 1d |
| +7¢ | KXHIGHTHOU-26DEC20-B64.5 | 64° to 65° | YES | 4¢ | 38% | 11% | $0 | center 64.52, market mean 61.3, lead 0d |
| +7¢ | KXHIGHTSFO-26DEC21-B53.5 | 53° to 54° | NO | 37¢ | 32% | 56% | $0 | center 52.63, market mean 53.74, lead 1d |
| +7¢ | KXHIGHTDC-26DEC21-B54.5 | 54° to 55° | YES | 2¢ | 31% | 9% | $0 | center 55.56, market mean 59.38, lead 1d |
| +7¢ | KXHIGHDEN-26DEC20-T63 | 64° or above | YES | 58¢ | 89% | 65% | $0 | center 64.11, market mean 63.52, lead 0d |
| +7¢ | KXHIGHTLV-26DEC20-B64.5 | 64° to 65° | YES | 4¢ | 32% | 11% | $0 | center 63.28, market mean 61.94, lead 0d |
| +7¢ | KXAAAGASD-26DEC21-3.3400 | Above 3.3400 | YES | 4¢ | 32% | 11% | $0 |  |
| +6¢ | KXHIGHAUS-26DEC20-B66.5 | 66° to 67° | YES | 4¢ | 31% | 10% | $0 | center 65.65, market mean 64.65, lead 0d |
| +6¢ | KXHIGHTDC-26DEC20-B50.5 | 50° to 51° | YES | 3¢ | 32% | 10% | $0 | center 48.56, market mean 48.56, lead 0d |
| +6¢ | KXAAAGASW-26DEC21-3.3400 | Above 3.3400 | YES | 3¢ | 32% | 10% | $0 |  |
| +6¢ | KXHIGHLAX-26DEC20-B70.5 | 70° to 71° | NO | 25¢ | 40% | 69% | $0 | center 71.17, market mean 71.01, lead 0d |
| +6¢ | KXHIGHTPHX-26DEC21-B71.5 | 71° to 72° | NO | 34¢ | 40% | 60% | $0 | center 71.76, market mean 71.03, lead 1d |
| +6¢ | KXHIGHTBOS-26DEC21-B48.5 | 48° to 49° | NO | 36¢ | 36% | 58% | $0 | center 47.9, market mean 48.66, lead 1d |
| +6¢ | KXHIGHMIA-26DEC20-B72.5 | 72° to 73° | YES | 13¢ | 42% | 19% | $0 | center 72.05, market mean 70.96, lead 0d |
| +6¢ | KXHIGHMIA-26DEC20-B70.5 | 70° to 71° | NO | 25¢ | 32% | 69% | $0 | center 72.05, market mean 70.96, lead 0d |
| +6¢ | KXHIGHMIA-26DEC20-B74.5 | 74° to 75° | YES | 6¢ | 18% | 11% | $0 | center 72.05, market mean 70.96, lead 0d |
| +5¢ | KXHIGHTDAL-26DEC21-T68 | 67° or below | NO | 81¢ | 5% | 14% | $100 | center 72.07, market mean 69.07, lead 1d |
| +4¢ | KXHIGHTLV-26DEC21-B61.5 | 61° to 62° | NO | 55¢ | 29% | 41% | $100 | center 60.28, market mean 60.55, lead 1d |
