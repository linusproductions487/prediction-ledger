# Model vs. market

Scanned 2026-12-30 14:11 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +9¢ | KXAAAGASD-26DEC31-3.3350 | Above 3.3350 | NO | 14¢ | 66% | 77% | $100 |  |
| +9¢ | KXAAAGASW-27JAN04-3.3600 | Above 3.3600 | YES | 15¢ | 34% | 24% | $100 |  |
| +8¢ | KXAAAGASW-27JAN04-3.3800 | Above 3.3800 | YES | 3¢ | 20% | 11% | $100 |  |
| +7¢ | KXAAAGASW-27JAN04-3.3000 | Above 3.3000 | NO | 2¢ | 83% | 91% | $100 |  |
| +7¢ | KXAAAGASM-26DEC31-3.33 | Above 3.33 | NO | 2¢ | 83% | 91% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXHIGHTMIN-26DEC30-B32.5 | 32° to 33° | NO | 30¢ | 21% | 58% | $0 | center 34.82, market mean 33.21, lead 0d |
| +11¢ | KXHIGHTSEA-26DEC30-B47.5 | 47° to 48° | NO | 42¢ | 36% | 47% | $0 | center 47.95, market mean 47.65, lead 0d |
| +10¢ | KXHIGHTNOLA-26DEC30-B58.5 | 58° to 59° | NO | 40¢ | 16% | 50% | $0 | center 59.18, market mean 58.57, lead 0d |
| +10¢ | KXHIGHCHI-26DEC30-B45.5 | 45° to 46° | YES | 3¢ | 24% | 13% | $0 | center 43.45, market mean 41.95, lead 0d |
| +10¢ | KXHIGHTBOS-26DEC30-T37 | 36° or below | YES | 4¢ | 24% | 14% | $0 | center 37.67, market mean 38.39, lead 0d |
| +9¢ | KXHIGHLAX-26DEC30-B63.5 | 63° to 64° | NO | 37¢ | 24% | 54% | $0 | center 65.02, market mean 63.34, lead 0d |
| +9¢ | KXHIGHDEN-26DEC30-T58 | 59° or above | YES | 10¢ | 29% | 19% | $0 | center 56.1, market mean 56.47, lead 0d |
| +9¢ | KXHIGHTHOU-26DEC30-B67.5 | 67° to 68° | YES | 2¢ | 21% | 11% | $0 | center 65.38, market mean 64.26, lead 0d |
| +9¢ | KXHIGHTATL-26DEC30-B50.5 | 50° to 51° | NO | 43¢ | 38% | 48% | $0 | center 50.35, market mean 50.82, lead 0d |
| +9¢ | KXHIGHTLV-26DEC30-B60.5 | 60° to 61° | NO | 65¢ | 16% | 26% | $0 | center 63.82, market mean 62.19, lead 0d |
| +9¢ | KXHIGHTNOLA-26DEC30-T56 | 55° or below | YES | 2¢ | 21% | 11% | $0 | center 59.18, market mean 58.57, lead 0d |
| +9¢ | KXHIGHTDAL-26DEC30-B65.5 | 65° to 66° | YES | 2¢ | 20% | 11% | $0 | center 63.12, market mean 62.27, lead 0d |
| +8¢ | KXHIGHNY-26DEC30-B44.5 | 44° to 45° | NO | 56¢ | 26% | 36% | $0 | center 42.83, market mean 43.36, lead 0d |
| +8¢ | KXHIGHCHI-26DEC30-B41.5 | 41° to 42° | NO | 57¢ | 25% | 35% | $0 | center 43.45, market mean 41.95, lead 0d |
| +8¢ | KXHIGHTSATX-26DEC30-B66.5 | 66° to 67° | NO | 29¢ | 37% | 63% | $0 | center 67.49, market mean 66.99, lead 0d |
| +8¢ | KXHIGHMIA-26DEC30-T67 | 66° or below | NO | 25¢ | 40% | 67% | $0 | center 67.23, market mean 66.12, lead 0d |
| +8¢ | KXHIGHNY-26DEC30-B40.5 | 40° to 41° | YES | 5¢ | 22% | 13% | $0 | center 42.83, market mean 43.36, lead 0d |
| +8¢ | KXHIGHMIA-26DEC30-B69.5 | 69° to 70° | YES | 4¢ | 20% | 12% | $0 | center 67.23, market mean 66.12, lead 0d |
| +8¢ | KXHIGHTBOS-26DEC30-B39.5 | 39° to 40° | NO | 56¢ | 27% | 36% | $0 | center 37.67, market mean 38.39, lead 0d |
| +8¢ | KXHIGHTDC-26DEC30-B48.5 | 48° to 49° | NO | 51¢ | 31% | 41% | $0 | center 47.11, market mean 47.63, lead 0d |
| +8¢ | KXHIGHTHOU-26DEC30-B63.5 | 63° to 64° | NO | 39¢ | 27% | 53% | $0 | center 65.38, market mean 64.26, lead 0d |
| +8¢ | KXHIGHTDAL-26DEC30-B61.5 | 61° to 62° | NO | 40¢ | 27% | 52% | $0 | center 63.12, market mean 62.27, lead 0d |
| +8¢ | KXHIGHTPHX-26DEC30-B71.5 | 71° to 72° | YES | 7¢ | 23% | 15% | $0 | center 69.35, market mean 68.59, lead 0d |
| +8¢ | KXHIGHTOKC-26DEC30-B58.5 | 58° to 59° | NO | 34¢ | 34% | 58% | $0 | center 57.39, market mean 58.03, lead 0d |
| +8¢ | KXHIGHLAX-26DEC30-B65.5 | 65° to 66° | YES | 12¢ | 27% | 19% | $0 | center 65.02, market mean 63.34, lead 0d |
| +7¢ | KXHIGHAUS-26DEC30-B67.5 | 67° to 68° | NO | 28¢ | 42% | 65% | $0 | center 66.97, market mean 67.27, lead 0d |
| +7¢ | KXHIGHDEN-26DEC30-B55.5 | 55° to 56° | NO | 55¢ | 15% | 38% | $0 | center 56.1, market mean 56.47, lead 0d |
| +7¢ | KXHIGHDEN-26DEC30-B57.5 | 57° to 58° | NO | 64¢ | 21% | 29% | $0 | center 56.1, market mean 56.47, lead 0d |
| +7¢ | KXHIGHTPHX-26DEC30-B67.5 | 67° to 68° | NO | 45¢ | 25% | 48% | $0 | center 69.35, market mean 68.59, lead 0d |
| +6¢ | KXHIGHTLV-26DEC30-B62.5 | 62° to 63° | NO | 55¢ | 17% | 39% | $0 | center 63.82, market mean 62.19, lead 0d |
| +6¢ | KXHIGHTMIN-26DEC30-B36.5 | 36° to 37° | YES | 2¢ | 28% | 8% | $0 | center 34.82, market mean 33.21, lead 0d |
| +6¢ | KXHIGHTOKC-26DEC30-B54.5 | 54° to 55° | YES | 2¢ | 14% | 8% | $0 | center 57.39, market mean 58.03, lead 0d |
| +6¢ | KXHIGHPHIL-26DEC30-B45.5 | 45° to 46° | NO | 34¢ | 37% | 60% | $0 | center 44.62, market mean 44.85, lead 0d |
| +6¢ | KXHIGHTSATX-26DEC30-B64.5 | 64° to 65° | YES | 2¢ | 14% | 8% | $0 | center 67.49, market mean 66.99, lead 0d |
| +6¢ | KXHIGHTSFO-26DEC30-B62.5 | 62° to 63° | YES | 7¢ | 20% | 13% | $0 | center 58.57, market mean 60.57, lead 0d |
| +6¢ | KXHIGHCHI-26DEC30-T41 | 40° or below | NO | 81¢ | 7% | 14% | $0 | center 43.45, market mean 41.95, lead 0d |
| +6¢ | KXHIGHTBOS-26DEC30-B37.5 | 37° to 38° | NO | 48¢ | 40% | 46% | $0 | center 37.67, market mean 38.39, lead 0d |
| +6¢ | KXHIGHTNOLA-26DEC30-B60.5 | 60° to 61° | NO | 79¢ | 9% | 15% | $0 | center 59.18, market mean 58.57, lead 0d |
| +5¢ | KXHIGHAUS-26DEC30-B69.5 | 69° to 70° | YES | 8¢ | 19% | 13% | $0 | center 66.97, market mean 67.27, lead 0d |
| +5¢ | KXHIGHTSFO-26DEC30-B60.5 | 60° to 61° | NO | 9¢ | 79% | 86% | $0 | center 58.57, market mean 60.57, lead 0d |
