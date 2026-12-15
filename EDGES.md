# Model vs. market

Scanned 2026-12-15 10:00 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXAAAGASW-26DEC21-3.4000 | Above 3.4000 | YES | 5¢ | 27% | 15% | $100 |  |
| +7¢ | KXAAAGASW-26DEC21-3.3200 | Above 3.3200 | YES | 59¢ | 73% | 66% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.20 | Above 3.20 | YES | 72¢ | 86% | 79% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.50 | Above 3.50 | YES | 3¢ | 15% | 9% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXHIGHTDAL-26DEC15-B54.5 | 54° to 55° | YES | 2¢ | 26% | 14% | $0 | center 56.25, market mean 57.18, lead 0d |
| +12¢ | KXHIGHTPHX-26DEC15-B67.5 | 67° to 68° | NO | 29¢ | 20% | 59% | $0 | center 67.75, market mean 67.13, lead 0d |
| +12¢ | KXHIGHTPHX-26DEC15-B69.5 | 69° to 70° | YES | 5¢ | 29% | 17% | $0 | center 67.75, market mean 67.13, lead 0d |
| +11¢ | KXHIGHTLV-26DEC15-B59.5 | 59° to 60° | NO | 20¢ | 35% | 69% | $0 | center 59.53, market mean 59.51, lead 0d |
| +11¢ | KXHIGHTSATX-26DEC15-B59.5 | 59° to 60° | NO | 17¢ | 39% | 72% | $0 | center 59.36, market mean 59.4, lead 0d |
| +10¢ | KXHIGHTOKC-26DEC15-B53.5 | 53° to 54° | NO | 21¢ | 37% | 69% | $0 | center 52.85, market mean 53.18, lead 0d |
| +10¢ | KXHIGHCHI-26DEC15-B35.5 | 35° to 36° | NO | 42¢ | 37% | 48% | $0 | center 35.67, market mean 34.87, lead 0d |
| +10¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | YES | 23¢ | 64% | 33% | $0 |  |
| +10¢ | KXHIGHCHI-26DEC15-B37.5 | 37° to 38° | YES | 5¢ | 25% | 15% | $0 | center 35.67, market mean 34.87, lead 0d |
| +10¢ | KXAAAGASW-26DEC21-3.3600 | Above 3.3600 | YES | 10¢ | 50% | 20% | $0 |  |
| +10¢ | KXHIGHNY-26DEC15-B64.5 | 64° to 65° | NO | 12¢ | 46% | 79% | $0 | center 64.47, market mean 64.77, lead 0d |
| +9¢ | KXHIGHTDC-26DEC15-B64.5 | 64° to 65° | NO | 58¢ | 21% | 33% | $0 | center 66.9, market mean 65.43, lead 0d |
| +9¢ | KXHIGHTMIN-26DEC15-T21 | 20° or below | YES | 2¢ | 21% | 11% | $0 | center 22.44, market mean 23.08, lead 0d |
| +9¢ | KXHIGHNY-26DEC15-B66.5 | 66° to 67° | YES | 10¢ | 29% | 19% | $0 | center 64.47, market mean 64.77, lead 0d |
| +9¢ | KXHIGHMIA-26DEC15-B83.5 | 83° to 84° | YES | 18¢ | 37% | 27% | $0 | center 82.17, market mean 81.23, lead 0d |
| +9¢ | KXHIGHTHOU-26DEC15-B55.5 | 55° to 56° | YES | 9¢ | 29% | 18% | $0 | center 57.31, market mean 57.69, lead 0d |
| +9¢ | KXHIGHTHOU-26DEC15-B57.5 | 57° to 58° | NO | 26¢ | 38% | 65% | $0 | center 57.31, market mean 57.69, lead 0d |
| +8¢ | KXHIGHTBOS-26DEC15-B64.5 | 64° to 65° | NO | 51¢ | 30% | 41% | $0 | center 65.98, market mean 65.6, lead 0d |
| +8¢ | KXHIGHTSEA-26DEC15-B49.5 | 49° to 50° | NO | 30¢ | 36% | 62% | $0 | center 48.61, market mean 49.02, lead 0d |
| +8¢ | KXAAAGASW-26DEC21-3.3400 | Above 3.3400 | YES | 28¢ | 62% | 36% | $0 |  |
| +8¢ | KXHIGHTNOLA-26DEC15-B54.5 | 54° to 55° | NO | 28¢ | 31% | 64% | $0 | center 52.99, market mean 54.58, lead 0d |
| +7¢ | KXAAAGASW-26DEC21-3.3800 | Above 3.3800 | YES | 7¢ | 38% | 14% | $0 |  |
| +7¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 6¢ | 37% | 13% | $0 |  |
| +7¢ | KXHIGHPHIL-26DEC15-B64.5 | 64° to 65° | NO | 46¢ | 23% | 47% | $0 | center 66.73, market mean 65.51, lead 0d |
| +7¢ | KXHIGHTSATX-26DEC15-B61.5 | 61° to 62° | YES | 7¢ | 22% | 14% | $0 | center 59.36, market mean 59.4, lead 0d |
| +7¢ | KXHIGHTDC-26DEC15-B68.5 | 68° to 69° | YES | 8¢ | 23% | 15% | $0 | center 66.9, market mean 65.43, lead 0d |
| +7¢ | KXHIGHDEN-26DEC15-B50.5 | 50° to 51° | YES | 20¢ | 34% | 27% | $0 | center 51.53, market mean 52.53, lead 0d |
| +7¢ | KXHIGHTOKC-26DEC15-B51.5 | 51° to 52° | YES | 17¢ | 31% | 24% | $0 | center 52.85, market mean 53.18, lead 0d |
| +6¢ | KXHIGHTDAL-26DEC15-B56.5 | 56° to 57° | NO | 34¢ | 39% | 60% | $0 | center 56.25, market mean 57.18, lead 0d |
| +6¢ | KXHIGHTOKC-26DEC15-B55.5 | 55° to 56° | YES | 4¢ | 17% | 10% | $0 | center 52.85, market mean 53.18, lead 0d |
| +6¢ | KXHIGHDEN-26DEC15-B54.5 | 54° to 55° | NO | 73¢ | 14% | 21% | $0 | center 51.53, market mean 52.53, lead 0d |
| +6¢ | KXHIGHTSEA-26DEC15-B51.5 | 51° to 52° | YES | 2¢ | 15% | 8% | $0 | center 48.61, market mean 49.02, lead 0d |
| +6¢ | KXHIGHMIA-26DEC15-B79.5 | 79° to 80° | NO | 70¢ | 16% | 24% | $0 | center 82.17, market mean 81.23, lead 0d |
| +6¢ | KXHIGHPHIL-26DEC15-B68.5 | 68° to 69° | YES | 2¢ | 28% | 8% | $0 | center 66.73, market mean 65.51, lead 0d |
| +6¢ | KXHIGHTBOS-26DEC15-B68.5 | 68° to 69° | YES | 7¢ | 20% | 13% | $0 | center 65.98, market mean 65.6, lead 0d |
| +6¢ | KXHIGHTPHX-26DEC15-T65 | 64° or below | YES | 2¢ | 15% | 8% | $0 | center 67.75, market mean 67.13, lead 0d |
| +6¢ | KXHIGHTSATX-26DEC15-B57.5 | 57° to 58° | YES | 13¢ | 26% | 19% | $0 | center 59.36, market mean 59.4, lead 0d |
| +6¢ | KXHIGHTLV-26DEC15-B61.5 | 61° to 62° | YES | 11¢ | 25% | 17% | $0 | center 59.53, market mean 59.51, lead 0d |
| +6¢ | KXHIGHTNOLA-26DEC15-B52.5 | 52° to 53° | YES | 11¢ | 38% | 17% | $0 | center 52.99, market mean 54.58, lead 0d |
| +6¢ | KXHIGHDEN-26DEC15-B52.5 | 52° to 53° | NO | 54¢ | 34% | 40% | $0 | center 51.53, market mean 52.53, lead 0d |
