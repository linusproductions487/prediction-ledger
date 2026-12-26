# Model vs. market

Scanned 2026-12-26 12:54 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXAAAGASM-26DEC31-3.38 | Above 3.38 | YES | 5¢ | 28% | 16% | $100 |  |
| +10¢ | KXAAAGASM-26DEC31-3.32 | Above 3.32 | YES | 56¢ | 76% | 65% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 2¢ | 15% | 8% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXHIGHTDC-26DEC26-B50.5 | 50° to 51° | NO | 41¢ | 37% | 48% | $0 | center 49.57, market mean 50.68, lead 0d |
| +10¢ | KXHIGHTSFO-26DEC26-B57.5 | 57° to 58° | YES | 4¢ | 25% | 14% | $0 | center 59.43, market mean 60.36, lead 0d |
| +10¢ | KXHIGHTATL-26DEC26-B51.5 | 51° to 52° | YES | 6¢ | 28% | 16% | $0 | center 53.19, market mean 54.08, lead 0d |
| +10¢ | KXHIGHTOKC-26DEC26-B54.5 | 54° to 55° | NO | 44¢ | 35% | 46% | $0 | center 53.67, market mean 54.39, lead 0d |
| +10¢ | KXHIGHTSATX-26DEC26-B69.5 | 69° to 70° | YES | 2¢ | 22% | 12% | $0 | center 71.86, market mean 73.23, lead 0d |
| +10¢ | KXAAAGASW-26DEC28-3.3500 | Above 3.3500 | YES | 14¢ | 54% | 24% | $0 |  |
| +10¢ | KXHIGHTBOS-26DEC26-B45.5 | 45° to 46° | NO | 42¢ | 38% | 48% | $0 | center 45.9, market mean 46.21, lead 0d |
| +10¢ | KXHIGHTDC-26DEC26-B48.5 | 48° to 49° | YES | 12¢ | 32% | 22% | $0 | center 49.57, market mean 50.68, lead 0d |
| +9¢ | KXHIGHPHIL-26DEC26-B50.5 | 50° to 51° | NO | 49¢ | 30% | 42% | $0 | center 48.99, market mean 49.48, lead 0d |
| +9¢ | KXHIGHTPHX-26DEC26-B68.5 | 68° to 69° | NO | 45¢ | 16% | 46% | $0 | center 68.75, market mean 69.25, lead 0d |
| +9¢ | KXHIGHNY-26DEC26-B44.5 | 44° to 45° | YES | 14¢ | 33% | 23% | $0 | center 45.73, market mean 46.68, lead 0d |
| +9¢ | KXHIGHTATL-26DEC26-B53.5 | 53° to 54° | NO | 43¢ | 38% | 48% | $0 | center 53.19, market mean 54.08, lead 0d |
| +9¢ | KXHIGHTLV-26DEC26-B54.5 | 54° to 55° | NO | 37¢ | 26% | 54% | $0 | center 53.2, market mean 53.9, lead 0d |
| +9¢ | KXHIGHNY-26DEC26-B46.5 | 46° to 47° | NO | 33¢ | 30% | 58% | $0 | center 45.73, market mean 46.68, lead 0d |
| +9¢ | KXHIGHDEN-26DEC26-B44.5 | 44° to 45° | NO | 47¢ | 35% | 44% | $0 | center 43.65, market mean 43.91, lead 0d |
| +9¢ | KXHIGHTNOLA-26DEC26-B63.5 | 63° to 64° | YES | 6¢ | 24% | 15% | $0 | center 62.82, market mean 60.34, lead 0d |
| +8¢ | KXHIGHTBOS-26DEC26-B43.5 | 43° to 44° | YES | 3¢ | 20% | 11% | $0 | center 45.9, market mean 46.21, lead 0d |
| +8¢ | KXHIGHTNOLA-26DEC26-T61 | 60° or below | NO | 34¢ | 23% | 58% | $0 | center 62.82, market mean 60.34, lead 0d |
| +8¢ | KXHIGHTSEA-26DEC26-T51 | 52° or above | NO | 78¢ | 6% | 14% | $0 | center 46.71, market mean 50.84, lead 0d |
| +8¢ | KXHIGHCHI-26DEC26-B45.5 | 45° to 46° | NO | 57¢ | 26% | 35% | $0 | center 44.2, market mean 44.6, lead 0d |
| +8¢ | KXHIGHTMIN-26DEC26-B33.5 | 33° to 34° | YES | 12¢ | 48% | 20% | $0 | center 34.06, market mean 36.0, lead 0d |
| +8¢ | KXHIGHTPHX-26DEC26-B72.5 | 72° to 73° | YES | 2¢ | 18% | 10% | $0 | center 68.75, market mean 69.25, lead 0d |
| +8¢ | KXHIGHTSEA-26DEC26-B50.5 | 50° to 51° | NO | 23¢ | 42% | 69% | $0 | center 46.71, market mean 50.84, lead 0d |
| +7¢ | KXAAAGASM-26DEC31-3.34 | Above 3.34 | YES | 27¢ | 61% | 34% | $0 |  |
| +7¢ | KXHIGHTSFO-26DEC26-B61.5 | 61° to 62° | NO | 62¢ | 23% | 31% | $0 | center 59.43, market mean 60.36, lead 0d |
| +7¢ | KXHIGHTATL-26DEC26-B55.5 | 55° to 56° | NO | 65¢ | 20% | 28% | $0 | center 53.19, market mean 54.08, lead 0d |
| +7¢ | KXAAAGASM-26DEC31-3.36 | Above 3.36 | YES | 14¢ | 44% | 21% | $0 |  |
| +7¢ | KXHIGHTHOU-26DEC26-B70.5 | 70° to 71° | NO | 46¢ | 25% | 47% | $0 | center 71.43, market mean 71.14, lead 0d |
| +7¢ | KXHIGHLAX-26DEC26-B71.5 | 71° to 72° | NO | 54¢ | 31% | 39% | $0 | center 70.43, market mean 71.15, lead 0d |
| +7¢ | KXHIGHTLV-26DEC26-B56.5 | 56° to 57° | YES | 2¢ | 16% | 9% | $0 | center 53.2, market mean 53.9, lead 0d |
| +7¢ | KXHIGHLAX-26DEC26-B67.5 | 67° to 68° | YES | 3¢ | 17% | 10% | $0 | center 70.43, market mean 71.15, lead 0d |
| +7¢ | KXHIGHPHIL-26DEC26-B46.5 | 46° to 47° | YES | 4¢ | 18% | 11% | $0 | center 48.99, market mean 49.48, lead 0d |
| +7¢ | KXHIGHTSATX-26DEC26-B73.5 | 73° to 74° | NO | 43¢ | 25% | 50% | $0 | center 71.86, market mean 73.23, lead 0d |
| +6¢ | KXHIGHAUS-26DEC26-B75.5 | 75° to 76° | NO | 37¢ | 35% | 56% | $0 | center 74.66, market mean 75.14, lead 0d |
| +6¢ | KXHIGHTDAL-26DEC26-B67.5 | 67° to 68° | YES | 14¢ | 30% | 20% | $0 | center 68.98, market mean 70.16, lead 0d |
| +6¢ | KXHIGHTLV-26DEC26-T52 | 51° or below | YES | 2¢ | 27% | 8% | $0 | center 53.2, market mean 53.9, lead 0d |
| +6¢ | KXHIGHTMIN-26DEC26-T36 | 37° or above | NO | 60¢ | 14% | 34% | $0 | center 34.06, market mean 36.0, lead 0d |
| +6¢ | KXHIGHMIA-26DEC26-B75.5 | 75° to 76° | NO | 49¢ | 39% | 45% | $0 | center 75.3, market mean 75.09, lead 0d |
| +6¢ | KXHIGHTOKC-26DEC26-T52 | 51° or below | YES | 2¢ | 14% | 8% | $0 | center 53.67, market mean 54.39, lead 0d |
| +6¢ | KXHIGHTPHX-26DEC26-B66.5 | 66° to 67° | YES | 4¢ | 16% | 10% | $0 | center 68.75, market mean 69.25, lead 0d |
