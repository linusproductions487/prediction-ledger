# Model vs. market

Scanned 2026-12-27 21:37 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXAAAGASM-26DEC31-3.32 | Above 3.32 | YES | 41¢ | 63% | 51% | $100 |  |
| +9¢ | KXAAAGASD-26DEC28-3.3300 | Above 3.3300 | NO | 2¢ | 80% | 89% | $100 |  |
| +8¢ | KXAAAGASM-26DEC31-3.36 | Above 3.36 | YES | 5¢ | 22% | 13% | $100 |  |
| +8¢ | KXHIGHTBOS-26DEC28-B50.5 | 50° to 51° | NO | 61¢ | 19% | 31% | $100 | center 53.6, market mean 50.12, lead 1d |
| +8¢ | KXAAAGASW-26DEC28-3.3300 | Above 3.3300 | NO | 3¢ | 80% | 89% | $100 |  |
| +6¢ | KXHIGHMIA-26DEC28-B69.5 | 69° to 70° | NO | 55¢ | 28% | 39% | $100 | center 70.08, market mean 70.43, lead 1d |
| +5¢ | KXHIGHNY-26DEC28-B48.5 | 48° to 49° | NO | 74¢ | 14% | 21% | $100 | center 48.93, market mean 47.62, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +17¢ | KXHIGHNY-26DEC27-B46.5 | 46° to 47° | NO | 3¢ | 27% | 80% | $0 | center 47.58, market mean 46.63, lead 0d |
| +15¢ | KXHIGHCHI-26DEC27-B44.5 | 44° to 45° | NO | 3¢ | 36% | 82% | $0 | center 45.84, market mean 44.57, lead 0d |
| +14¢ | KXHIGHLAX-26DEC27-B71.5 | 71° to 72° | NO | 14¢ | 27% | 72% | $0 | center 73.43, market mean 71.85, lead 0d |
| +13¢ | KXHIGHCHI-26DEC27-B46.5 | 46° to 47° | YES | 3¢ | 55% | 16% | $0 | center 45.84, market mean 44.57, lead 0d |
| +12¢ | KXHIGHTATL-26DEC27-T47 | 46° or below | NO | 2¢ | 47% | 86% | $0 | center 46.76, market mean 45.67, lead 0d |
| +12¢ | KXHIGHNY-26DEC27-B48.5 | 48° to 49° | YES | 3¢ | 27% | 15% | $0 | center 47.58, market mean 46.63, lead 0d |
| +12¢ | KXHIGHLAX-26DEC27-B75.5 | 75° to 76° | YES | 2¢ | 26% | 14% | $0 | center 73.43, market mean 71.85, lead 0d |
| +11¢ | KXHIGHPHIL-26DEC27-B48.5 | 48° to 49° | NO | 5¢ | 45% | 84% | $0 | center 48.2, market mean 48.54, lead 0d |
| +11¢ | KXHIGHTDAL-26DEC27-B57.5 | 57° to 58° | NO | 6¢ | 42% | 83% | $0 | center 58.69, market mean 57.55, lead 0d |
| +11¢ | KXHIGHTHOU-26DEC28-B64.5 | 64° to 65° | NO | 33¢ | 22% | 56% | $0 | center 62.69, market mean 63.94, lead 1d |
| +11¢ | KXHIGHTNOLA-26DEC27-B61.5 | 61° to 62° | NO | 2¢ | 54% | 87% | $0 | center 60.8, market mean 61.53, lead 0d |
| +11¢ | KXHIGHAUS-26DEC27-B63.5 | 63° to 64° | NO | 3¢ | 53% | 86% | $0 | center 63.56, market mean 63.53, lead 0d |
| +10¢ | KXHIGHTDAL-26DEC27-B59.5 | 59° to 60° | YES | 2¢ | 45% | 12% | $0 | center 58.69, market mean 57.55, lead 0d |
| +10¢ | KXHIGHDEN-26DEC27-B53.5 | 53° to 54° | NO | 3¢ | 54% | 87% | $0 | center 54.0, market mean 53.47, lead 0d |
| +10¢ | KXHIGHDEN-26DEC27-T54 | 55° or above | YES | 4¢ | 46% | 14% | $0 | center 54.0, market mean 53.47, lead 0d |
| +10¢ | KXHIGHAUS-26DEC27-B65.5 | 65° to 66° | YES | 2¢ | 23% | 12% | $0 | center 63.56, market mean 63.53, lead 0d |
| +10¢ | KXAAAGASD-26DEC28-3.3350 | Above 3.3350 | YES | 18¢ | 62% | 28% | $0 |  |
| +9¢ | KXHIGHAUS-26DEC28-B66.5 | 66° to 67° | NO | 34¢ | 27% | 57% | $0 | center 65.01, market mean 66.09, lead 1d |
| +9¢ | KXHIGHTSATX-26DEC27-B64.5 | 64° to 65° | NO | 2¢ | 59% | 89% | $0 | center 64.9, market mean 64.55, lead 0d |
| +9¢ | KXAAAGASD-26DEC28-3.3400 | Above 3.3400 | YES | 2¢ | 40% | 11% | $0 |  |
| +9¢ | KXAAAGASW-26DEC28-3.3400 | Above 3.3400 | YES | 2¢ | 40% | 11% | $0 |  |
| +9¢ | KXHIGHTDAL-26DEC28-B62.5 | 62° to 63° | NO | 38¢ | 24% | 53% | $0 | center 60.69, market mean 61.8, lead 1d |
| +9¢ | KXHIGHTPHX-26DEC27-B69.5 | 69° to 70° | NO | 45¢ | 34% | 46% | $0 | center 69.8, market mean 70.31, lead 0d |
| +8¢ | KXHIGHAUS-26DEC27-B61.5 | 61° to 62° | YES | 2¢ | 19% | 10% | $0 | center 63.56, market mean 63.53, lead 0d |
| +8¢ | KXHIGHTOKC-26DEC28-B53.5 | 53° to 54° | NO | 30¢ | 35% | 62% | $0 | center 53.38, market mean 53.72, lead 1d |
| +8¢ | KXHIGHTOKC-26DEC27-B54.5 | 54° to 55° | NO | 3¢ | 62% | 89% | $0 | center 54.0, market mean 54.54, lead 0d |
| +8¢ | KXHIGHTSATX-26DEC28-B66.5 | 66° to 67° | NO | 37¢ | 28% | 55% | $0 | center 65.86, market mean 66.17, lead 1d |
| +8¢ | KXHIGHTHOU-26DEC27-B63.5 | 63° to 64° | NO | 32¢ | 49% | 60% | $0 | center 64.4, market mean 64.1, lead 0d |
| +8¢ | KXHIGHTSEA-26DEC27-B51.5 | 51° to 52° | NO | 35¢ | 32% | 57% | $0 | center 49.81, market mean 51.08, lead 0d |
| +8¢ | KXHIGHTPHX-26DEC28-B72.5 | 72° to 73° | NO | 47¢ | 21% | 45% | $0 | center 73.16, market mean 73.16, lead 1d |
| +7¢ | KXHIGHPHIL-26DEC28-B47.5 | 47° to 48° | NO | 53¢ | 16% | 40% | $0 | center 48.71, market mean 47.84, lead 1d |
| +7¢ | KXHIGHTNOLA-26DEC28-B55.5 | 55° to 56° | NO | 45¢ | 23% | 48% | $0 | center 55.27, market mean 55.8, lead 1d |
| +6¢ | KXHIGHTSEA-26DEC28-T53 | 54° or above | NO | 49¢ | 24% | 45% | $0 | center 49.61, market mean 53.06, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC27-B60.5 | 60° to 61° | YES | 2¢ | 15% | 8% | $0 | center 57.67, market mean 55.95, lead 0d |
| +6¢ | KXHIGHTSATX-26DEC27-B66.5 | 66° to 67° | YES | 2¢ | 28% | 8% | $0 | center 64.9, market mean 64.55, lead 0d |
| +6¢ | KXHIGHMIA-26DEC28-T69 | 68° or below | YES | 5¢ | 31% | 11% | $0 | center 70.08, market mean 70.43, lead 1d |
| +6¢ | KXHIGHTMIN-26DEC28-B34.5 | 34° to 35° | YES | 5¢ | 30% | 11% | $0 | center 35.82, market mean 37.35, lead 1d |
| +6¢ | KXHIGHTATL-26DEC27-B47.5 | 47° to 48° | YES | 2¢ | 27% | 8% | $0 | center 46.76, market mean 45.67, lead 0d |
| +6¢ | KXHIGHTSFO-26DEC27-B58.5 | 58° to 59° | YES | 11¢ | 36% | 17% | $0 | center 57.67, market mean 55.95, lead 0d |
| +6¢ | KXHIGHTSEA-26DEC27-B49.5 | 49° to 50° | YES | 30¢ | 43% | 36% | $0 | center 49.81, market mean 51.08, lead 0d |
