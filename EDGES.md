# Model vs. market

Scanned 2026-12-07 07:58 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| – | none this scan | | | | | | | |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +13¢ | KXHIGHTATL-26DEC07-B68.5 | 68° to 69° | NO | 3¢ | 44% | 84% | $0 | center 68.26, market mean 68.57, lead 0d |
| +11¢ | KXHIGHTLV-26DEC07-B57.5 | 57° to 58° | NO | 19¢ | 35% | 70% | $0 | center 57.82, market mean 57.78, lead 1d |
| +11¢ | KXHIGHTSEA-26DEC07-B50.5 | 50° to 51° | NO | 27¢ | 28% | 62% | $0 | center 50.57, market mean 50.62, lead 1d |
| +11¢ | KXHIGHPHIL-26DEC07-B66.5 | 66° to 67° | NO | 39¢ | 38% | 50% | $0 | center 66.69, market mean 66.63, lead 0d |
| +11¢ | KXHIGHTMIN-26DEC07-B41.5 | 41° to 42° | YES | 4¢ | 26% | 15% | $0 | center 43.35, market mean 44.73, lead 0d |
| +10¢ | KXHIGHTBOS-26DEC07-B65.5 | 65° to 66° | NO | 58¢ | 22% | 32% | $0 | center 66.87, market mean 66.52, lead 0d |
| +10¢ | KXHIGHTOKC-26DEC07-B46.5 | 46° to 47° | YES | 16¢ | 36% | 26% | $0 | center 47.89, market mean 48.41, lead 0d |
| +10¢ | KXHIGHTDAL-26DEC07-B54.5 | 54° to 55° | NO | 34¢ | 25% | 56% | $0 | center 53.48, market mean 54.5, lead 0d |
| +9¢ | KXHIGHNY-26DEC07-B68.5 | 68° to 69° | YES | 6¢ | 25% | 15% | $0 | center 66.51, market mean 65.58, lead 0d |
| +9¢ | KXHIGHTSATX-26DEC07-B64.5 | 64° to 65° | YES | 5¢ | 24% | 14% | $0 | center 62.63, market mean 61.79, lead 0d |
| +9¢ | KXHIGHAUS-26DEC07-B60.5 | 60° to 61° | NO | 34¢ | 48% | 57% | $0 | center 60.71, market mean 60.17, lead 0d |
| +9¢ | KXHIGHDEN-26DEC07-B41.5 | 41° to 42° | NO | 60¢ | 21% | 31% | $0 | center 40.91, market mean 41.33, lead 0d |
| +9¢ | KXHIGHMIA-26DEC07-B86.5 | 86° to 87° | NO | 45¢ | 36% | 46% | $0 | center 85.81, market mean 85.76, lead 0d |
| +9¢ | KXHIGHTNOLA-26DEC07-B67.5 | 67° to 68° | NO | 14¢ | 38% | 77% | $0 | center 68.6, market mean 67.71, lead 0d |
| +9¢ | KXHIGHCHI-26DEC07-B39.5 | 39° to 40° | YES | 5¢ | 23% | 14% | $0 | center 41.68, market mean 42.33, lead 0d |
| +8¢ | KXHIGHTSATX-26DEC07-B60.5 | 60° to 61° | NO | 62¢ | 21% | 30% | $0 | center 62.63, market mean 61.79, lead 0d |
| +8¢ | KXHIGHTMIN-26DEC07-B45.5 | 45° to 46° | NO | 42¢ | 23% | 50% | $0 | center 43.35, market mean 44.73, lead 0d |
| +8¢ | KXHIGHTOKC-26DEC07-B48.5 | 48° to 49° | NO | 34¢ | 34% | 58% | $0 | center 47.89, market mean 48.41, lead 0d |
| +8¢ | KXHIGHTPHX-26DEC07-B69.5 | 69° to 70° | NO | 34¢ | 34% | 58% | $0 | center 68.48, market mean 68.86, lead 0d |
| +8¢ | KXHIGHTBOS-26DEC07-B69.5 | 69° to 70° | YES | 7¢ | 22% | 14% | $0 | center 66.87, market mean 66.52, lead 0d |
| +7¢ | KXHIGHTDAL-26DEC07-B52.5 | 52° to 53° | YES | 20¢ | 38% | 27% | $0 | center 53.48, market mean 54.5, lead 0d |
| +7¢ | KXHIGHTDAL-26DEC07-B50.5 | 50° to 51° | YES | 2¢ | 17% | 9% | $0 | center 53.48, market mean 54.5, lead 0d |
| +7¢ | KXHIGHCHI-26DEC07-B43.5 | 43° to 44° | NO | 59¢ | 25% | 34% | $0 | center 41.68, market mean 42.33, lead 0d |
| +6¢ | KXHIGHTHOU-26DEC07-B60.5 | 60° to 61° | NO | 48¢ | 26% | 46% | $0 | center 61.38, market mean 61.09, lead 0d |
| +6¢ | KXHIGHMIA-26DEC07-B88.5 | 88° to 89° | YES | 4¢ | 17% | 10% | $0 | center 85.81, market mean 85.76, lead 0d |
| +6¢ | KXHIGHTATL-26DEC07-B70.5 | 70° to 71° | YES | 3¢ | 28% | 9% | $0 | center 68.26, market mean 68.57, lead 0d |
| +6¢ | KXHIGHTPHX-26DEC07-B65.5 | 65° to 66° | YES | 2¢ | 14% | 8% | $0 | center 68.48, market mean 68.86, lead 0d |
| +6¢ | KXHIGHDEN-26DEC07-T44 | 45° or above | YES | 4¢ | 16% | 10% | $0 | center 40.91, market mean 41.33, lead 0d |
| +5¢ | KXHIGHNY-26DEC07-T66 | 65° or below | NO | 45¢ | 31% | 50% | $0 | center 66.51, market mean 65.58, lead 0d |
| +5¢ | KXHIGHTPHX-26DEC07-B71.5 | 71° to 72° | YES | 3¢ | 14% | 8% | $0 | center 68.48, market mean 68.86, lead 0d |
| +4¢ | KXHIGHTSFO-26DEC07-B56.5 | 56° to 57° | YES | 12¢ | 28% | 16% | $100 | center 58.14, market mean 59.54, lead 1d |
| +4¢ | KXHIGHTLV-26DEC07-T57 | 56° or below | YES | 11¢ | 27% | 15% | $100 | center 57.82, market mean 57.78, lead 1d |
| +3¢ | KXHIGHLAX-26DEC07-B69.5 | 69° to 70° | NO | 57¢ | 33% | 40% | $100 | center 70.72, market mean 70.27, lead 1d |
| +3¢ | KXHIGHLAX-26DEC07-T72 | 73° or above | YES | 7¢ | 18% | 10% | $100 | center 70.72, market mean 70.27, lead 1d |
| +0¢ | KXHIGHTSEA-26DEC07-T48 | 47° or below | YES | 7¢ | 13% | 7% | $100 | center 50.57, market mean 50.62, lead 1d |
| +0¢ | KXHIGHTLV-26DEC07-B59.5 | 59° to 60° | YES | 19¢ | 27% | 19% | $100 | center 57.82, market mean 57.78, lead 1d |
| -1¢ | KXHIGHTSEA-26DEC07-B48.5 | 48° to 49° | YES | 17¢ | 22% | 16% | $100 | center 50.57, market mean 50.62, lead 1d |
