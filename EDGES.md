# Model vs. market

Scanned 2026-12-27 22:09 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXAAAGASM-26DEC31-3.32 | Above 3.32 | YES | 40¢ | 63% | 51% | $100 |  |
| +9¢ | KXAAAGASD-26DEC28-3.3300 | Above 3.3300 | NO | 2¢ | 80% | 89% | $100 |  |
| +8¢ | KXAAAGASM-26DEC31-3.36 | Above 3.36 | YES | 5¢ | 22% | 13% | $100 |  |
| +8¢ | KXAAAGASW-26DEC28-3.3300 | Above 3.3300 | NO | 3¢ | 80% | 89% | $100 |  |
| +7¢ | KXHIGHTBOS-26DEC28-B50.5 | 50° to 51° | NO | 62¢ | 19% | 31% | $100 | center 53.6, market mean 50.13, lead 1d |
| +7¢ | KXHIGHTLV-26DEC28-T53 | 52° or below | YES | 7¢ | 26% | 14% | $100 | center 54.25, market mean 54.97, lead 1d |
| +6¢ | KXHIGHMIA-26DEC28-B69.5 | 69° to 70° | NO | 55¢ | 27% | 39% | $100 | center 69.98, market mean 70.43, lead 1d |
| +6¢ | KXHIGHTDC-26DEC28-B44.5 | 44° to 45° | NO | 59¢ | 25% | 35% | $100 | center 45.85, market mean 45.48, lead 1d |
| +5¢ | KXHIGHNY-26DEC28-B48.5 | 48° to 49° | NO | 74¢ | 14% | 21% | $100 | center 48.93, market mean 47.58, lead 1d |
| +5¢ | KXHIGHTHOU-26DEC28-B60.5 | 60° to 61° | YES | 9¢ | 26% | 14% | $100 | center 62.69, market mean 63.94, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +17¢ | KXHIGHLAX-26DEC27-B71.5 | 71° to 72° | NO | 2¢ | 27% | 81% | $0 | center 73.43, market mean 71.61, lead 0d |
| +15¢ | KXHIGHCHI-26DEC27-B44.5 | 44° to 45° | NO | 2¢ | 36% | 83% | $0 | center 45.84, market mean 44.53, lead 0d |
| +15¢ | KXHIGHNY-26DEC27-B46.5 | 46° to 47° | NO | 3¢ | 37% | 82% | $0 | center 47.58, market mean 46.63, lead 0d |
| +13¢ | KXHIGHTATL-26DEC27-T47 | 46° or below | NO | 2¢ | 44% | 85% | $0 | center 46.76, market mean 45.67, lead 0d |
| +12¢ | KXHIGHTSEA-26DEC27-B51.5 | 51° to 52° | NO | 12¢ | 33% | 76% | $0 | center 49.81, market mean 51.67, lead 0d |
| +11¢ | KXHIGHTHOU-26DEC28-B64.5 | 64° to 65° | NO | 33¢ | 22% | 56% | $0 | center 62.69, market mean 63.94, lead 1d |
| +11¢ | KXHIGHAUS-26DEC27-B63.5 | 63° to 64° | NO | 2¢ | 53% | 87% | $0 | center 63.56, market mean 63.55, lead 0d |
| +11¢ | KXAAAGASD-26DEC28-3.3350 | Above 3.3350 | YES | 17¢ | 62% | 28% | $0 |  |
| +11¢ | KXHIGHTNOLA-26DEC27-B61.5 | 61° to 62° | NO | 2¢ | 54% | 87% | $0 | center 60.8, market mean 61.53, lead 0d |
| +10¢ | KXHIGHAUS-26DEC27-B65.5 | 65° to 66° | YES | 2¢ | 23% | 12% | $0 | center 63.56, market mean 63.55, lead 0d |
| +10¢ | KXHIGHTLV-26DEC27-B59.5 | 59° to 60° | NO | 15¢ | 40% | 75% | $0 | center 58.4, market mean 59.27, lead 0d |
| +9¢ | KXHIGHTATL-26DEC27-B47.5 | 47° to 48° | YES | 2¢ | 41% | 11% | $0 | center 46.76, market mean 45.67, lead 0d |
| +9¢ | KXHIGHAUS-26DEC28-B66.5 | 66° to 67° | NO | 34¢ | 28% | 57% | $0 | center 65.06, market mean 66.15, lead 1d |
| +9¢ | KXAAAGASD-26DEC28-3.3400 | Above 3.3400 | YES | 2¢ | 40% | 11% | $0 |  |
| +9¢ | KXHIGHLAX-26DEC27-B73.5 | 73° to 74° | YES | 2¢ | 40% | 11% | $0 | center 73.43, market mean 71.61, lead 0d |
| +9¢ | KXHIGHTNOLA-26DEC28-B55.5 | 55° to 56° | NO | 40¢ | 23% | 51% | $0 | center 55.27, market mean 55.74, lead 1d |
| +9¢ | KXHIGHTSATX-26DEC27-B64.5 | 64° to 65° | NO | 4¢ | 57% | 87% | $0 | center 64.9, market mean 64.55, lead 0d |
| +8¢ | KXHIGHNY-26DEC27-B48.5 | 48° to 49° | YES | 3¢ | 38% | 11% | $0 | center 47.58, market mean 46.63, lead 0d |
| +8¢ | KXHIGHTOKC-26DEC28-B53.5 | 53° to 54° | NO | 28¢ | 35% | 64% | $0 | center 53.38, market mean 53.68, lead 1d |
| +8¢ | KXHIGHTSATX-26DEC28-B66.5 | 66° to 67° | NO | 37¢ | 28% | 55% | $0 | center 65.86, market mean 66.22, lead 1d |
| +8¢ | KXHIGHTPHX-26DEC28-B72.5 | 72° to 73° | NO | 46¢ | 21% | 46% | $0 | center 73.36, market mean 73.16, lead 1d |
| +7¢ | KXHIGHTDAL-26DEC28-B62.5 | 62° to 63° | NO | 39¢ | 24% | 54% | $0 | center 60.64, market mean 61.83, lead 1d |
| +7¢ | KXHIGHTSEA-26DEC28-T53 | 54° or above | NO | 42¢ | 24% | 51% | $0 | center 49.61, market mean 53.19, lead 1d |
| +7¢ | KXHIGHTSFO-26DEC27-B56.5 | 56° to 57° | NO | 50¢ | 33% | 43% | $0 | center 57.67, market mean 55.89, lead 0d |
| +7¢ | KXHIGHTSFO-26DEC27-B58.5 | 58° to 59° | YES | 8¢ | 38% | 15% | $0 | center 57.67, market mean 55.89, lead 0d |
| +6¢ | KXHIGHMIA-26DEC28-T69 | 68° or below | YES | 5¢ | 32% | 11% | $0 | center 69.98, market mean 70.43, lead 1d |
| +6¢ | KXHIGHTPHX-26DEC27-B69.5 | 69° to 70° | YES | 20¢ | 34% | 27% | $0 | center 69.8, market mean 71.1, lead 0d |
| +6¢ | KXHIGHTSATX-26DEC27-B66.5 | 66° to 67° | YES | 2¢ | 29% | 8% | $0 | center 64.9, market mean 64.55, lead 0d |
| +6¢ | KXHIGHTPHX-26DEC27-B71.5 | 71° to 72° | NO | 23¢ | 42% | 71% | $0 | center 69.8, market mean 71.1, lead 0d |
| +6¢ | KXHIGHTNOLA-26DEC28-T55 | 54° or below | YES | 19¢ | 45% | 25% | $0 | center 55.27, market mean 55.74, lead 1d |
| +6¢ | KXHIGHTMIN-26DEC28-B34.5 | 34° to 35° | YES | 5¢ | 30% | 11% | $0 | center 35.82, market mean 37.37, lead 1d |
| +6¢ | KXHIGHTBOS-26DEC28-T50 | 49° or below | NO | 62¢ | 10% | 32% | $0 | center 53.6, market mean 50.13, lead 1d |
| +6¢ | KXAAAGASM-26DEC31-3.34 | Above 3.34 | YES | 15¢ | 41% | 21% | $0 |  |
| +4¢ | KXHIGHPHIL-26DEC28-T47 | 46° or below | YES | 23¢ | 38% | 27% | $100 | center 48.71, market mean 47.88, lead 1d |
| +4¢ | KXHIGHPHIL-26DEC28-B49.5 | 49° to 50° | NO | 75¢ | 12% | 20% | $100 | center 48.71, market mean 47.88, lead 1d |
| +4¢ | KXHIGHMIA-26DEC28-B71.5 | 71° to 72° | NO | 65¢ | 21% | 31% | $100 | center 69.98, market mean 70.43, lead 1d |
| +4¢ | KXHIGHLAX-26DEC28-B72.5 | 72° to 73° | NO | 57¢ | 30% | 39% | $100 | center 71.23, market mean 71.45, lead 1d |
| +4¢ | KXHIGHAUS-26DEC28-B62.5 | 62° to 63° | YES | 6¢ | 19% | 10% | $100 | center 65.06, market mean 66.15, lead 1d |
| +4¢ | KXHIGHTPHX-26DEC28-T72 | 71° or below | YES | 15¢ | 29% | 19% | $100 | center 73.36, market mean 73.16, lead 1d |
| +4¢ | KXHIGHNY-26DEC28-T48 | 47° or below | NO | 43¢ | 45% | 53% | $100 | center 48.93, market mean 47.58, lead 1d |
