# Model vs. market

Scanned 2026-12-08 21:37 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +7¢ | KXHIGHTSATX-26DEC09-B66.5 | 66° to 67° | NO | 68¢ | 14% | 25% | $100 | center 66.35, market mean 65.75, lead 1d |
| +6¢ | KXHIGHPHIL-26DEC09-B54.5 | 54° to 55° | NO | 75¢ | 9% | 19% | $100 | center 50.94, market mean 52.78, lead 1d |
| +6¢ | KXHIGHTHOU-26DEC09-B57.5 | 57° to 58° | NO | 69¢ | 16% | 25% | $100 | center 60.67, market mean 58.67, lead 1d |
| +6¢ | KXHIGHNY-26DEC09-B48.5 | 48° to 49° | YES | 9¢ | 26% | 14% | $100 | center 50.22, market mean 51.38, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +15¢ | KXHIGHAUS-26DEC08-T56 | 55° or below | NO | 9¢ | 22% | 76% | $0 | center 58.11, market mean 54.73, lead 0d |
| +13¢ | KXHIGHTPHX-26DEC08-B68.5 | 68° to 69° | NO | 6¢ | 39% | 81% | $0 | center 69.52, market mean 68.55, lead 0d |
| +13¢ | KXHIGHLAX-26DEC08-B70.5 | 70° to 71° | NO | 20¢ | 25% | 67% | $0 | center 71.1, market mean 70.22, lead 0d |
| +12¢ | KXHIGHTSEA-26DEC08-B54.5 | 54° to 55° | NO | 5¢ | 45% | 83% | $0 | center 54.51, market mean 54.49, lead 0d |
| +10¢ | KXHIGHTLV-26DEC09-B61.5 | 61° to 62° | NO | 30¢ | 27% | 60% | $0 | center 61.89, market mean 61.9, lead 1d |
| +10¢ | KXHIGHTSATX-26DEC08-B58.5 | 58° to 59° | YES | 2¢ | 23% | 12% | $0 | center 59.7, market mean 56.67, lead 0d |
| +9¢ | KXHIGHTDAL-26DEC09-B64.5 | 64° to 65° | NO | 38¢ | 21% | 53% | $0 | center 62.38, market mean 64.47, lead 1d |
| +9¢ | KXHIGHTPHX-26DEC08-B70.5 | 70° to 71° | YES | 3¢ | 40% | 12% | $0 | center 69.52, market mean 68.55, lead 0d |
| +9¢ | KXHIGHLAX-26DEC09-B76.5 | 76° to 77° | NO | 46¢ | 17% | 45% | $0 | center 74.6, market mean 76.07, lead 1d |
| +8¢ | KXHIGHTBOS-26DEC09-B51.5 | 51° to 52° | NO | 35¢ | 29% | 56% | $0 | center 50.23, market mean 51.31, lead 1d |
| +8¢ | KXHIGHTOKC-26DEC09-B57.5 | 57° to 58° | NO | 40¢ | 22% | 52% | $0 | center 55.44, market mean 57.17, lead 1d |
| +8¢ | KXHIGHTSEA-26DEC09-B54.5 | 54° to 55° | NO | 36¢ | 29% | 56% | $0 | center 54.11, market mean 54.8, lead 1d |
| +7¢ | KXHIGHDEN-26DEC09-B47.5 | 47° to 48° | NO | 50¢ | 20% | 43% | $0 | center 45.57, market mean 47.29, lead 1d |
| +7¢ | KXHIGHAUS-26DEC08-B56.5 | 56° to 57° | YES | 6¢ | 21% | 13% | $0 | center 58.11, market mean 54.73, lead 0d |
| +6¢ | KXHIGHAUS-26DEC09-B67.5 | 67° to 68° | NO | 55¢ | 18% | 39% | $0 | center 65.51, market mean 67.26, lead 1d |
| +6¢ | KXHIGHTSEA-26DEC08-B56.5 | 56° to 57° | YES | 2¢ | 29% | 8% | $0 | center 54.51, market mean 54.49, lead 0d |
| +6¢ | KXHIGHTSATX-26DEC09-T69 | 70° or above | YES | 2¢ | 29% | 8% | $0 | center 66.35, market mean 65.75, lead 1d |
| +6¢ | KXHIGHMIA-26DEC09-B85.5 | 85° to 86° | NO | 39¢ | 36% | 55% | $0 | center 84.73, market mean 84.81, lead 1d |
| +6¢ | KXHIGHPHIL-26DEC09-B50.5 | 50° to 51° | YES | 11¢ | 37% | 17% | $0 | center 50.94, market mean 52.78, lead 1d |
| +6¢ | KXHIGHCHI-26DEC09-B47.5 | 47° to 48° | NO | 41¢ | 34% | 53% | $0 | center 46.82, market mean 47.53, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC08-B60.5 | 60° to 61° | NO | 37¢ | 36% | 57% | $0 | center 61.2, market mean 60.67, lead 0d |
| +6¢ | KXHIGHNY-26DEC09-B52.5 | 52° to 53° | NO | 54¢ | 21% | 40% | $0 | center 50.22, market mean 51.38, lead 1d |
| +6¢ | KXHIGHTLV-26DEC09-T61 | 60° or below | YES | 7¢ | 32% | 13% | $0 | center 61.89, market mean 61.9, lead 1d |
| +6¢ | KXHIGHTMIN-26DEC09-B44.5 | 44° to 45° | NO | 41¢ | 33% | 53% | $0 | center 43.53, market mean 44.44, lead 1d |
| +5¢ | KXHIGHPHIL-26DEC09-B52.5 | 52° to 53° | NO | 42¢ | 29% | 53% | $0 | center 50.94, market mean 52.78, lead 1d |
| +5¢ | KXHIGHNY-26DEC09-B50.5 | 50° to 51° | NO | 52¢ | 35% | 43% | $100 | center 50.22, market mean 51.38, lead 1d |
| +4¢ | KXHIGHDEN-26DEC09-B43.5 | 43° to 44° | YES | 9¢ | 24% | 13% | $100 | center 45.57, market mean 47.29, lead 1d |
| +3¢ | KXHIGHTDAL-26DEC09-B60.5 | 60° to 61° | YES | 10¢ | 25% | 13% | $100 | center 62.38, market mean 64.47, lead 1d |
| +3¢ | KXHIGHTHOU-26DEC09-B59.5 | 59° to 60° | NO | 68¢ | 20% | 29% | $100 | center 60.67, market mean 58.67, lead 1d |
| +2¢ | KXHIGHTDC-26DEC09-B56.5 | 56° to 57° | NO | 58¢ | 30% | 40% | $100 | center 55.41, market mean 55.82, lead 1d |
| +2¢ | KXHIGHPHIL-26DEC09-B48.5 | 48° to 49° | YES | 8¢ | 19% | 10% | $100 | center 50.94, market mean 52.78, lead 1d |
| +1¢ | KXHIGHCHI-26DEC09-B45.5 | 45° to 46° | YES | 22¢ | 30% | 23% | $100 | center 46.82, market mean 47.53, lead 1d |
| +1¢ | KXHIGHTDAL-26DEC09-B62.5 | 62° to 63° | YES | 22¢ | 31% | 23% | $100 | center 62.38, market mean 64.47, lead 1d |
| +0¢ | KXHIGHTNOLA-26DEC09-B59.5 | 59° to 60° | NO | 61¢ | 32% | 39% | $100 | center 59.62, market mean 59.26, lead 1d |
| +0¢ | KXHIGHTSEA-26DEC09-B52.5 | 52° to 53° | YES | 16¢ | 24% | 16% | $100 | center 54.11, market mean 54.8, lead 1d |
| +0¢ | KXHIGHMIA-26DEC09-B87.5 | 87° to 88° | YES | 9¢ | 16% | 9% | $100 | center 84.73, market mean 84.81, lead 1d |
| -0¢ | KXHIGHCHI-26DEC09-T45 | 44° or below | YES | 8¢ | 14% | 8% | $100 | center 46.82, market mean 47.53, lead 1d |
| -0¢ | KXHIGHLAX-26DEC09-B72.5 | 72° to 73° | YES | 11¢ | 19% | 11% | $100 | center 74.6, market mean 76.07, lead 1d |
| -0¢ | KXHIGHTPHX-26DEC09-B65.5 | 65° to 66° | YES | 10¢ | 16% | 10% | $100 | center 68.37, market mean 68.66, lead 1d |
| -0¢ | KXHIGHTOKC-26DEC09-B53.5 | 53° to 54° | YES | 15¢ | 25% | 14% | $100 | center 55.44, market mean 57.17, lead 1d |
