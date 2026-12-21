# Model vs. market

Scanned 2026-12-21 05:27 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +7¢ | KXHIGHTOKC-26DEC21-B65.5 | 65° to 66° | NO | 58¢ | 24% | 35% | $100 | center 67.46, market mean 66.13, lead 1d |
| +7¢ | KXHIGHDEN-26DEC21-B64.5 | 64° to 65° | NO | 52¢ | 31% | 41% | $100 | center 64.26, market mean 64.88, lead 1d |
| +6¢ | KXHIGHTDAL-26DEC21-T68 | 67° or below | NO | 73¢ | 8% | 20% | $100 | center 71.82, market mean 68.65, lead 1d |
| +6¢ | KXHIGHCHI-26DEC21-B44.5 | 44° to 45° | NO | 52¢ | 33% | 42% | $100 | center 45.58, market mean 45.39, lead 1d |
| +5¢ | KXHIGHTSFO-26DEC21-B51.5 | 51° to 52° | YES | 11¢ | 28% | 16% | $100 | center 52.98, market mean 53.92, lead 1d |
| +5¢ | KXHIGHTDAL-26DEC21-B68.5 | 68° to 69° | NO | 68¢ | 16% | 27% | $100 | center 71.82, market mean 68.65, lead 1d |
| +5¢ | KXHIGHTSEA-26DEC21-B41.5 | 41° to 42° | NO | 62¢ | 23% | 33% | $100 | center 39.51, market mean 40.43, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXHIGHTSATX-26DEC21-T70 | 69° or below | NO | 30¢ | 19% | 58% | $0 | center 72.17, market mean 69.66, lead 1d |
| +12¢ | KXHIGHTDC-26DEC21-T59 | 60° or above | NO | 47¢ | 3% | 41% | $0 | center 55.71, market mean 59.27, lead 0d |
| +12¢ | KXHIGHPHIL-26DEC21-B54.5 | 54° to 55° | NO | 51¢ | 26% | 38% | $0 | center 52.59, market mean 54.72, lead 0d |
| +11¢ | KXHIGHNY-26DEC21-B49.5 | 49° to 50° | YES | 10¢ | 33% | 21% | $0 | center 50.66, market mean 52.05, lead 0d |
| +10¢ | KXHIGHTATL-26DEC21-B58.5 | 58° to 59° | YES | 2¢ | 23% | 12% | $0 | center 60.51, market mean 62.21, lead 0d |
| +10¢ | KXHIGHNY-26DEC21-B53.5 | 53° to 54° | NO | 64¢ | 15% | 26% | $0 | center 50.66, market mean 52.05, lead 0d |
| +10¢ | KXHIGHPHIL-26DEC21-B50.5 | 50° to 51° | YES | 3¢ | 22% | 12% | $0 | center 52.59, market mean 54.72, lead 0d |
| +9¢ | KXHIGHTATL-26DEC21-B62.5 | 62° to 63° | NO | 33¢ | 25% | 58% | $0 | center 60.51, market mean 62.21, lead 0d |
| +9¢ | KXHIGHTBOS-26DEC21-B46.5 | 46° to 47° | YES | 14¢ | 32% | 23% | $0 | center 47.7, market mean 48.43, lead 0d |
| +9¢ | KXHIGHTBOS-26DEC21-B48.5 | 48° to 49° | NO | 27¢ | 36% | 64% | $0 | center 47.7, market mean 48.43, lead 0d |
| +9¢ | KXHIGHTPHX-26DEC21-B71.5 | 71° to 72° | NO | 28¢ | 36% | 63% | $0 | center 70.61, market mean 71.11, lead 1d |
| +8¢ | KXHIGHMIA-26DEC21-B76.5 | 76° to 77° | NO | 45¢ | 38% | 47% | $0 | center 76.05, market mean 76.68, lead 0d |
| +8¢ | KXHIGHTATL-26DEC21-B60.5 | 60° to 61° | YES | 21¢ | 39% | 29% | $0 | center 60.51, market mean 62.21, lead 0d |
| +8¢ | KXHIGHTSFO-26DEC21-B53.5 | 53° to 54° | NO | 32¢ | 34% | 60% | $0 | center 52.98, market mean 53.92, lead 1d |
| +7¢ | KXHIGHNY-26DEC21-B51.5 | 51° to 52° | NO | 49¢ | 36% | 44% | $0 | center 50.66, market mean 52.05, lead 0d |
| +7¢ | KXHIGHTDC-26DEC21-B54.5 | 54° to 55° | YES | 2¢ | 32% | 9% | $0 | center 55.71, market mean 59.27, lead 0d |
| +7¢ | KXHIGHTDC-26DEC21-B58.5 | 58° to 59° | NO | 68¢ | 16% | 25% | $0 | center 55.71, market mean 59.27, lead 0d |
| +7¢ | KXHIGHAUS-26DEC21-T71 | 70° or below | NO | 35¢ | 36% | 58% | $0 | center 71.65, market mean 70.41, lead 1d |
| +6¢ | KXHIGHLAX-26DEC21-B64.5 | 64° to 65° | NO | 36¢ | 36% | 57% | $0 | center 64.17, market mean 64.25, lead 1d |
| +6¢ | KXHIGHPHIL-26DEC21-B52.5 | 52° to 53° | YES | 11¢ | 39% | 18% | $0 | center 52.59, market mean 54.72, lead 0d |
| +6¢ | KXHIGHTMIN-26DEC21-B37.5 | 37° to 38° | NO | 39¢ | 35% | 55% | $0 | center 38.16, market mean 37.94, lead 1d |
| +6¢ | KXHIGHPHIL-26DEC21-T55 | 56° or above | NO | 68¢ | 7% | 26% | $0 | center 52.59, market mean 54.72, lead 0d |
| +6¢ | KXHIGHTNOLA-26DEC21-B68.5 | 68° to 69° | NO | 49¢ | 24% | 45% | $0 | center 68.57, market mean 68.83, lead 1d |
| +5¢ | KXHIGHTDC-26DEC21-B56.5 | 56° to 57° | YES | 10¢ | 35% | 15% | $0 | center 55.71, market mean 59.27, lead 0d |
| +2¢ | KXHIGHDEN-26DEC21-B62.5 | 62° to 63° | YES | 16¢ | 25% | 18% | $100 | center 64.26, market mean 64.88, lead 1d |
| +2¢ | KXHIGHTDAL-26DEC21-B72.5 | 72° to 73° | YES | 12¢ | 22% | 14% | $100 | center 71.82, market mean 68.65, lead 1d |
| +2¢ | KXHIGHLAX-26DEC21-B66.5 | 66° to 67° | YES | 13¢ | 21% | 15% | $100 | center 64.17, market mean 64.25, lead 1d |
| +1¢ | KXHIGHTOKC-26DEC21-B69.5 | 69° to 70° | YES | 12¢ | 24% | 13% | $100 | center 67.46, market mean 66.13, lead 1d |
| +1¢ | KXHIGHTSEA-26DEC21-B37.5 | 37° to 38° | YES | 15¢ | 23% | 16% | $100 | center 39.51, market mean 40.43, lead 1d |
| +1¢ | KXHIGHTSEA-26DEC21-B39.5 | 39° to 40° | NO | 62¢ | 32% | 37% | $100 | center 39.51, market mean 40.43, lead 1d |
| +1¢ | KXHIGHAUS-26DEC21-B73.5 | 73° to 74° | YES | 14¢ | 21% | 15% | $100 | center 71.65, market mean 70.41, lead 1d |
| +1¢ | KXHIGHTLV-26DEC21-B59.5 | 59° to 60° | NO | 58¢ | 35% | 41% | $100 | center 60.13, market mean 60.47, lead 1d |
| +0¢ | KXHIGHTLV-26DEC21-B57.5 | 57° to 58° | YES | 9¢ | 17% | 9% | $100 | center 60.13, market mean 60.47, lead 1d |
| -1¢ | KXHIGHTSATX-26DEC21-B72.5 | 72° to 73° | YES | 17¢ | 26% | 16% | $100 | center 72.17, market mean 69.66, lead 1d |
| -1¢ | KXHIGHCHI-26DEC21-B48.5 | 48° to 49° | YES | 10¢ | 15% | 9% | $100 | center 45.58, market mean 45.39, lead 1d |
| -1¢ | KXHIGHTPHX-26DEC21-T69 | 68° or below | YES | 9¢ | 14% | 8% | $100 | center 70.61, market mean 71.11, lead 1d |
| -5¢ | KXHIGHTNOLA-26DEC21-T66 | 65° or below | YES | 13¢ | 14% | 8% | $100 | center 68.57, market mean 68.83, lead 1d |
