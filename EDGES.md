# Model vs. market

Scanned 2026-12-17 05:43 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXAAAGASW-26DEC21-3.3200 | Above 3.3200 | NO | 10¢ | 68% | 79% | $100 |  |
| +10¢ | KXAAAGASW-26DEC21-3.3800 | Above 3.3800 | YES | 5¢ | 26% | 15% | $100 |  |
| +8¢ | KXAAAGASW-26DEC21-3.3600 | Above 3.3600 | YES | 22¢ | 39% | 30% | $100 |  |
| +8¢ | KXHIGHTPHX-26DEC17-B71.5 | 71° to 72° | NO | 68¢ | 13% | 24% | $100 | center 71.7, market mean 72.73, lead 1d |
| +7¢ | KXHIGHCHI-26DEC17-B34.5 | 34° to 35° | NO | 49¢ | 32% | 44% | $100 | center 35.57, market mean 35.42, lead 1d |
| +6¢ | KXAAAGASW-26DEC21-3.4000 | Above 3.4000 | YES | 2¢ | 15% | 8% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.20 | Above 3.20 | NO | 4¢ | 84% | 90% | $100 |  |
| +5¢ | KXHIGHTOKC-26DEC17-B51.5 | 51° to 52° | NO | 53¢ | 32% | 42% | $100 | center 52.46, market mean 52.45, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXHIGHTDAL-26DEC17-B57.5 | 57° to 58° | NO | 23¢ | 30% | 66% | $0 | center 56.94, market mean 57.65, lead 1d |
| +10¢ | KXHIGHTNOLA-26DEC17-B65.5 | 65° to 66° | NO | 42¢ | 14% | 48% | $0 | center 62.65, market mean 65.17, lead 1d |
| +10¢ | KXHIGHTSATX-26DEC17-B63.5 | 63° to 64° | NO | 27¢ | 32% | 63% | $0 | center 62.67, market mean 63.65, lead 1d |
| +10¢ | KXHIGHPHIL-26DEC17-B45.5 | 45° to 46° | NO | 51¢ | 29% | 39% | $0 | center 43.95, market mean 44.56, lead 0d |
| +9¢ | KXHIGHTBOS-26DEC17-B42.5 | 42° to 43° | NO | 26¢ | 35% | 65% | $0 | center 43.19, market mean 42.86, lead 0d |
| +9¢ | KXHIGHTLV-26DEC17-B59.5 | 59° to 60° | NO | 34¢ | 28% | 57% | $0 | center 58.35, market mean 59.16, lead 1d |
| +9¢ | KXHIGHTNOLA-26DEC17-B61.5 | 61° to 62° | YES | 3¢ | 40% | 12% | $0 | center 62.65, market mean 65.17, lead 1d |
| +9¢ | KXHIGHAUS-26DEC17-B61.5 | 61° to 62° | NO | 30¢ | 34% | 61% | $0 | center 61.4, market mean 61.63, lead 1d |
| +8¢ | KXHIGHPHIL-26DEC17-B41.5 | 41° to 42° | YES | 2¢ | 19% | 10% | $0 | center 43.95, market mean 44.56, lead 0d |
| +8¢ | KXHIGHTSEA-26DEC17-B49.5 | 49° to 50° | NO | 35¢ | 30% | 57% | $0 | center 49.73, market mean 49.99, lead 1d |
| +8¢ | KXHIGHTPHX-26DEC17-B73.5 | 73° to 74° | NO | 47¢ | 17% | 45% | $0 | center 71.7, market mean 72.73, lead 1d |
| +8¢ | KXHIGHTBOS-26DEC17-B40.5 | 40° to 41° | YES | 4¢ | 20% | 12% | $0 | center 43.19, market mean 42.86, lead 0d |
| +7¢ | KXHIGHTDC-26DEC17-B46.5 | 46° to 47° | NO | 29¢ | 38% | 64% | $0 | center 46.6, market mean 46.37, lead 0d |
| +7¢ | KXHIGHMIA-26DEC17-B74.5 | 74° to 75° | NO | 48¢ | 37% | 45% | $0 | center 75.12, market mean 75.21, lead 0d |
| +7¢ | KXHIGHLAX-26DEC17-B74.5 | 74° to 75° | NO | 35¢ | 36% | 58% | $0 | center 74.29, market mean 74.7, lead 1d |
| +7¢ | KXHIGHTDC-26DEC17-B48.5 | 48° to 49° | YES | 11¢ | 25% | 18% | $0 | center 46.6, market mean 46.37, lead 0d |
| +6¢ | KXHIGHNY-26DEC17-B43.5 | 43° to 44° | NO | 39¢ | 35% | 55% | $0 | center 43.02, market mean 44.04, lead 0d |
| +6¢ | KXHIGHNY-26DEC17-B41.5 | 41° to 42° | YES | 7¢ | 33% | 13% | $0 | center 43.02, market mean 44.04, lead 0d |
| +6¢ | KXHIGHTMIN-26DEC17-B34.5 | 34° to 35° | NO | 40¢ | 35% | 54% | $0 | center 34.51, market mean 34.4, lead 1d |
| +6¢ | KXHIGHNY-26DEC17-B45.5 | 45° to 46° | NO | 70¢ | 18% | 24% | $0 | center 43.02, market mean 44.04, lead 0d |
| +5¢ | KXHIGHTBOS-26DEC17-B46.5 | 46° to 47° | YES | 2¢ | 13% | 7% | $0 | center 43.19, market mean 42.86, lead 0d |
| +4¢ | KXHIGHTHOU-26DEC17-B65.5 | 65° to 66° | NO | 65¢ | 20% | 31% | $100 | center 63.5, market mean 64.15, lead 1d |
| +4¢ | KXHIGHTDAL-26DEC17-B55.5 | 55° to 56° | YES | 14¢ | 28% | 18% | $100 | center 56.94, market mean 57.65, lead 1d |
| +3¢ | KXHIGHTHOU-26DEC17-B61.5 | 61° to 62° | YES | 15¢ | 27% | 18% | $100 | center 63.5, market mean 64.15, lead 1d |
| +3¢ | KXHIGHLAX-26DEC17-B72.5 | 72° to 73° | YES | 16¢ | 26% | 19% | $100 | center 74.29, market mean 74.7, lead 1d |
| +3¢ | KXHIGHTSATX-26DEC17-B61.5 | 61° to 62° | YES | 16¢ | 30% | 19% | $100 | center 62.67, market mean 63.65, lead 1d |
| +2¢ | KXHIGHCHI-26DEC17-T34 | 33° or below | YES | 7¢ | 16% | 9% | $100 | center 35.57, market mean 35.42, lead 1d |
| +1¢ | KXHIGHTSEA-26DEC17-B47.5 | 47° to 48° | YES | 12¢ | 21% | 13% | $100 | center 49.73, market mean 49.99, lead 1d |
| +1¢ | KXHIGHTSFO-26DEC17-B61.5 | 61° to 62° | YES | 14¢ | 23% | 15% | $100 | center 59.19, market mean 58.41, lead 1d |
| +1¢ | KXHIGHAUS-26DEC17-B59.5 | 59° to 60° | YES | 17¢ | 25% | 18% | $100 | center 61.4, market mean 61.63, lead 1d |
| +0¢ | KXHIGHTPHX-26DEC17-B75.5 | 75° to 76° | YES | 11¢ | 17% | 11% | $100 | center 71.7, market mean 72.73, lead 1d |
| -0¢ | KXHIGHTHOU-26DEC17-B63.5 | 63° to 64° | NO | 60¢ | 34% | 40% | $100 | center 63.5, market mean 64.15, lead 1d |
| -1¢ | KXHIGHTOKC-26DEC17-B49.5 | 49° to 50° | YES | 10¢ | 15% | 9% | $100 | center 52.46, market mean 52.45, lead 1d |
| -3¢ | KXHIGHCHI-26DEC17-B38.5 | 38° to 39° | YES | 12¢ | 15% | 9% | $100 | center 35.57, market mean 35.42, lead 1d |
