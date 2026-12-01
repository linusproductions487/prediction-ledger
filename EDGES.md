# Model vs. market

Scanned 2026-12-01 21:38 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXAAAGASM-26DEC31-3.60 | Above 3.60 | NO | 70¢ | 6% | 18% | $100 |  |
| +11¢ | KXAAAGASM-26DEC31-3.10 | Above 3.10 | NO | 7¢ | 70% | 82% | $100 |  |
| +10¢ | KXAAAGASD-26DEC02-3.5000 | Above 3.5000 | NO | 78¢ | 0% | 12% | $100 |  |
| +8¢ | KXHIGHTSEA-26DEC02-B49.5 | 49° to 50° | NO | 56¢ | 25% | 36% | $100 | center 48.57, market mean 48.6, lead 1d |
| +7¢ | KXAAAGASM-26DEC31-3.70 | Above 3.70 | NO | 83¢ | 2% | 10% | $100 |  |
| +7¢ | KXAAAGASM-26DEC31-3.00 | Above 3.00 | NO | 4¢ | 82% | 89% | $100 |  |
| +6¢ | KXHIGHCHI-26DEC02-T53 | 52° or below | YES | 19¢ | 36% | 25% | $100 | center 53.24, market mean 54.31, lead 1d |
| +6¢ | KXAAAGASW-26DEC07-3.5400 | Above 3.5400 | NO | 88¢ | 0% | 6% | $100 |  |
| +5¢ | KXHIGHNY-26DEC02-B50.5 | 50° to 51° | NO | 57¢ | 29% | 38% | $100 | center 49.27, market mean 49.61, lead 1d |
| +5¢ | KXHIGHMIA-26DEC02-B86.5 | 86° to 87° | NO | 80¢ | 8% | 15% | $100 | center 82.85, market mean 84.65, lead 1d |
| +5¢ | KXHIGHNY-26DEC02-B48.5 | 48° to 49° | NO | 54¢ | 32% | 41% | $100 | center 49.27, market mean 49.61, lead 1d |
| +5¢ | KXHIGHTATL-26DEC02-B63.5 | 63° to 64° | NO | 47¢ | 36% | 48% | $100 | center 63.32, market mean 63.87, lead 1d |
| +5¢ | KXHIGHTDAL-26DEC02-B73.5 | 73° to 74° | NO | 59¢ | 24% | 36% | $100 | center 73.08, market mean 72.7, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +23¢ | KXAAAGASD-26DEC02-3.4900 | Above 3.4900 | NO | 6¢ | 0% | 71% | $0 |  |
| +21¢ | KXAAAGASW-26DEC07-3.4400 | Above 3.4400 | NO | 3¢ | 12% | 76% | $0 |  |
| +20¢ | KXAAAGASW-26DEC07-3.4600 | Above 3.4600 | NO | 13¢ | 4% | 67% | $0 |  |
| +18¢ | KXAAAGASD-26DEC02-3.4950 | Above 3.4950 | NO | 25¢ | 0% | 57% | $0 |  |
| +18¢ | KXAAAGASW-26DEC07-3.4800 | Above 3.4800 | NO | 26¢ | 1% | 56% | $0 |  |
| +15¢ | KXHIGHTOKC-26DEC01-T62 | 61° or below | NO | 6¢ | 27% | 79% | $0 | center 62.24, market mean 60.7, lead 0d |
| +13¢ | KXHIGHTSEA-26DEC01-B50.5 | 50° to 51° | NO | 4¢ | 42% | 83% | $0 | center 50.97, market mean 50.61, lead 0d |
| +13¢ | KXHIGHDEN-26DEC01-B58.5 | 58° to 59° | NO | 7¢ | 40% | 80% | $0 | center 59.0, market mean 58.61, lead 0d |
| +12¢ | KXHIGHTSFO-26DEC01-B62.5 | 62° to 63° | NO | 36¢ | 40% | 52% | $0 | center 61.37, market mean 62.02, lead 0d |
| +11¢ | KXAAAGASW-26DEC07-3.5000 | Above 3.5000 | NO | 54¢ | 0% | 35% | $0 |  |
| +11¢ | KXHIGHTDAL-26DEC01-B72.5 | 72° to 73° | NO | 2¢ | 54% | 87% | $0 | center 71.6, market mean 72.47, lead 0d |
| +10¢ | KXHIGHTHOU-26DEC01-B74.5 | 74° to 75° | NO | 4¢ | 49% | 85% | $0 | center 75.2, market mean 74.54, lead 0d |
| +10¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | NO | 35¢ | 23% | 55% | $0 |  |
| +10¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 21¢ | 37% | 69% | $0 |  |
| +9¢ | KXHIGHTSATX-26DEC01-B72.5 | 72° to 73° | YES | 16¢ | 36% | 25% | $0 | center 73.88, market mean 74.19, lead 0d |
| +9¢ | KXHIGHTSFO-26DEC02-B64.5 | 64° to 65° | NO | 41¢ | 21% | 50% | $0 | center 62.27, market mean 63.95, lead 1d |
| +9¢ | KXAAAGASM-26DEC31-3.20 | Above 3.20 | NO | 9¢ | 54% | 82% | $0 |  |
| +9¢ | KXHIGHMIA-26DEC02-B84.5 | 84° to 85° | NO | 36¢ | 28% | 55% | $0 | center 82.85, market mean 84.65, lead 1d |
| +8¢ | KXAAAGASM-26DEC31-3.50 | Above 3.50 | NO | 54¢ | 12% | 38% | $0 |  |
| +8¢ | KXHIGHTSATX-26DEC01-B74.5 | 74° to 75° | NO | 20¢ | 36% | 72% | $0 | center 73.88, market mean 74.19, lead 0d |
| +7¢ | KXHIGHNY-26DEC01-B48.5 | 48° to 49° | NO | 5¢ | 65% | 88% | $0 | center 48.9, market mean 48.52, lead 0d |
| +7¢ | KXHIGHTSEA-26DEC01-B52.5 | 52° to 53° | YES | 5¢ | 33% | 12% | $0 | center 50.97, market mean 50.61, lead 0d |
| +7¢ | KXAAAGASW-26DEC07-3.5200 | Above 3.5200 | NO | 72¢ | 0% | 21% | $0 |  |
| +6¢ | KXHIGHNY-26DEC01-B50.5 | 50° to 51° | YES | 4¢ | 33% | 10% | $0 | center 48.9, market mean 48.52, lead 0d |
| +6¢ | KXHIGHDEN-26DEC01-B60.5 | 60° to 61° | YES | 8¢ | 34% | 14% | $0 | center 59.0, market mean 58.61, lead 0d |
| +6¢ | KXHIGHMIA-26DEC02-B82.5 | 82° to 83° | YES | 13¢ | 38% | 19% | $0 | center 82.85, market mean 84.65, lead 1d |
| +6¢ | KXHIGHPHIL-26DEC02-B51.5 | 51° to 52° | NO | 41¢ | 34% | 53% | $0 | center 52.13, market mean 52.11, lead 1d |
| +6¢ | KXHIGHTOKC-26DEC01-B62.5 | 62° to 63° | YES | 5¢ | 33% | 10% | $0 | center 62.24, market mean 60.7, lead 0d |
| +5¢ | KXHIGHTSFO-26DEC01-B60.5 | 60° to 61° | YES | 31¢ | 42% | 36% | $0 | center 61.37, market mean 62.02, lead 0d |
| +5¢ | KXHIGHCHI-26DEC02-B55.5 | 55° to 56° | NO | 64¢ | 21% | 31% | $100 | center 53.24, market mean 54.31, lead 1d |
| +5¢ | KXHIGHLAX-26DEC02-B69.5 | 69° to 70° | NO | 53¢ | 34% | 42% | $100 | center 68.31, market mean 68.98, lead 1d |
| +4¢ | KXHIGHTSFO-26DEC02-B60.5 | 60° to 61° | YES | 11¢ | 27% | 15% | $100 | center 62.27, market mean 63.95, lead 1d |
| +4¢ | KXHIGHMIA-26DEC02-B80.5 | 80° to 81° | YES | 7¢ | 20% | 11% | $100 | center 82.85, market mean 84.65, lead 1d |
| +3¢ | KXHIGHNY-26DEC02-T48 | 47° or below | YES | 9¢ | 22% | 12% | $100 | center 49.27, market mean 49.61, lead 1d |
| +3¢ | KXHIGHDEN-26DEC02-B54.5 | 54° to 55° | NO | 71¢ | 16% | 26% | $100 | center 56.13, market mean 55.08, lead 1d |
| +3¢ | KXHIGHTATL-26DEC02-B61.5 | 61° to 62° | YES | 12¢ | 24% | 15% | $100 | center 63.32, market mean 63.87, lead 1d |
| +3¢ | KXHIGHTBOS-26DEC02-B46.5 | 46° to 47° | NO | 65¢ | 22% | 32% | $100 | center 44.49, market mean 45.43, lead 1d |
| +2¢ | KXHIGHTOKC-26DEC02-B70.5 | 70° to 71° | NO | 57¢ | 34% | 41% | $100 | center 70.74, market mean 69.89, lead 1d |
| +2¢ | KXHIGHTBOS-26DEC02-B42.5 | 42° to 43° | YES | 13¢ | 25% | 15% | $100 | center 44.49, market mean 45.43, lead 1d |
| +2¢ | KXHIGHTBOS-26DEC02-B44.5 | 44° to 45° | NO | 58¢ | 31% | 40% | $100 | center 44.49, market mean 45.43, lead 1d |
