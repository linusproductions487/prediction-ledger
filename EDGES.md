# Model vs. market

Scanned 2026-12-22 13:53 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXAAAGASW-26DEC28-3.3200 | Above 3.3200 | NO | 5¢ | 73% | 85% | $100 |  |
| +9¢ | KXAAAGASD-26DEC23-3.3450 | Above 3.3450 | NO | 3¢ | 77% | 88% | $100 |  |
| +8¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 8¢ | 75% | 84% | $100 |  |
| +8¢ | KXAAAGASW-26DEC28-3.3600 | Above 3.3600 | NO | 35¢ | 47% | 57% | $100 |  |
| +7¢ | KXAAAGASW-26DEC28-3.3000 | Above 3.3000 | NO | 2¢ | 83% | 91% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXHIGHTDAL-26DEC22-T75 | 76° or above | YES | 14¢ | 63% | 26% | $0 | center 76.12, market mean 73.93, lead 0d |
| +11¢ | KXHIGHTATL-26DEC22-B63.5 | 63° to 64° | NO | 41¢ | 35% | 48% | $0 | center 62.61, market mean 63.05, lead 0d |
| +11¢ | KXAAAGASD-26DEC23-3.3550 | Above 3.3550 | NO | 18¢ | 38% | 71% | $0 |  |
| +10¢ | KXHIGHTDC-26DEC22-B56.5 | 56° to 57° | YES | 11¢ | 32% | 21% | $0 | center 55.24, market mean 54.27, lead 0d |
| +10¢ | KXHIGHTSATX-26DEC22-T72 | 71° or below | NO | 23¢ | 34% | 67% | $0 | center 73.26, market mean 71.05, lead 0d |
| +10¢ | KXHIGHDEN-26DEC22-B34.5 | 34° to 35° | YES | 4¢ | 24% | 14% | $0 | center 33.04, market mean 31.32, lead 0d |
| +10¢ | KXHIGHDEN-26DEC22-T32 | 31° or below | NO | 31¢ | 29% | 59% | $0 | center 33.04, market mean 31.32, lead 0d |
| +9¢ | KXHIGHTSFO-26DEC22-B55.5 | 55° to 56° | NO | 37¢ | 25% | 54% | $0 | center 53.59, market mean 55.07, lead 0d |
| +9¢ | KXHIGHTMIN-26DEC22-B45.5 | 45° to 46° | YES | 2¢ | 20% | 11% | $0 | center 42.97, market mean 42.0, lead 0d |
| +8¢ | KXAAAGASD-26DEC23-3.3500 | Above 3.3500 | NO | 6¢ | 58% | 85% | $0 |  |
| +8¢ | KXHIGHAUS-26DEC22-B74.5 | 74° to 75° | NO | 63¢ | 20% | 29% | $0 | center 75.59, market mean 73.2, lead 0d |
| +8¢ | KXHIGHAUS-26DEC22-B78.5 | 78° to 79° | YES | 2¢ | 19% | 10% | $0 | center 75.59, market mean 73.2, lead 0d |
| +8¢ | KXHIGHLAX-26DEC22-B63.5 | 63° to 64° | YES | 4¢ | 20% | 12% | $0 | center 61.09, market mean 60.69, lead 0d |
| +8¢ | KXHIGHNY-26DEC22-B47.5 | 47° to 48° | NO | 50¢ | 34% | 42% | $0 | center 46.85, market mean 46.59, lead 0d |
| +8¢ | KXHIGHTSATX-26DEC22-B74.5 | 74° to 75° | YES | 2¢ | 18% | 10% | $0 | center 73.26, market mean 71.05, lead 0d |
| +8¢ | KXHIGHTMIN-26DEC22-B41.5 | 41° to 42° | NO | 37¢ | 26% | 55% | $0 | center 42.97, market mean 42.0, lead 0d |
| +8¢ | KXHIGHMIA-26DEC22-B76.5 | 76° to 77° | YES | 2¢ | 18% | 10% | $0 | center 79.08, market mean 80.02, lead 0d |
| +8¢ | KXHIGHMIA-26DEC22-B80.5 | 80° to 81° | NO | 36¢ | 31% | 56% | $0 | center 79.08, market mean 80.02, lead 0d |
| +8¢ | KXHIGHTLV-26DEC22-B50.5 | 50° to 51° | NO | 19¢ | 47% | 73% | $0 | center 50.15, market mean 50.85, lead 0d |
| +7¢ | KXHIGHAUS-26DEC22-B76.5 | 76° to 77° | YES | 8¢ | 23% | 15% | $0 | center 75.59, market mean 73.2, lead 0d |
| +7¢ | KXHIGHTBOS-26DEC22-B43.5 | 43° to 44° | NO | 31¢ | 38% | 62% | $0 | center 43.63, market mean 43.69, lead 0d |
| +7¢ | KXHIGHTPHX-26DEC22-B64.5 | 64° to 65° | YES | 2¢ | 17% | 9% | $0 | center 61.86, market mean 61.27, lead 0d |
| +7¢ | KXHIGHTDC-26DEC22-B54.5 | 54° to 55° | NO | 31¢ | 36% | 62% | $0 | center 55.24, market mean 54.27, lead 0d |
| +7¢ | KXHIGHPHIL-26DEC22-B49.5 | 49° to 50° | NO | 36¢ | 35% | 57% | $0 | center 50.43, market mean 49.75, lead 0d |
| +7¢ | KXHIGHTNOLA-26DEC22-B72.5 | 72° to 73° | NO | 52¢ | 32% | 41% | $0 | center 73.06, market mean 72.6, lead 0d |
| +7¢ | KXHIGHTDAL-26DEC22-B74.5 | 74° to 75° | NO | 45¢ | 27% | 48% | $0 | center 76.12, market mean 73.93, lead 0d |
| +6¢ | KXHIGHTSFO-26DEC22-T53 | 52° or below | YES | 2¢ | 29% | 8% | $0 | center 53.59, market mean 55.07, lead 0d |
| +6¢ | KXAAAGASD-26DEC23-3.3600 | Above 3.3600 | NO | 45¢ | 20% | 48% | $0 |  |
| +6¢ | KXAAAGASD-26DEC23-3.3650 | Above 3.3650 | NO | 64¢ | 9% | 30% | $0 |  |
| +6¢ | KXHIGHNY-26DEC22-B49.5 | 49° to 50° | YES | 4¢ | 17% | 10% | $0 | center 46.85, market mean 46.59, lead 0d |
| +6¢ | KXHIGHCHI-26DEC22-B59.5 | 59° to 60° | NO | 58¢ | 29% | 36% | $0 | center 57.88, market mean 58.41, lead 0d |
| +6¢ | KXHIGHTPHX-26DEC22-B60.5 | 60° to 61° | NO | 40¢ | 31% | 54% | $0 | center 61.86, market mean 61.27, lead 0d |
| +6¢ | KXHIGHNY-26DEC22-B45.5 | 45° to 46° | NO | 54¢ | 33% | 40% | $0 | center 46.85, market mean 46.59, lead 0d |
| +6¢ | KXHIGHAUS-26DEC22-B72.5 | 72° to 73° | NO | 74¢ | 14% | 20% | $0 | center 75.59, market mean 73.2, lead 0d |
| +6¢ | KXHIGHTSEA-26DEC22-B39.5 | 39° to 40° | NO | 58¢ | 29% | 36% | $0 | center 36.8, market mean 38.48, lead 0d |
| +6¢ | KXAAAGASW-26DEC28-3.3400 | Above 3.3400 | NO | 15¢ | 60% | 79% | $0 |  |
| +6¢ | KXHIGHAUS-26DEC22-T72 | 71° or below | NO | 76¢ | 12% | 18% | $0 | center 75.59, market mean 73.2, lead 0d |
| +5¢ | KXHIGHTATL-26DEC22-B59.5 | 59° to 60° | YES | 2¢ | 12% | 7% | $0 | center 62.61, market mean 63.05, lead 0d |
