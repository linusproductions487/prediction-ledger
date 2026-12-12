# Model vs. market

Scanned 2026-12-12 05:48 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXHIGHDEN-26DEC12-B36.5 | 36° to 37° | NO | 50¢ | 30% | 40% | $100 | center 35.23, market mean 35.68, lead 1d |
| +7¢ | KXAAAGASM-26DEC31-3.20 | Above 3.20 | YES | 78¢ | 93% | 85% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.60 | Above 3.60 | YES | 2¢ | 15% | 8% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +14¢ | KXAAAGASW-26DEC14-3.4250 | Above 3.4250 | YES | 7¢ | 68% | 21% | $0 |  |
| +12¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 10¢ | 58% | 22% | $0 |  |
| +11¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | YES | 36¢ | 80% | 47% | $0 |  |
| +10¢ | KXHIGHTSEA-26DEC12-B43.5 | 43° to 44° | NO | 28¢ | 29% | 62% | $0 | center 43.77, market mean 43.43, lead 1d |
| +10¢ | KXHIGHTBOS-26DEC12-B48.5 | 48° to 49° | NO | 23¢ | 34% | 67% | $0 | center 47.54, market mean 48.13, lead 0d |
| +10¢ | KXHIGHTSFO-26DEC12-B57.5 | 57° to 58° | NO | 26¢ | 33% | 64% | $0 | center 56.76, market mean 57.61, lead 1d |
| +9¢ | KXHIGHTPHX-26DEC12-B68.5 | 68° to 69° | NO | 24¢ | 35% | 67% | $0 | center 69.36, market mean 68.87, lead 1d |
| +9¢ | KXHIGHTDC-26DEC12-B51.5 | 51° to 52° | NO | 23¢ | 38% | 68% | $0 | center 51.14, market mean 51.93, lead 0d |
| +8¢ | KXHIGHPHIL-26DEC12-B46.5 | 46° to 47° | YES | 4¢ | 22% | 13% | $0 | center 48.7, market mean 49.32, lead 0d |
| +8¢ | KXHIGHTLV-26DEC12-B53.5 | 53° to 54° | NO | 36¢ | 31% | 56% | $0 | center 54.9, market mean 54.31, lead 1d |
| +8¢ | KXHIGHMIA-26DEC12-B77.5 | 77° to 78° | NO | 46¢ | 36% | 46% | $0 | center 78.17, market mean 78.28, lead 0d |
| +8¢ | KXHIGHNY-26DEC12-B48.5 | 48° to 49° | NO | 31¢ | 37% | 61% | $0 | center 47.96, market mean 48.1, lead 0d |
| +8¢ | KXHIGHPHIL-26DEC12-B50.5 | 50° to 51° | NO | 57¢ | 27% | 35% | $0 | center 48.7, market mean 49.32, lead 0d |
| +7¢ | KXHIGHTOKC-26DEC12-B56.5 | 56° to 57° | NO | 48¢ | 21% | 45% | $0 | center 56.52, market mean 55.98, lead 1d |
| +7¢ | KXAAAGASM-26DEC31-3.50 | Above 3.50 | YES | 3¢ | 34% | 10% | $0 |  |
| +7¢ | KXHIGHAUS-26DEC12-B78.5 | 78° to 79° | NO | 39¢ | 32% | 54% | $0 | center 79.22, market mean 78.32, lead 1d |
| +7¢ | KXHIGHTATL-26DEC12-B55.5 | 55° to 56° | NO | 37¢ | 35% | 56% | $0 | center 56.08, market mean 55.65, lead 0d |
| +7¢ | KXHIGHTBOS-26DEC12-B46.5 | 46° to 47° | YES | 20¢ | 34% | 27% | $0 | center 47.54, market mean 48.13, lead 0d |
| +6¢ | KXHIGHNY-26DEC12-B50.5 | 50° to 51° | YES | 5¢ | 18% | 11% | $0 | center 47.96, market mean 48.1, lead 0d |
| +6¢ | KXHIGHPHIL-26DEC12-B48.5 | 48° to 49° | NO | 48¢ | 38% | 46% | $0 | center 48.7, market mean 49.32, lead 0d |
| +6¢ | KXHIGHTDC-26DEC12-B49.5 | 49° to 50° | YES | 2¢ | 28% | 8% | $0 | center 51.14, market mean 51.93, lead 0d |
| +6¢ | KXHIGHMIA-26DEC12-B75.5 | 75° to 76° | YES | 4¢ | 16% | 10% | $0 | center 78.17, market mean 78.28, lead 0d |
| +5¢ | KXHIGHTBOS-26DEC12-B50.5 | 50° to 51° | YES | 3¢ | 14% | 8% | $0 | center 47.54, market mean 48.13, lead 0d |
| +5¢ | KXAAAGASW-26DEC14-3.4200 | Above 3.4200 | YES | 47¢ | 73% | 52% | $0 |  |
| +5¢ | KXHIGHTDAL-26DEC12-B76.5 | 76° to 77° | NO | 53¢ | 23% | 42% | $0 | center 74.42, market mean 75.43, lead 1d |
| +5¢ | KXHIGHLAX-26DEC12-B69.5 | 69° to 70° | NO | 51¢ | 35% | 44% | $100 | center 69.14, market mean 68.78, lead 1d |
| +4¢ | KXHIGHCHI-26DEC12-B55.5 | 55° to 56° | NO | 52¢ | 36% | 44% | $100 | center 56.28, market mean 56.31, lead 1d |
| +4¢ | KXHIGHLAX-26DEC12-B67.5 | 67° to 68° | NO | 61¢ | 27% | 35% | $100 | center 69.14, market mean 68.78, lead 1d |
| +4¢ | KXHIGHTSFO-26DEC12-B55.5 | 55° to 56° | YES | 17¢ | 30% | 21% | $100 | center 56.76, market mean 57.61, lead 1d |
| +3¢ | KXHIGHTHOU-26DEC12-B77.5 | 77° to 78° | NO | 60¢ | 28% | 37% | $100 | center 77.41, market mean 76.79, lead 1d |
| +2¢ | KXHIGHLAX-26DEC12-B71.5 | 71° to 72° | YES | 10¢ | 20% | 12% | $100 | center 69.14, market mean 68.78, lead 1d |
| +2¢ | KXHIGHTSATX-26DEC12-B74.5 | 74° to 75° | NO | 62¢ | 25% | 36% | $100 | center 76.6, market mean 75.66, lead 1d |
| +2¢ | KXHIGHAUS-26DEC12-B80.5 | 80° to 81° | YES | 19¢ | 29% | 21% | $100 | center 79.22, market mean 78.32, lead 1d |
| +2¢ | KXHIGHTDAL-26DEC12-B72.5 | 72° to 73° | YES | 12¢ | 23% | 13% | $100 | center 74.42, market mean 75.43, lead 1d |
| +1¢ | KXHIGHTDAL-26DEC12-B74.5 | 74° to 75° | NO | 60¢ | 32% | 39% | $100 | center 74.42, market mean 75.43, lead 1d |
| +0¢ | KXHIGHTOKC-26DEC12-B54.5 | 54° to 55° | NO | 71¢ | 19% | 29% | $100 | center 56.52, market mean 55.98, lead 1d |
| +0¢ | KXHIGHTSATX-26DEC12-B78.5 | 78° to 79° | YES | 13¢ | 22% | 13% | $100 | center 76.6, market mean 75.66, lead 1d |
| +0¢ | KXHIGHDEN-26DEC12-B32.5 | 32° to 33° | YES | 9¢ | 17% | 9% | $100 | center 35.23, market mean 35.68, lead 1d |
| -2¢ | KXHIGHCHI-26DEC12-B53.5 | 53° to 54° | YES | 12¢ | 16% | 10% | $100 | center 56.28, market mean 56.31, lead 1d |
| -3¢ | KXHIGHTNOLA-26DEC12-B68.5 | 68° to 69° | NO | 66¢ | 28% | 37% | $100 | center 69.02, market mean 67.88, lead 1d |
