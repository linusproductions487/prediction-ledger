# Model vs. market

Scanned 2026-12-11 21:38 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +9¢ | KXHIGHLAX-26DEC12-B69.5 | 69° to 70° | NO | 46¢ | 34% | 45% | $100 | center 68.84, market mean 68.91, lead 1d |
| +8¢ | KXHIGHTSATX-26DEC12-B76.5 | 76° to 77° | NO | 44¢ | 36% | 48% | $100 | center 76.55, market mean 75.82, lead 1d |
| +7¢ | KXHIGHMIA-26DEC12-B77.5 | 77° to 78° | NO | 46¢ | 37% | 47% | $100 | center 78.02, market mean 78.44, lead 1d |
| +6¢ | KXHIGHAUS-26DEC12-B78.5 | 78° to 79° | NO | 49¢ | 33% | 45% | $100 | center 78.87, market mean 78.46, lead 1d |
| +6¢ | KXHIGHCHI-26DEC12-B55.5 | 55° to 56° | NO | 46¢ | 37% | 48% | $100 | center 55.23, market mean 56.25, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +18¢ | KXHIGHTNOLA-26DEC11-B61.5 | 61° to 62° | NO | 4¢ | 24% | 78% | $0 | center 62.6, market mean 61.47, lead 0d |
| +15¢ | KXHIGHTPHX-26DEC11-B71.5 | 71° to 72° | NO | 8¢ | 26% | 77% | $0 | center 72.06, market mean 71.67, lead 0d |
| +13¢ | KXHIGHTSATX-26DEC11-B65.5 | 65° to 66° | NO | 9¢ | 29% | 78% | $0 | center 67.35, market mean 65.68, lead 0d |
| +11¢ | KXHIGHTLV-26DEC11-B58.5 | 58° to 59° | NO | 19¢ | 36% | 70% | $0 | center 59.3, market mean 58.58, lead 0d |
| +11¢ | KXHIGHTBOS-26DEC12-B48.5 | 48° to 49° | NO | 27¢ | 29% | 62% | $0 | center 47.09, market mean 48.26, lead 1d |
| +11¢ | KXHIGHTDC-26DEC12-B51.5 | 51° to 52° | NO | 25¢ | 31% | 64% | $0 | center 50.59, market mean 51.75, lead 1d |
| +10¢ | KXHIGHTSFO-26DEC12-B57.5 | 57° to 58° | NO | 29¢ | 31% | 61% | $0 | center 56.41, market mean 57.46, lead 1d |
| +10¢ | KXHIGHTSEA-26DEC12-B43.5 | 43° to 44° | NO | 31¢ | 29% | 59% | $0 | center 43.67, market mean 43.36, lead 1d |
| +9¢ | KXHIGHTLV-26DEC12-B53.5 | 53° to 54° | NO | 34¢ | 27% | 57% | $0 | center 55.25, market mean 54.33, lead 1d |
| +9¢ | KXHIGHTLV-26DEC11-B60.5 | 60° to 61° | YES | 12¢ | 33% | 21% | $0 | center 59.3, market mean 58.58, lead 0d |
| +9¢ | KXHIGHDEN-26DEC12-B36.5 | 36° to 37° | NO | 34¢ | 29% | 57% | $0 | center 35.18, market mean 35.82, lead 1d |
| +9¢ | KXHIGHTOKC-26DEC11-B64.5 | 64° to 65° | NO | 9¢ | 50% | 82% | $0 | center 64.9, market mean 64.64, lead 0d |
| +8¢ | KXHIGHTSFO-26DEC11-B55.5 | 55° to 56° | NO | 26¢ | 36% | 66% | $0 | center 56.41, market mean 56.08, lead 0d |
| +8¢ | KXHIGHTSEA-26DEC11-B44.5 | 44° to 45° | NO | 24¢ | 33% | 68% | $0 | center 45.67, market mean 44.99, lead 0d |
| +8¢ | KXHIGHNY-26DEC12-B48.5 | 48° to 49° | NO | 36¢ | 33% | 57% | $0 | center 47.51, market mean 48.1, lead 1d |
| +7¢ | KXHIGHTPHX-26DEC11-B73.5 | 73° to 74° | YES | 8¢ | 37% | 15% | $0 | center 72.06, market mean 71.67, lead 0d |
| +6¢ | KXHIGHTSEA-26DEC11-B48.5 | 48° to 49° | YES | 2¢ | 16% | 9% | $0 | center 45.67, market mean 44.99, lead 0d |
| +6¢ | KXHIGHTPHX-26DEC12-B68.5 | 68° to 69° | NO | 32¢ | 36% | 62% | $0 | center 69.46, market mean 68.87, lead 1d |
| +6¢ | KXHIGHTOKC-26DEC11-B66.5 | 66° to 67° | YES | 10¢ | 36% | 16% | $0 | center 64.9, market mean 64.64, lead 0d |
| +6¢ | KXHIGHTDAL-26DEC12-B76.5 | 76° to 77° | NO | 54¢ | 19% | 40% | $0 | center 73.97, market mean 75.42, lead 1d |
| +5¢ | KXHIGHTSFO-26DEC11-B59.5 | 59° to 60° | YES | 2¢ | 13% | 7% | $0 | center 56.41, market mean 56.08, lead 0d |
| +5¢ | KXHIGHTSATX-26DEC11-B67.5 | 67° to 68° | YES | 7¢ | 34% | 12% | $0 | center 67.35, market mean 65.68, lead 0d |
| +5¢ | KXHIGHTOKC-26DEC12-B54.5 | 54° to 55° | NO | 66¢ | 17% | 29% | $100 | center 56.72, market mean 55.68, lead 1d |
| +5¢ | KXHIGHTDC-26DEC12-B49.5 | 49° to 50° | YES | 14¢ | 30% | 19% | $100 | center 50.59, market mean 51.75, lead 1d |
| +4¢ | KXHIGHNY-26DEC12-T46 | 45° or below | YES | 5¢ | 17% | 9% | $100 | center 47.51, market mean 48.1, lead 1d |
| +4¢ | KXHIGHTATL-26DEC12-B55.5 | 55° to 56° | NO | 56¢ | 29% | 40% | $100 | center 56.08, market mean 55.58, lead 1d |
| +4¢ | KXHIGHCHI-26DEC12-B53.5 | 53° to 54° | YES | 11¢ | 27% | 15% | $100 | center 55.23, market mean 56.25, lead 1d |
| +4¢ | KXHIGHCHI-26DEC12-B57.5 | 57° to 58° | NO | 67¢ | 21% | 29% | $100 | center 55.23, market mean 56.25, lead 1d |
| +4¢ | KXHIGHTDAL-26DEC12-B72.5 | 72° to 73° | YES | 13¢ | 27% | 17% | $100 | center 73.97, market mean 75.42, lead 1d |
| +3¢ | KXHIGHTHOU-26DEC12-B77.5 | 77° to 78° | NO | 61¢ | 28% | 36% | $100 | center 76.36, market mean 76.92, lead 1d |
| +2¢ | KXHIGHPHIL-26DEC12-B46.5 | 46° to 47° | YES | 9¢ | 21% | 11% | $100 | center 48.7, market mean 49.37, lead 1d |
| +2¢ | KXHIGHTSFO-26DEC12-B55.5 | 55° to 56° | YES | 22¢ | 32% | 24% | $100 | center 56.41, market mean 57.46, lead 1d |
| +2¢ | KXHIGHPHIL-26DEC12-B48.5 | 48° to 49° | NO | 51¢ | 38% | 47% | $100 | center 48.7, market mean 49.37, lead 1d |
| +2¢ | KXHIGHTSFO-26DEC12-T55 | 54° or below | YES | 9¢ | 20% | 11% | $100 | center 56.41, market mean 57.46, lead 1d |
| +1¢ | KXHIGHMIA-26DEC12-B75.5 | 75° to 76° | YES | 8¢ | 17% | 9% | $100 | center 78.02, market mean 78.44, lead 1d |
| +1¢ | KXHIGHPHIL-26DEC12-B50.5 | 50° to 51° | NO | 64¢ | 27% | 35% | $100 | center 48.7, market mean 49.37, lead 1d |
| +1¢ | KXHIGHTDAL-26DEC12-B74.5 | 74° to 75° | NO | 61¢ | 31% | 38% | $100 | center 73.97, market mean 75.42, lead 1d |
| +1¢ | KXHIGHTBOS-26DEC12-B46.5 | 46° to 47° | YES | 24¢ | 33% | 25% | $100 | center 47.09, market mean 48.26, lead 1d |
| +1¢ | KXHIGHTBOS-26DEC12-B44.5 | 44° to 45° | YES | 9¢ | 19% | 10% | $100 | center 47.09, market mean 48.26, lead 1d |
| +1¢ | KXHIGHDEN-26DEC12-B32.5 | 32° to 33° | YES | 9¢ | 18% | 10% | $100 | center 35.18, market mean 35.82, lead 1d |
