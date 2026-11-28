# Model vs. market

Scanned 2026-11-28 21:38 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +9¢ | KXHIGHLAX-26NOV29-B72.5 | 72° to 73° | NO | 55¢ | 25% | 36% | $100 | center 72.98, market mean 71.62, lead 1d |
| +5¢ | KXHIGHLAX-26NOV29-B70.5 | 70° to 71° | NO | 65¢ | 19% | 30% | $100 | center 72.98, market mean 71.62, lead 1d |
| +5¢ | KXHIGHTBOS-26NOV29-B53.5 | 53° to 54° | YES | 13¢ | 30% | 18% | $100 | center 54.4, market mean 56.4, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +19¢ | KXHIGHTOKC-26NOV28-B61.5 | 61° to 62° | NO | 3¢ | 19% | 78% | $0 | center 63.38, market mean 61.56, lead 0d |
| +15¢ | KXAAAGASD-26NOV29-3.5150 | Above 3.5150 | NO | 3¢ | 37% | 82% | $0 |  |
| +14¢ | KXHIGHTNOLA-26NOV28-B65.5 | 65° to 66° | NO | 2¢ | 41% | 84% | $0 | center 66.2, market mean 65.56, lead 0d |
| +14¢ | KXHIGHTDAL-26NOV28-B70.5 | 70° to 71° | NO | 10¢ | 30% | 77% | $0 | center 71.6, market mean 70.67, lead 0d |
| +13¢ | KXHIGHTBOS-26NOV28-T51 | 50° or below | NO | 3¢ | 44% | 84% | $0 | center 50.4, market mean 49.7, lead 0d |
| +12¢ | KXHIGHTSATX-26NOV28-B74.5 | 74° to 75° | NO | 7¢ | 37% | 81% | $0 | center 73.4, market mean 74.41, lead 0d |
| +12¢ | KXHIGHTDAL-26NOV28-B72.5 | 72° to 73° | YES | 8¢ | 56% | 20% | $0 | center 71.6, market mean 70.67, lead 0d |
| +11¢ | KXHIGHTLV-26NOV28-B71.5 | 71° to 72° | YES | 2¢ | 25% | 13% | $0 | center 69.52, market mean 66.57, lead 0d |
| +10¢ | KXHIGHLAX-26NOV28-T73 | 72° or below | NO | 31¢ | 11% | 59% | $0 | center 75.14, market mean 72.16, lead 0d |
| +10¢ | KXHIGHTBOS-26NOV28-B51.5 | 51° to 52° | YES | 4¢ | 44% | 14% | $0 | center 50.4, market mean 49.7, lead 0d |
| +9¢ | KXHIGHTSATX-26NOV28-B72.5 | 72° to 73° | YES | 4¢ | 43% | 13% | $0 | center 73.4, market mean 74.41, lead 0d |
| +9¢ | KXHIGHTLV-26NOV28-T67 | 66° or below | NO | 46¢ | 7% | 45% | $0 | center 69.52, market mean 66.57, lead 0d |
| +9¢ | KXHIGHTSFO-26NOV28-B68.5 | 68° to 69° | YES | 2¢ | 20% | 11% | $0 | center 62.67, market mean 64.33, lead 0d |
| +9¢ | KXHIGHNY-26NOV28-T52 | 51° or below | NO | 6¢ | 58% | 85% | $0 | center 51.1, market mean 50.74, lead 0d |
| +9¢ | KXHIGHTHOU-26NOV29-B71.5 | 71° to 72° | NO | 43¢ | 18% | 48% | $0 | center 68.86, market mean 70.72, lead 1d |
| +8¢ | KXHIGHAUS-26NOV29-B66.5 | 66° to 67° | NO | 45¢ | 20% | 47% | $0 | center 64.3, market mean 65.49, lead 1d |
| +8¢ | KXHIGHTOKC-26NOV28-B63.5 | 63° to 64° | YES | 3¢ | 39% | 11% | $0 | center 63.38, market mean 61.56, lead 0d |
| +8¢ | KXHIGHTDAL-26NOV29-T61 | 60° or below | YES | 2¢ | 36% | 10% | $0 | center 61.98, market mean 64.38, lead 1d |
| +8¢ | KXHIGHTLV-26NOV28-B69.5 | 69° to 70° | YES | 4¢ | 38% | 12% | $0 | center 69.52, market mean 66.57, lead 0d |
| +8¢ | KXHIGHNY-26NOV29-B57.5 | 57° to 58° | NO | 56¢ | 11% | 36% | $0 | center 54.05, market mean 56.34, lead 1d |
| +8¢ | KXHIGHTSEA-26NOV28-B48.5 | 48° to 49° | NO | 21¢ | 35% | 71% | $0 | center 49.53, market mean 48.92, lead 0d |
| +8¢ | KXHIGHTSFO-26NOV28-B66.5 | 66° to 67° | YES | 13¢ | 30% | 21% | $0 | center 62.67, market mean 64.33, lead 0d |
| +8¢ | KXHIGHNY-26NOV28-B52.5 | 52° to 53° | YES | 6¢ | 39% | 14% | $0 | center 51.1, market mean 50.74, lead 0d |
| +7¢ | KXHIGHTBOS-26NOV29-B57.5 | 57° to 58° | NO | 54¢ | 15% | 39% | $0 | center 54.4, market mean 56.4, lead 1d |
| +7¢ | KXHIGHTSFO-26NOV28-B64.5 | 64° to 65° | NO | 42¢ | 19% | 51% | $0 | center 62.67, market mean 64.33, lead 0d |
| +7¢ | KXHIGHTDAL-26NOV29-B65.5 | 65° to 66° | NO | 56¢ | 13% | 37% | $0 | center 61.98, market mean 64.38, lead 1d |
| +7¢ | KXHIGHPHIL-26NOV29-B59.5 | 59° to 60° | NO | 63¢ | 7% | 30% | $0 | center 55.41, market mean 58.11, lead 1d |
| +7¢ | KXHIGHNY-26NOV29-B53.5 | 53° to 54° | YES | 6¢ | 34% | 13% | $0 | center 54.05, market mean 56.34, lead 1d |
| +7¢ | KXHIGHLAX-26NOV28-B75.5 | 75° to 76° | YES | 4¢ | 32% | 11% | $0 | center 75.14, market mean 72.16, lead 0d |
| +6¢ | KXHIGHPHIL-26NOV29-B57.5 | 57° to 58° | NO | 49¢ | 23% | 44% | $0 | center 55.41, market mean 58.11, lead 1d |
| +6¢ | KXHIGHPHIL-26NOV29-B55.5 | 55° to 56° | YES | 8¢ | 35% | 14% | $0 | center 55.41, market mean 58.11, lead 1d |
| +6¢ | KXHIGHAUS-26NOV29-B62.5 | 62° to 63° | YES | 5¢ | 31% | 11% | $0 | center 64.3, market mean 65.49, lead 1d |
| +6¢ | KXHIGHTMIN-26NOV29-B40.5 | 40° to 41° | NO | 51¢ | 16% | 43% | $0 | center 37.75, market mean 39.91, lead 1d |
| +6¢ | KXHIGHTOKC-26NOV29-B53.5 | 53° to 54° | NO | 47¢ | 19% | 47% | $0 | center 52.13, market mean 53.55, lead 1d |
| +6¢ | KXHIGHTSEA-26NOV29-B49.5 | 49° to 50° | NO | 45¢ | 24% | 49% | $0 | center 49.48, market mean 49.69, lead 1d |
| +6¢ | KXHIGHTNOLA-26NOV28-B67.5 | 67° to 68° | YES | 3¢ | 28% | 9% | $0 | center 66.2, market mean 65.56, lead 0d |
| +6¢ | KXHIGHTMIN-26NOV29-B36.5 | 36° to 37° | YES | 7¢ | 33% | 12% | $0 | center 37.75, market mean 39.91, lead 1d |
| +5¢ | KXHIGHTSEA-26NOV28-B50.5 | 50° to 51° | YES | 20¢ | 34% | 25% | $0 | center 49.53, market mean 48.92, lead 0d |
| +5¢ | KXHIGHTPHX-26NOV28-B75.5 | 75° to 76° | NO | 21¢ | 50% | 74% | $0 | center 76.06, market mean 75.85, lead 0d |
| +5¢ | KXHIGHNY-26NOV29-T53 | 52° or below | YES | 8¢ | 24% | 13% | $100 | center 54.05, market mean 56.34, lead 1d |
