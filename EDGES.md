# Model vs. market

Scanned 2026-12-02 02:10 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXAAAGASM-26DEC31-3.10 | Above 3.10 | NO | 6¢ | 70% | 82% | $100 |  |
| +8¢ | KXAAAGASM-26DEC31-3.70 | Above 3.70 | NO | 82¢ | 2% | 10% | $100 |  |
| +7¢ | KXHIGHCHI-26DEC02-T53 | 52° or below | YES | 12¢ | 30% | 19% | $100 | center 53.49, market mean 54.73, lead 1d |
| +6¢ | KXAAAGASW-26DEC07-3.5400 | Above 3.5400 | NO | 87¢ | 0% | 7% | $100 |  |
| +6¢ | KXHIGHTDAL-26DEC02-B73.5 | 73° to 74° | NO | 52¢ | 30% | 42% | $100 | center 73.43, market mean 73.36, lead 1d |
| +6¢ | KXHIGHNY-26DEC02-B50.5 | 50° to 51° | NO | 56¢ | 28% | 38% | $100 | center 49.27, market mean 49.66, lead 1d |
| +5¢ | KXHIGHNY-26DEC02-T48 | 47° or below | YES | 8¢ | 23% | 13% | $100 | center 49.27, market mean 49.66, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +24¢ | KXAAAGASD-26DEC02-3.4900 | Above 3.4900 | NO | 2¢ | 0% | 74% | $0 |  |
| +21¢ | KXAAAGASW-26DEC07-3.4400 | Above 3.4400 | NO | 3¢ | 12% | 76% | $0 |  |
| +20¢ | KXAAAGASW-26DEC07-3.4600 | Above 3.4600 | NO | 13¢ | 4% | 67% | $0 |  |
| +18¢ | KXAAAGASW-26DEC07-3.4800 | Above 3.4800 | NO | 26¢ | 1% | 56% | $0 |  |
| +16¢ | KXAAAGASD-26DEC02-3.4950 | Above 3.4950 | NO | 30¢ | 0% | 54% | $0 |  |
| +12¢ | KXAAAGASW-26DEC07-3.5000 | Above 3.5000 | NO | 50¢ | 0% | 38% | $0 |  |
| +10¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 19¢ | 37% | 70% | $0 |  |
| +10¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | NO | 33¢ | 23% | 57% | $0 |  |
| +10¢ | KXHIGHTDC-26DEC02-B54.5 | 54° to 55° | NO | 30¢ | 29% | 60% | $0 | center 54.9, market mean 54.89, lead 1d |
| +9¢ | KXHIGHPHIL-26DEC02-B51.5 | 51° to 52° | NO | 28¢ | 33% | 63% | $0 | center 52.28, market mean 52.05, lead 1d |
| +9¢ | KXHIGHTSFO-26DEC02-B64.5 | 64° to 65° | NO | 38¢ | 24% | 53% | $0 | center 62.47, market mean 64.03, lead 1d |
| +9¢ | KXAAAGASM-26DEC31-3.20 | Above 3.20 | NO | 9¢ | 54% | 82% | $0 |  |
| +9¢ | KXAAAGASM-26DEC31-3.50 | Above 3.50 | NO | 50¢ | 12% | 41% | $0 |  |
| +7¢ | KXHIGHMIA-26DEC02-B82.5 | 82° to 83° | YES | 7¢ | 38% | 14% | $0 | center 82.85, market mean 85.17, lead 1d |
| +7¢ | KXHIGHMIA-26DEC02-B86.5 | 86° to 87° | NO | 60¢ | 8% | 33% | $0 | center 82.85, market mean 85.17, lead 1d |
| +6¢ | KXHIGHMIA-26DEC02-B84.5 | 84° to 85° | NO | 46¢ | 28% | 48% | $0 | center 82.85, market mean 85.17, lead 1d |
| +6¢ | KXHIGHCHI-26DEC02-B55.5 | 55° to 56° | NO | 47¢ | 24% | 47% | $0 | center 53.49, market mean 54.73, lead 1d |
| +6¢ | KXAAAGASW-26DEC07-3.5200 | Above 3.5200 | NO | 75¢ | 0% | 19% | $0 |  |
| +6¢ | KXHIGHTSEA-26DEC02-B49.5 | 49° to 50° | NO | 47¢ | 25% | 48% | $0 | center 48.77, market mean 48.76, lead 1d |
| +6¢ | KXAAAGASM-26DEC31-3.60 | Above 3.60 | NO | 69¢ | 6% | 25% | $0 |  |
| +4¢ | KXHIGHTBOS-26DEC02-B44.5 | 44° to 45° | NO | 57¢ | 32% | 39% | $100 | center 44.49, market mean 45.45, lead 1d |
| +4¢ | KXHIGHLAX-26DEC02-T67 | 66° or below | YES | 8¢ | 18% | 12% | $100 | center 68.31, market mean 68.56, lead 1d |
| +4¢ | KXHIGHLAX-26DEC02-B69.5 | 69° to 70° | NO | 56¢ | 33% | 40% | $100 | center 68.31, market mean 68.56, lead 1d |
| +4¢ | KXHIGHNY-26DEC02-B48.5 | 48° to 49° | NO | 57¢ | 32% | 39% | $100 | center 49.27, market mean 49.66, lead 1d |
| +4¢ | KXHIGHTBOS-26DEC02-B46.5 | 46° to 47° | NO | 65¢ | 22% | 31% | $100 | center 44.49, market mean 45.45, lead 1d |
| +4¢ | KXHIGHTSFO-26DEC02-B60.5 | 60° to 61° | YES | 10¢ | 25% | 14% | $100 | center 62.47, market mean 64.03, lead 1d |
| +3¢ | KXHIGHTLV-26DEC02-T58 | 57° or below | YES | 13¢ | 24% | 16% | $100 | center 59.25, market mean 59.97, lead 1d |
| +3¢ | KXHIGHTATL-26DEC02-B65.5 | 65° to 66° | NO | 66¢ | 22% | 31% | $100 | center 63.32, market mean 64.08, lead 1d |
| +3¢ | KXHIGHTATL-26DEC02-B61.5 | 61° to 62° | YES | 13¢ | 25% | 16% | $100 | center 63.32, market mean 64.08, lead 1d |
| +2¢ | KXHIGHTATL-26DEC02-B63.5 | 63° to 64° | NO | 55¢ | 34% | 43% | $100 | center 63.32, market mean 64.08, lead 1d |
| +2¢ | KXHIGHTOKC-26DEC02-B70.5 | 70° to 71° | NO | 54¢ | 34% | 44% | $100 | center 70.59, market mean 70.13, lead 1d |
| +2¢ | KXHIGHTSFO-26DEC02-B62.5 | 62° to 63° | YES | 31¢ | 41% | 33% | $100 | center 62.47, market mean 64.03, lead 1d |
| +2¢ | KXHIGHTHOU-26DEC02-B75.5 | 75° to 76° | NO | 60¢ | 28% | 38% | $100 | center 77.0, market mean 76.26, lead 1d |
| +1¢ | KXHIGHTBOS-26DEC02-B42.5 | 42° to 43° | YES | 14¢ | 25% | 15% | $100 | center 44.49, market mean 45.45, lead 1d |
| +1¢ | KXHIGHAUS-26DEC02-B77.5 | 77° to 78° | NO | 50¢ | 42% | 49% | $100 | center 77.99, market mean 77.51, lead 1d |
| +0¢ | KXHIGHTHOU-26DEC02-B79.5 | 79° to 80° | YES | 11¢ | 19% | 11% | $100 | center 77.0, market mean 76.26, lead 1d |
| -0¢ | KXHIGHTSATX-26DEC02-B79.5 | 79° to 80° | YES | 12¢ | 19% | 12% | $100 | center 76.68, market mean 76.43, lead 1d |
| -0¢ | KXHIGHTPHX-26DEC02-B64.5 | 64° to 65° | NO | 63¢ | 26% | 37% | $100 | center 64.7, market mean 64.66, lead 1d |
| -0¢ | KXHIGHPHIL-26DEC02-B49.5 | 49° to 50° | YES | 10¢ | 17% | 10% | $100 | center 52.28, market mean 52.05, lead 1d |
| -1¢ | KXHIGHTSATX-26DEC02-T75 | 74° or below | YES | 16¢ | 22% | 15% | $100 | center 76.68, market mean 76.43, lead 1d |
