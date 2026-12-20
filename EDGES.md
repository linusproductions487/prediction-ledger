# Model vs. market

Scanned 2026-12-20 12:02 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +6¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 31¢ | 56% | 63% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXHIGHTHOU-26DEC20-B66.5 | 66° to 67° | YES | 5¢ | 27% | 16% | $0 | center 64.69, market mean 62.99, lead 0d |
| +11¢ | KXHIGHTDAL-26DEC20-B69.5 | 69° to 70° | NO | 39¢ | 39% | 50% | $0 | center 69.06, market mean 69.12, lead 0d |
| +10¢ | KXHIGHNY-26DEC20-B41.5 | 41° to 42° | YES | 3¢ | 25% | 14% | $0 | center 43.67, market mean 43.95, lead 0d |
| +10¢ | KXHIGHTSEA-26DEC20-B39.5 | 39° to 40° | NO | 8¢ | 46% | 82% | $0 | center 39.44, market mean 39.65, lead 0d |
| +10¢ | KXHIGHTSEA-26DEC20-B41.5 | 41° to 42° | YES | 7¢ | 28% | 17% | $0 | center 39.44, market mean 39.65, lead 0d |
| +10¢ | KXHIGHCHI-26DEC20-B47.5 | 47° to 48° | NO | 44¢ | 35% | 46% | $0 | center 46.53, market mean 47.19, lead 0d |
| +10¢ | KXHIGHDEN-26DEC20-T63 | 64° or above | NO | 20¢ | 59% | 70% | $0 | center 64.06, market mean 63.84, lead 0d |
| +10¢ | KXHIGHTBOS-26DEC20-B38.5 | 38° to 39° | NO | 22¢ | 32% | 68% | $0 | center 40.04, market mean 38.81, lead 0d |
| +10¢ | KXHIGHPHIL-26DEC20-B47.5 | 47° to 48° | NO | 43¢ | 36% | 47% | $0 | center 46.68, market mean 46.85, lead 0d |
| +10¢ | KXHIGHTOKC-26DEC20-B63.5 | 63° to 64° | NO | 27¢ | 33% | 64% | $0 | center 62.42, market mean 63.61, lead 0d |
| +10¢ | KXHIGHTNOLA-26DEC20-B62.5 | 62° to 63° | YES | 3¢ | 23% | 13% | $0 | center 61.04, market mean 58.04, lead 0d |
| +9¢ | KXHIGHTATL-26DEC20-B57.5 | 57° to 58° | NO | 29¢ | 32% | 62% | $0 | center 56.18, market mean 57.59, lead 0d |
| +8¢ | KXHIGHTNOLA-26DEC20-B58.5 | 58° to 59° | NO | 61¢ | 21% | 31% | $0 | center 61.04, market mean 58.04, lead 0d |
| +8¢ | KXHIGHTBOS-26DEC20-B40.5 | 40° to 41° | YES | 19¢ | 36% | 27% | $0 | center 40.04, market mean 38.81, lead 0d |
| +8¢ | KXHIGHTSFO-26DEC20-B58.5 | 58° to 59° | YES | 17¢ | 34% | 25% | $0 | center 59.59, market mean 60.81, lead 0d |
| +8¢ | KXHIGHNY-26DEC20-B43.5 | 43° to 44° | NO | 28¢ | 38% | 64% | $0 | center 43.67, market mean 43.95, lead 0d |
| +8¢ | KXHIGHTNOLA-26DEC20-B60.5 | 60° to 61° | YES | 11¢ | 27% | 19% | $0 | center 61.04, market mean 58.04, lead 0d |
| +7¢ | KXHIGHMIA-26DEC20-B74.5 | 74° to 75° | NO | 52¢ | 18% | 41% | $0 | center 71.89, market mean 73.54, lead 0d |
| +7¢ | KXHIGHTLV-26DEC20-B62.5 | 62° to 63° | NO | 40¢ | 26% | 53% | $0 | center 63.3, market mean 62.24, lead 0d |
| +7¢ | KXHIGHTATL-26DEC20-B53.5 | 53° to 54° | YES | 2¢ | 16% | 9% | $0 | center 56.18, market mean 57.59, lead 0d |
| +7¢ | KXHIGHTSFO-26DEC20-B62.5 | 62° to 63° | NO | 71¢ | 14% | 22% | $0 | center 59.59, market mean 60.81, lead 0d |
| +6¢ | KXHIGHLAX-26DEC20-B70.5 | 70° to 71° | NO | 37¢ | 36% | 57% | $0 | center 71.22, market mean 70.67, lead 0d |
| +6¢ | KXHIGHTLV-26DEC20-B64.5 | 64° to 65° | YES | 11¢ | 25% | 18% | $0 | center 63.3, market mean 62.24, lead 0d |
| +6¢ | KXHIGHTPHX-26DEC20-B73.5 | 73° to 74° | NO | 35¢ | 36% | 59% | $0 | center 73.72, market mean 74.19, lead 0d |
| +6¢ | KXHIGHCHI-26DEC20-T45 | 44° or below | YES | 3¢ | 16% | 9% | $0 | center 46.53, market mean 47.19, lead 0d |
| +6¢ | KXHIGHTOKC-26DEC20-B59.5 | 59° to 60° | YES | 2¢ | 14% | 8% | $0 | center 62.42, market mean 63.61, lead 0d |
| +6¢ | KXHIGHTPHX-26DEC20-T73 | 72° or below | YES | 3¢ | 28% | 9% | $0 | center 73.72, market mean 74.19, lead 0d |
| +6¢ | KXHIGHTSFO-26DEC20-B60.5 | 60° to 61° | NO | 53¢ | 34% | 41% | $0 | center 59.59, market mean 60.81, lead 0d |
| +6¢ | KXHIGHTDC-26DEC20-B50.5 | 50° to 51° | NO | 38¢ | 37% | 56% | $0 | center 49.56, market mean 50.27, lead 0d |
| +6¢ | KXHIGHMIA-26DEC20-B70.5 | 70° to 71° | YES | 4¢ | 29% | 10% | $0 | center 71.89, market mean 73.54, lead 0d |
| +6¢ | KXHIGHDEN-26DEC20-B60.5 | 60° to 61° | YES | 3¢ | 15% | 9% | $0 | center 64.06, market mean 63.84, lead 0d |
| +6¢ | KXHIGHMIA-26DEC20-T70 | 69° or below | YES | 2¢ | 14% | 8% | $0 | center 71.89, market mean 73.54, lead 0d |
| +6¢ | KXHIGHTSFO-26DEC20-T58 | 57° or below | YES | 3¢ | 15% | 9% | $0 | center 59.59, market mean 60.81, lead 0d |
| +5¢ | KXHIGHLAX-26DEC20-B72.5 | 72° to 73° | YES | 20¢ | 32% | 25% | $0 | center 71.22, market mean 70.67, lead 0d |
| +5¢ | KXHIGHTDAL-26DEC20-B71.5 | 71° to 72° | YES | 10¢ | 21% | 15% | $0 | center 69.06, market mean 69.12, lead 0d |
| +5¢ | KXHIGHTATL-26DEC20-B55.5 | 55° to 56° | YES | 11¢ | 36% | 16% | $0 | center 56.18, market mean 57.59, lead 0d |
| +5¢ | KXHIGHDEN-26DEC20-B58.5 | 58° to 59° | YES | 2¢ | 13% | 7% | $0 | center 64.06, market mean 63.84, lead 0d |
| +5¢ | KXHIGHPHIL-26DEC20-B49.5 | 49° to 50° | YES | 5¢ | 15% | 10% | $0 | center 46.68, market mean 46.85, lead 0d |
| +5¢ | KXHIGHTOKC-26DEC20-B61.5 | 61° to 62° | YES | 10¢ | 35% | 15% | $0 | center 62.42, market mean 63.61, lead 0d |
| +5¢ | KXHIGHTDC-26DEC20-B46.5 | 46° to 47° | YES | 2¢ | 12% | 7% | $0 | center 49.56, market mean 50.27, lead 0d |
