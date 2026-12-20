# Model vs. market

Scanned 2026-12-20 04:52 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +9¢ | KXHIGHTMIN-26DEC20-T43 | 44° or above | NO | 73¢ | 8% | 18% | $100 | center 40.5, market mean 42.55, lead 1d |
| +7¢ | KXHIGHLAX-26DEC20-B72.5 | 72° to 73° | YES | 17¢ | 36% | 24% | $100 | center 72.02, market mean 70.37, lead 1d |
| +7¢ | KXHIGHTDAL-26DEC20-B69.5 | 69° to 70° | NO | 53¢ | 28% | 40% | $100 | center 68.11, market mean 68.76, lead 1d |
| +6¢ | KXAAAGASM-26DEC31-3.20 | Above 3.20 | NO | 2¢ | 86% | 92% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 32¢ | 56% | 62% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXHIGHTATL-26DEC20-B57.5 | 57° to 58° | NO | 30¢ | 30% | 60% | $0 | center 56.43, market mean 57.34, lead 1d |
| +9¢ | KXHIGHTOKC-26DEC20-B63.5 | 63° to 64° | NO | 30¢ | 32% | 61% | $0 | center 62.52, market mean 63.34, lead 1d |
| +8¢ | KXHIGHNY-26DEC20-B43.5 | 43° to 44° | NO | 30¢ | 36% | 62% | $0 | center 43.82, market mean 43.95, lead 1d |
| +7¢ | KXHIGHLAX-26DEC20-B70.5 | 70° to 71° | NO | 41¢ | 28% | 52% | $0 | center 72.02, market mean 70.37, lead 1d |
| +7¢ | KXHIGHTPHX-26DEC20-B73.5 | 73° to 74° | NO | 37¢ | 31% | 56% | $0 | center 73.87, market mean 74.19, lead 1d |
| +7¢ | KXAAAGASD-26DEC20-3.3450 | Above 3.3450 | YES | 2¢ | 32% | 9% | $0 |  |
| +7¢ | KXHIGHTBOS-26DEC20-B38.5 | 38° to 39° | NO | 33¢ | 35% | 60% | $0 | center 38.84, market mean 39.15, lead 1d |
| +7¢ | KXHIGHTSEA-26DEC20-B39.5 | 39° to 40° | NO | 36¢ | 31% | 57% | $0 | center 39.19, market mean 39.89, lead 1d |
| +6¢ | KXHIGHTDC-26DEC20-B50.5 | 50° to 51° | NO | 44¢ | 29% | 50% | $0 | center 49.16, market mean 50.47, lead 1d |
| +6¢ | KXHIGHTNOLA-26DEC20-B62.5 | 62° to 63° | YES | 3¢ | 29% | 9% | $0 | center 61.64, market mean 58.39, lead 1d |
| +6¢ | KXHIGHMIA-26DEC20-B74.5 | 74° to 75° | NO | 56¢ | 18% | 38% | $0 | center 71.89, market mean 73.7, lead 1d |
| +6¢ | KXHIGHTPHX-26DEC20-T73 | 72° or below | YES | 4¢ | 29% | 10% | $0 | center 73.87, market mean 74.19, lead 1d |
| +6¢ | KXHIGHTNOLA-26DEC20-T58 | 57° or below | NO | 71¢ | 4% | 23% | $0 | center 61.64, market mean 58.39, lead 1d |
| +6¢ | KXHIGHMIA-26DEC20-B70.5 | 70° to 71° | YES | 3¢ | 28% | 9% | $0 | center 71.89, market mean 73.7, lead 1d |
| +6¢ | KXHIGHTHOU-26DEC20-B62.5 | 62° to 63° | NO | 50¢ | 22% | 44% | $0 | center 64.69, market mean 62.76, lead 1d |
| +5¢ | KXHIGHTLV-26DEC20-B62.5 | 62° to 63° | NO | 48¢ | 23% | 47% | $0 | center 64.05, market mean 62.85, lead 1d |
| +4¢ | KXHIGHTMIN-26DEC20-B42.5 | 42° to 43° | NO | 61¢ | 24% | 35% | $100 | center 40.5, market mean 42.55, lead 1d |
| +4¢ | KXHIGHCHI-26DEC20-B47.5 | 47° to 48° | NO | 57¢ | 31% | 39% | $100 | center 46.28, market mean 46.86, lead 1d |
| +4¢ | KXHIGHLAX-26DEC20-B74.5 | 74° to 75° | YES | 7¢ | 20% | 11% | $100 | center 72.02, market mean 70.37, lead 1d |
| +4¢ | KXHIGHLAX-26DEC20-T70 | 69° or below | NO | 78¢ | 11% | 18% | $100 | center 72.02, market mean 70.37, lead 1d |
| +3¢ | KXHIGHNY-26DEC20-B41.5 | 41° to 42° | YES | 10¢ | 22% | 13% | $100 | center 43.82, market mean 43.95, lead 1d |
| +3¢ | KXHIGHDEN-26DEC20-T63 | 64° or above | NO | 35¢ | 55% | 62% | $100 | center 63.61, market mean 63.72, lead 1d |
| +2¢ | KXHIGHCHI-26DEC20-T45 | 44° or below | YES | 9¢ | 20% | 12% | $100 | center 46.28, market mean 46.86, lead 1d |
| +2¢ | KXHIGHPHIL-26DEC20-B47.5 | 47° to 48° | NO | 51¢ | 37% | 47% | $100 | center 46.78, market mean 46.8, lead 1d |
| +2¢ | KXHIGHTSFO-26DEC20-B60.5 | 60° to 61° | NO | 53¢ | 33% | 45% | $100 | center 59.79, market mean 60.63, lead 1d |
| +1¢ | KXHIGHTMIN-26DEC20-B40.5 | 40° to 41° | YES | 27¢ | 37% | 28% | $100 | center 40.5, market mean 42.55, lead 1d |
| +1¢ | KXHIGHPHIL-26DEC20-B49.5 | 49° to 50° | YES | 9¢ | 16% | 10% | $100 | center 46.78, market mean 46.8, lead 1d |
| +1¢ | KXHIGHTSFO-26DEC20-B58.5 | 58° to 59° | YES | 23¢ | 30% | 24% | $100 | center 59.79, market mean 60.63, lead 1d |
| -0¢ | KXHIGHTSEA-26DEC20-B37.5 | 37° to 38° | YES | 17¢ | 25% | 17% | $100 | center 39.19, market mean 39.89, lead 1d |
| -1¢ | KXHIGHTDAL-26DEC20-B65.5 | 65° to 66° | YES | 11¢ | 18% | 10% | $100 | center 68.11, market mean 68.76, lead 1d |
| -1¢ | KXHIGHTOKC-26DEC20-B61.5 | 61° to 62° | YES | 25¢ | 32% | 24% | $100 | center 62.52, market mean 63.34, lead 1d |
| -1¢ | KXHIGHTLV-26DEC20-B66.5 | 66° to 67° | YES | 12¢ | 19% | 11% | $100 | center 64.05, market mean 62.85, lead 1d |
| -1¢ | KXHIGHTSFO-26DEC20-T58 | 57° or below | YES | 10¢ | 15% | 9% | $100 | center 59.79, market mean 60.63, lead 1d |
| -1¢ | KXHIGHTMIN-26DEC20-B38.5 | 38° to 39° | YES | 14¢ | 24% | 13% | $100 | center 40.5, market mean 42.55, lead 1d |
| -1¢ | KXHIGHTBOS-26DEC20-B36.5 | 36° to 37° | YES | 14¢ | 23% | 13% | $100 | center 38.84, market mean 39.15, lead 1d |
| -2¢ | KXHIGHTATL-26DEC20-B53.5 | 53° to 54° | YES | 10¢ | 16% | 8% | $100 | center 56.43, market mean 57.34, lead 1d |
| -2¢ | KXHIGHTSATX-26DEC20-B66.5 | 66° to 67° | NO | 73¢ | 23% | 29% | $100 | center 65.24, market mean 65.75, lead 1d |
| -2¢ | KXHIGHTNOLA-26DEC20-B60.5 | 60° to 61° | YES | 25¢ | 30% | 23% | $100 | center 61.64, market mean 58.39, lead 1d |
| -3¢ | KXHIGHTOKC-26DEC20-B59.5 | 59° to 60° | YES | 11¢ | 15% | 8% | $100 | center 62.52, market mean 63.34, lead 1d |
| -3¢ | KXHIGHTHOU-26DEC20-B66.5 | 66° to 67° | YES | 17¢ | 26% | 14% | $100 | center 64.69, market mean 62.76, lead 1d |
