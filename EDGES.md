# Model vs. market

Scanned 2026-12-27 13:04 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +13¢ | KXAAAGASM-26DEC31-3.34 | Above 3.34 | YES | 16¢ | 41% | 29% | $100 |  |
| +8¢ | KXAAAGASM-26DEC31-3.36 | Above 3.36 | YES | 6¢ | 22% | 14% | $100 |  |
| +6¢ | KXAAAGASW-26DEC28-3.3300 | Above 3.3300 | NO | 5¢ | 80% | 89% | $100 |  |
| +6¢ | KXAAAGASD-26DEC28-3.3300 | Above 3.3300 | NO | 5¢ | 80% | 89% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXHIGHNY-26DEC27-B46.5 | 46° to 47° | NO | 34¢ | 19% | 55% | $0 | center 48.31, market mean 47.18, lead 0d |
| +11¢ | KXHIGHTHOU-26DEC27-B61.5 | 61° to 62° | YES | 5¢ | 28% | 16% | $0 | center 63.46, market mean 64.03, lead 0d |
| +11¢ | KXHIGHTSATX-26DEC27-B62.5 | 62° to 63° | YES | 10¢ | 33% | 21% | $0 | center 63.94, market mean 64.72, lead 0d |
| +11¢ | KXHIGHTSFO-26DEC27-T56 | 55° or below | NO | 62¢ | 15% | 27% | $0 | center 57.66, market mean 56.34, lead 0d |
| +11¢ | KXHIGHLAX-26DEC27-B71.5 | 71° to 72° | NO | 45¢ | 32% | 44% | $0 | center 72.27, market mean 72.22, lead 0d |
| +10¢ | KXHIGHTBOS-26DEC27-B51.5 | 51° to 52° | YES | 5¢ | 27% | 16% | $0 | center 49.69, market mean 48.5, lead 0d |
| +10¢ | KXHIGHTNOLA-26DEC27-B61.5 | 61° to 62° | NO | 8¢ | 49% | 82% | $0 | center 60.73, market mean 61.67, lead 0d |
| +10¢ | KXHIGHTOKC-26DEC27-B52.5 | 52° to 53° | YES | 4¢ | 25% | 14% | $0 | center 54.38, market mean 54.98, lead 0d |
| +10¢ | KXHIGHTLV-26DEC27-B59.5 | 59° to 60° | NO | 26¢ | 32% | 64% | $0 | center 58.18, market mean 59.13, lead 0d |
| +10¢ | KXHIGHTSEA-26DEC27-B47.5 | 47° to 48° | YES | 2¢ | 22% | 12% | $0 | center 49.84, market mean 51.03, lead 0d |
| +8¢ | KXHIGHMIA-26DEC27-B80.5 | 80° to 81° | NO | 59¢ | 23% | 32% | $0 | center 79.06, market mean 79.39, lead 0d |
| +8¢ | KXHIGHTSATX-26DEC27-B64.5 | 64° to 65° | NO | 27¢ | 36% | 64% | $0 | center 63.94, market mean 64.72, lead 0d |
| +8¢ | KXHIGHAUS-26DEC27-B63.5 | 63° to 64° | NO | 28¢ | 37% | 64% | $0 | center 63.06, market mean 63.63, lead 0d |
| +8¢ | KXHIGHAUS-26DEC27-B61.5 | 61° to 62° | YES | 13¢ | 30% | 21% | $0 | center 63.06, market mean 63.63, lead 0d |
| +8¢ | KXHIGHTSEA-26DEC27-B51.5 | 51° to 52° | NO | 51¢ | 31% | 41% | $0 | center 49.84, market mean 51.03, lead 0d |
| +8¢ | KXHIGHTMIN-26DEC27-B31.5 | 31° to 32° | YES | 4¢ | 21% | 12% | $0 | center 33.5, market mean 34.91, lead 0d |
| +8¢ | KXHIGHNY-26DEC27-T46 | 45° or below | YES | 4¢ | 20% | 12% | $0 | center 48.31, market mean 47.18, lead 0d |
| +8¢ | KXHIGHTPHX-26DEC27-B69.5 | 69° to 70° | NO | 49¢ | 19% | 43% | $0 | center 68.78, market mean 70.41, lead 0d |
| +8¢ | KXHIGHTMIN-26DEC27-T34 | 35° or above | NO | 23¢ | 39% | 69% | $0 | center 33.5, market mean 34.91, lead 0d |
| +8¢ | KXHIGHMIA-26DEC27-B78.5 | 78° to 79° | NO | 57¢ | 27% | 35% | $0 | center 79.06, market mean 79.39, lead 0d |
| +7¢ | KXHIGHTSFO-26DEC27-B58.5 | 58° to 59° | YES | 21¢ | 36% | 28% | $0 | center 57.66, market mean 56.34, lead 0d |
| +7¢ | KXHIGHLAX-26DEC27-T71 | 70° or below | YES | 7¢ | 22% | 14% | $0 | center 72.27, market mean 72.22, lead 0d |
| +7¢ | KXHIGHTATL-26DEC27-B47.5 | 47° to 48° | YES | 17¢ | 32% | 24% | $0 | center 46.43, market mean 45.97, lead 0d |
| +7¢ | KXHIGHTOKC-26DEC27-B54.5 | 54° to 55° | NO | 30¢ | 38% | 63% | $0 | center 54.38, market mean 54.98, lead 0d |
| +7¢ | KXHIGHNY-26DEC27-B50.5 | 50° to 51° | YES | 5¢ | 19% | 12% | $0 | center 48.31, market mean 47.18, lead 0d |
| +7¢ | KXHIGHPHIL-26DEC27-T46 | 45° or below | NO | 65¢ | 20% | 28% | $0 | center 47.99, market mean 46.11, lead 0d |
| +7¢ | KXHIGHTBOS-26DEC27-B47.5 | 47° to 48° | NO | 48¢ | 22% | 45% | $0 | center 49.69, market mean 48.5, lead 0d |
| +7¢ | KXHIGHTNOLA-26DEC27-B63.5 | 63° to 64° | YES | 8¢ | 22% | 15% | $0 | center 60.73, market mean 61.67, lead 0d |
| +6¢ | KXHIGHPHIL-26DEC27-B48.5 | 48° to 49° | YES | 13¢ | 27% | 20% | $0 | center 47.99, market mean 46.11, lead 0d |
| +6¢ | KXAAAGASM-26DEC31-3.32 | Above 3.32 | YES | 35¢ | 63% | 42% | $0 |  |
| +6¢ | KXHIGHTPHX-26DEC27-B67.5 | 67° to 68° | YES | 3¢ | 16% | 9% | $0 | center 68.78, market mean 70.41, lead 0d |
| +6¢ | KXHIGHCHI-26DEC27-B48.5 | 48° to 49° | YES | 3¢ | 16% | 9% | $0 | center 45.75, market mean 45.51, lead 0d |
| +6¢ | KXHIGHCHI-26DEC27-B46.5 | 46° to 47° | NO | 51¢ | 36% | 43% | $0 | center 45.75, market mean 45.51, lead 0d |
| +6¢ | KXHIGHTATL-26DEC27-T47 | 46° or below | NO | 19¢ | 53% | 75% | $0 | center 46.43, market mean 45.97, lead 0d |
| +6¢ | KXHIGHTPHX-26DEC27-B71.5 | 71° to 72° | NO | 55¢ | 19% | 39% | $0 | center 68.78, market mean 70.41, lead 0d |
| +6¢ | KXHIGHTSFO-26DEC27-B60.5 | 60° to 61° | YES | 4¢ | 17% | 10% | $0 | center 57.66, market mean 56.34, lead 0d |
| +6¢ | KXHIGHMIA-26DEC27-B76.5 | 76° to 77° | YES | 8¢ | 20% | 14% | $0 | center 79.06, market mean 79.39, lead 0d |
| +6¢ | KXHIGHPHIL-26DEC27-B46.5 | 46° to 47° | NO | 51¢ | 23% | 43% | $0 | center 47.99, market mean 46.11, lead 0d |
| +6¢ | KXHIGHTDAL-26DEC27-B59.5 | 59° to 60° | NO | 38¢ | 35% | 56% | $0 | center 58.67, market mean 58.98, lead 0d |
| +5¢ | KXHIGHTHOU-26DEC27-B63.5 | 63° to 64° | NO | 33¢ | 40% | 62% | $0 | center 63.46, market mean 64.03, lead 0d |
