# Model vs. market

Scanned 2026-12-03 07:03 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +7¢ | KXAAAGASW-26DEC07-3.4600 | Above 3.4600 | NO | 4¢ | 81% | 89% | $100 |  |
| +6¢ | KXHIGHLAX-26DEC03-B67.5 | 67° to 68° | NO | 44¢ | 40% | 50% | $100 | center 67.31, market mean 67.24, lead 1d |
| +6¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | NO | 28¢ | 59% | 66% | $100 |  |
| +6¢ | KXHIGHTLV-26DEC03-B60.5 | 60° to 61° | NO | 53¢ | 34% | 41% | $100 | center 60.91, market mean 61.33, lead 1d |
| +5¢ | KXAAAGASW-26DEC07-3.5200 | Above 3.5200 | NO | 80¢ | 9% | 15% | $100 |  |
| +5¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 14¢ | 75% | 81% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +13¢ | KXHIGHDEN-26DEC03-B41.5 | 41° to 42° | NO | 19¢ | 29% | 68% | $0 | center 42.24, market mean 42.0, lead 0d |
| +12¢ | KXHIGHTMIN-26DEC03-B50.5 | 50° to 51° | YES | 6¢ | 30% | 18% | $0 | center 48.64, market mean 47.46, lead 0d |
| +12¢ | KXHIGHTDAL-26DEC03-T71 | 70° or below | NO | 21¢ | 31% | 67% | $0 | center 72.12, market mean 70.25, lead 0d |
| +10¢ | KXHIGHTPHX-26DEC03-T65 | 64° or below | YES | 2¢ | 22% | 12% | $0 | center 66.06, market mean 66.62, lead 0d |
| +9¢ | KXHIGHMIA-26DEC03-B85.5 | 85° to 86° | NO | 26¢ | 36% | 65% | $0 | center 84.75, market mean 85.27, lead 0d |
| +9¢ | KXHIGHTSATX-26DEC03-B82.5 | 82° to 83° | YES | 3¢ | 22% | 12% | $0 | center 80.37, market mean 78.87, lead 0d |
| +9¢ | KXHIGHTMIN-26DEC03-T48 | 47° or below | NO | 34¢ | 30% | 57% | $0 | center 48.64, market mean 47.46, lead 0d |
| +8¢ | KXHIGHTPHX-26DEC03-B67.5 | 67° to 68° | NO | 52¢ | 30% | 39% | $0 | center 66.06, market mean 66.62, lead 0d |
| +8¢ | KXHIGHCHI-26DEC03-B59.5 | 59° to 60° | NO | 47¢ | 34% | 45% | $0 | center 58.47, market mean 58.88, lead 0d |
| +8¢ | KXHIGHTBOS-26DEC03-B52.5 | 52° to 53° | YES | 2¢ | 18% | 10% | $0 | center 55.04, market mean 56.2, lead 0d |
| +8¢ | KXHIGHTBOS-26DEC03-B56.5 | 56° to 57° | NO | 37¢ | 30% | 55% | $0 | center 55.04, market mean 56.2, lead 0d |
| +8¢ | KXHIGHTHOU-26DEC03-B82.5 | 82° to 83° | NO | 64¢ | 20% | 28% | $0 | center 79.63, market mean 81.12, lead 0d |
| +8¢ | KXHIGHTOKC-26DEC03-B70.5 | 70° to 71° | YES | 6¢ | 22% | 14% | $0 | center 68.23, market mean 66.55, lead 0d |
| +7¢ | KXHIGHTNOLA-26DEC03-B78.5 | 78° to 79° | NO | 48¢ | 35% | 45% | $0 | center 77.81, market mean 78.21, lead 0d |
| +7¢ | KXHIGHTSATX-26DEC03-B78.5 | 78° to 79° | NO | 41¢ | 24% | 52% | $0 | center 80.37, market mean 78.87, lead 0d |
| +7¢ | KXAAAGASW-26DEC07-3.4800 | Above 3.4800 | NO | 14¢ | 55% | 79% | $0 |  |
| +7¢ | KXHIGHMIA-26DEC03-B83.5 | 83° to 84° | YES | 17¢ | 32% | 24% | $0 | center 84.75, market mean 85.27, lead 0d |
| +7¢ | KXHIGHPHIL-26DEC03-B57.5 | 57° to 58° | NO | 34¢ | 38% | 59% | $0 | center 57.68, market mean 57.8, lead 0d |
| +7¢ | KXHIGHTOKC-26DEC03-B66.5 | 66° to 67° | NO | 59¢ | 24% | 34% | $0 | center 68.23, market mean 66.55, lead 0d |
| +6¢ | KXHIGHTOKC-26DEC03-T66 | 65° or below | NO | 72¢ | 13% | 22% | $0 | center 68.23, market mean 66.55, lead 0d |
| +6¢ | KXHIGHTBOS-26DEC03-B54.5 | 54° to 55° | YES | 24¢ | 37% | 30% | $0 | center 55.04, market mean 56.2, lead 0d |
| +6¢ | KXHIGHTOKC-26DEC03-B68.5 | 68° to 69° | YES | 20¢ | 33% | 26% | $0 | center 68.23, market mean 66.55, lead 0d |
| +6¢ | KXHIGHTDAL-26DEC03-B73.5 | 73° to 74° | YES | 8¢ | 22% | 14% | $0 | center 72.12, market mean 70.25, lead 0d |
| +6¢ | KXHIGHNY-26DEC03-T54 | 53° or below | YES | 3¢ | 15% | 9% | $0 | center 55.55, market mean 55.63, lead 0d |
| +6¢ | KXHIGHAUS-26DEC03-B83.5 | 83° to 84° | YES | 3¢ | 15% | 9% | $0 | center 80.37, market mean 79.6, lead 0d |
| +6¢ | KXAAAGASW-26DEC07-3.5000 | Above 3.5000 | NO | 47¢ | 28% | 47% | $0 |  |
| +6¢ | KXHIGHTDAL-26DEC03-B75.5 | 75° to 76° | YES | 3¢ | 15% | 9% | $0 | center 72.12, market mean 70.25, lead 0d |
| +6¢ | KXHIGHCHI-26DEC03-T57 | 56° or below | YES | 5¢ | 16% | 10% | $0 | center 58.47, market mean 58.88, lead 0d |
| +6¢ | KXHIGHTHOU-26DEC03-B80.5 | 80° to 81° | NO | 58¢ | 28% | 36% | $0 | center 79.63, market mean 81.12, lead 0d |
| +5¢ | KXHIGHTDC-26DEC03-B59.5 | 59° to 60° | NO | 53¢ | 31% | 42% | $0 | center 60.5, market mean 59.73, lead 0d |
| +5¢ | KXHIGHTDC-26DEC03-B63.5 | 63° to 64° | YES | 3¢ | 14% | 8% | $0 | center 60.5, market mean 59.73, lead 0d |
| +5¢ | KXHIGHNY-26DEC03-B56.5 | 56° to 57° | NO | 55¢ | 33% | 40% | $0 | center 55.55, market mean 55.63, lead 0d |
| +5¢ | KXHIGHTSEA-26DEC03-B46.5 | 46° to 47° | NO | 48¢ | 25% | 47% | $0 | center 47.5, market mean 47.39, lead 1d |
| +4¢ | KXHIGHTLV-26DEC03-B62.5 | 62° to 63° | NO | 62¢ | 27% | 35% | $100 | center 60.91, market mean 61.33, lead 1d |
| -2¢ | KXHIGHTLV-26DEC03-B58.5 | 58° to 59° | YES | 15¢ | 20% | 14% | $100 | center 60.91, market mean 61.33, lead 1d |
| -2¢ | KXHIGHTSEA-26DEC03-B44.5 | 44° to 45° | YES | 11¢ | 17% | 9% | $100 | center 47.5, market mean 47.39, lead 1d |
| -5¢ | KXHIGHTSEA-26DEC03-B50.5 | 50° to 51° | YES | 14¢ | 15% | 9% | $100 | center 47.5, market mean 47.39, lead 1d |
