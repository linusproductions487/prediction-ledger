# Model vs. market

Scanned 2026-12-28 16:30 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +16¢ | KXAAAGASD-26DEC29-3.3300 | Above 3.3300 | YES | 31¢ | 59% | 47% | $100 |  |
| +10¢ | KXAAAGASW-27JAN04-3.3000 | Above 3.3000 | NO | 12¢ | 67% | 78% | $100 |  |
| +9¢ | KXAAAGASD-26DEC29-3.3350 | Above 3.3350 | YES | 18¢ | 38% | 27% | $100 |  |
| +9¢ | KXAAAGASW-27JAN04-3.3200 | Above 3.3200 | NO | 28¢ | 54% | 63% | $100 |  |
| +8¢ | KXAAAGASM-26DEC31-3.34 | Above 3.34 | YES | 19¢ | 34% | 27% | $100 |  |
| +7¢ | KXAAAGASD-26DEC29-3.3400 | Above 3.3400 | YES | 3¢ | 19% | 10% | $100 |  |
| +7¢ | KXAAAGASW-27JAN04-3.2800 | Above 3.2800 | NO | 8¢ | 78% | 85% | $100 |  |
| +6¢ | KXHIGHTATL-26DEC29-B49.5 | 49° to 50° | NO | 58¢ | 25% | 36% | $100 | center 47.97, market mean 49.02, lead 1d |
| +5¢ | KXHIGHTATL-26DEC29-T47 | 46° or below | YES | 13¢ | 30% | 18% | $100 | center 47.97, market mean 49.02, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +14¢ | KXHIGHTNOLA-26DEC28-B55.5 | 55° to 56° | NO | 26¢ | 15% | 60% | $0 | center 55.41, market mean 55.77, lead 0d |
| +12¢ | KXHIGHTSEA-26DEC28-T53 | 54° or above | NO | 19¢ | 25% | 69% | $0 | center 50.18, market mean 54.04, lead 0d |
| +11¢ | KXHIGHTBOS-26DEC29-T50 | 49° or below | NO | 34¢ | 20% | 55% | $0 | center 51.34, market mean 49.61, lead 1d |
| +10¢ | KXHIGHTHOU-26DEC28-B64.5 | 64° to 65° | NO | 23¢ | 27% | 67% | $0 | center 63.67, market mean 64.12, lead 0d |
| +10¢ | KXHIGHTPHX-26DEC28-T72 | 71° or below | YES | 3¢ | 24% | 13% | $0 | center 74.03, market mean 73.73, lead 0d |
| +10¢ | KXHIGHTPHX-26DEC28-B72.5 | 72° to 73° | NO | 61¢ | 18% | 29% | $0 | center 74.03, market mean 73.73, lead 0d |
| +10¢ | KXHIGHTLV-26DEC28-B55.5 | 55° to 56° | NO | 42¢ | 38% | 48% | $0 | center 55.34, market mean 55.91, lead 0d |
| +10¢ | KXHIGHDEN-26DEC28-B45.5 | 45° to 46° | YES | 5¢ | 25% | 15% | $0 | center 47.34, market mean 48.5, lead 0d |
| +10¢ | KXHIGHTSATX-26DEC28-B66.5 | 66° to 67° | NO | 27¢ | 30% | 63% | $0 | center 66.33, market mean 66.03, lead 0d |
| +10¢ | KXHIGHMIA-26DEC28-B69.5 | 69° to 70° | NO | 32¢ | 24% | 58% | $0 | center 69.28, market mean 69.62, lead 0d |
| +9¢ | KXHIGHTMIN-26DEC28-B38.5 | 38° to 39° | NO | 62¢ | 17% | 29% | $0 | center 35.81, market mean 37.26, lead 0d |
| +9¢ | KXHIGHTNOLA-26DEC28-T55 | 54° or below | YES | 11¢ | 52% | 20% | $0 | center 55.41, market mean 55.77, lead 0d |
| +9¢ | KXHIGHDEN-26DEC28-B49.5 | 49° to 50° | NO | 57¢ | 24% | 34% | $0 | center 47.34, market mean 48.5, lead 0d |
| +9¢ | KXHIGHTBOS-26DEC28-T50 | 49° or below | NO | 69¢ | 12% | 22% | $0 | center 52.39, market mean 50.33, lead 0d |
| +9¢ | KXHIGHTDAL-26DEC28-B62.5 | 62° to 63° | NO | 59¢ | 21% | 32% | $0 | center 60.27, market mean 61.39, lead 0d |
| +9¢ | KXHIGHTPHX-26DEC28-B76.5 | 76° to 77° | YES | 3¢ | 21% | 12% | $0 | center 74.03, market mean 73.73, lead 0d |
| +9¢ | KXHIGHCHI-26DEC28-B43.5 | 43° to 44° | NO | 33¢ | 29% | 58% | $0 | center 41.94, market mean 42.93, lead 0d |
| +9¢ | KXHIGHTMIN-26DEC28-B36.5 | 36° to 37° | NO | 45¢ | 35% | 46% | $0 | center 35.81, market mean 37.26, lead 0d |
| +9¢ | KXHIGHTOKC-26DEC28-B53.5 | 53° to 54° | NO | 24¢ | 37% | 67% | $0 | center 52.99, market mean 53.54, lead 0d |
| +8¢ | KXHIGHNY-26DEC28-B48.5 | 48° to 49° | NO | 72¢ | 11% | 20% | $0 | center 48.73, market mean 47.29, lead 0d |
| +8¢ | KXHIGHTBOS-26DEC28-B50.5 | 50° to 51° | NO | 56¢ | 25% | 36% | $0 | center 52.39, market mean 50.33, lead 0d |
| +8¢ | KXHIGHAUS-26DEC28-B66.5 | 66° to 67° | NO | 29¢ | 37% | 63% | $0 | center 66.0, market mean 66.48, lead 0d |
| +8¢ | KXHIGHTSATX-26DEC28-B68.5 | 68° to 69° | YES | 4¢ | 20% | 12% | $0 | center 66.33, market mean 66.03, lead 0d |
| +8¢ | KXHIGHTPHX-26DEC28-B74.5 | 74° to 75° | NO | 44¢ | 22% | 48% | $0 | center 74.03, market mean 73.73, lead 0d |
| +8¢ | KXHIGHTHOU-26DEC28-B62.5 | 62° to 63° | YES | 18¢ | 34% | 26% | $0 | center 63.67, market mean 64.12, lead 0d |
| +8¢ | KXHIGHTOKC-26DEC28-B51.5 | 51° to 52° | YES | 13¢ | 30% | 21% | $0 | center 52.99, market mean 53.54, lead 0d |
| +7¢ | KXHIGHLAX-26DEC28-B70.5 | 70° to 71° | NO | 51¢ | 34% | 42% | $0 | center 70.88, market mean 70.86, lead 0d |
| +7¢ | KXHIGHNY-26DEC28-T48 | 47° or below | NO | 33¢ | 52% | 60% | $0 | center 48.73, market mean 47.29, lead 0d |
| +7¢ | KXHIGHTSATX-26DEC29-B61.5 | 61° to 62° | NO | 39¢ | 29% | 54% | $0 | center 60.93, market mean 61.76, lead 1d |
| +7¢ | KXHIGHTHOU-26DEC28-B60.5 | 60° to 61° | YES | 2¢ | 16% | 9% | $0 | center 63.67, market mean 64.12, lead 0d |
| +6¢ | KXHIGHTATL-26DEC28-B50.5 | 50° to 51° | NO | 53¢ | 33% | 41% | $0 | center 49.17, market mean 49.67, lead 0d |
| +6¢ | KXHIGHTDC-26DEC28-B48.5 | 48° to 49° | YES | 8¢ | 22% | 14% | $0 | center 46.6, market mean 45.88, lead 0d |
| +6¢ | KXHIGHMIA-26DEC28-T69 | 68° or below | YES | 15¢ | 43% | 21% | $0 | center 69.28, market mean 69.62, lead 0d |
| +6¢ | KXHIGHTHOU-26DEC28-B66.5 | 66° to 67° | YES | 2¢ | 15% | 8% | $0 | center 63.67, market mean 64.12, lead 0d |
| +6¢ | KXHIGHTPHX-26DEC29-B67.5 | 67° to 68° | NO | 42¢ | 32% | 52% | $0 | center 66.93, market mean 67.75, lead 1d |
| +6¢ | KXHIGHTDAL-26DEC28-B58.5 | 58° to 59° | YES | 2¢ | 28% | 8% | $0 | center 60.27, market mean 61.39, lead 0d |
| +5¢ | KXHIGHTLV-26DEC28-B53.5 | 53° to 54° | YES | 14¢ | 26% | 19% | $0 | center 55.34, market mean 55.91, lead 0d |
| +5¢ | KXHIGHTDAL-26DEC28-B60.5 | 60° to 61° | NO | 50¢ | 38% | 45% | $0 | center 60.27, market mean 61.39, lead 0d |
| +5¢ | KXHIGHAUS-26DEC28-B64.5 | 64° to 65° | YES | 17¢ | 29% | 22% | $0 | center 66.0, market mean 66.48, lead 0d |
| +5¢ | KXAAAGASW-27JAN04-3.2600 | Above 3.2600 | NO | 3¢ | 86% | 92% | $100 |  |
