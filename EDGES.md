# Model vs. market

Scanned 2026-12-13 13:18 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXAAAGASM-26DEC31-3.50 | Above 3.50 | YES | 4¢ | 24% | 14% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.20 | Above 3.20 | YES | 78¢ | 90% | 83% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +14¢ | KXHIGHTSATX-26DEC13-T68 | 67° or below | NO | 18¢ | 26% | 68% | $0 | center 69.41, market mean 66.95, lead 0d |
| +13¢ | KXHIGHTATL-26DEC13-T57 | 56° or below | NO | 41¢ | 4% | 46% | $0 | center 59.95, market mean 56.69, lead 0d |
| +12¢ | KXHIGHTSATX-26DEC13-B70.5 | 70° to 71° | YES | 2¢ | 25% | 13% | $0 | center 69.41, market mean 66.95, lead 0d |
| +11¢ | KXHIGHPHIL-26DEC13-B54.5 | 54° to 55° | YES | 11¢ | 34% | 22% | $0 | center 55.45, market mean 56.7, lead 0d |
| +11¢ | KXHIGHTOKC-26DEC13-B46.5 | 46° to 47° | YES | 4¢ | 27% | 15% | $0 | center 44.87, market mean 43.33, lead 0d |
| +11¢ | KXHIGHTPHX-26DEC13-B64.5 | 64° to 65° | YES | 8¢ | 31% | 19% | $0 | center 63.12, market mean 61.9, lead 0d |
| +11¢ | KXHIGHTSFO-26DEC13-B57.5 | 57° to 58° | NO | 41¢ | 36% | 48% | $0 | center 56.85, market mean 57.8, lead 0d |
| +10¢ | KXHIGHNY-26DEC13-B55.5 | 55° to 56° | NO | 46¢ | 33% | 44% | $0 | center 54.42, market mean 54.84, lead 0d |
| +10¢ | KXHIGHTPHX-26DEC13-T62 | 61° or below | NO | 59¢ | 21% | 31% | $0 | center 63.12, market mean 61.9, lead 0d |
| +10¢ | KXHIGHTOKC-26DEC13-B42.5 | 42° to 43° | NO | 36¢ | 24% | 54% | $0 | center 44.87, market mean 43.33, lead 0d |
| +10¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 9¢ | 49% | 19% | $0 |  |
| +10¢ | KXHIGHAUS-26DEC13-B66.5 | 66° to 67° | YES | 5¢ | 25% | 15% | $0 | center 64.42, market mean 63.47, lead 0d |
| +9¢ | KXHIGHPHIL-26DEC13-B56.5 | 56° to 57° | NO | 27¢ | 34% | 64% | $0 | center 55.45, market mean 56.7, lead 0d |
| +9¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | YES | 32¢ | 74% | 41% | $0 |  |
| +9¢ | KXHIGHTLV-26DEC13-B50.5 | 50° to 51° | NO | 44¢ | 37% | 47% | $0 | center 50.88, market mean 49.88, lead 0d |
| +9¢ | KXHIGHTDC-26DEC13-B57.5 | 57° to 58° | NO | 43¢ | 38% | 48% | $0 | center 57.18, market mean 57.11, lead 0d |
| +9¢ | KXHIGHLAX-26DEC13-B68.5 | 68° to 69° | NO | 49¢ | 33% | 42% | $0 | center 67.6, market mean 67.75, lead 0d |
| +9¢ | KXHIGHMIA-26DEC13-B81.5 | 81° to 82° | NO | 32¢ | 32% | 59% | $0 | center 82.79, market mean 81.72, lead 0d |
| +9¢ | KXHIGHTHOU-26DEC13-B74.5 | 74° to 75° | YES | 6¢ | 24% | 15% | $0 | center 72.56, market mean 70.45, lead 0d |
| +9¢ | KXHIGHTBOS-26DEC13-B49.5 | 49° to 50° | NO | 33¢ | 31% | 58% | $0 | center 50.87, market mean 49.76, lead 0d |
| +9¢ | KXHIGHTMIN-26DEC13-B29.5 | 29° to 30° | NO | 30¢ | 34% | 61% | $0 | center 30.48, market mean 29.38, lead 0d |
| +8¢ | KXHIGHTDAL-26DEC13-T53 | 52° or below | NO | 65¢ | 18% | 27% | $0 | center 54.56, market mean 53.34, lead 0d |
| +8¢ | KXHIGHDEN-26DEC13-B32.5 | 32° to 33° | YES | 3¢ | 20% | 11% | $0 | center 34.85, market mean 35.16, lead 0d |
| +8¢ | KXHIGHTNOLA-26DEC13-B67.5 | 67° to 68° | NO | 61¢ | 22% | 31% | $0 | center 69.32, market mean 68.23, lead 0d |
| +8¢ | KXHIGHTBOS-26DEC13-B51.5 | 51° to 52° | YES | 20¢ | 36% | 28% | $0 | center 50.87, market mean 49.76, lead 0d |
| +8¢ | KXHIGHTHOU-26DEC13-B72.5 | 72° to 73° | YES | 20¢ | 36% | 28% | $0 | center 72.56, market mean 70.45, lead 0d |
| +8¢ | KXHIGHTDAL-26DEC13-B57.5 | 57° to 58° | YES | 2¢ | 18% | 10% | $0 | center 54.56, market mean 53.34, lead 0d |
| +7¢ | KXAAAGASD-26DEC14-3.4200 | Above 3.4200 | YES | 3¢ | 34% | 10% | $0 |  |
| +7¢ | KXAAAGASW-26DEC14-3.4200 | Above 3.4200 | YES | 3¢ | 34% | 10% | $0 |  |
| +7¢ | KXHIGHCHI-26DEC13-T44 | 43° or below | NO | 44¢ | 26% | 49% | $0 | center 44.84, market mean 43.52, lead 0d |
| +7¢ | KXHIGHMIA-26DEC13-B83.5 | 83° to 84° | YES | 21¢ | 36% | 28% | $0 | center 82.79, market mean 81.72, lead 0d |
| +7¢ | KXHIGHTSFO-26DEC13-B55.5 | 55° to 56° | YES | 16¢ | 31% | 23% | $0 | center 56.85, market mean 57.8, lead 0d |
| +7¢ | KXHIGHMIA-26DEC13-B85.5 | 85° to 86° | YES | 2¢ | 16% | 9% | $0 | center 82.79, market mean 81.72, lead 0d |
| +7¢ | KXHIGHTSEA-26DEC13-B51.5 | 51° to 52° | YES | 2¢ | 16% | 9% | $0 | center 48.61, market mean 48.29, lead 0d |
| +7¢ | KXHIGHTLV-26DEC13-T50 | 49° or below | NO | 61¢ | 25% | 32% | $0 | center 50.88, market mean 49.88, lead 0d |
| +7¢ | KXHIGHTHOU-26DEC13-T70 | 69° or below | NO | 64¢ | 8% | 29% | $0 | center 72.56, market mean 70.45, lead 0d |
| +7¢ | KXHIGHAUS-26DEC13-B62.5 | 62° to 63° | NO | 47¢ | 25% | 46% | $0 | center 64.42, market mean 63.47, lead 0d |
| +6¢ | KXHIGHTHOU-26DEC13-B70.5 | 70° to 71° | NO | 61¢ | 23% | 32% | $0 | center 72.56, market mean 70.45, lead 0d |
| +6¢ | KXHIGHTSEA-26DEC13-B47.5 | 47° to 48° | NO | 44¢ | 29% | 50% | $0 | center 48.61, market mean 48.29, lead 0d |
| +6¢ | KXHIGHTSEA-26DEC13-B45.5 | 45° to 46° | YES | 2¢ | 15% | 8% | $0 | center 48.61, market mean 48.29, lead 0d |
