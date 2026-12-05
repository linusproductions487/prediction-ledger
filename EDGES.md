# Model vs. market

Scanned 2026-12-05 21:41 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +8¢ | KXHIGHLAX-26DEC06-B67.5 | 67° to 68° | NO | 43¢ | 38% | 49% | $100 | center 68.13, market mean 68.25, lead 1d |
| +5¢ | KXHIGHNY-26DEC06-B56.5 | 56° to 57° | YES | 14¢ | 30% | 19% | $100 | center 55.42, market mean 53.76, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +22¢ | KXHIGHDEN-26DEC05-T37 | 36° or below | NO | 5¢ | 7% | 73% | $0 | center 39.74, market mean 35.67, lead 0d |
| +16¢ | KXHIGHTMIN-26DEC05-B44.5 | 44° to 45° | NO | 3¢ | 30% | 81% | $0 | center 46.07, market mean 44.61, lead 0d |
| +13¢ | KXHIGHTMIN-26DEC05-B46.5 | 46° to 47° | YES | 2¢ | 57% | 15% | $0 | center 46.07, market mean 44.61, lead 0d |
| +12¢ | KXHIGHTSATX-26DEC05-B83.5 | 83° to 84° | NO | 9¢ | 35% | 79% | $0 | center 84.37, market mean 83.67, lead 0d |
| +10¢ | KXHIGHDEN-26DEC05-B37.5 | 37° to 38° | YES | 2¢ | 23% | 12% | $0 | center 39.74, market mean 35.67, lead 0d |
| +10¢ | KXHIGHTSEA-26DEC05-B50.5 | 50° to 51° | NO | 13¢ | 40% | 77% | $0 | center 49.3, market mean 50.58, lead 0d |
| +10¢ | KXHIGHTPHX-26DEC05-B64.5 | 64° to 65° | NO | 8¢ | 47% | 82% | $0 | center 63.6, market mean 64.47, lead 0d |
| +10¢ | KXHIGHAUS-26DEC06-B76.5 | 76° to 77° | NO | 36¢ | 22% | 54% | $0 | center 74.3, market mean 75.88, lead 1d |
| +10¢ | KXHIGHTPHX-26DEC05-B62.5 | 62° to 63° | YES | 2¢ | 44% | 12% | $0 | center 63.6, market mean 64.47, lead 0d |
| +10¢ | KXHIGHTHOU-26DEC06-B78.5 | 78° to 79° | NO | 38¢ | 22% | 52% | $0 | center 76.68, market mean 78.63, lead 1d |
| +10¢ | KXHIGHTDAL-26DEC06-T72 | 73° or above | NO | 35¢ | 25% | 55% | $0 | center 68.85, market mean 72.36, lead 1d |
| +8¢ | KXHIGHTSATX-26DEC06-B73.5 | 73° to 74° | YES | 2¢ | 37% | 10% | $0 | center 73.92, market mean 76.29, lead 1d |
| +8¢ | KXHIGHTLV-26DEC05-B58.5 | 58° to 59° | NO | 18¢ | 40% | 74% | $0 | center 57.4, market mean 58.28, lead 0d |
| +8¢ | KXHIGHTHOU-26DEC06-T76 | 75° or below | YES | 2¢ | 34% | 10% | $0 | center 76.68, market mean 78.63, lead 1d |
| +8¢ | KXHIGHTSFO-26DEC05-B56.5 | 56° to 57° | YES | 2¢ | 18% | 10% | $0 | center 59.11, market mean 59.01, lead 0d |
| +8¢ | KXHIGHTBOS-26DEC06-T48 | 49° or above | YES | 2¢ | 34% | 10% | $0 | center 47.51, market mean 45.29, lead 1d |
| +7¢ | KXHIGHNY-26DEC06-T54 | 53° or below | NO | 48¢ | 19% | 45% | $0 | center 55.42, market mean 53.76, lead 1d |
| +7¢ | KXHIGHTSEA-26DEC06-B48.5 | 48° to 49° | NO | 43¢ | 27% | 50% | $0 | center 49.15, market mean 48.74, lead 1d |
| +7¢ | KXHIGHTSATX-26DEC06-B75.5 | 75° to 76° | NO | 43¢ | 29% | 50% | $0 | center 73.92, market mean 76.29, lead 1d |
| +7¢ | KXHIGHTBOS-26DEC06-B45.5 | 45° to 46° | NO | 42¢ | 24% | 51% | $0 | center 47.51, market mean 45.29, lead 1d |
| +6¢ | KXHIGHTPHX-26DEC06-B65.5 | 65° to 66° | NO | 45¢ | 28% | 49% | $0 | center 63.8, market mean 64.67, lead 1d |
| +6¢ | KXHIGHTLV-26DEC05-B60.5 | 60° to 61° | YES | 2¢ | 15% | 8% | $0 | center 57.4, market mean 58.28, lead 0d |
| +6¢ | KXHIGHMIA-26DEC06-B85.5 | 85° to 86° | NO | 39¢ | 35% | 55% | $0 | center 84.65, market mean 84.78, lead 1d |
| +6¢ | KXHIGHLAX-26DEC05-B67.5 | 67° to 68° | NO | 51¢ | 35% | 43% | $0 | center 66.28, market mean 66.6, lead 0d |
| +5¢ | KXHIGHLAX-26DEC05-B69.5 | 69° to 70° | YES | 2¢ | 13% | 7% | $0 | center 66.28, market mean 66.6, lead 0d |
| +4¢ | KXHIGHTSFO-26DEC06-B56.5 | 56° to 57° | NO | 52¢ | 32% | 44% | $100 | center 56.06, market mean 56.73, lead 1d |
| +4¢ | KXHIGHTBOS-26DEC06-B43.5 | 43° to 44° | NO | 81¢ | 8% | 15% | $100 | center 47.51, market mean 45.29, lead 1d |
| +3¢ | KXHIGHAUS-26DEC06-B72.5 | 72° to 73° | YES | 11¢ | 26% | 14% | $100 | center 74.3, market mean 75.88, lead 1d |
| +3¢ | KXHIGHTSATX-26DEC06-T73 | 72° or below | YES | 10¢ | 24% | 13% | $100 | center 73.92, market mean 76.29, lead 1d |
| +2¢ | KXHIGHTBOS-26DEC06-B47.5 | 47° to 48° | YES | 20¢ | 33% | 22% | $100 | center 47.51, market mean 45.29, lead 1d |
| +2¢ | KXHIGHTPHX-26DEC06-B61.5 | 61° to 62° | YES | 9¢ | 20% | 11% | $100 | center 63.8, market mean 64.67, lead 1d |
| +2¢ | KXHIGHTHOU-26DEC06-B76.5 | 76° to 77° | YES | 22¢ | 32% | 24% | $100 | center 76.68, market mean 78.63, lead 1d |
| +1¢ | KXHIGHLAX-26DEC06-B65.5 | 65° to 66° | YES | 8¢ | 17% | 9% | $100 | center 68.13, market mean 68.25, lead 1d |
| +1¢ | KXHIGHTNOLA-26DEC06-T84 | 85° or above | NO | 85¢ | 8% | 14% | $100 | center 80.42, market mean 82.6, lead 1d |
| +1¢ | KXHIGHTLV-26DEC06-T54 | 53° or below | YES | 10¢ | 19% | 11% | $100 | center 55.4, market mean 55.61, lead 1d |
| +1¢ | KXHIGHMIA-26DEC06-B81.5 | 81° to 82° | YES | 6¢ | 13% | 7% | $100 | center 84.65, market mean 84.78, lead 1d |
| +1¢ | KXHIGHTNOLA-26DEC06-B79.5 | 79° to 80° | YES | 17¢ | 27% | 18% | $100 | center 80.42, market mean 82.6, lead 1d |
| +1¢ | KXHIGHNY-26DEC06-B58.5 | 58° to 59° | YES | 7¢ | 14% | 8% | $100 | center 55.42, market mean 53.76, lead 1d |
| +0¢ | KXHIGHTOKC-26DEC06-B56.5 | 56° to 57° | NO | 79¢ | 14% | 20% | $100 | center 59.65, market mean 58.37, lead 1d |
| -0¢ | KXHIGHMIA-26DEC06-B87.5 | 87° to 88° | YES | 9¢ | 15% | 9% | $100 | center 84.65, market mean 84.78, lead 1d |
