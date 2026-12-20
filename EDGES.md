# Model vs. market

Scanned 2026-12-20 21:38 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +8¢ | KXHIGHLAX-26DEC21-B64.5 | 64° to 65° | NO | 43¢ | 36% | 48% | $100 | center 64.17, market mean 64.09, lead 1d |
| +8¢ | KXHIGHMIA-26DEC21-B76.5 | 76° to 77° | NO | 46¢ | 34% | 46% | $100 | center 76.05, market mean 77.0, lead 1d |
| +7¢ | KXHIGHNY-26DEC21-B49.5 | 49° to 50° | YES | 13¢ | 32% | 20% | $100 | center 50.66, market mean 52.32, lead 1d |
| +6¢ | KXHIGHAUS-26DEC21-T71 | 70° or below | NO | 51¢ | 32% | 43% | $100 | center 72.2, market mean 70.69, lead 1d |
| +6¢ | KXHIGHPHIL-26DEC21-B54.5 | 54° to 55° | NO | 57¢ | 27% | 37% | $100 | center 52.69, market mean 55.09, lead 1d |
| +6¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 31¢ | 56% | 63% | $100 |  |
| +6¢ | KXHIGHTOKC-26DEC21-B65.5 | 65° to 66° | NO | 57¢ | 24% | 37% | $100 | center 67.46, market mean 65.7, lead 1d |
| +6¢ | KXHIGHCHI-26DEC21-B44.5 | 44° to 45° | NO | 50¢ | 35% | 44% | $100 | center 45.18, market mean 45.33, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +18¢ | KXHIGHTNOLA-26DEC20-B58.5 | 58° to 59° | NO | 2¢ | 27% | 81% | $0 | center 60.57, market mean 58.59, lead 0d |
| +16¢ | KXHIGHTSFO-26DEC20-B62.5 | 62° to 63° | NO | 3¢ | 28% | 81% | $0 | center 59.68, market mean 62.53, lead 0d |
| +16¢ | KXHIGHTDAL-26DEC20-B67.5 | 67° to 68° | NO | 3¢ | 30% | 81% | $0 | center 69.07, market mean 67.53, lead 0d |
| +15¢ | KXHIGHTBOS-26DEC20-B38.5 | 38° to 39° | NO | 2¢ | 36% | 83% | $0 | center 39.5, market mean 38.53, lead 0d |
| +15¢ | KXHIGHAUS-26DEC20-B64.5 | 64° to 65° | NO | 6¢ | 29% | 79% | $0 | center 65.65, market mean 64.67, lead 0d |
| +14¢ | KXHIGHMIA-26DEC20-B70.5 | 70° to 71° | NO | 9¢ | 31% | 77% | $0 | center 72.05, market mean 70.77, lead 0d |
| +12¢ | KXHIGHTHOU-26DEC20-T62 | 61° or below | NO | 32¢ | 8% | 56% | $0 | center 63.97, market mean 61.2, lead 0d |
| +12¢ | KXHIGHTSEA-26DEC20-B39.5 | 39° to 40° | NO | 3¢ | 45% | 85% | $0 | center 39.51, market mean 39.55, lead 0d |
| +12¢ | KXHIGHTDC-26DEC20-B48.5 | 48° to 49° | NO | 3¢ | 48% | 86% | $0 | center 48.56, market mean 48.56, lead 0d |
| +11¢ | KXAAAGASD-26DEC21-3.3350 | Above 3.3350 | NO | 2¢ | 52% | 87% | $0 |  |
| +11¢ | KXHIGHNY-26DEC20-B43.5 | 43° to 44° | NO | 4¢ | 49% | 85% | $0 | center 44.11, market mean 43.57, lead 0d |
| +11¢ | KXHIGHAUS-26DEC20-B66.5 | 66° to 67° | YES | 6¢ | 29% | 17% | $0 | center 65.65, market mean 64.67, lead 0d |
| +10¢ | KXHIGHTATL-26DEC20-B57.5 | 57° to 58° | NO | 2¢ | 56% | 88% | $0 | center 57.2, market mean 57.49, lead 0d |
| +10¢ | KXHIGHTDC-26DEC21-T59 | 60° or above | NO | 47¢ | 4% | 43% | $0 | center 55.56, market mean 59.37, lead 1d |
| +10¢ | KXHIGHTATL-26DEC21-B62.5 | 62° to 63° | NO | 37¢ | 24% | 54% | $0 | center 60.51, market mean 62.26, lead 1d |
| +9¢ | KXHIGHTHOU-26DEC20-B64.5 | 64° to 65° | YES | 4¢ | 43% | 13% | $0 | center 63.97, market mean 61.2, lead 0d |
| +8¢ | KXHIGHNY-26DEC21-B53.5 | 53° to 54° | NO | 49¢ | 16% | 43% | $0 | center 50.66, market mean 52.32, lead 1d |
| +8¢ | KXHIGHTATL-26DEC20-B59.5 | 59° to 60° | YES | 2¢ | 19% | 10% | $0 | center 57.2, market mean 57.49, lead 0d |
| +8¢ | KXHIGHMIA-26DEC20-B74.5 | 74° to 75° | YES | 3¢ | 19% | 11% | $0 | center 72.05, market mean 70.77, lead 0d |
| +8¢ | KXHIGHPHIL-26DEC21-T55 | 56° or above | NO | 58¢ | 7% | 34% | $0 | center 52.69, market mean 55.09, lead 1d |
| +8¢ | KXHIGHTPHX-26DEC21-B71.5 | 71° to 72° | NO | 34¢ | 35% | 59% | $0 | center 70.46, market mean 71.04, lead 1d |
| +7¢ | KXHIGHNY-26DEC20-B45.5 | 45° to 46° | YES | 3¢ | 34% | 10% | $0 | center 44.11, market mean 43.57, lead 0d |
| +7¢ | KXHIGHTSFO-26DEC21-B53.5 | 53° to 54° | NO | 37¢ | 33% | 56% | $0 | center 52.83, market mean 53.74, lead 1d |
| +7¢ | KXAAAGASD-26DEC21-3.3400 | Above 3.3400 | YES | 2¢ | 32% | 9% | $0 |  |
| +7¢ | KXHIGHLAX-26DEC20-B70.5 | 70° to 71° | NO | 22¢ | 40% | 71% | $0 | center 71.17, market mean 70.94, lead 0d |
| +7¢ | KXHIGHTDC-26DEC20-B50.5 | 50° to 51° | YES | 3¢ | 33% | 10% | $0 | center 48.56, market mean 48.56, lead 0d |
| +7¢ | KXAAAGASW-26DEC21-3.3400 | Above 3.3400 | YES | 3¢ | 32% | 10% | $0 |  |
| +7¢ | KXHIGHTDC-26DEC21-B54.5 | 54° to 55° | YES | 2¢ | 31% | 9% | $0 | center 55.56, market mean 59.37, lead 1d |
| +7¢ | KXHIGHPHIL-26DEC21-B52.5 | 52° to 53° | YES | 8¢ | 39% | 15% | $0 | center 52.69, market mean 55.09, lead 1d |
| +6¢ | KXHIGHMIA-26DEC20-B72.5 | 72° to 73° | YES | 8¢ | 40% | 15% | $0 | center 72.05, market mean 70.77, lead 0d |
| +6¢ | KXHIGHTSEA-26DEC20-B41.5 | 41° to 42° | YES | 2¢ | 29% | 8% | $0 | center 39.51, market mean 39.55, lead 0d |
| +6¢ | KXHIGHTSATX-26DEC20-B62.5 | 62° to 63° | NO | 31¢ | 24% | 63% | $0 | center 64.62, market mean 63.11, lead 0d |
| +6¢ | KXHIGHTBOS-26DEC21-B48.5 | 48° to 49° | NO | 36¢ | 35% | 58% | $0 | center 47.7, market mean 48.66, lead 1d |
| +6¢ | KXHIGHTLV-26DEC20-B64.5 | 64° to 65° | YES | 3¢ | 28% | 9% | $0 | center 63.28, market mean 61.87, lead 0d |
| +6¢ | KXHIGHDEN-26DEC20-T63 | 64° or above | YES | 55¢ | 91% | 61% | $0 | center 64.11, market mean 63.45, lead 0d |
| +6¢ | KXHIGHTLV-26DEC20-B60.5 | 60° to 61° | NO | 67¢ | 18% | 27% | $0 | center 63.28, market mean 61.87, lead 0d |
| +4¢ | KXHIGHTNOLA-26DEC21-B68.5 | 68° to 69° | NO | 51¢ | 34% | 45% | $100 | center 68.77, market mean 68.8, lead 1d |
| +4¢ | KXHIGHTLV-26DEC21-B59.5 | 59° to 60° | NO | 62¢ | 23% | 34% | $100 | center 59.98, market mean 60.55, lead 1d |
| +4¢ | KXHIGHTHOU-26DEC21-B68.5 | 68° to 69° | NO | 61¢ | 25% | 35% | $100 | center 69.52, market mean 69.29, lead 1d |
| +4¢ | KXHIGHTSEA-26DEC21-B39.5 | 39° to 40° | NO | 56¢ | 32% | 40% | $100 | center 39.51, market mean 40.36, lead 1d |
