# Model vs. market

Scanned 2026-12-19 11:55 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +8¢ | KXAAAGASW-26DEC21-3.3500 | Above 3.3500 | YES | 4¢ | 21% | 12% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 30¢ | 56% | 64% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.20 | Above 3.20 | NO | 2¢ | 86% | 92% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXHIGHTNOLA-26DEC19-B55.5 | 55° to 56° | NO | 41¢ | 36% | 48% | $0 | center 55.99, market mean 55.98, lead 0d |
| +11¢ | KXHIGHAUS-26DEC19-B66.5 | 66° to 67° | NO | 44¢ | 33% | 45% | $0 | center 65.52, market mean 65.97, lead 0d |
| +11¢ | KXHIGHTOKC-26DEC19-B55.5 | 55° to 56° | YES | 2¢ | 24% | 13% | $0 | center 57.48, market mean 58.95, lead 0d |
| +11¢ | KXHIGHPHIL-26DEC19-B44.5 | 44° to 45° | YES | 4¢ | 26% | 15% | $0 | center 42.65, market mean 41.91, lead 0d |
| +10¢ | KXHIGHTSATX-26DEC19-B65.5 | 65° to 66° | NO | 40¢ | 38% | 50% | $0 | center 65.63, market mean 65.76, lead 0d |
| +10¢ | KXHIGHTMIN-26DEC19-B42.5 | 42° to 43° | YES | 11¢ | 32% | 21% | $0 | center 42.64, market mean 45.02, lead 0d |
| +10¢ | KXHIGHPHIL-26DEC19-B42.5 | 42° to 43° | NO | 40¢ | 38% | 50% | $0 | center 42.65, market mean 41.91, lead 0d |
| +10¢ | KXHIGHNY-26DEC19-B40.5 | 40° to 41° | NO | 25¢ | 33% | 65% | $0 | center 41.67, market mean 40.93, lead 0d |
| +10¢ | KXHIGHTSEA-26DEC19-B44.5 | 44° to 45° | NO | 9¢ | 49% | 81% | $0 | center 44.95, market mean 44.68, lead 0d |
| +10¢ | KXHIGHTNOLA-26DEC19-B53.5 | 53° to 54° | YES | 9¢ | 29% | 19% | $0 | center 55.99, market mean 55.98, lead 0d |
| +10¢ | KXHIGHTSFO-26DEC19-B64.5 | 64° to 65° | YES | 3¢ | 23% | 13% | $0 | center 61.84, market mean 60.06, lead 0d |
| +10¢ | KXAAAGASW-26DEC21-3.3300 | Above 3.3300 | NO | 2¢ | 58% | 88% | $0 |  |
| +9¢ | KXHIGHTMIN-26DEC19-T45 | 46° or above | NO | 49¢ | 12% | 42% | $0 | center 42.64, market mean 45.02, lead 0d |
| +9¢ | KXHIGHTPHX-26DEC19-B70.5 | 70° to 71° | YES | 2¢ | 21% | 11% | $0 | center 73.22, market mean 73.26, lead 0d |
| +9¢ | KXHIGHTMIN-26DEC19-B40.5 | 40° to 41° | YES | 4¢ | 22% | 13% | $0 | center 42.64, market mean 45.02, lead 0d |
| +9¢ | KXHIGHCHI-26DEC19-T38 | 37° or below | YES | 2¢ | 20% | 11% | $0 | center 39.3, market mean 40.43, lead 0d |
| +9¢ | KXHIGHTPHX-26DEC19-B72.5 | 72° to 73° | NO | 39¢ | 25% | 52% | $0 | center 73.22, market mean 73.26, lead 0d |
| +8¢ | KXHIGHTBOS-26DEC19-B40.5 | 40° to 41° | NO | 46¢ | 36% | 46% | $0 | center 41.33, market mean 41.29, lead 0d |
| +8¢ | KXHIGHTLV-26DEC19-B64.5 | 64° to 65° | NO | 29¢ | 35% | 62% | $0 | center 65.31, market mean 64.83, lead 0d |
| +8¢ | KXHIGHTATL-26DEC19-B49.5 | 49° to 50° | NO | 48¢ | 14% | 44% | $0 | center 46.72, market mean 48.66, lead 0d |
| +8¢ | KXHIGHNY-26DEC19-B42.5 | 42° to 43° | YES | 19¢ | 36% | 27% | $0 | center 41.67, market mean 40.93, lead 0d |
| +8¢ | KXHIGHTOKC-26DEC19-B59.5 | 59° to 60° | NO | 38¢ | 24% | 54% | $0 | center 57.48, market mean 58.95, lead 0d |
| +8¢ | KXHIGHTATL-26DEC19-B45.5 | 45° to 46° | YES | 3¢ | 35% | 11% | $0 | center 46.72, market mean 48.66, lead 0d |
| +7¢ | KXHIGHTHOU-26DEC19-B66.5 | 66° to 67° | YES | 4¢ | 19% | 11% | $0 | center 64.08, market mean 63.97, lead 0d |
| +7¢ | KXHIGHMIA-26DEC19-B71.5 | 71° to 72° | NO | 34¢ | 48% | 59% | $0 | center 71.99, market mean 72.11, lead 0d |
| +7¢ | KXHIGHDEN-26DEC19-B61.5 | 61° to 62° | NO | 51¢ | 34% | 42% | $0 | center 60.98, market mean 61.33, lead 0d |
| +7¢ | KXHIGHTDC-26DEC19-B41.5 | 41° to 42° | NO | 75¢ | 9% | 18% | $0 | center 45.06, market mean 43.21, lead 0d |
| +7¢ | KXHIGHTSFO-26DEC19-T60 | 59° or below | NO | 56¢ | 14% | 37% | $0 | center 61.84, market mean 60.06, lead 0d |
| +6¢ | KXHIGHNY-26DEC19-B44.5 | 44° to 45° | YES | 2¢ | 16% | 9% | $0 | center 41.67, market mean 40.93, lead 0d |
| +6¢ | KXHIGHTDAL-26DEC19-B59.5 | 59° to 60° | YES | 4¢ | 18% | 11% | $0 | center 62.08, market mean 62.32, lead 0d |
| +6¢ | KXHIGHTMIN-26DEC19-B44.5 | 44° to 45° | NO | 62¢ | 24% | 32% | $0 | center 42.64, market mean 45.02, lead 0d |
| +6¢ | KXHIGHTSEA-26DEC19-B46.5 | 46° to 47° | YES | 9¢ | 38% | 15% | $0 | center 44.95, market mean 44.68, lead 0d |
| +6¢ | KXHIGHTPHX-26DEC19-B76.5 | 76° to 77° | YES | 3¢ | 16% | 9% | $0 | center 73.22, market mean 73.26, lead 0d |
| +6¢ | KXHIGHLAX-26DEC19-B80.5 | 80° to 81° | YES | 3¢ | 16% | 9% | $0 | center 77.76, market mean 76.98, lead 0d |
| +6¢ | KXHIGHLAX-26DEC19-B76.5 | 76° to 77° | NO | 42¢ | 32% | 52% | $0 | center 77.76, market mean 76.98, lead 0d |
| +6¢ | KXHIGHCHI-26DEC19-B38.5 | 38° to 39° | YES | 22¢ | 34% | 28% | $0 | center 39.3, market mean 40.43, lead 0d |
| +6¢ | KXHIGHTLV-26DEC19-B66.5 | 66° to 67° | YES | 20¢ | 32% | 26% | $0 | center 65.31, market mean 64.83, lead 0d |
| +6¢ | KXHIGHTDAL-26DEC19-B63.5 | 63° to 64° | NO | 57¢ | 31% | 37% | $0 | center 62.08, market mean 62.32, lead 0d |
| +5¢ | KXHIGHCHI-26DEC19-B40.5 | 40° to 41° | NO | 43¢ | 31% | 52% | $0 | center 39.3, market mean 40.43, lead 0d |
| +5¢ | KXHIGHAUS-26DEC19-B62.5 | 62° to 63° | YES | 2¢ | 13% | 7% | $0 | center 65.52, market mean 65.97, lead 0d |
