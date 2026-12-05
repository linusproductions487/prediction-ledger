# Model vs. market

Scanned 2026-12-05 20:23 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +8¢ | KXHIGHTNOLA-26DEC06-T84 | 85° or above | NO | 75¢ | 8% | 17% | $100 | center 80.42, market mean 82.79, lead 1d |
| +6¢ | KXHIGHTOKC-26DEC06-B58.5 | 58° to 59° | NO | 57¢ | 27% | 37% | $100 | center 60.45, market mean 58.59, lead 1d |
| +5¢ | KXHIGHNY-26DEC06-B56.5 | 56° to 57° | YES | 14¢ | 30% | 19% | $100 | center 55.42, market mean 53.73, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +16¢ | KXHIGHTMIN-26DEC05-B44.5 | 44° to 45° | NO | 3¢ | 29% | 81% | $0 | center 46.07, market mean 44.65, lead 0d |
| +15¢ | KXHIGHNY-26DEC05-B65.5 | 65° to 66° | NO | 4¢ | 33% | 81% | $0 | center 66.72, market mean 65.63, lead 0d |
| +15¢ | KXHIGHTATL-26DEC05-B79.5 | 79° to 80° | NO | 3¢ | 34% | 82% | $0 | center 78.8, market mean 79.43, lead 0d |
| +13¢ | KXHIGHTHOU-26DEC05-B81.5 | 81° to 82° | NO | 5¢ | 42% | 82% | $0 | center 82.4, market mean 81.67, lead 0d |
| +13¢ | KXHIGHTSATX-26DEC05-B83.5 | 83° to 84° | NO | 5¢ | 37% | 82% | $0 | center 84.2, market mean 83.53, lead 0d |
| +13¢ | KXHIGHTMIN-26DEC05-B46.5 | 46° to 47° | YES | 2¢ | 55% | 15% | $0 | center 46.07, market mean 44.65, lead 0d |
| +13¢ | KXHIGHTATL-26DEC05-T80 | 81° or above | YES | 2¢ | 55% | 15% | $0 | center 78.8, market mean 79.43, lead 0d |
| +13¢ | KXHIGHTLV-26DEC05-B58.5 | 58° to 59° | NO | 12¢ | 34% | 75% | $0 | center 57.4, market mean 58.44, lead 0d |
| +12¢ | KXHIGHTSFO-26DEC05-B58.5 | 58° to 59° | NO | 39¢ | 37% | 49% | $0 | center 59.11, market mean 59.29, lead 0d |
| +11¢ | KXHIGHNY-26DEC05-B67.5 | 67° to 68° | YES | 3¢ | 50% | 14% | $0 | center 66.72, market mean 65.63, lead 0d |
| +11¢ | KXHIGHDEN-26DEC05-T37 | 36° or below | NO | 30¢ | 7% | 59% | $0 | center 39.74, market mean 36.15, lead 0d |
| +11¢ | KXHIGHTHOU-26DEC05-B83.5 | 83° to 84° | YES | 3¢ | 48% | 14% | $0 | center 82.4, market mean 81.67, lead 0d |
| +10¢ | KXHIGHAUS-26DEC06-B76.5 | 76° to 77° | NO | 38¢ | 18% | 52% | $0 | center 73.9, market mean 75.86, lead 1d |
| +10¢ | KXHIGHTPHX-26DEC05-B64.5 | 64° to 65° | NO | 18¢ | 35% | 72% | $0 | center 63.5, market mean 64.3, lead 0d |
| +10¢ | KXHIGHTDAL-26DEC06-T72 | 73° or above | NO | 36¢ | 24% | 54% | $0 | center 68.65, market mean 72.37, lead 1d |
| +9¢ | KXHIGHTPHX-26DEC05-B62.5 | 62° to 63° | YES | 14¢ | 35% | 23% | $0 | center 63.5, market mean 64.3, lead 0d |
| +8¢ | KXHIGHNY-26DEC06-T54 | 53° or below | NO | 45¢ | 19% | 46% | $0 | center 55.42, market mean 53.73, lead 1d |
| +8¢ | KXHIGHTSEA-26DEC05-B50.5 | 50° to 51° | NO | 23¢ | 39% | 69% | $0 | center 49.2, market mean 50.28, lead 0d |
| +8¢ | KXHIGHLAX-26DEC05-B67.5 | 67° to 68° | NO | 50¢ | 33% | 42% | $0 | center 66.28, market mean 66.62, lead 0d |
| +8¢ | KXHIGHTHOU-26DEC06-T76 | 75° or below | YES | 2¢ | 34% | 10% | $0 | center 76.68, market mean 78.75, lead 1d |
| +8¢ | KXHIGHTPHX-26DEC06-B65.5 | 65° to 66° | NO | 40¢ | 28% | 52% | $0 | center 63.8, market mean 64.88, lead 1d |
| +8¢ | KXHIGHTSFO-26DEC05-B56.5 | 56° to 57° | YES | 2¢ | 18% | 10% | $0 | center 59.11, market mean 59.29, lead 0d |
| +7¢ | KXHIGHTOKC-26DEC05-T72 | 73° or above | YES | 9¢ | 48% | 16% | $0 | center 71.6, market mean 71.52, lead 0d |
| +7¢ | KXHIGHDEN-26DEC05-B39.5 | 39° to 40° | YES | 2¢ | 33% | 9% | $0 | center 39.74, market mean 36.15, lead 0d |
| +7¢ | KXHIGHTBOS-26DEC06-T48 | 49° or above | YES | 3¢ | 34% | 10% | $0 | center 47.51, market mean 45.36, lead 1d |
| +7¢ | KXHIGHTSEA-26DEC06-B48.5 | 48° to 49° | NO | 43¢ | 27% | 50% | $0 | center 49.15, market mean 48.76, lead 1d |
| +7¢ | KXHIGHLAX-26DEC05-B63.5 | 63° to 64° | YES | 2¢ | 16% | 9% | $0 | center 66.28, market mean 66.62, lead 0d |
| +7¢ | KXHIGHTHOU-26DEC06-B78.5 | 78° to 79° | NO | 45¢ | 22% | 48% | $0 | center 76.68, market mean 78.75, lead 1d |
| +6¢ | KXHIGHMIA-26DEC06-B85.5 | 85° to 86° | NO | 39¢ | 34% | 55% | $0 | center 84.55, market mean 84.79, lead 1d |
| +6¢ | KXHIGHTOKC-26DEC05-B71.5 | 71° to 72° | NO | 10¢ | 52% | 84% | $0 | center 71.6, market mean 71.52, lead 0d |
| +6¢ | KXHIGHAUS-26DEC06-B72.5 | 72° to 73° | YES | 3¢ | 29% | 9% | $0 | center 73.9, market mean 75.86, lead 1d |
| +6¢ | KXHIGHTSATX-26DEC06-B73.5 | 73° to 74° | YES | 6¢ | 37% | 12% | $0 | center 73.92, market mean 76.21, lead 1d |
| +6¢ | KXHIGHTSATX-26DEC06-B75.5 | 75° to 76° | NO | 45¢ | 29% | 49% | $0 | center 73.92, market mean 76.21, lead 1d |
| +5¢ | KXHIGHTBOS-26DEC06-B45.5 | 45° to 46° | NO | 46¢ | 24% | 49% | $0 | center 47.51, market mean 45.36, lead 1d |
| +5¢ | KXHIGHTPHX-26DEC05-B66.5 | 66° to 67° | YES | 3¢ | 14% | 8% | $0 | center 63.5, market mean 64.3, lead 0d |
| +5¢ | KXHIGHTLV-26DEC05-B56.5 | 56° to 57° | YES | 9¢ | 36% | 14% | $0 | center 57.4, market mean 58.44, lead 0d |
| +5¢ | KXHIGHTMIN-26DEC05-B48.5 | 48° to 49° | YES | 2¢ | 13% | 7% | $0 | center 46.07, market mean 44.65, lead 0d |
| +5¢ | KXHIGHTSEA-26DEC05-B48.5 | 48° to 49° | YES | 19¢ | 45% | 24% | $0 | center 49.2, market mean 50.28, lead 0d |
| +4¢ | KXHIGHLAX-26DEC06-B67.5 | 67° to 68° | NO | 49¢ | 38% | 47% | $100 | center 68.13, market mean 68.36, lead 1d |
| +3¢ | KXHIGHTBOS-26DEC06-B43.5 | 43° to 44° | NO | 81¢ | 8% | 16% | $100 | center 47.51, market mean 45.36, lead 1d |
