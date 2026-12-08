# Model vs. market

Scanned 2026-12-08 18:11 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +8¢ | KXHIGHCHI-26DEC09-B47.5 | 47° to 48° | NO | 48¢ | 32% | 44% | $100 | center 46.47, market mean 47.89, lead 1d |
| +7¢ | KXHIGHMIA-26DEC09-B85.5 | 85° to 86° | NO | 46¢ | 35% | 47% | $100 | center 84.63, market mean 84.74, lead 1d |
| +7¢ | KXHIGHPHIL-26DEC09-B54.5 | 54° to 55° | NO | 75¢ | 8% | 18% | $100 | center 50.69, market mean 52.78, lead 1d |
| +6¢ | KXHIGHCHI-26DEC09-B45.5 | 45° to 46° | YES | 16¢ | 32% | 22% | $100 | center 46.47, market mean 47.89, lead 1d |
| +5¢ | KXHIGHNY-26DEC09-B48.5 | 48° to 49° | YES | 10¢ | 26% | 15% | $100 | center 50.22, market mean 51.52, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +16¢ | KXHIGHTNOLA-26DEC08-B60.5 | 60° to 61° | NO | 21¢ | 13% | 63% | $0 | center 60.52, market mean 60.91, lead 0d |
| +13¢ | KXHIGHNY-26DEC08-B49.5 | 49° to 50° | NO | 9¢ | 35% | 78% | $0 | center 48.42, market mean 49.59, lead 0d |
| +13¢ | KXHIGHTDAL-26DEC08-B59.5 | 59° to 60° | NO | 27¢ | 15% | 60% | $0 | center 57.08, market mean 58.94, lead 0d |
| +11¢ | KXHIGHTPHX-26DEC08-B68.5 | 68° to 69° | NO | 18¢ | 34% | 71% | $0 | center 69.47, market mean 68.71, lead 0d |
| +10¢ | KXHIGHTMIN-26DEC08-B45.5 | 45° to 46° | NO | 18¢ | 34% | 72% | $0 | center 44.58, market mean 45.46, lead 0d |
| +10¢ | KXHIGHTATL-26DEC08-B62.5 | 62° to 63° | NO | 30¢ | 21% | 60% | $0 | center 59.86, market mean 62.77, lead 0d |
| +10¢ | KXHIGHAUS-26DEC08-T56 | 55° or below | NO | 27¢ | 28% | 64% | $0 | center 58.11, market mean 55.1, lead 0d |
| +10¢ | KXHIGHTNOLA-26DEC08-B58.5 | 58° to 59° | YES | 2¢ | 41% | 11% | $0 | center 60.52, market mean 60.91, lead 0d |
| +9¢ | KXHIGHCHI-26DEC08-B45.5 | 45° to 46° | NO | 20¢ | 36% | 71% | $0 | center 46.17, market mean 45.75, lead 0d |
| +9¢ | KXHIGHPHIL-26DEC08-B49.5 | 49° to 50° | NO | 17¢ | 38% | 74% | $0 | center 49.09, market mean 49.71, lead 0d |
| +9¢ | KXHIGHTPHX-26DEC08-B70.5 | 70° to 71° | YES | 14¢ | 34% | 23% | $0 | center 69.47, market mean 68.71, lead 0d |
| +9¢ | KXHIGHTBOS-26DEC09-B51.5 | 51° to 52° | NO | 35¢ | 27% | 56% | $0 | center 49.93, market mean 51.37, lead 1d |
| +9¢ | KXHIGHTDAL-26DEC09-B64.5 | 64° to 65° | NO | 41¢ | 17% | 50% | $0 | center 61.83, market mean 64.42, lead 1d |
| +9¢ | KXHIGHNY-26DEC08-B47.5 | 47° to 48° | YES | 2¢ | 38% | 11% | $0 | center 48.42, market mean 49.59, lead 0d |
| +8¢ | KXHIGHTDC-26DEC08-B53.5 | 53° to 54° | NO | 28¢ | 34% | 64% | $0 | center 52.51, market mean 52.96, lead 0d |
| +8¢ | KXHIGHDEN-26DEC08-B40.5 | 40° to 41° | NO | 45¢ | 36% | 47% | $0 | center 39.62, market mean 40.41, lead 0d |
| +8¢ | KXHIGHTATL-26DEC08-T63 | 64° or above | NO | 78¢ | 5% | 14% | $0 | center 59.86, market mean 62.77, lead 0d |
| +8¢ | KXHIGHTBOS-26DEC08-T49 | 50° or above | YES | 4¢ | 21% | 12% | $0 | center 47.78, market mean 47.15, lead 0d |
| +8¢ | KXHIGHTOKC-26DEC09-B57.5 | 57° to 58° | NO | 41¢ | 22% | 51% | $0 | center 55.44, market mean 57.09, lead 1d |
| +8¢ | KXHIGHAUS-26DEC08-B58.5 | 58° to 59° | YES | 2¢ | 18% | 10% | $0 | center 58.11, market mean 55.1, lead 0d |
| +8¢ | KXHIGHTSATX-26DEC08-T58 | 57° or below | NO | 32¢ | 27% | 60% | $0 | center 60.05, market mean 57.26, lead 0d |
| +8¢ | KXHIGHTATL-26DEC08-B60.5 | 60° to 61° | YES | 6¢ | 41% | 14% | $0 | center 59.86, market mean 62.77, lead 0d |
| +7¢ | KXHIGHLAX-26DEC09-B76.5 | 76° to 77° | NO | 47¢ | 17% | 46% | $0 | center 74.6, market mean 76.09, lead 1d |
| +7¢ | KXHIGHTSEA-26DEC09-B54.5 | 54° to 55° | NO | 35¢ | 28% | 58% | $0 | center 53.66, market mean 54.73, lead 1d |
| +7¢ | KXHIGHTOKC-26DEC08-B54.5 | 54° to 55° | NO | 38¢ | 26% | 55% | $0 | center 52.84, market mean 53.84, lead 0d |
| +7¢ | KXHIGHTDAL-26DEC08-B55.5 | 55° to 56° | YES | 4¢ | 33% | 11% | $0 | center 57.08, market mean 58.94, lead 0d |
| +7¢ | KXHIGHCHI-26DEC08-B47.5 | 47° to 48° | YES | 16¢ | 31% | 23% | $0 | center 46.17, market mean 45.75, lead 0d |
| +7¢ | KXHIGHTBOS-26DEC08-B46.5 | 46° to 47° | NO | 34¢ | 33% | 59% | $0 | center 47.78, market mean 47.15, lead 0d |
| +6¢ | KXHIGHTSFO-26DEC08-B58.5 | 58° to 59° | YES | 3¢ | 17% | 10% | $0 | center 61.2, market mean 61.99, lead 0d |
| +6¢ | KXHIGHTSEA-26DEC08-B56.5 | 56° to 57° | YES | 8¢ | 22% | 14% | $0 | center 54.21, market mean 54.24, lead 0d |
| +6¢ | KXHIGHTLV-26DEC08-B58.5 | 58° to 59° | NO | 41¢ | 27% | 53% | $0 | center 60.19, market mean 59.31, lead 0d |
| +6¢ | KXHIGHTLV-26DEC09-T61 | 60° or below | YES | 7¢ | 38% | 13% | $0 | center 61.39, market mean 62.22, lead 1d |
| +6¢ | KXHIGHNY-26DEC09-B52.5 | 52° to 53° | NO | 52¢ | 21% | 42% | $0 | center 50.22, market mean 51.52, lead 1d |
| +6¢ | KXHIGHLAX-26DEC08-B72.5 | 72° to 73° | NO | 51¢ | 19% | 43% | $0 | center 71.4, market mean 71.31, lead 0d |
| +6¢ | KXHIGHPHIL-26DEC08-B47.5 | 47° to 48° | YES | 2¢ | 29% | 8% | $0 | center 49.09, market mean 49.71, lead 0d |
| +6¢ | KXHIGHCHI-26DEC08-B43.5 | 43° to 44° | YES | 4¢ | 17% | 10% | $0 | center 46.17, market mean 45.75, lead 0d |
| +6¢ | KXHIGHTDAL-26DEC09-B60.5 | 60° to 61° | YES | 2¢ | 28% | 8% | $0 | center 61.83, market mean 64.42, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC08-B62.5 | 62° to 63° | NO | 39¢ | 32% | 55% | $0 | center 61.2, market mean 61.99, lead 0d |
| +6¢ | KXHIGHTHOU-26DEC08-B58.5 | 58° to 59° | NO | 48¢ | 26% | 46% | $0 | center 60.47, market mean 59.5, lead 0d |
| +6¢ | KXHIGHTSATX-26DEC08-B60.5 | 60° to 61° | YES | 6¢ | 19% | 12% | $0 | center 60.05, market mean 57.26, lead 0d |
