# Model vs. market

Scanned 2026-12-10 14:22 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| – | none this scan | | | | | | | |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXHIGHTDAL-26DEC10-B61.5 | 61° to 62° | YES | 5¢ | 29% | 17% | $0 | center 63.12, market mean 63.75, lead 0d |
| +10¢ | KXHIGHTMIN-26DEC10-B40.5 | 40° to 41° | NO | 18¢ | 38% | 71% | $0 | center 40.44, market mean 40.34, lead 0d |
| +10¢ | KXHIGHTHOU-26DEC10-B69.5 | 69° to 70° | NO | 59¢ | 20% | 31% | $0 | center 67.3, market mean 68.29, lead 0d |
| +10¢ | KXHIGHPHIL-26DEC10-B52.5 | 52° to 53° | NO | 55¢ | 26% | 36% | $0 | center 54.03, market mean 53.5, lead 0d |
| +10¢ | KXHIGHTDAL-26DEC10-B63.5 | 63° to 64° | NO | 23¢ | 37% | 68% | $0 | center 63.12, market mean 63.75, lead 0d |
| +9¢ | KXHIGHTPHX-26DEC10-B74.5 | 74° to 75° | NO | 34¢ | 21% | 57% | $0 | center 74.06, market mean 74.29, lead 0d |
| +9¢ | KXHIGHPHIL-26DEC10-B56.5 | 56° to 57° | YES | 2¢ | 21% | 11% | $0 | center 54.03, market mean 53.5, lead 0d |
| +9¢ | KXHIGHTMIN-26DEC10-B42.5 | 42° to 43° | YES | 5¢ | 23% | 14% | $0 | center 40.44, market mean 40.34, lead 0d |
| +9¢ | KXHIGHTSEA-26DEC10-B55.5 | 55° to 56° | NO | 18¢ | 41% | 73% | $0 | center 54.62, market mean 55.77, lead 0d |
| +8¢ | KXHIGHTHOU-26DEC10-B67.5 | 67° to 68° | NO | 45¢ | 37% | 46% | $0 | center 67.3, market mean 68.29, lead 0d |
| +8¢ | KXHIGHLAX-26DEC10-B75.5 | 75° to 76° | YES | 4¢ | 21% | 12% | $0 | center 76.79, market mean 79.31, lead 0d |
| +8¢ | KXHIGHTBOS-26DEC10-B46.5 | 46° to 47° | NO | 28¢ | 37% | 64% | $0 | center 46.91, market mean 46.67, lead 0d |
| +8¢ | KXHIGHTPHX-26DEC10-B70.5 | 70° to 71° | YES | 2¢ | 18% | 10% | $0 | center 74.06, market mean 74.29, lead 0d |
| +8¢ | KXHIGHAUS-26DEC10-B68.5 | 68° to 69° | NO | 30¢ | 38% | 62% | $0 | center 68.92, market mean 68.81, lead 0d |
| +8¢ | KXHIGHTSFO-26DEC10-B60.5 | 60° to 61° | YES | 11¢ | 27% | 19% | $0 | center 59.04, market mean 57.64, lead 0d |
| +7¢ | KXHIGHMIA-26DEC10-B87.5 | 87° to 88° | NO | 31¢ | 36% | 62% | $0 | center 86.81, market mean 87.21, lead 0d |
| +7¢ | KXHIGHTLV-26DEC10-B61.5 | 61° to 62° | NO | 29¢ | 36% | 64% | $0 | center 62.29, market mean 62.09, lead 0d |
| +7¢ | KXHIGHTOKC-26DEC10-B56.5 | 56° to 57° | NO | 51¢ | 34% | 42% | $0 | center 57.54, market mean 57.5, lead 0d |
| +7¢ | KXHIGHTNOLA-26DEC10-B66.5 | 66° to 67° | NO | 70¢ | 13% | 23% | $0 | center 63.55, market mean 65.1, lead 0d |
| +7¢ | KXHIGHTSFO-26DEC10-T58 | 57° or below | NO | 42¢ | 27% | 51% | $0 | center 59.04, market mean 57.64, lead 0d |
| +7¢ | KXHIGHNY-26DEC10-B51.5 | 51° to 52° | NO | 34¢ | 37% | 59% | $0 | center 52.16, market mean 50.93, lead 0d |
| +7¢ | KXHIGHLAX-26DEC10-B79.5 | 79° to 80° | NO | 54¢ | 17% | 39% | $0 | center 76.79, market mean 79.31, lead 0d |
| +7¢ | KXHIGHTSATX-26DEC10-B69.5 | 69° to 70° | NO | 31¢ | 38% | 62% | $0 | center 69.86, market mean 70.12, lead 0d |
| +7¢ | KXHIGHCHI-26DEC10-B42.5 | 42° to 43° | NO | 52¢ | 34% | 41% | $0 | center 43.61, market mean 43.35, lead 0d |
| +7¢ | KXHIGHTPHX-26DEC10-B76.5 | 76° to 77° | YES | 12¢ | 26% | 19% | $0 | center 74.06, market mean 74.29, lead 0d |
| +6¢ | KXHIGHNY-26DEC10-B49.5 | 49° to 50° | NO | 69¢ | 18% | 24% | $0 | center 52.16, market mean 50.93, lead 0d |
| +6¢ | KXHIGHNY-26DEC10-B53.5 | 53° to 54° | YES | 3¢ | 30% | 9% | $0 | center 52.16, market mean 50.93, lead 0d |
| +6¢ | KXHIGHTHOU-26DEC10-B65.5 | 65° to 66° | YES | 2¢ | 29% | 8% | $0 | center 67.3, market mean 68.29, lead 0d |
| +6¢ | KXHIGHDEN-26DEC10-B52.5 | 52° to 53° | YES | 10¢ | 24% | 16% | $0 | center 54.21, market mean 55.35, lead 0d |
| +6¢ | KXHIGHDEN-26DEC10-T55 | 56° or above | NO | 45¢ | 26% | 49% | $0 | center 54.21, market mean 55.35, lead 0d |
| +6¢ | KXHIGHTOKC-26DEC10-B58.5 | 58° to 59° | NO | 53¢ | 34% | 41% | $0 | center 57.54, market mean 57.5, lead 0d |
| +5¢ | KXHIGHTNOLA-26DEC10-B64.5 | 64° to 65° | NO | 36¢ | 34% | 59% | $0 | center 63.55, market mean 65.1, lead 0d |
