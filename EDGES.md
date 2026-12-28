# Model vs. market

Scanned 2026-12-28 21:38 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXAAAGASW-27JAN04-3.3600 | Above 3.3600 | YES | 6¢ | 29% | 17% | $100 |  |
| +10¢ | KXAAAGASM-26DEC31-3.31 | Above 3.31 | YES | 55¢ | 75% | 65% | $100 |  |
| +9¢ | KXAAAGASM-26DEC31-3.35 | Above 3.35 | YES | 3¢ | 22% | 12% | $100 |  |
| +8¢ | KXHIGHTSEA-26DEC29-B51.5 | 51° to 52° | NO | 53¢ | 27% | 39% | $100 | center 50.73, market mean 51.53, lead 1d |
| +8¢ | KXAAAGASW-27JAN04-3.3200 | Above 3.3200 | YES | 37¢ | 54% | 45% | $100 |  |
| +8¢ | KXHIGHPHIL-26DEC29-B48.5 | 48° to 49° | NO | 43¢ | 38% | 49% | $100 | center 49.03, market mean 48.48, lead 1d |
| +7¢ | KXHIGHTATL-26DEC29-B49.5 | 49° to 50° | NO | 56¢ | 26% | 37% | $100 | center 49.22, market mean 48.71, lead 1d |
| +7¢ | KXHIGHTDAL-26DEC29-B57.5 | 57° to 58° | NO | 51¢ | 32% | 42% | $100 | center 58.02, market mean 58.15, lead 1d |
| +7¢ | KXAAAGASW-27JAN04-3.3800 | Above 3.3800 | YES | 4¢ | 19% | 11% | $100 |  |
| +6¢ | KXHIGHTNOLA-26DEC29-B58.5 | 58° to 59° | YES | 15¢ | 33% | 21% | $100 | center 59.56, market mean 60.75, lead 1d |
| +5¢ | KXHIGHTSFO-26DEC29-B58.5 | 58° to 59° | NO | 50¢ | 34% | 45% | $100 | center 58.07, market mean 58.83, lead 1d |
| +5¢ | KXHIGHAUS-26DEC29-B60.5 | 60° to 61° | NO | 50¢ | 34% | 45% | $100 | center 60.25, market mean 60.25, lead 1d |
| +5¢ | KXHIGHNY-26DEC29-B48.5 | 48° to 49° | YES | 12¢ | 25% | 17% | $100 | center 46.83, market mean 46.04, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +19¢ | KXHIGHTNOLA-26DEC28-B55.5 | 55° to 56° | NO | 2¢ | 20% | 79% | $0 | center 55.41, market mean 55.59, lead 0d |
| +15¢ | KXHIGHTSFO-26DEC28-B55.5 | 55° to 56° | NO | 9¢ | 23% | 76% | $0 | center 57.62, market mean 55.7, lead 0d |
| +15¢ | KXHIGHPHIL-26DEC28-T47 | 46° or below | NO | 5¢ | 32% | 80% | $0 | center 47.88, market mean 45.72, lead 0d |
| +14¢ | KXAAAGASD-26DEC29-3.3300 | Above 3.3300 | YES | 2¢ | 59% | 16% | $0 |  |
| +14¢ | KXHIGHTDC-26DEC28-B46.5 | 46° to 47° | NO | 3¢ | 38% | 83% | $0 | center 46.45, market mean 46.55, lead 0d |
| +14¢ | KXHIGHNY-26DEC28-T48 | 47° or below | NO | 5¢ | 37% | 81% | $0 | center 46.78, market mean 46.71, lead 0d |
| +13¢ | KXHIGHTSATX-26DEC28-B66.5 | 66° to 67° | NO | 7¢ | 39% | 80% | $0 | center 66.2, market mean 66.54, lead 0d |
| +13¢ | KXHIGHCHI-26DEC28-B41.5 | 41° to 42° | NO | 3¢ | 43% | 84% | $0 | center 42.59, market mean 41.61, lead 0d |
| +12¢ | KXAAAGASD-26DEC29-3.3250 | Above 3.3250 | YES | 26¢ | 79% | 38% | $0 |  |
| +12¢ | KXHIGHCHI-26DEC28-B43.5 | 43° to 44° | YES | 2¢ | 51% | 14% | $0 | center 42.59, market mean 41.61, lead 0d |
| +12¢ | KXHIGHDEN-26DEC28-B49.5 | 49° to 50° | NO | 7¢ | 41% | 81% | $0 | center 48.2, market mean 49.4, lead 0d |
| +12¢ | KXHIGHTPHX-26DEC28-B74.5 | 74° to 75° | NO | 17¢ | 29% | 71% | $0 | center 74.08, market mean 74.3, lead 0d |
| +12¢ | KXHIGHLAX-26DEC28-B70.5 | 70° to 71° | NO | 9¢ | 39% | 79% | $0 | center 71.23, market mean 70.65, lead 0d |
| +11¢ | KXHIGHAUS-26DEC28-B66.5 | 66° to 67° | NO | 2¢ | 52% | 87% | $0 | center 65.9, market mean 66.51, lead 0d |
| +11¢ | KXHIGHTBOS-26DEC28-B50.5 | 50° to 51° | NO | 54¢ | 24% | 35% | $0 | center 52.54, market mean 50.38, lead 0d |
| +10¢ | KXHIGHPHIL-26DEC28-B47.5 | 47° to 48° | YES | 5¢ | 26% | 15% | $0 | center 47.88, market mean 45.72, lead 0d |
| +10¢ | KXHIGHTBOS-26DEC28-T50 | 49° or below | NO | 69¢ | 10% | 21% | $0 | center 52.54, market mean 50.38, lead 0d |
| +10¢ | KXHIGHTDAL-26DEC28-B60.5 | 60° to 61° | NO | 3¢ | 54% | 87% | $0 | center 60.8, market mean 60.55, lead 0d |
| +10¢ | KXHIGHDEN-26DEC28-B47.5 | 47° to 48° | YES | 5¢ | 47% | 15% | $0 | center 48.2, market mean 49.4, lead 0d |
| +10¢ | KXAAAGASM-26DEC31-3.32 | Above 3.32 | YES | 22¢ | 63% | 32% | $0 |  |
| +10¢ | KXHIGHTSATX-26DEC28-B68.5 | 68° to 69° | YES | 5¢ | 25% | 15% | $0 | center 66.2, market mean 66.54, lead 0d |
| +9¢ | KXAAAGASM-26DEC31-3.33 | Above 3.33 | YES | 10¢ | 48% | 19% | $0 |  |
| +8¢ | KXHIGHTBOS-26DEC29-T50 | 49° or below | NO | 39¢ | 20% | 53% | $0 | center 51.29, market mean 49.47, lead 1d |
| +8¢ | KXHIGHTPHX-26DEC29-B67.5 | 67° to 68° | NO | 31¢ | 34% | 61% | $0 | center 66.83, market mean 67.87, lead 1d |
| +8¢ | KXHIGHTNOLA-26DEC29-B60.5 | 60° to 61° | NO | 33¢ | 30% | 59% | $0 | center 59.56, market mean 60.75, lead 1d |
| +8¢ | KXHIGHTDAL-26DEC28-B62.5 | 62° to 63° | YES | 2¢ | 37% | 10% | $0 | center 60.8, market mean 60.55, lead 0d |
| +8¢ | KXHIGHTLV-26DEC28-B55.5 | 55° to 56° | NO | 12¢ | 47% | 80% | $0 | center 54.24, market mean 55.73, lead 0d |
| +8¢ | KXHIGHTOKC-26DEC29-B55.5 | 55° to 56° | NO | 36¢ | 31% | 56% | $0 | center 55.94, market mean 55.48, lead 1d |
| +7¢ | KXHIGHTHOU-26DEC29-B61.5 | 61° to 62° | NO | 34¢ | 36% | 59% | $0 | center 61.52, market mean 61.82, lead 1d |
| +7¢ | KXHIGHTSFO-26DEC28-B57.5 | 57° to 58° | YES | 7¢ | 39% | 14% | $0 | center 57.62, market mean 55.7, lead 0d |
| +7¢ | KXHIGHTPHX-26DEC28-B76.5 | 76° to 77° | YES | 2¢ | 32% | 9% | $0 | center 74.08, market mean 74.3, lead 0d |
| +7¢ | KXHIGHTMIN-26DEC29-B34.5 | 34° to 35° | NO | 42¢ | 29% | 51% | $0 | center 34.76, market mean 34.12, lead 1d |
| +7¢ | KXHIGHTOKC-26DEC28-B53.5 | 53° to 54° | NO | 2¢ | 70% | 91% | $0 | center 53.64, market mean 53.54, lead 0d |
| +6¢ | KXAAAGASM-26DEC31-3.34 | Above 3.34 | YES | 5¢ | 34% | 12% | $0 |  |
| +6¢ | KXHIGHTBOS-26DEC29-B52.5 | 52° to 53° | YES | 8¢ | 38% | 14% | $0 | center 51.29, market mean 49.47, lead 1d |
| +6¢ | KXAAAGASW-27JAN04-3.3400 | Above 3.3400 | YES | 15¢ | 41% | 21% | $0 |  |
| +6¢ | KXHIGHLAX-26DEC29-B62.5 | 62° to 63° | NO | 48¢ | 27% | 46% | $0 | center 64.28, market mean 63.44, lead 1d |
| +6¢ | KXHIGHTDC-26DEC28-B48.5 | 48° to 49° | YES | 2¢ | 27% | 8% | $0 | center 46.45, market mean 46.55, lead 0d |
| +6¢ | KXHIGHTHOU-26DEC29-B59.5 | 59° to 60° | YES | 7¢ | 32% | 13% | $0 | center 61.52, market mean 61.82, lead 1d |
| +6¢ | KXHIGHLAX-26DEC28-B72.5 | 72° to 73° | YES | 8¢ | 35% | 14% | $0 | center 71.23, market mean 70.65, lead 0d |
