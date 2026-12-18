# Model vs. market

Scanned 2026-12-18 21:38 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +8¢ | KXHIGHLAX-26DEC19-B76.5 | 76° to 77° | NO | 49¢ | 31% | 43% | $100 | center 77.81, market mean 77.09, lead 1d |
| +6¢ | KXAAAGASW-26DEC21-3.3700 | Above 3.3700 | YES | 4¢ | 18% | 10% | $100 |  |
| +5¢ | KXAAAGASM-26DEC31-3.20 | Above 3.20 | NO | 2¢ | 87% | 93% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +20¢ | KXHIGHMIA-26DEC18-T75 | 74° or below | NO | 2¢ | 16% | 78% | $0 | center 76.14, market mean 73.65, lead 0d |
| +17¢ | KXHIGHTNOLA-26DEC18-B62.5 | 62° to 63° | NO | 3¢ | 27% | 80% | $0 | center 62.6, market mean 62.41, lead 0d |
| +13¢ | KXHIGHDEN-26DEC18-B50.5 | 50° to 51° | NO | 13¢ | 27% | 74% | $0 | center 51.8, market mean 50.68, lead 0d |
| +13¢ | KXHIGHTSEA-26DEC18-B50.5 | 50° to 51° | NO | 3¢ | 42% | 84% | $0 | center 50.25, market mean 50.55, lead 0d |
| +12¢ | KXHIGHTHOU-26DEC18-B63.5 | 63° to 64° | NO | 3¢ | 46% | 85% | $0 | center 62.63, market mean 63.48, lead 0d |
| +10¢ | KXHIGHTSEA-26DEC18-B52.5 | 52° to 53° | YES | 2¢ | 24% | 13% | $0 | center 50.25, market mean 50.55, lead 0d |
| +10¢ | KXHIGHTDAL-26DEC18-B60.5 | 60° to 61° | NO | 4¢ | 53% | 86% | $0 | center 60.8, market mean 60.49, lead 0d |
| +10¢ | KXHIGHTLV-26DEC18-B63.5 | 63° to 64° | NO | 22¢ | 35% | 68% | $0 | center 62.31, market mean 63.2, lead 0d |
| +10¢ | KXHIGHTSATX-26DEC18-T69 | 70° or above | YES | 32¢ | 73% | 41% | $0 | center 69.8, market mean 69.01, lead 0d |
| +9¢ | KXHIGHTATL-26DEC19-B49.5 | 49° to 50° | NO | 43¢ | 18% | 48% | $0 | center 46.92, market mean 48.83, lead 1d |
| +9¢ | KXHIGHTPHX-26DEC18-B71.5 | 71° to 72° | NO | 31¢ | 24% | 60% | $0 | center 71.27, market mean 71.06, lead 0d |
| +9¢ | KXAAAGASD-26DEC19-3.3550 | Above 3.3550 | YES | 2¢ | 39% | 11% | $0 |  |
| +9¢ | KXAAAGASW-26DEC21-3.3500 | Above 3.3500 | YES | 3¢ | 40% | 12% | $0 |  |
| +9¢ | KXAAAGASD-26DEC19-3.3500 | Above 3.3500 | YES | 21¢ | 59% | 30% | $0 |  |
| +9¢ | KXHIGHTLV-26DEC18-B61.5 | 61° to 62° | YES | 19¢ | 38% | 28% | $0 | center 62.31, market mean 63.2, lead 0d |
| +8¢ | KXHIGHTMIN-26DEC19-T45 | 46° or above | NO | 56¢ | 3% | 36% | $0 | center 41.69, market mean 44.81, lead 1d |
| +8¢ | KXHIGHTSEA-26DEC19-B44.5 | 44° to 45° | NO | 36¢ | 30% | 56% | $0 | center 43.9, market mean 44.35, lead 1d |
| +8¢ | KXHIGHTMIN-26DEC18-B27.5 | 27° to 28° | NO | 19¢ | 41% | 73% | $0 | center 28.4, market mean 27.79, lead 0d |
| +7¢ | KXHIGHTDAL-26DEC18-B62.5 | 62° to 63° | YES | 2¢ | 33% | 9% | $0 | center 60.8, market mean 60.49, lead 0d |
| +7¢ | KXHIGHNY-26DEC19-B40.5 | 40° to 41° | NO | 36¢ | 33% | 57% | $0 | center 41.57, market mean 41.16, lead 1d |
| +7¢ | KXHIGHTOKC-26DEC19-B59.5 | 59° to 60° | NO | 38¢ | 28% | 55% | $0 | center 57.98, market mean 58.86, lead 1d |
| +7¢ | KXHIGHTPHX-26DEC19-B74.5 | 74° to 75° | NO | 48¢ | 19% | 45% | $0 | center 73.32, market mean 74.05, lead 1d |
| +7¢ | KXHIGHCHI-26DEC19-B40.5 | 40° to 41° | NO | 41¢ | 30% | 52% | $0 | center 39.15, market mean 40.64, lead 1d |
| +7¢ | KXHIGHTSATX-26DEC18-B68.5 | 68° to 69° | NO | 35¢ | 27% | 58% | $0 | center 69.8, market mean 69.01, lead 0d |
| +7¢ | KXHIGHTLV-26DEC19-B64.5 | 64° to 65° | NO | 34¢ | 33% | 59% | $0 | center 65.01, market mean 64.84, lead 1d |
| +6¢ | KXHIGHDEN-26DEC18-B52.5 | 52° to 53° | YES | 15¢ | 51% | 21% | $0 | center 51.8, market mean 50.68, lead 0d |
| +6¢ | KXHIGHTBOS-26DEC19-B40.5 | 40° to 41° | NO | 37¢ | 35% | 57% | $0 | center 40.78, market mean 41.09, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC18-B59.5 | 59° to 60° | NO | 37¢ | 31% | 57% | $0 | center 60.44, market mean 59.32, lead 0d |
| +6¢ | KXHIGHTHOU-26DEC19-B62.5 | 62° to 63° | NO | 44¢ | 30% | 50% | $0 | center 62.68, market mean 63.01, lead 1d |
| +6¢ | KXHIGHTATL-26DEC19-B45.5 | 45° to 46° | YES | 2¢ | 27% | 8% | $0 | center 46.92, market mean 48.83, lead 1d |
| +6¢ | KXHIGHTMIN-26DEC18-B29.5 | 29° to 30° | YES | 22¢ | 39% | 28% | $0 | center 28.4, market mean 27.79, lead 0d |
| +6¢ | KXAAAGASW-26DEC21-3.3600 | Above 3.3600 | YES | 3¢ | 28% | 9% | $0 |  |
| +6¢ | KXHIGHTSFO-26DEC19-T60 | 59° or below | NO | 59¢ | 10% | 35% | $0 | center 62.64, market mean 60.17, lead 1d |
| +6¢ | KXHIGHMIA-26DEC19-B73.5 | 73° to 74° | NO | 43¢ | 32% | 51% | $0 | center 72.24, market mean 72.82, lead 1d |
| +6¢ | KXHIGHTMIN-26DEC19-B40.5 | 40° to 41° | YES | 4¢ | 29% | 10% | $0 | center 41.69, market mean 44.81, lead 1d |
| +4¢ | KXHIGHPHIL-26DEC19-B40.5 | 40° to 41° | NO | 62¢ | 25% | 33% | $100 | center 42.45, market mean 41.72, lead 1d |
| +4¢ | KXHIGHTDAL-26DEC19-B59.5 | 59° to 60° | YES | 12¢ | 26% | 16% | $100 | center 61.03, market mean 62.16, lead 1d |
| +4¢ | KXHIGHTDAL-26DEC19-B63.5 | 63° to 64° | NO | 65¢ | 20% | 31% | $100 | center 61.03, market mean 62.16, lead 1d |
| +4¢ | KXHIGHDEN-26DEC19-B61.5 | 61° to 62° | NO | 54¢ | 30% | 42% | $100 | center 60.28, market mean 61.3, lead 1d |
| +4¢ | KXHIGHAUS-26DEC19-B64.5 | 64° to 65° | NO | 51¢ | 35% | 45% | $100 | center 64.87, market mean 64.9, lead 1d |
