# Model vs. market

Scanned 2026-12-31 23:29 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +8¢ | KXAAAGASD-27JAN01-3.3300 | Above $3.3300 | NO | 3¢ | 80% | 89% | $100 |  |
| +6¢ | KXAAAGASM-27JAN31-3.50 | Above $3.50 | NO | 70¢ | 16% | 24% | $100 |  |
| +6¢ | KXAAAGASM-27JAN31-3.60 | Above $3.60 | NO | 81¢ | 5% | 13% | $100 |  |
| +6¢ | KXAAAGASW-27JAN04-3.3600 | Above 3.3600 | YES | 13¢ | 26% | 19% | $100 |  |
| +6¢ | KXHIGHMIA-27JAN01-B72.5 | 72° to 73° | YES | 14¢ | 30% | 20% | $100 | center 73.6, market mean 74.76, lead 1d |
| +6¢ | KXAAAGASM-27JAN31-3.40 | Above $3.40 | NO | 52¢ | 35% | 42% | $100 |  |
| +5¢ | KXAAAGASW-27JAN04-3.3700 | Above 3.3700 | YES | 5¢ | 17% | 10% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +15¢ | KXHIGHTMIN-27JAN01-T36 | 35° or below | NO | 18¢ | 14% | 67% | $0 | center 37.97, market mean 35.03, lead 1d |
| +12¢ | KXHIGHTSEA-26DEC31-B48.5 | 48° to 49° | NO | 2¢ | 49% | 86% | $0 | center 48.2, market mean 48.47, lead 0d |
| +9¢ | KXAAAGASD-27JAN01-3.3400 | Above $3.3400 | YES | 3¢ | 39% | 12% | $0 |  |
| +8¢ | KXHIGHTPHX-27JAN01-B76.5 | 76° to 77° | NO | 35¢ | 29% | 57% | $0 | center 75.29, market mean 76.65, lead 1d |
| +8¢ | KXHIGHLAX-26DEC31-B66.5 | 66° to 67° | YES | 2¢ | 36% | 10% | $0 | center 64.9, market mean 64.61, lead 0d |
| +8¢ | KXHIGHTDC-27JAN01-B49.5 | 49° to 50° | NO | 27¢ | 35% | 65% | $0 | center 49.53, market mean 49.31, lead 1d |
| +8¢ | KXHIGHLAX-27JAN01-B63.5 | 63° to 64° | NO | 36¢ | 32% | 56% | $0 | center 63.41, market mean 63.76, lead 1d |
| +7¢ | KXHIGHMIA-27JAN01-B74.5 | 74° to 75° | NO | 35¢ | 35% | 58% | $0 | center 73.6, market mean 74.76, lead 1d |
| +7¢ | KXAAAGASW-27JAN04-3.3200 | Above 3.3200 | NO | 2¢ | 68% | 91% | $0 |  |
| +7¢ | KXHIGHTMIN-27JAN01-B38.5 | 38° to 39° | YES | 5¢ | 34% | 12% | $0 | center 37.97, market mean 35.03, lead 1d |
| +6¢ | KXHIGHPHIL-27JAN01-B47.5 | 47° to 48° | NO | 33¢ | 39% | 61% | $0 | center 47.48, market mean 47.16, lead 1d |
| +6¢ | KXAAAGASW-27JAN04-3.3300 | Above 3.3300 | NO | 15¢ | 58% | 79% | $0 |  |
| +6¢ | KXHIGHAUS-27JAN01-B78.5 | 78° to 79° | NO | 55¢ | 20% | 39% | $0 | center 79.66, market mean 78.43, lead 1d |
| +5¢ | KXHIGHNY-27JAN01-B44.5 | 44° to 45° | NO | 41¢ | 35% | 54% | $0 | center 44.55, market mean 44.51, lead 1d |
| +4¢ | KXHIGHTOKC-27JAN01-T65 | 64° or below | NO | 64¢ | 20% | 32% | $100 | center 67.4, market mean 65.42, lead 1d |
| +4¢ | KXHIGHPHIL-27JAN01-B49.5 | 49° to 50° | YES | 12¢ | 24% | 16% | $100 | center 47.48, market mean 47.16, lead 1d |
| +4¢ | KXHIGHDEN-27JAN01-B61.5 | 61° to 62° | NO | 76¢ | 14% | 21% | $100 | center 60.2, market mean 61.54, lead 1d |
| +3¢ | KXAAAGASD-27JAN01-3.3350 | Above $3.3350 | YES | 49¢ | 61% | 52% | $100 |  |
| +3¢ | KXHIGHCHI-27JAN01-B45.5 | 45° to 46° | NO | 61¢ | 29% | 36% | $100 | center 44.22, market mean 44.53, lead 1d |
| +3¢ | KXHIGHTHOU-27JAN01-B78.5 | 78° to 79° | NO | 60¢ | 25% | 37% | $100 | center 76.51, market mean 77.77, lead 1d |
| +3¢ | KXHIGHTLV-27JAN01-B61.5 | 61° to 62° | NO | 68¢ | 20% | 29% | $100 | center 59.31, market mean 61.02, lead 1d |
| +2¢ | KXHIGHAUS-27JAN01-B82.5 | 82° to 83° | YES | 7¢ | 17% | 9% | $100 | center 79.66, market mean 78.43, lead 1d |
| +2¢ | KXHIGHDEN-27JAN01-T57 | 56° or below | YES | 13¢ | 26% | 15% | $100 | center 60.2, market mean 61.54, lead 1d |
| +1¢ | KXHIGHTDAL-27JAN01-T73 | 72° or below | YES | 13¢ | 22% | 14% | $100 | center 74.38, market mean 75.33, lead 1d |
| +1¢ | KXHIGHTATL-27JAN01-B54.5 | 54° to 55° | YES | 12¢ | 24% | 13% | $100 | center 56.3, market mean 57.57, lead 1d |
| +1¢ | KXHIGHLAX-27JAN01-B61.5 | 61° to 62° | YES | 18¢ | 25% | 19% | $100 | center 63.41, market mean 63.76, lead 1d |
| +1¢ | KXHIGHTHOU-27JAN01-B74.5 | 74° to 75° | YES | 12¢ | 21% | 13% | $100 | center 76.51, market mean 77.77, lead 1d |
| +0¢ | KXHIGHTDC-27JAN01-B51.5 | 51° to 52° | YES | 16¢ | 25% | 16% | $100 | center 49.53, market mean 49.31, lead 1d |
| +0¢ | KXHIGHTDAL-27JAN01-B75.5 | 75° to 76° | NO | 63¢ | 29% | 37% | $100 | center 74.38, market mean 75.33, lead 1d |
| +0¢ | KXHIGHTLV-27JAN01-B57.5 | 57° to 58° | YES | 18¢ | 25% | 18% | $100 | center 59.31, market mean 61.02, lead 1d |
| -0¢ | KXHIGHCHI-27JAN01-T43 | 42° or below | YES | 14¢ | 20% | 14% | $100 | center 44.22, market mean 44.53, lead 1d |
| -0¢ | KXHIGHTMIN-27JAN01-B36.5 | 36° to 37° | YES | 20¢ | 27% | 20% | $100 | center 37.97, market mean 35.03, lead 1d |
| -1¢ | KXHIGHTSEA-27JAN01-B43.5 | 43° to 44° | YES | 8¢ | 13% | 7% | $100 | center 46.83, market mean 47.62, lead 1d |
| -1¢ | KXHIGHDEN-27JAN01-B63.5 | 63° to 64° | NO | 80¢ | 13% | 21% | $100 | center 60.2, market mean 61.54, lead 1d |
| -1¢ | KXHIGHTSATX-27JAN01-B77.5 | 77° to 78° | NO | 66¢ | 28% | 35% | $100 | center 77.85, market mean 77.8, lead 1d |
| -2¢ | KXHIGHTBOS-27JAN01-B41.5 | 41° to 42° | NO | 59¢ | 35% | 43% | $100 | center 42.16, market mean 41.79, lead 1d |
| -3¢ | KXHIGHTNOLA-27JAN01-B72.5 | 72° to 73° | NO | 70¢ | 23% | 33% | $100 | center 70.5, market mean 71.25, lead 1d |
| -5¢ | KXHIGHTOKC-27JAN01-B69.5 | 69° to 70° | YES | 18¢ | 19% | 13% | $100 | center 67.4, market mean 65.42, lead 1d |
