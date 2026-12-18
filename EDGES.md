# Model vs. market

Scanned 2026-12-18 21:54 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXHIGHMIA-26DEC19-B73.5 | 73° to 74° | NO | 45¢ | 32% | 44% | $100 | center 72.24, market mean 72.78, lead 1d |
| +10¢ | KXHIGHTHOU-26DEC19-B62.5 | 62° to 63° | NO | 46¢ | 32% | 44% | $100 | center 62.68, market mean 62.99, lead 1d |
| +8¢ | KXHIGHLAX-26DEC19-B76.5 | 76° to 77° | NO | 49¢ | 31% | 43% | $100 | center 77.81, market mean 77.09, lead 1d |
| +7¢ | KXAAAGASW-26DEC21-3.3700 | Above 3.3700 | YES | 3¢ | 18% | 10% | $100 |  |
| +6¢ | KXHIGHPHIL-26DEC19-B42.5 | 42° to 43° | NO | 47¢ | 39% | 47% | $100 | center 42.45, market mean 41.71, lead 1d |
| +5¢ | KXAAAGASM-26DEC31-3.20 | Above 3.20 | NO | 2¢ | 87% | 93% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +20¢ | KXHIGHMIA-26DEC18-T75 | 74° or below | NO | 2¢ | 17% | 78% | $0 | center 76.14, market mean 73.65, lead 0d |
| +13¢ | KXHIGHTSEA-26DEC18-B50.5 | 50° to 51° | NO | 3¢ | 42% | 84% | $0 | center 50.25, market mean 50.55, lead 0d |
| +13¢ | KXHIGHDEN-26DEC18-B50.5 | 50° to 51° | NO | 9¢ | 27% | 78% | $0 | center 51.8, market mean 50.64, lead 0d |
| +10¢ | KXHIGHTSEA-26DEC18-B52.5 | 52° to 53° | YES | 2¢ | 24% | 13% | $0 | center 50.25, market mean 50.55, lead 0d |
| +10¢ | KXAAAGASD-26DEC19-3.3500 | Above 3.3500 | YES | 16¢ | 59% | 26% | $0 |  |
| +10¢ | KXHIGHTDAL-26DEC18-B60.5 | 60° to 61° | NO | 3¢ | 55% | 87% | $0 | center 60.8, market mean 60.47, lead 0d |
| +10¢ | KXHIGHTHOU-26DEC18-B63.5 | 63° to 64° | NO | 4¢ | 53% | 86% | $0 | center 63.0, market mean 63.49, lead 0d |
| +10¢ | KXHIGHTATL-26DEC19-B49.5 | 49° to 50° | NO | 43¢ | 18% | 48% | $0 | center 46.92, market mean 48.83, lead 1d |
| +9¢ | KXAAAGASW-26DEC21-3.3500 | Above 3.3500 | YES | 3¢ | 40% | 12% | $0 |  |
| +8¢ | KXHIGHTPHX-26DEC18-B71.5 | 71° to 72° | NO | 50¢ | 31% | 42% | $0 | center 71.27, market mean 70.62, lead 0d |
| +8¢ | KXHIGHTLV-26DEC19-B64.5 | 64° to 65° | NO | 32¢ | 32% | 60% | $0 | center 65.01, market mean 64.83, lead 1d |
| +8¢ | KXHIGHTSEA-26DEC19-B44.5 | 44° to 45° | NO | 37¢ | 30% | 56% | $0 | center 43.9, market mean 44.36, lead 1d |
| +7¢ | KXHIGHNY-26DEC19-B40.5 | 40° to 41° | NO | 36¢ | 33% | 57% | $0 | center 41.57, market mean 41.12, lead 1d |
| +7¢ | KXHIGHTOKC-26DEC19-B59.5 | 59° to 60° | NO | 38¢ | 28% | 55% | $0 | center 57.98, market mean 58.92, lead 1d |
| +7¢ | KXHIGHTPHX-26DEC19-B74.5 | 74° to 75° | NO | 48¢ | 21% | 45% | $0 | center 73.32, market mean 74.02, lead 1d |
| +7¢ | KXHIGHCHI-26DEC19-B40.5 | 40° to 41° | NO | 42¢ | 30% | 51% | $0 | center 39.15, market mean 40.59, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC18-B59.5 | 59° to 60° | NO | 43¢ | 30% | 51% | $0 | center 60.44, market mean 59.29, lead 0d |
| +6¢ | KXHIGHTHOU-26DEC18-B65.5 | 65° to 66° | YES | 2¢ | 15% | 8% | $0 | center 63.0, market mean 63.49, lead 0d |
| +6¢ | KXHIGHTATL-26DEC19-B45.5 | 45° to 46° | YES | 2¢ | 28% | 8% | $0 | center 46.92, market mean 48.83, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC19-T60 | 59° or below | NO | 59¢ | 10% | 35% | $0 | center 62.64, market mean 60.17, lead 1d |
| +6¢ | KXHIGHTMIN-26DEC19-T45 | 46° or above | NO | 60¢ | 4% | 34% | $0 | center 41.69, market mean 44.63, lead 1d |
| +6¢ | KXAAAGASW-26DEC21-3.3600 | Above 3.3600 | YES | 3¢ | 28% | 9% | $0 |  |
| +6¢ | KXHIGHTSATX-26DEC18-T69 | 70° or above | YES | 58¢ | 73% | 64% | $0 | center 69.8, market mean 69.46, lead 0d |
| +6¢ | KXHIGHTBOS-26DEC19-B40.5 | 40° to 41° | NO | 38¢ | 35% | 56% | $0 | center 40.78, market mean 41.08, lead 1d |
| +4¢ | KXHIGHTDAL-26DEC19-B63.5 | 63° to 64° | NO | 66¢ | 20% | 30% | $100 | center 61.03, market mean 62.09, lead 1d |
| +4¢ | KXHIGHPHIL-26DEC19-B40.5 | 40° to 41° | NO | 62¢ | 25% | 34% | $100 | center 42.45, market mean 41.71, lead 1d |
| +4¢ | KXHIGHTDAL-26DEC19-B59.5 | 59° to 60° | YES | 13¢ | 27% | 17% | $100 | center 61.03, market mean 62.09, lead 1d |
| +4¢ | KXHIGHAUS-26DEC19-B64.5 | 64° to 65° | NO | 51¢ | 35% | 45% | $100 | center 64.87, market mean 64.88, lead 1d |
| +4¢ | KXHIGHCHI-26DEC19-T38 | 37° or below | YES | 8¢ | 22% | 12% | $100 | center 39.15, market mean 40.59, lead 1d |
| +3¢ | KXHIGHDEN-26DEC19-B61.5 | 61° to 62° | NO | 55¢ | 30% | 42% | $100 | center 60.28, market mean 61.28, lead 1d |
| +3¢ | KXHIGHPHIL-26DEC19-B44.5 | 44° to 45° | YES | 10¢ | 24% | 13% | $100 | center 42.45, market mean 41.71, lead 1d |
| +3¢ | KXHIGHTMIN-26DEC19-B44.5 | 44° to 45° | NO | 73¢ | 18% | 24% | $100 | center 41.69, market mean 44.63, lead 1d |
| +3¢ | KXHIGHTPHX-26DEC19-B72.5 | 72° to 73° | NO | 68¢ | 22% | 29% | $100 | center 73.32, market mean 74.02, lead 1d |
| +2¢ | KXHIGHTMIN-26DEC19-B40.5 | 40° to 41° | YES | 15¢ | 27% | 17% | $100 | center 41.69, market mean 44.63, lead 1d |
| +1¢ | KXHIGHCHI-26DEC19-B38.5 | 38° to 39° | YES | 26¢ | 35% | 27% | $100 | center 39.15, market mean 40.59, lead 1d |
| +1¢ | KXHIGHTDAL-26DEC19-B61.5 | 61° to 62° | NO | 57¢ | 31% | 42% | $100 | center 61.03, market mean 62.09, lead 1d |
| +1¢ | KXHIGHLAX-26DEC19-B80.5 | 80° to 81° | YES | 9¢ | 17% | 10% | $100 | center 77.81, market mean 77.09, lead 1d |
| +1¢ | KXHIGHTBOS-26DEC19-B38.5 | 38° to 39° | YES | 12¢ | 22% | 13% | $100 | center 40.78, market mean 41.08, lead 1d |
| +1¢ | KXHIGHTMIN-26DEC19-B42.5 | 42° to 43° | YES | 24¢ | 34% | 25% | $100 | center 41.69, market mean 44.63, lead 1d |
| +1¢ | KXHIGHTPHX-26DEC19-B70.5 | 70° to 71° | YES | 9¢ | 18% | 10% | $100 | center 73.32, market mean 74.02, lead 1d |
