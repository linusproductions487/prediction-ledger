# Model vs. market

Scanned 2026-12-26 05:44 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +8¢ | KXAAAGASM-26DEC31-3.38 | Above 3.38 | YES | 8¢ | 24% | 16% | $100 |  |
| +7¢ | KXAAAGASM-26DEC31-3.36 | Above 3.36 | YES | 21¢ | 37% | 28% | $100 |  |
| +7¢ | KXHIGHTSEA-26DEC26-B50.5 | 50° to 51° | NO | 70¢ | 11% | 23% | $100 | center 46.81, market mean 48.84, lead 1d |
| +7¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 8¢ | 78% | 85% | $100 |  |
| +7¢ | KXHIGHDEN-26DEC26-T44 | 43° or below | YES | 42¢ | 59% | 49% | $100 | center 43.0, market mean 43.95, lead 1d |
| +6¢ | KXHIGHCHI-26DEC26-B45.5 | 45° to 46° | NO | 59¢ | 25% | 35% | $100 | center 44.2, market mean 45.01, lead 1d |
| +6¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 2¢ | 14% | 8% | $100 |  |
| +6¢ | KXHIGHTOKC-26DEC26-B54.5 | 54° to 55° | NO | 53¢ | 30% | 41% | $100 | center 54.82, market mean 54.35, lead 1d |
| +6¢ | KXHIGHLAX-26DEC26-B71.5 | 71° to 72° | NO | 62¢ | 24% | 32% | $100 | center 69.43, market mean 70.65, lead 1d |
| +5¢ | KXHIGHLAX-26DEC26-B67.5 | 67° to 68° | YES | 10¢ | 25% | 15% | $100 | center 69.43, market mean 70.65, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXHIGHPHIL-26DEC26-B46.5 | 46° to 47° | YES | 4¢ | 26% | 15% | $0 | center 48.29, market mean 49.51, lead 0d |
| +10¢ | KXHIGHNY-26DEC26-B44.5 | 44° to 45° | YES | 10¢ | 31% | 20% | $0 | center 45.73, market mean 46.85, lead 0d |
| +9¢ | KXHIGHMIA-26DEC26-B73.5 | 73° to 74° | YES | 9¢ | 28% | 18% | $0 | center 75.05, market mean 75.79, lead 0d |
| +9¢ | KXHIGHTBOS-26DEC26-B43.5 | 43° to 44° | YES | 2¢ | 20% | 11% | $0 | center 45.9, market mean 46.39, lead 0d |
| +8¢ | KXHIGHTATL-26DEC26-B55.5 | 55° to 56° | NO | 68¢ | 14% | 24% | $0 | center 52.59, market mean 54.05, lead 0d |
| +8¢ | KXHIGHNY-26DEC26-B46.5 | 46° to 47° | NO | 36¢ | 30% | 56% | $0 | center 45.73, market mean 46.85, lead 0d |
| +8¢ | KXHIGHTBOS-26DEC26-B47.5 | 47° to 48° | NO | 56¢ | 28% | 36% | $0 | center 45.9, market mean 46.39, lead 0d |
| +8¢ | KXHIGHTMIN-26DEC26-B33.5 | 33° to 34° | YES | 5¢ | 37% | 13% | $0 | center 33.41, market mean 36.25, lead 1d |
| +7¢ | KXHIGHAUS-26DEC26-B75.5 | 75° to 76° | NO | 36¢ | 33% | 57% | $0 | center 75.21, market mean 75.1, lead 1d |
| +7¢ | KXHIGHTDAL-26DEC26-B69.5 | 69° to 70° | NO | 36¢ | 32% | 57% | $0 | center 68.98, market mean 69.3, lead 1d |
| +7¢ | KXHIGHTDC-26DEC26-B52.5 | 52° to 53° | NO | 67¢ | 15% | 26% | $0 | center 49.62, market mean 51.13, lead 0d |
| +7¢ | KXHIGHMIA-26DEC26-B75.5 | 75° to 76° | NO | 31¢ | 38% | 62% | $0 | center 75.05, market mean 75.79, lead 0d |
| +7¢ | KXHIGHTATL-26DEC26-B51.5 | 51° to 52° | YES | 4¢ | 33% | 11% | $0 | center 52.59, market mean 54.05, lead 0d |
| +7¢ | KXHIGHTDC-26DEC26-B50.5 | 50° to 51° | NO | 47¢ | 36% | 46% | $0 | center 49.62, market mean 51.13, lead 0d |
| +7¢ | KXHIGHPHIL-26DEC26-B50.5 | 50° to 51° | NO | 46¢ | 22% | 47% | $0 | center 48.29, market mean 49.51, lead 0d |
| +7¢ | KXHIGHTPHX-26DEC26-B70.5 | 70° to 71° | NO | 46¢ | 25% | 47% | $0 | center 68.75, market mean 69.54, lead 1d |
| +7¢ | KXHIGHTLV-26DEC26-B54.5 | 54° to 55° | NO | 43¢ | 24% | 50% | $0 | center 53.25, market mean 53.83, lead 1d |
| +7¢ | KXAAAGASW-26DEC28-3.3500 | Above 3.3500 | YES | 12¢ | 41% | 19% | $0 |  |
| +6¢ | KXHIGHTLV-26DEC26-T52 | 51° or below | YES | 2¢ | 29% | 8% | $0 | center 53.25, market mean 53.83, lead 1d |
| +6¢ | KXHIGHTATL-26DEC26-B53.5 | 53° to 54° | NO | 37¢ | 35% | 57% | $0 | center 52.59, market mean 54.05, lead 0d |
| +6¢ | KXHIGHTSFO-26DEC26-B61.5 | 61° to 62° | NO | 45¢ | 26% | 49% | $0 | center 59.73, market mean 60.71, lead 1d |
| +6¢ | KXHIGHTDC-26DEC26-B48.5 | 48° to 49° | YES | 6¢ | 32% | 12% | $0 | center 49.62, market mean 51.13, lead 0d |
| +6¢ | KXAAAGASW-26DEC28-3.3300 | Above 3.3300 | NO | 6¢ | 69% | 88% | $0 |  |
| +6¢ | KXHIGHDEN-26DEC26-B44.5 | 44° to 45° | NO | 46¢ | 28% | 48% | $0 | center 43.0, market mean 43.95, lead 1d |
| +6¢ | KXHIGHTMIN-26DEC26-T36 | 37° or above | NO | 54¢ | 8% | 40% | $0 | center 33.41, market mean 36.25, lead 1d |
| +5¢ | KXHIGHTBOS-26DEC26-B45.5 | 45° to 46° | NO | 51¢ | 38% | 44% | $0 | center 45.9, market mean 46.39, lead 0d |
| +3¢ | KXHIGHTHOU-26DEC26-B70.5 | 70° to 71° | NO | 63¢ | 28% | 34% | $100 | center 71.78, market mean 71.48, lead 1d |
| +2¢ | KXHIGHTSEA-26DEC26-B44.5 | 44° to 45° | YES | 9¢ | 20% | 11% | $100 | center 46.81, market mean 48.84, lead 1d |
| +2¢ | KXHIGHTMIN-26DEC26-B35.5 | 35° to 36° | NO | 69¢ | 22% | 29% | $100 | center 33.41, market mean 36.25, lead 1d |
| +1¢ | KXHIGHTSFO-26DEC26-B57.5 | 57° to 58° | YES | 11¢ | 22% | 12% | $100 | center 59.73, market mean 60.71, lead 1d |
| +1¢ | KXHIGHTLV-26DEC26-B56.5 | 56° to 57° | YES | 9¢ | 16% | 10% | $100 | center 53.25, market mean 53.83, lead 1d |
| +0¢ | KXHIGHTSATX-26DEC26-B73.5 | 73° to 74° | NO | 58¢ | 29% | 42% | $100 | center 72.66, market mean 73.1, lead 1d |
| +0¢ | KXHIGHTDAL-26DEC26-T70 | 71° or above | YES | 20¢ | 26% | 20% | $100 | center 68.98, market mean 69.3, lead 1d |
| -0¢ | KXHIGHTPHX-26DEC26-B68.5 | 68° to 69° | NO | 71¢ | 22% | 29% | $100 | center 68.75, market mean 69.54, lead 1d |
| -0¢ | KXHIGHTMIN-26DEC26-B31.5 | 31° to 32° | YES | 15¢ | 26% | 15% | $100 | center 33.41, market mean 36.25, lead 1d |
| -0¢ | KXHIGHTNOLA-26DEC26-B61.5 | 61° to 62° | NO | 71¢ | 22% | 29% | $100 | center 62.87, market mean 60.92, lead 1d |
| -2¢ | KXHIGHTNOLA-26DEC26-B65.5 | 65° to 66° | YES | 12¢ | 17% | 9% | $100 | center 62.87, market mean 60.92, lead 1d |
| -4¢ | KXHIGHTPHX-26DEC26-B72.5 | 72° to 73° | YES | 12¢ | 15% | 8% | $100 | center 68.75, market mean 69.54, lead 1d |
