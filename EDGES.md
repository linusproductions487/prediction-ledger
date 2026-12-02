# Model vs. market

Scanned 2026-12-02 21:39 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXAAAGASW-26DEC07-3.5200 | Above 3.5200 | NO | 68¢ | 9% | 21% | $100 |  |
| +8¢ | KXAAAGASW-26DEC07-3.4600 | Above 3.4600 | NO | 2¢ | 81% | 90% | $100 |  |
| +7¢ | KXHIGHDEN-26DEC03-T41 | 40° or below | YES | 30¢ | 48% | 37% | $100 | center 40.99, market mean 41.74, lead 1d |
| +6¢ | KXAAAGASM-26DEC31-3.50 | Above 3.50 | NO | 45¢ | 42% | 49% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | NO | 28¢ | 59% | 66% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +21¢ | KXAAAGASD-26DEC03-3.5000 | Above 3.5000 | NO | 8¢ | 5% | 71% | $0 |  |
| +17¢ | KXHIGHDEN-26DEC02-B54.5 | 54° to 55° | NO | 8¢ | 17% | 75% | $0 | center 57.74, market mean 54.61, lead 0d |
| +16¢ | KXHIGHTDAL-26DEC02-B73.5 | 73° to 74° | NO | 3¢ | 33% | 81% | $0 | center 74.32, market mean 73.58, lead 0d |
| +14¢ | KXHIGHAUS-26DEC02-B77.5 | 77° to 78° | NO | 5¢ | 33% | 81% | $0 | center 78.92, market mean 77.59, lead 0d |
| +14¢ | KXHIGHTSATX-26DEC02-B75.5 | 75° to 76° | NO | 11¢ | 21% | 75% | $0 | center 77.62, market mean 75.72, lead 0d |
| +13¢ | KXHIGHTSEA-26DEC02-B49.5 | 49° to 50° | NO | 4¢ | 41% | 83% | $0 | center 48.75, market mean 49.55, lead 0d |
| +13¢ | KXHIGHTLV-26DEC02-B62.5 | 62° to 63° | NO | 8¢ | 31% | 79% | $0 | center 59.86, market mean 62.51, lead 0d |
| +11¢ | KXHIGHDEN-26DEC02-B56.5 | 56° to 57° | YES | 4¢ | 27% | 15% | $0 | center 57.74, market mean 54.61, lead 0d |
| +11¢ | KXAAAGASW-26DEC07-3.5000 | Above 3.5000 | NO | 26¢ | 28% | 63% | $0 |  |
| +11¢ | KXHIGHLAX-26DEC02-B69.5 | 69° to 70° | NO | 3¢ | 50% | 86% | $0 | center 68.16, market mean 69.54, lead 0d |
| +11¢ | KXHIGHAUS-26DEC02-B79.5 | 79° to 80° | YES | 4¢ | 48% | 15% | $0 | center 78.92, market mean 77.59, lead 0d |
| +9¢ | KXAAAGASW-26DEC07-3.4800 | Above 3.4800 | NO | 7¢ | 55% | 84% | $0 |  |
| +9¢ | KXHIGHMIA-26DEC03-B85.5 | 85° to 86° | NO | 28¢ | 35% | 63% | $0 | center 84.75, market mean 85.34, lead 1d |
| +9¢ | KXHIGHTSFO-26DEC02-B64.5 | 64° to 65° | NO | 8¢ | 49% | 83% | $0 | center 62.69, market mean 64.6, lead 0d |
| +8¢ | KXHIGHCHI-26DEC02-B55.5 | 55° to 56° | NO | 2¢ | 63% | 90% | $0 | center 55.4, market mean 55.55, lead 0d |
| +8¢ | KXHIGHCHI-26DEC02-B57.5 | 57° to 58° | YES | 2¢ | 19% | 10% | $0 | center 55.4, market mean 55.55, lead 0d |
| +8¢ | KXHIGHNY-26DEC03-T54 | 53° or below | YES | 3¢ | 36% | 11% | $0 | center 54.35, market mean 55.77, lead 1d |
| +8¢ | KXHIGHTBOS-26DEC03-B56.5 | 56° to 57° | NO | 42¢ | 24% | 50% | $0 | center 54.54, market mean 56.32, lead 1d |
| +8¢ | KXHIGHTMIN-26DEC03-T48 | 47° or below | NO | 31¢ | 29% | 61% | $0 | center 48.69, market mean 47.48, lead 1d |
| +7¢ | KXHIGHDEN-26DEC03-B41.5 | 41° to 42° | NO | 52¢ | 18% | 41% | $0 | center 40.99, market mean 41.74, lead 1d |
| +7¢ | KXHIGHPHIL-26DEC03-B57.5 | 57° to 58° | NO | 35¢ | 35% | 58% | $0 | center 57.03, market mean 57.54, lead 1d |
| +7¢ | KXHIGHAUS-26DEC03-T77 | 76° or below | YES | 5¢ | 33% | 12% | $0 | center 77.77, market mean 79.7, lead 1d |
| +6¢ | KXHIGHTSEA-26DEC02-B51.5 | 51° to 52° | YES | 5¢ | 18% | 11% | $0 | center 48.75, market mean 49.55, lead 0d |
| +6¢ | KXHIGHNY-26DEC03-B56.5 | 56° to 57° | NO | 51¢ | 22% | 43% | $0 | center 54.35, market mean 55.77, lead 1d |
| +6¢ | KXHIGHTDAL-26DEC02-B75.5 | 75° to 76° | YES | 4¢ | 31% | 10% | $0 | center 74.32, market mean 73.58, lead 0d |
| +6¢ | KXHIGHTSFO-26DEC03-B59.5 | 59° to 60° | NO | 38¢ | 35% | 56% | $0 | center 58.64, market mean 59.06, lead 1d |
| +6¢ | KXAAAGASD-26DEC03-3.5050 | Above 3.5050 | NO | 73¢ | 0% | 21% | $0 |  |
| +6¢ | KXHIGHLAX-26DEC03-B67.5 | 67° to 68° | NO | 42¢ | 33% | 52% | $0 | center 66.76, market mean 67.58, lead 1d |
| +5¢ | KXHIGHTDAL-26DEC03-T71 | 70° or below | NO | 30¢ | 42% | 65% | $0 | center 71.07, market mean 70.3, lead 1d |
| +5¢ | KXHIGHTSATX-26DEC02-B77.5 | 77° to 78° | YES | 10¢ | 40% | 15% | $0 | center 77.62, market mean 75.72, lead 0d |
| +5¢ | KXHIGHTSEA-26DEC03-B46.5 | 46° to 47° | NO | 57¢ | 26% | 38% | $100 | center 47.3, market mean 47.44, lead 1d |
| +4¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 15¢ | 75% | 81% | $100 |  |
| +3¢ | KXHIGHTLV-26DEC03-B60.5 | 60° to 61° | NO | 55¢ | 33% | 42% | $100 | center 61.21, market mean 61.17, lead 1d |
| +3¢ | KXHIGHTMIN-26DEC03-B50.5 | 50° to 51° | YES | 16¢ | 29% | 19% | $100 | center 48.69, market mean 47.48, lead 1d |
| +2¢ | KXHIGHMIA-26DEC03-B83.5 | 83° to 84° | YES | 20¢ | 31% | 22% | $100 | center 84.75, market mean 85.34, lead 1d |
| +2¢ | KXHIGHLAX-26DEC03-B65.5 | 65° to 66° | YES | 21¢ | 30% | 23% | $100 | center 66.76, market mean 67.58, lead 1d |
| +2¢ | KXHIGHTATL-26DEC03-B66.5 | 66° to 67° | YES | 20¢ | 30% | 22% | $100 | center 64.7, market mean 63.76, lead 1d |
| +2¢ | KXHIGHTBOS-26DEC03-B52.5 | 52° to 53° | YES | 11¢ | 23% | 13% | $100 | center 54.54, market mean 56.32, lead 1d |
| +1¢ | KXHIGHTATL-26DEC03-B62.5 | 62° to 63° | NO | 74¢ | 17% | 25% | $100 | center 64.7, market mean 63.76, lead 1d |
| +0¢ | KXHIGHTOKC-26DEC03-B66.5 | 66° to 67° | NO | 69¢ | 23% | 31% | $100 | center 65.18, market mean 67.06, lead 1d |
