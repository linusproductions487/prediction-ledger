# Model vs. market

Scanned 2026-12-16 23:59 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXAAAGASW-26DEC21-3.3800 | Above 3.3800 | YES | 3¢ | 26% | 14% | $100 |  |
| +9¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 13¢ | 32% | 22% | $100 |  |
| +8¢ | KXHIGHTPHX-26DEC17-B71.5 | 71° to 72° | NO | 68¢ | 14% | 24% | $100 | center 71.7, market mean 72.75, lead 1d |
| +7¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | YES | 45¢ | 60% | 52% | $100 |  |
| +7¢ | KXHIGHNY-26DEC17-B43.5 | 43° to 44° | NO | 47¢ | 36% | 46% | $100 | center 43.17, market mean 44.1, lead 1d |
| +6¢ | KXHIGHTHOU-26DEC17-B61.5 | 61° to 62° | YES | 17¢ | 35% | 23% | $100 | center 62.5, market mean 63.96, lead 1d |
| +6¢ | KXHIGHNY-26DEC17-B41.5 | 41° to 42° | YES | 11¢ | 28% | 17% | $100 | center 43.17, market mean 44.1, lead 1d |
| +6¢ | KXAAAGASW-26DEC21-3.3000 | Above 3.3000 | NO | 8¢ | 80% | 86% | $100 |  |
| +6¢ | KXHIGHCHI-26DEC17-B38.5 | 38° to 39° | YES | 6¢ | 19% | 11% | $100 | center 36.07, market mean 35.5, lead 1d |
| +5¢ | KXHIGHNY-26DEC17-B45.5 | 45° to 46° | NO | 68¢ | 20% | 27% | $100 | center 43.17, market mean 44.1, lead 1d |
| +5¢ | KXHIGHTHOU-26DEC17-B65.5 | 65° to 66° | NO | 71¢ | 15% | 24% | $100 | center 62.5, market mean 63.96, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +17¢ | KXHIGHMIA-26DEC16-B71.5 | 71° to 72° | NO | 13¢ | 6% | 70% | $0 | center 68.0, market mean 71.45, lead 0d |
| +15¢ | KXHIGHTSFO-26DEC16-B59.5 | 59° to 60° | NO | 7¢ | 28% | 78% | $0 | center 60.8, market mean 59.58, lead 0d |
| +15¢ | KXHIGHCHI-26DEC16-B31.5 | 31° to 32° | NO | 4¢ | 36% | 81% | $0 | center 32.82, market mean 31.63, lead 0d |
| +14¢ | KXHIGHCHI-26DEC16-B33.5 | 33° to 34° | YES | 3¢ | 59% | 17% | $0 | center 32.82, market mean 31.63, lead 0d |
| +12¢ | KXHIGHTSEA-26DEC16-B44.5 | 44° to 45° | NO | 5¢ | 41% | 83% | $0 | center 45.53, market mean 44.57, lead 0d |
| +11¢ | KXHIGHTSFO-26DEC16-B61.5 | 61° to 62° | YES | 5¢ | 56% | 16% | $0 | center 60.8, market mean 59.58, lead 0d |
| +11¢ | KXHIGHAUS-26DEC17-B61.5 | 61° to 62° | NO | 23¢ | 33% | 66% | $0 | center 61.05, market mean 61.73, lead 1d |
| +10¢ | KXHIGHNY-26DEC16-B57.5 | 57° to 58° | NO | 20¢ | 57% | 70% | $0 | center 57.0, market mean 57.26, lead 0d |
| +10¢ | KXHIGHTDAL-26DEC17-B57.5 | 57° to 58° | NO | 25¢ | 30% | 66% | $0 | center 56.99, market mean 57.58, lead 1d |
| +9¢ | KXHIGHTSEA-26DEC16-B46.5 | 46° to 47° | YES | 3¢ | 41% | 12% | $0 | center 45.53, market mean 44.57, lead 0d |
| +8¢ | KXHIGHTNOLA-26DEC17-B61.5 | 61° to 62° | YES | 3¢ | 38% | 11% | $0 | center 62.3, market mean 65.02, lead 1d |
| +8¢ | KXHIGHMIA-26DEC16-B69.5 | 69° to 70° | YES | 4¢ | 38% | 12% | $0 | center 68.0, market mean 71.45, lead 0d |
| +8¢ | KXAAAGASD-26DEC17-3.3650 | Above 3.3650 | YES | 29¢ | 62% | 37% | $0 |  |
| +8¢ | KXHIGHTLV-26DEC17-B59.5 | 59° to 60° | NO | 36¢ | 28% | 56% | $0 | center 58.4, market mean 59.17, lead 1d |
| +7¢ | KXHIGHTSATX-26DEC17-B63.5 | 63° to 64° | NO | 31¢ | 32% | 62% | $0 | center 62.47, market mean 63.59, lead 1d |
| +7¢ | KXAAAGASW-26DEC21-3.3600 | Above 3.3600 | YES | 9¢ | 39% | 16% | $0 |  |
| +7¢ | KXAAAGASW-26DEC21-3.3400 | Above 3.3400 | YES | 23¢ | 54% | 30% | $0 |  |
| +6¢ | KXHIGHLAX-26DEC17-B74.5 | 74° to 75° | NO | 36¢ | 37% | 58% | $0 | center 74.49, market mean 74.82, lead 1d |
| +6¢ | KXHIGHTNOLA-26DEC17-B65.5 | 65° to 66° | NO | 56¢ | 11% | 38% | $0 | center 62.3, market mean 65.02, lead 1d |
| +6¢ | KXHIGHTPHX-26DEC17-B73.5 | 73° to 74° | NO | 50¢ | 18% | 44% | $0 | center 71.7, market mean 72.75, lead 1d |
| +6¢ | KXHIGHTHOU-26DEC17-B63.5 | 63° to 64° | NO | 45¢ | 26% | 50% | $0 | center 62.5, market mean 63.96, lead 1d |
| +5¢ | KXHIGHCHI-26DEC17-B34.5 | 34° to 35° | NO | 47¢ | 28% | 48% | $0 | center 36.07, market mean 35.5, lead 1d |
| +5¢ | KXHIGHTBOS-26DEC17-B42.5 | 42° to 43° | NO | 36¢ | 34% | 59% | $0 | center 42.99, market mean 42.88, lead 1d |
| +5¢ | KXHIGHAUS-26DEC17-B59.5 | 59° to 60° | YES | 12¢ | 28% | 17% | $100 | center 61.05, market mean 61.73, lead 1d |
| +4¢ | KXHIGHTMIN-26DEC17-B34.5 | 34° to 35° | NO | 49¢ | 34% | 47% | $100 | center 33.76, market mean 34.22, lead 1d |
| +4¢ | KXHIGHTSATX-26DEC17-T61 | 60° or below | YES | 6¢ | 19% | 10% | $100 | center 62.47, market mean 63.59, lead 1d |
| +3¢ | KXHIGHPHIL-26DEC17-B41.5 | 41° to 42° | YES | 6¢ | 17% | 9% | $100 | center 44.15, market mean 44.51, lead 1d |
| +3¢ | KXHIGHPHIL-26DEC17-B45.5 | 45° to 46° | NO | 58¢ | 31% | 39% | $100 | center 44.15, market mean 44.51, lead 1d |
| +2¢ | KXHIGHLAX-26DEC17-B72.5 | 72° to 73° | YES | 16¢ | 24% | 18% | $100 | center 74.49, market mean 74.82, lead 1d |
| +2¢ | KXHIGHPHIL-26DEC17-B43.5 | 43° to 44° | NO | 55¢ | 37% | 43% | $100 | center 44.15, market mean 44.51, lead 1d |
| +2¢ | KXHIGHTNOLA-26DEC17-B59.5 | 59° to 60° | YES | 8¢ | 19% | 10% | $100 | center 62.3, market mean 65.02, lead 1d |
| +2¢ | KXHIGHTSATX-26DEC17-B61.5 | 61° to 62° | YES | 20¢ | 31% | 22% | $100 | center 62.47, market mean 63.59, lead 1d |
| +1¢ | KXHIGHTDAL-26DEC17-B55.5 | 55° to 56° | YES | 17¢ | 28% | 18% | $100 | center 56.99, market mean 57.58, lead 1d |
| -0¢ | KXHIGHTOKC-26DEC17-B51.5 | 51° to 52° | NO | 60¢ | 31% | 40% | $100 | center 52.56, market mean 52.52, lead 1d |
| -0¢ | KXHIGHTOKC-26DEC17-B49.5 | 49° to 50° | YES | 9¢ | 15% | 9% | $100 | center 52.56, market mean 52.52, lead 1d |
| -0¢ | KXHIGHTSFO-26DEC17-B59.5 | 59° to 60° | NO | 66¢ | 26% | 34% | $100 | center 58.99, market mean 58.77, lead 1d |
| -2¢ | KXHIGHDEN-26DEC17-B49.5 | 49° to 50° | YES | 25¢ | 29% | 23% | $100 | center 50.51, market mean 51.91, lead 1d |
