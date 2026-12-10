# Model vs. market

Scanned 2026-12-10 21:37 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +6¢ | KXHIGHLAX-26DEC11-B71.5 | 71° to 72° | NO | 46¢ | 38% | 48% | $100 | center 71.04, market mean 71.11, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +15¢ | KXHIGHTSFO-26DEC10-T58 | 57° or below | NO | 4¢ | 33% | 81% | $0 | center 59.06, market mean 56.69, lead 0d |
| +13¢ | KXHIGHTPHX-26DEC10-B74.5 | 74° to 75° | NO | 10¢ | 32% | 77% | $0 | center 73.86, market mean 74.6, lead 0d |
| +12¢ | KXHIGHTPHX-26DEC11-B71.5 | 71° to 72° | NO | 22¢ | 27% | 66% | $0 | center 72.31, market mean 71.75, lead 1d |
| +10¢ | KXHIGHMIA-26DEC11-B71.5 | 71° to 72° | NO | 34¢ | 24% | 56% | $0 | center 69.81, market mean 71.41, lead 1d |
| +10¢ | KXHIGHTHOU-26DEC11-B68.5 | 68° to 69° | NO | 28¢ | 30% | 62% | $0 | center 67.3, market mean 68.54, lead 1d |
| +10¢ | KXHIGHTNOLA-26DEC11-B61.5 | 61° to 62° | NO | 35¢ | 22% | 55% | $0 | center 60.6, market mean 61.67, lead 1d |
| +10¢ | KXHIGHTSFO-26DEC10-B58.5 | 58° to 59° | YES | 3¢ | 23% | 13% | $0 | center 59.06, market mean 56.69, lead 0d |
| +9¢ | KXHIGHTATL-26DEC11-B54.5 | 54° to 55° | NO | 41¢ | 20% | 50% | $0 | center 52.1, market mean 53.79, lead 1d |
| +9¢ | KXHIGHTDAL-26DEC11-B70.5 | 70° to 71° | NO | 34¢ | 28% | 57% | $0 | center 69.32, market mean 70.09, lead 1d |
| +9¢ | KXHIGHTLV-26DEC10-B61.5 | 61° to 62° | NO | 20¢ | 38% | 71% | $0 | center 62.34, market mean 61.91, lead 0d |
| +8¢ | KXHIGHAUS-26DEC11-B69.5 | 69° to 70° | NO | 42¢ | 23% | 50% | $0 | center 67.52, market mean 69.06, lead 1d |
| +8¢ | KXHIGHDEN-26DEC11-T62 | 63° or above | NO | 61¢ | 4% | 31% | $0 | center 58.86, market mean 61.5, lead 1d |
| +8¢ | KXHIGHTSATX-26DEC11-B67.5 | 67° to 68° | NO | 39¢ | 27% | 53% | $0 | center 67.06, market mean 67.8, lead 1d |
| +8¢ | KXHIGHTOKC-26DEC10-B56.5 | 56° to 57° | NO | 19¢ | 42% | 73% | $0 | center 57.54, market mean 56.79, lead 0d |
| +8¢ | KXHIGHAUS-26DEC11-T67 | 66° or below | YES | 2¢ | 33% | 9% | $0 | center 67.52, market mean 69.06, lead 1d |
| +7¢ | KXHIGHTSFO-26DEC11-B57.5 | 57° to 58° | NO | 30¢ | 34% | 63% | $0 | center 56.61, market mean 57.57, lead 1d |
| +7¢ | KXHIGHNY-26DEC11-B49.5 | 49° to 50° | NO | 38¢ | 31% | 55% | $0 | center 50.31, market mean 49.86, lead 1d |
| +7¢ | KXHIGHTMIN-26DEC11-B47.5 | 47° to 48° | NO | 31¢ | 38% | 62% | $0 | center 47.59, market mean 47.59, lead 1d |
| +7¢ | KXHIGHTDC-26DEC11-B52.5 | 52° to 53° | NO | 36¢ | 33% | 57% | $0 | center 52.81, market mean 52.71, lead 1d |
| +7¢ | KXHIGHTLV-26DEC10-B63.5 | 63° to 64° | YES | 19¢ | 36% | 26% | $0 | center 62.34, market mean 61.91, lead 0d |
| +6¢ | KXHIGHTBOS-26DEC11-B44.5 | 44° to 45° | NO | 49¢ | 23% | 44% | $0 | center 46.51, market mean 45.2, lead 1d |
| +6¢ | KXHIGHCHI-26DEC11-B43.5 | 43° to 44° | NO | 42¢ | 31% | 52% | $0 | center 43.16, market mean 42.93, lead 1d |
| +5¢ | KXHIGHTPHX-26DEC10-B76.5 | 76° to 77° | YES | 9¢ | 37% | 14% | $0 | center 73.86, market mean 74.6, lead 0d |
| +4¢ | KXHIGHMIA-26DEC11-B67.5 | 67° to 68° | YES | 7¢ | 21% | 11% | $100 | center 69.81, market mean 71.41, lead 1d |
| +4¢ | KXHIGHTATL-26DEC11-B50.5 | 50° to 51° | YES | 9¢ | 25% | 13% | $100 | center 52.1, market mean 53.79, lead 1d |
| +4¢ | KXHIGHTOKC-26DEC11-B62.5 | 62° to 63° | YES | 16¢ | 31% | 20% | $100 | center 63.54, market mean 64.86, lead 1d |
| +4¢ | KXHIGHTSFO-26DEC11-B55.5 | 55° to 56° | YES | 18¢ | 33% | 22% | $100 | center 56.61, market mean 57.57, lead 1d |
| +4¢ | KXHIGHTOKC-26DEC11-B64.5 | 64° to 65° | NO | 54¢ | 30% | 42% | $100 | center 63.54, market mean 64.86, lead 1d |
| +4¢ | KXHIGHDEN-26DEC11-B59.5 | 59° to 60° | YES | 20¢ | 36% | 24% | $100 | center 58.86, market mean 61.5, lead 1d |
| +3¢ | KXHIGHMIA-26DEC11-B69.5 | 69° to 70° | YES | 20¢ | 30% | 23% | $100 | center 69.81, market mean 71.41, lead 1d |
| +3¢ | KXHIGHTLV-26DEC11-B58.5 | 58° to 59° | NO | 57¢ | 28% | 40% | $100 | center 59.39, market mean 59.37, lead 1d |
| +3¢ | KXHIGHTNOLA-26DEC11-B59.5 | 59° to 60° | YES | 19¢ | 31% | 22% | $100 | center 60.6, market mean 61.67, lead 1d |
| +3¢ | KXHIGHDEN-26DEC11-B61.5 | 61° to 62° | NO | 68¢ | 19% | 29% | $100 | center 58.86, market mean 61.5, lead 1d |
| +3¢ | KXHIGHTHOU-26DEC11-B66.5 | 66° to 67° | YES | 21¢ | 34% | 24% | $100 | center 67.3, market mean 68.54, lead 1d |
| +3¢ | KXHIGHDEN-26DEC11-B57.5 | 57° to 58° | YES | 16¢ | 28% | 19% | $100 | center 58.86, market mean 61.5, lead 1d |
| +2¢ | KXHIGHTOKC-26DEC11-B66.5 | 66° to 67° | NO | 74¢ | 15% | 24% | $100 | center 63.54, market mean 64.86, lead 1d |
| +2¢ | KXHIGHTBOS-26DEC11-B48.5 | 48° to 49° | YES | 12¢ | 25% | 14% | $100 | center 46.51, market mean 45.2, lead 1d |
| +2¢ | KXHIGHNY-26DEC11-B53.5 | 53° to 54° | YES | 6¢ | 14% | 8% | $100 | center 50.31, market mean 49.86, lead 1d |
| +2¢ | KXHIGHTLV-26DEC11-T58 | 57° or below | YES | 13¢ | 23% | 15% | $100 | center 59.39, market mean 59.37, lead 1d |
| +2¢ | KXHIGHTNOLA-26DEC11-B57.5 | 57° to 58° | YES | 9¢ | 20% | 11% | $100 | center 60.6, market mean 61.67, lead 1d |
