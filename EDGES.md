# Model vs. market

Scanned 2026-12-20 17:15 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +8¢ | KXHIGHPHIL-26DEC21-T55 | 56° or above | NO | 78¢ | 2% | 14% | $100 | center 51.59, market mean 54.68, lead 1d |
| +7¢ | KXHIGHNY-26DEC21-B51.5 | 51° to 52° | NO | 66¢ | 16% | 27% | $100 | center 48.66, market mean 52.27, lead 1d |
| +7¢ | KXHIGHLAX-26DEC21-B64.5 | 64° to 65° | NO | 45¢ | 36% | 48% | $100 | center 64.17, market mean 64.1, lead 1d |
| +6¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 31¢ | 56% | 63% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +13¢ | KXHIGHTDC-26DEC21-T59 | 60° or above | NO | 47¢ | 1% | 40% | $0 | center 54.56, market mean 59.1, lead 1d |
| +12¢ | KXHIGHAUS-26DEC20-B68.5 | 68° to 69° | YES | 4¢ | 28% | 16% | $0 | center 67.65, market mean 64.82, lead 0d |
| +12¢ | KXHIGHTPHX-26DEC20-T73 | 72° or below | YES | 3¢ | 27% | 15% | $0 | center 73.76, market mean 74.03, lead 0d |
| +12¢ | KXHIGHTHOU-26DEC20-B66.5 | 66° to 67° | YES | 3¢ | 27% | 15% | $0 | center 64.52, market mean 62.56, lead 0d |
| +12¢ | KXHIGHTATL-26DEC20-B57.5 | 57° to 58° | NO | 25¢ | 24% | 63% | $0 | center 55.51, market mean 57.2, lead 0d |
| +12¢ | KXHIGHTATL-26DEC21-B62.5 | 62° to 63° | NO | 28¢ | 24% | 60% | $0 | center 60.51, market mean 62.29, lead 1d |
| +11¢ | KXAAAGASD-26DEC21-3.3350 | Above 3.3350 | NO | 3¢ | 52% | 86% | $0 |  |
| +11¢ | KXHIGHLAX-26DEC20-B70.5 | 70° to 71° | NO | 41¢ | 36% | 48% | $0 | center 71.17, market mean 70.68, lead 0d |
| +11¢ | KXHIGHPHIL-26DEC21-B54.5 | 54° to 55° | NO | 42¢ | 14% | 47% | $0 | center 51.59, market mean 54.68, lead 1d |
| +11¢ | KXHIGHTBOS-26DEC20-B38.5 | 38° to 39° | NO | 19¢ | 33% | 70% | $0 | center 39.9, market mean 38.53, lead 0d |
| +10¢ | KXHIGHNY-26DEC21-B53.5 | 53° to 54° | NO | 54¢ | 3% | 36% | $0 | center 48.66, market mean 52.27, lead 1d |
| +10¢ | KXHIGHNY-26DEC20-B43.5 | 43° to 44° | NO | 19¢ | 38% | 71% | $0 | center 43.66, market mean 43.62, lead 0d |
| +10¢ | KXHIGHTSEA-26DEC20-B39.5 | 39° to 40° | NO | 5¢ | 49% | 85% | $0 | center 38.51, market mean 39.61, lead 0d |
| +10¢ | KXHIGHTOKC-26DEC20-B63.5 | 63° to 64° | NO | 45¢ | 34% | 45% | $0 | center 62.46, market mean 63.9, lead 0d |
| +10¢ | KXHIGHTHOU-26DEC20-B62.5 | 62° to 63° | NO | 38¢ | 21% | 52% | $0 | center 64.52, market mean 62.56, lead 0d |
| +10¢ | KXHIGHTOKC-26DEC20-B61.5 | 61° to 62° | YES | 13¢ | 35% | 23% | $0 | center 62.46, market mean 63.9, lead 0d |
| +9¢ | KXHIGHCHI-26DEC20-B45.5 | 45° to 46° | YES | 13¢ | 33% | 22% | $0 | center 46.58, market mean 47.75, lead 0d |
| +9¢ | KXHIGHTNOLA-26DEC20-T58 | 57° or below | NO | 75¢ | 7% | 16% | $0 | center 61.77, market mean 58.42, lead 0d |
| +9¢ | KXHIGHTATL-26DEC20-B55.5 | 55° to 56° | YES | 19¢ | 38% | 28% | $0 | center 55.51, market mean 57.2, lead 0d |
| +8¢ | KXHIGHMIA-26DEC20-B72.5 | 72° to 73° | NO | 45¢ | 37% | 47% | $0 | center 72.05, market mean 72.14, lead 0d |
| +8¢ | KXHIGHTOKC-26DEC20-B65.5 | 65° to 66° | NO | 69¢ | 13% | 23% | $0 | center 62.46, market mean 63.9, lead 0d |
| +8¢ | KXHIGHTHOU-26DEC20-B64.5 | 64° to 65° | YES | 17¢ | 37% | 25% | $0 | center 64.52, market mean 62.56, lead 0d |
| +8¢ | KXHIGHNY-26DEC20-B41.5 | 41° to 42° | YES | 7¢ | 24% | 15% | $0 | center 43.66, market mean 43.62, lead 0d |
| +8¢ | KXHIGHTSFO-26DEC20-B62.5 | 62° to 63° | NO | 67¢ | 15% | 25% | $0 | center 59.63, market mean 60.77, lead 0d |
| +7¢ | KXHIGHTSEA-26DEC20-B41.5 | 41° to 42° | YES | 5¢ | 20% | 12% | $0 | center 38.51, market mean 39.61, lead 0d |
| +7¢ | KXHIGHDEN-26DEC20-B60.5 | 60° to 61° | YES | 2¢ | 16% | 9% | $0 | center 64.11, market mean 63.78, lead 0d |
| +7¢ | KXHIGHPHIL-26DEC21-B50.5 | 50° to 51° | YES | 4¢ | 34% | 11% | $0 | center 51.59, market mean 54.68, lead 1d |
| +7¢ | KXHIGHTDAL-26DEC20-B71.5 | 71° to 72° | YES | 6¢ | 21% | 13% | $0 | center 69.07, market mean 69.01, lead 0d |
| +7¢ | KXHIGHPHIL-26DEC21-B52.5 | 52° to 53° | YES | 7¢ | 36% | 14% | $0 | center 51.59, market mean 54.68, lead 1d |
| +7¢ | KXHIGHTSFO-26DEC21-B53.5 | 53° to 54° | NO | 39¢ | 32% | 54% | $0 | center 52.63, market mean 53.38, lead 1d |
| +7¢ | KXHIGHTDC-26DEC21-B54.5 | 54° to 55° | YES | 5¢ | 34% | 12% | $0 | center 54.56, market mean 59.1, lead 1d |
| +7¢ | KXHIGHNY-26DEC21-B47.5 | 47° to 48° | YES | 3¢ | 32% | 10% | $0 | center 48.66, market mean 52.27, lead 1d |
| +6¢ | KXHIGHTPHX-26DEC20-B73.5 | 73° to 74° | NO | 30¢ | 37% | 64% | $0 | center 73.76, market mean 74.03, lead 0d |
| +6¢ | KXHIGHTNOLA-26DEC20-B58.5 | 58° to 59° | NO | 45¢ | 17% | 49% | $0 | center 61.77, market mean 58.42, lead 0d |
| +6¢ | KXHIGHNY-26DEC20-B45.5 | 45° to 46° | YES | 11¢ | 24% | 17% | $0 | center 43.66, market mean 43.62, lead 0d |
| +6¢ | KXHIGHCHI-26DEC20-T45 | 44° or below | YES | 2¢ | 15% | 8% | $0 | center 46.58, market mean 47.75, lead 0d |
| +6¢ | KXHIGHNY-26DEC21-B49.5 | 49° to 50° | YES | 8¢ | 34% | 14% | $0 | center 48.66, market mean 52.27, lead 1d |
| +6¢ | KXHIGHTSATX-26DEC20-B64.5 | 64° to 65° | NO | 61¢ | 23% | 33% | $0 | center 66.77, market mean 64.8, lead 0d |
| +6¢ | KXHIGHTDC-26DEC20-B52.5 | 52° to 53° | YES | 2¢ | 15% | 8% | $0 | center 49.56, market mean 49.02, lead 0d |
| +6¢ | KXHIGHCHI-26DEC20-B47.5 | 47° to 48° | NO | 38¢ | 35% | 56% | $0 | center 46.58, market mean 47.75, lead 0d |
