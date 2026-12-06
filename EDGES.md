# Model vs. market

Scanned 2026-12-06 21:37 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +7¢ | KXHIGHMIA-26DEC07-B86.5 | 86° to 87° | NO | 54¢ | 28% | 39% | $100 | center 84.86, market mean 85.58, lead 1d |
| +6¢ | KXHIGHTDAL-26DEC07-B52.5 | 52° to 53° | YES | 15¢ | 33% | 21% | $100 | center 53.53, market mean 54.98, lead 1d |
| +5¢ | KXHIGHTPHX-26DEC07-B69.5 | 69° to 70° | NO | 50¢ | 35% | 45% | $100 | center 68.33, market mean 68.66, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +20¢ | KXHIGHTATL-26DEC06-B71.5 | 71° to 72° | NO | 2¢ | 16% | 78% | $0 | center 74.81, market mean 71.59, lead 0d |
| +18¢ | KXHIGHDEN-26DEC06-B31.5 | 31° to 32° | NO | 3¢ | 23% | 79% | $0 | center 33.46, market mean 31.59, lead 0d |
| +13¢ | KXHIGHTLV-26DEC06-B56.5 | 56° to 57° | NO | 4¢ | 41% | 83% | $0 | center 56.42, market mean 56.49, lead 0d |
| +12¢ | KXHIGHDEN-26DEC06-B33.5 | 33° to 34° | YES | 4¢ | 55% | 16% | $0 | center 33.46, market mean 31.59, lead 0d |
| +12¢ | KXHIGHAUS-26DEC06-B76.5 | 76° to 77° | YES | 2¢ | 26% | 14% | $0 | center 74.76, market mean 74.55, lead 0d |
| +12¢ | KXHIGHTBOS-26DEC06-B43.5 | 43° to 44° | NO | 31¢ | 10% | 57% | $0 | center 47.07, market mean 44.08, lead 0d |
| +11¢ | KXHIGHTLV-26DEC06-B58.5 | 58° to 59° | YES | 2¢ | 25% | 13% | $0 | center 56.42, market mean 56.49, lead 0d |
| +11¢ | KXHIGHTLV-26DEC06-B54.5 | 54° to 55° | YES | 4¢ | 27% | 15% | $0 | center 56.42, market mean 56.49, lead 0d |
| +11¢ | KXHIGHNY-26DEC06-B54.5 | 54° to 55° | NO | 38¢ | 40% | 51% | $0 | center 54.76, market mean 54.23, lead 0d |
| +9¢ | KXHIGHAUS-26DEC06-B74.5 | 74° to 75° | NO | 3¢ | 58% | 88% | $0 | center 74.76, market mean 74.55, lead 0d |
| +9¢ | KXHIGHLAX-26DEC06-B67.5 | 67° to 68° | NO | 16¢ | 44% | 75% | $0 | center 67.77, market mean 67.81, lead 0d |
| +8¢ | KXHIGHNY-26DEC06-B56.5 | 56° to 57° | YES | 10¢ | 27% | 18% | $0 | center 54.76, market mean 54.23, lead 0d |
| +8¢ | KXHIGHTSEA-26DEC07-B50.5 | 50° to 51° | NO | 34¢ | 28% | 58% | $0 | center 50.72, market mean 50.98, lead 1d |
| +8¢ | KXHIGHTLV-26DEC07-B57.5 | 57° to 58° | NO | 24¢ | 35% | 68% | $0 | center 57.82, market mean 58.02, lead 1d |
| +8¢ | KXHIGHTBOS-26DEC06-B47.5 | 47° to 48° | YES | 2¢ | 35% | 10% | $0 | center 47.07, market mean 44.08, lead 0d |
| +8¢ | KXHIGHTDC-26DEC06-B61.5 | 61° to 62° | YES | 5¢ | 37% | 13% | $0 | center 60.82, market mean 58.66, lead 0d |
| +8¢ | KXHIGHPHIL-26DEC06-B58.5 | 58° to 59° | NO | 41¢ | 39% | 52% | $0 | center 58.39, market mean 57.79, lead 0d |
| +7¢ | KXHIGHTSEA-26DEC06-T46 | 45° or below | NO | 72¢ | 12% | 21% | $0 | center 47.82, market mean 46.17, lead 0d |
| +7¢ | KXHIGHCHI-26DEC07-B43.5 | 43° to 44° | NO | 53¢ | 16% | 40% | $0 | center 40.83, market mean 42.41, lead 1d |
| +7¢ | KXHIGHLAX-26DEC06-B69.5 | 69° to 70° | YES | 16¢ | 31% | 23% | $0 | center 67.77, market mean 67.81, lead 0d |
| +7¢ | KXHIGHTHOU-26DEC07-B60.5 | 60° to 61° | NO | 53¢ | 19% | 40% | $0 | center 61.43, market mean 61.1, lead 1d |
| +7¢ | KXHIGHTSFO-26DEC06-B56.5 | 56° to 57° | NO | 21¢ | 39% | 72% | $0 | center 56.14, market mean 56.88, lead 0d |
| +7¢ | KXHIGHTSEA-26DEC06-B46.5 | 46° to 47° | NO | 35¢ | 31% | 58% | $0 | center 47.82, market mean 46.17, lead 0d |
| +7¢ | KXHIGHTDC-26DEC06-B63.5 | 63° to 64° | YES | 2¢ | 16% | 9% | $0 | center 60.82, market mean 58.66, lead 0d |
| +6¢ | KXHIGHTDAL-26DEC07-B54.5 | 54° to 55° | NO | 45¢ | 28% | 49% | $0 | center 53.53, market mean 54.98, lead 1d |
| +6¢ | KXHIGHTOKC-26DEC07-B48.5 | 48° to 49° | NO | 40¢ | 30% | 54% | $0 | center 47.54, market mean 48.51, lead 1d |
| +6¢ | KXHIGHTATL-26DEC07-B68.5 | 68° to 69° | NO | 44¢ | 29% | 50% | $0 | center 68.51, market mean 68.85, lead 1d |
| +6¢ | KXHIGHTNOLA-26DEC07-B69.5 | 69° to 70° | NO | 45¢ | 25% | 49% | $0 | center 67.7, market mean 68.8, lead 1d |
| +6¢ | KXHIGHCHI-26DEC07-B39.5 | 39° to 40° | YES | 7¢ | 32% | 13% | $0 | center 40.83, market mean 42.41, lead 1d |
| +6¢ | KXHIGHTPHX-26DEC06-B65.5 | 65° to 66° | NO | 11¢ | 55% | 83% | $0 | center 64.88, market mean 65.37, lead 0d |
| +6¢ | KXHIGHTDC-26DEC06-B57.5 | 57° to 58° | NO | 56¢ | 8% | 38% | $0 | center 60.82, market mean 58.66, lead 0d |
| +6¢ | KXHIGHTSEA-26DEC06-B48.5 | 48° to 49° | YES | 9¢ | 37% | 15% | $0 | center 47.82, market mean 46.17, lead 0d |
| +5¢ | KXHIGHTBOS-26DEC07-B65.5 | 65° to 66° | NO | 56¢ | 28% | 39% | $100 | center 66.72, market mean 66.24, lead 1d |
| +4¢ | KXHIGHNY-26DEC07-T66 | 65° or below | NO | 63¢ | 26% | 33% | $100 | center 66.96, market mean 66.06, lead 1d |
| +4¢ | KXHIGHTSFO-26DEC07-B56.5 | 56° to 57° | YES | 11¢ | 27% | 15% | $100 | center 58.29, market mean 59.59, lead 1d |
| +4¢ | KXHIGHTDC-26DEC07-B66.5 | 66° to 67° | NO | 57¢ | 29% | 40% | $100 | center 67.67, market mean 67.08, lead 1d |
| +3¢ | KXHIGHAUS-26DEC07-B60.5 | 60° to 61° | NO | 46¢ | 41% | 51% | $100 | center 60.61, market mean 60.46, lead 1d |
| +3¢ | KXHIGHDEN-26DEC07-B43.5 | 43° to 44° | NO | 68¢ | 21% | 29% | $100 | center 41.16, market mean 42.25, lead 1d |
| +3¢ | KXHIGHTDAL-26DEC07-B56.5 | 56° to 57° | NO | 74¢ | 13% | 23% | $100 | center 53.53, market mean 54.98, lead 1d |
| +3¢ | KXHIGHMIA-26DEC07-B82.5 | 82° to 83° | YES | 8¢ | 20% | 11% | $100 | center 84.86, market mean 85.58, lead 1d |
