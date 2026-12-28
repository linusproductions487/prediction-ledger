# Model vs. market

Scanned 2026-12-28 06:13 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +7¢ | KXAAAGASM-26DEC31-3.36 | Above 3.36 | YES | 6¢ | 22% | 13% | $100 |  |
| +6¢ | KXHIGHDEN-26DEC28-B49.5 | 49° to 50° | NO | 54¢ | 31% | 40% | $100 | center 48.55, market mean 48.75, lead 1d |
| +5¢ | KXAAAGASM-26DEC31-3.34 | Above 3.34 | YES | 29¢ | 41% | 34% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXHIGHMIA-26DEC28-B71.5 | 71° to 72° | NO | 56¢ | 20% | 32% | $0 | center 69.88, market mean 70.59, lead 0d |
| +12¢ | KXHIGHTMIN-26DEC28-B34.5 | 34° to 35° | YES | 5¢ | 29% | 17% | $0 | center 36.02, market mean 37.51, lead 0d |
| +12¢ | KXHIGHTNOLA-26DEC28-B55.5 | 55° to 56° | NO | 32¢ | 20% | 56% | $0 | center 55.22, market mean 55.9, lead 0d |
| +11¢ | KXHIGHTHOU-26DEC28-B60.5 | 60° to 61° | YES | 3¢ | 26% | 14% | $0 | center 62.69, market mean 63.9, lead 0d |
| +11¢ | KXHIGHTATL-26DEC28-B50.5 | 50° to 51° | NO | 39¢ | 38% | 50% | $0 | center 50.16, market mean 50.48, lead 0d |
| +10¢ | KXHIGHTOKC-26DEC28-B53.5 | 53° to 54° | NO | 19¢ | 38% | 71% | $0 | center 53.38, market mean 53.61, lead 0d |
| +10¢ | KXHIGHCHI-26DEC28-B41.5 | 41° to 42° | NO | 49¢ | 30% | 41% | $0 | center 42.89, market mean 42.24, lead 0d |
| +10¢ | KXHIGHTHOU-26DEC28-B64.5 | 64° to 65° | NO | 37¢ | 21% | 53% | $0 | center 62.69, market mean 63.9, lead 0d |
| +10¢ | KXHIGHTSEA-26DEC28-T53 | 54° or above | NO | 37¢ | 22% | 53% | $0 | center 49.81, market mean 53.36, lead 1d |
| +10¢ | KXHIGHTBOS-26DEC28-B54.5 | 54° to 55° | YES | 2¢ | 22% | 12% | $0 | center 53.55, market mean 50.27, lead 0d |
| +9¢ | KXHIGHTDAL-26DEC28-B58.5 | 58° to 59° | YES | 2¢ | 21% | 11% | $0 | center 60.79, market mean 61.61, lead 0d |
| +9¢ | KXHIGHTSATX-26DEC28-B66.5 | 66° to 67° | NO | 33¢ | 28% | 58% | $0 | center 65.81, market mean 66.11, lead 0d |
| +9¢ | KXHIGHTDAL-26DEC28-B62.5 | 62° to 63° | NO | 53¢ | 27% | 38% | $0 | center 60.79, market mean 61.61, lead 0d |
| +9¢ | KXHIGHMIA-26DEC28-B69.5 | 69° to 70° | NO | 57¢ | 25% | 34% | $0 | center 69.88, market mean 70.59, lead 0d |
| +9¢ | KXHIGHTOKC-26DEC28-B51.5 | 51° to 52° | YES | 8¢ | 26% | 17% | $0 | center 53.38, market mean 53.61, lead 0d |
| +8¢ | KXHIGHTNOLA-26DEC28-T55 | 54° or below | YES | 12¢ | 50% | 20% | $0 | center 55.22, market mean 55.9, lead 0d |
| +8¢ | KXHIGHPHIL-26DEC28-B47.5 | 47° to 48° | NO | 48¢ | 20% | 44% | $0 | center 49.21, market mean 47.78, lead 0d |
| +8¢ | KXHIGHCHI-26DEC28-B45.5 | 45° to 46° | YES | 2¢ | 18% | 10% | $0 | center 42.89, market mean 42.24, lead 0d |
| +7¢ | KXHIGHPHIL-26DEC28-T47 | 46° or below | YES | 17¢ | 33% | 24% | $0 | center 49.21, market mean 47.78, lead 0d |
| +7¢ | KXHIGHAUS-26DEC28-B66.5 | 66° to 67° | NO | 36¢ | 33% | 57% | $0 | center 65.41, market mean 66.28, lead 0d |
| +7¢ | KXHIGHAUS-26DEC28-B64.5 | 64° to 65° | YES | 21¢ | 35% | 28% | $0 | center 65.41, market mean 66.28, lead 0d |
| +7¢ | KXHIGHTPHX-26DEC28-B72.5 | 72° to 73° | NO | 49¢ | 22% | 44% | $0 | center 73.51, market mean 73.38, lead 1d |
| +7¢ | KXHIGHMIA-26DEC28-T69 | 68° or below | YES | 7¢ | 35% | 14% | $0 | center 69.88, market mean 70.59, lead 0d |
| +6¢ | KXHIGHTDC-26DEC28-T44 | 43° or below | YES | 3¢ | 16% | 9% | $0 | center 46.75, market mean 45.82, lead 0d |
| +6¢ | KXHIGHNY-26DEC28-T48 | 47° or below | NO | 30¢ | 43% | 64% | $0 | center 49.33, market mean 47.27, lead 0d |
| +6¢ | KXHIGHPHIL-26DEC28-B49.5 | 49° to 50° | NO | 76¢ | 11% | 18% | $0 | center 49.21, market mean 47.78, lead 0d |
| +6¢ | KXHIGHTSATX-26DEC28-B62.5 | 62° to 63° | YES | 2¢ | 15% | 8% | $0 | center 65.81, market mean 66.11, lead 0d |
| +6¢ | KXHIGHAUS-26DEC28-B62.5 | 62° to 63° | YES | 2¢ | 14% | 8% | $0 | center 65.41, market mean 66.28, lead 0d |
| +6¢ | KXHIGHNY-26DEC28-B48.5 | 48° to 49° | NO | 76¢ | 12% | 18% | $0 | center 49.33, market mean 47.27, lead 0d |
| +5¢ | KXHIGHTMIN-26DEC28-B38.5 | 38° to 39° | NO | 55¢ | 19% | 40% | $0 | center 36.02, market mean 37.51, lead 0d |
| +5¢ | KXHIGHTBOS-26DEC28-T50 | 49° or below | NO | 67¢ | 9% | 28% | $0 | center 53.55, market mean 50.27, lead 0d |
| +5¢ | KXHIGHTBOS-26DEC28-B50.5 | 50° to 51° | NO | 55¢ | 21% | 40% | $0 | center 53.55, market mean 50.27, lead 0d |
| +4¢ | KXHIGHTPHX-26DEC28-T72 | 71° or below | YES | 10¢ | 25% | 14% | $100 | center 73.51, market mean 73.38, lead 1d |
| +4¢ | KXHIGHLAX-26DEC28-B70.5 | 70° to 71° | NO | 55¢ | 34% | 41% | $100 | center 71.23, market mean 70.98, lead 1d |
| +3¢ | KXHIGHTPHX-26DEC28-B74.5 | 74° to 75° | NO | 64¢ | 26% | 33% | $100 | center 73.51, market mean 73.38, lead 1d |
| +2¢ | KXHIGHDEN-26DEC28-B45.5 | 45° to 46° | YES | 6¢ | 15% | 8% | $100 | center 48.55, market mean 48.75, lead 1d |
| +2¢ | KXHIGHTPHX-26DEC28-B76.5 | 76° to 77° | YES | 8¢ | 19% | 10% | $100 | center 73.51, market mean 73.38, lead 1d |
