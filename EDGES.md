# Model vs. market

Scanned 2026-12-31 21:37 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +9¢ | KXHIGHTATL-27JAN01-B58.5 | 58° to 59° | NO | 56¢ | 23% | 35% | $100 | center 56.3, market mean 57.54, lead 1d |
| +9¢ | KXAAAGASD-27JAN01-3.3350 | Above $3.3350 | YES | 42¢ | 61% | 51% | $100 |  |
| +8¢ | KXHIGHTDAL-27JAN01-B75.5 | 75° to 76° | NO | 54¢ | 28% | 38% | $100 | center 74.38, market mean 75.38, lead 1d |
| +8¢ | KXAAAGASD-27JAN01-3.3300 | Above $3.3300 | NO | 3¢ | 80% | 89% | $100 |  |
| +7¢ | KXAAAGASM-27JAN31-3.60 | Above $3.60 | NO | 80¢ | 5% | 13% | $100 |  |
| +6¢ | KXAAAGASM-27JAN31-3.50 | Above $3.50 | NO | 70¢ | 16% | 24% | $100 |  |
| +6¢ | KXAAAGASW-27JAN04-3.3700 | Above 3.3700 | YES | 4¢ | 17% | 10% | $100 |  |
| +6¢ | KXAAAGASW-27JAN04-3.3600 | Above 3.3600 | YES | 13¢ | 26% | 19% | $100 |  |
| +6¢ | KXAAAGASM-27JAN31-3.40 | Above $3.40 | NO | 52¢ | 35% | 42% | $100 |  |
| +6¢ | KXHIGHAUS-27JAN01-B78.5 | 78° to 79° | NO | 63¢ | 20% | 31% | $100 | center 79.66, market mean 78.36, lead 1d |
| +6¢ | KXHIGHTLV-27JAN01-B61.5 | 61° to 62° | NO | 67¢ | 19% | 27% | $100 | center 59.31, market mean 60.96, lead 1d |
| +5¢ | KXHIGHTHOU-27JAN01-B78.5 | 78° to 79° | NO | 58¢ | 26% | 37% | $100 | center 76.51, market mean 77.77, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +15¢ | KXHIGHTHOU-26DEC31-B73.5 | 73° to 74° | NO | 2¢ | 35% | 83% | $0 | center 72.96, market mean 73.54, lead 0d |
| +15¢ | KXHIGHTMIN-26DEC31-T36 | 35° or below | NO | 16¢ | 14% | 69% | $0 | center 36.92, market mean 34.88, lead 0d |
| +15¢ | KXHIGHTLV-26DEC31-B64.5 | 64° to 65° | NO | 5¢ | 30% | 80% | $0 | center 62.96, market mean 64.42, lead 0d |
| +15¢ | KXHIGHTSFO-26DEC31-B58.5 | 58° to 59° | NO | 5¢ | 33% | 80% | $0 | center 56.1, market mean 58.51, lead 0d |
| +15¢ | KXHIGHTMIN-27JAN01-T36 | 35° or below | NO | 21¢ | 19% | 64% | $0 | center 37.47, market mean 35.14, lead 1d |
| +13¢ | KXHIGHTSATX-26DEC31-B73.5 | 73° to 74° | NO | 4¢ | 41% | 83% | $0 | center 73.4, market mean 73.54, lead 0d |
| +13¢ | KXHIGHAUS-26DEC31-B73.5 | 73° to 74° | NO | 6¢ | 39% | 81% | $0 | center 73.66, market mean 73.67, lead 0d |
| +13¢ | KXHIGHLAX-26DEC31-B64.5 | 64° to 65° | NO | 2¢ | 46% | 85% | $0 | center 64.66, market mean 64.59, lead 0d |
| +11¢ | KXHIGHTSEA-26DEC31-B48.5 | 48° to 49° | NO | 4¢ | 48% | 85% | $0 | center 47.48, market mean 48.49, lead 0d |
| +11¢ | KXHIGHNY-26DEC31-B46.5 | 46° to 47° | NO | 4¢ | 49% | 85% | $0 | center 46.0, market mean 46.49, lead 0d |
| +10¢ | KXHIGHNY-26DEC31-B48.5 | 48° to 49° | YES | 2¢ | 22% | 12% | $0 | center 46.0, market mean 46.49, lead 0d |
| +9¢ | KXHIGHTDAL-26DEC31-T68 | 67° or below | NO | 15¢ | 41% | 76% | $0 | center 67.48, market mean 66.89, lead 0d |
| +9¢ | KXHIGHTDC-27JAN01-B49.5 | 49° to 50° | NO | 24¢ | 35% | 67% | $0 | center 49.48, market mean 49.47, lead 1d |
| +9¢ | KXAAAGASD-27JAN01-3.3400 | Above $3.3400 | YES | 3¢ | 39% | 12% | $0 |  |
| +8¢ | KXHIGHTSEA-26DEC31-B50.5 | 50° to 51° | YES | 2¢ | 19% | 10% | $0 | center 47.48, market mean 48.49, lead 0d |
| +8¢ | KXHIGHTPHX-27JAN01-B76.5 | 76° to 77° | NO | 33¢ | 26% | 59% | $0 | center 75.29, market mean 76.66, lead 1d |
| +8¢ | KXHIGHDEN-26DEC31-B61.5 | 61° to 62° | NO | 25¢ | 35% | 67% | $0 | center 60.8, market mean 61.03, lead 0d |
| +7¢ | KXAAAGASW-27JAN04-3.3200 | Above 3.3200 | NO | 2¢ | 68% | 91% | $0 |  |
| +6¢ | KXHIGHNY-27JAN01-B44.5 | 44° to 45° | NO | 34¢ | 37% | 59% | $0 | center 44.55, market mean 44.78, lead 1d |
| +6¢ | KXHIGHTOKC-27JAN01-T65 | 64° or below | NO | 53¢ | 20% | 41% | $0 | center 67.4, market mean 65.32, lead 1d |
| +6¢ | KXHIGHTMIN-27JAN01-B38.5 | 38° to 39° | YES | 5¢ | 32% | 11% | $0 | center 37.47, market mean 35.14, lead 1d |
| +6¢ | KXHIGHMIA-27JAN01-B74.5 | 74° to 75° | NO | 38¢ | 34% | 56% | $0 | center 73.6, market mean 74.67, lead 1d |
| +6¢ | KXHIGHLAX-27JAN01-B63.5 | 63° to 64° | NO | 40¢ | 30% | 54% | $0 | center 63.41, market mean 63.73, lead 1d |
| +6¢ | KXAAAGASW-27JAN04-3.3300 | Above 3.3300 | NO | 14¢ | 58% | 80% | $0 |  |
| +6¢ | KXHIGHAUS-26DEC31-B75.5 | 75° to 76° | YES | 6¢ | 33% | 12% | $0 | center 73.66, market mean 73.67, lead 0d |
| +6¢ | KXHIGHPHIL-27JAN01-B47.5 | 47° to 48° | NO | 36¢ | 39% | 58% | $0 | center 47.48, market mean 47.16, lead 1d |
| +5¢ | KXHIGHTMIN-26DEC31-B36.5 | 36° to 37° | YES | 15¢ | 44% | 20% | $0 | center 36.92, market mean 34.88, lead 0d |
| +4¢ | KXAAAGASW-27JAN04-3.3400 | Above 3.3400 | NO | 43¢ | 46% | 53% | $100 |  |
| +4¢ | KXHIGHCHI-27JAN01-B45.5 | 45° to 46° | NO | 60¢ | 28% | 36% | $100 | center 44.22, market mean 44.62, lead 1d |
| +4¢ | KXHIGHAUS-27JAN01-B76.5 | 76° to 77° | NO | 76¢ | 14% | 20% | $100 | center 79.66, market mean 78.36, lead 1d |
| +4¢ | KXHIGHMIA-27JAN01-B72.5 | 72° to 73° | YES | 18¢ | 30% | 22% | $100 | center 73.6, market mean 74.67, lead 1d |
| +3¢ | KXHIGHDEN-27JAN01-B61.5 | 61° to 62° | NO | 74¢ | 14% | 23% | $100 | center 60.2, market mean 60.99, lead 1d |
| +3¢ | KXHIGHNY-27JAN01-B42.5 | 42° to 43° | YES | 15¢ | 25% | 18% | $100 | center 44.55, market mean 44.78, lead 1d |
| +2¢ | KXHIGHDEN-27JAN01-B63.5 | 63° to 64° | NO | 78¢ | 13% | 20% | $100 | center 60.2, market mean 60.99, lead 1d |
| +2¢ | KXHIGHPHIL-27JAN01-B49.5 | 49° to 50° | YES | 14¢ | 24% | 16% | $100 | center 47.48, market mean 47.16, lead 1d |
| +2¢ | KXHIGHDEN-27JAN01-B59.5 | 59° to 60° | NO | 78¢ | 13% | 20% | $100 | center 60.2, market mean 60.99, lead 1d |
| +2¢ | KXHIGHTMIN-27JAN01-B36.5 | 36° to 37° | YES | 23¢ | 31% | 25% | $100 | center 37.47, market mean 35.14, lead 1d |
| +2¢ | KXHIGHDEN-27JAN01-T57 | 56° or below | YES | 14¢ | 25% | 15% | $100 | center 60.2, market mean 60.99, lead 1d |
| +2¢ | KXHIGHTSATX-27JAN01-B77.5 | 77° to 78° | NO | 64¢ | 26% | 35% | $100 | center 77.85, market mean 77.81, lead 1d |
| +1¢ | KXHIGHLAX-27JAN01-T61 | 60° or below | YES | 6¢ | 13% | 7% | $100 | center 63.41, market mean 63.73, lead 1d |
