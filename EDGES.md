# Model vs. market

Scanned 2026-12-19 21:38 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +9¢ | KXAAAGASW-26DEC21-3.3500 | Above 3.3500 | YES | 2¢ | 21% | 11% | $100 |  |
| +7¢ | KXHIGHTDC-26DEC20-B50.5 | 50° to 51° | NO | 50¢ | 31% | 43% | $100 | center 49.36, market mean 50.59, lead 1d |
| +7¢ | KXHIGHCHI-26DEC20-B47.5 | 47° to 48° | NO | 53¢ | 29% | 40% | $100 | center 46.53, market mean 47.26, lead 1d |
| +6¢ | KXHIGHTMIN-26DEC20-B40.5 | 40° to 41° | YES | 18¢ | 36% | 24% | $100 | center 40.75, market mean 43.08, lead 1d |
| +6¢ | KXAAAGASM-26DEC31-3.20 | Above 3.20 | NO | 2¢ | 86% | 92% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 32¢ | 56% | 62% | $100 |  |
| +6¢ | KXHIGHAUS-26DEC20-B64.5 | 64° to 65° | NO | 70¢ | 16% | 24% | $100 | center 65.87, market mean 65.45, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +17¢ | KXHIGHTHOU-26DEC19-B62.5 | 62° to 63° | NO | 3¢ | 25% | 80% | $0 | center 64.44, market mean 62.53, lead 0d |
| +16¢ | KXHIGHDEN-26DEC19-B61.5 | 61° to 62° | NO | 8¢ | 22% | 76% | $0 | center 62.6, market mean 61.56, lead 0d |
| +14¢ | KXHIGHTDAL-26DEC19-B61.5 | 61° to 62° | NO | 8¢ | 31% | 78% | $0 | center 62.6, market mean 61.6, lead 0d |
| +13¢ | KXHIGHTNOLA-26DEC19-B55.5 | 55° to 56° | NO | 3¢ | 41% | 84% | $0 | center 56.09, market mean 55.53, lead 0d |
| +12¢ | KXHIGHTMIN-26DEC19-B42.5 | 42° to 43° | NO | 6¢ | 42% | 82% | $0 | center 43.45, market mean 42.6, lead 0d |
| +12¢ | KXHIGHCHI-26DEC19-B38.5 | 38° to 39° | NO | 12¢ | 33% | 76% | $0 | center 39.83, market mean 38.52, lead 0d |
| +11¢ | KXHIGHTDAL-26DEC19-B63.5 | 63° to 64° | YES | 8¢ | 57% | 19% | $0 | center 62.6, market mean 61.6, lead 0d |
| +11¢ | KXHIGHTSATX-26DEC19-B65.5 | 65° to 66° | NO | 3¢ | 50% | 86% | $0 | center 66.19, market mean 65.53, lead 0d |
| +11¢ | KXHIGHAUS-26DEC19-B66.5 | 66° to 67° | NO | 4¢ | 48% | 85% | $0 | center 66.42, market mean 66.44, lead 0d |
| +11¢ | KXAAAGASD-26DEC20-3.3400 | Above 3.3400 | NO | 3¢ | 52% | 86% | $0 |  |
| +11¢ | KXHIGHTSFO-26DEC19-T60 | 59° or below | NO | 24¢ | 23% | 65% | $0 | center 61.69, market mean 59.09, lead 0d |
| +10¢ | KXHIGHDEN-26DEC19-B63.5 | 63° to 64° | YES | 6¢ | 48% | 16% | $0 | center 62.6, market mean 61.56, lead 0d |
| +9¢ | KXHIGHCHI-26DEC19-B40.5 | 40° to 41° | YES | 2¢ | 40% | 11% | $0 | center 39.83, market mean 38.52, lead 0d |
| +9¢ | KXHIGHTMIN-26DEC20-T43 | 44° or above | NO | 53¢ | 10% | 38% | $0 | center 40.75, market mean 43.08, lead 1d |
| +9¢ | KXHIGHTATL-26DEC20-B57.5 | 57° to 58° | NO | 34¢ | 29% | 57% | $0 | center 56.43, market mean 57.44, lead 1d |
| +9¢ | KXHIGHTLV-26DEC19-B64.5 | 64° to 65° | NO | 17¢ | 39% | 74% | $0 | center 65.0, market mean 64.25, lead 0d |
| +8¢ | KXHIGHLAX-26DEC20-B70.5 | 70° to 71° | NO | 39¢ | 26% | 53% | $0 | center 72.22, market mean 70.56, lead 1d |
| +8¢ | KXHIGHTPHX-26DEC19-B72.5 | 72° to 73° | NO | 22¢ | 35% | 70% | $0 | center 73.22, market mean 72.88, lead 0d |
| +8¢ | KXHIGHNY-26DEC20-B43.5 | 43° to 44° | NO | 30¢ | 35% | 62% | $0 | center 43.67, market mean 43.97, lead 1d |
| +7¢ | KXHIGHTSEA-26DEC20-B39.5 | 39° to 40° | NO | 34¢ | 31% | 59% | $0 | center 40.04, market mean 39.93, lead 1d |
| +7¢ | KXHIGHTSATX-26DEC19-B67.5 | 67° to 68° | YES | 4¢ | 35% | 11% | $0 | center 66.19, market mean 65.53, lead 0d |
| +7¢ | KXHIGHMIA-26DEC20-B74.5 | 74° to 75° | NO | 47¢ | 18% | 46% | $0 | center 71.89, market mean 73.96, lead 1d |
| +7¢ | KXHIGHTLV-26DEC20-B62.5 | 62° to 63° | NO | 49¢ | 21% | 44% | $0 | center 64.3, market mean 62.96, lead 1d |
| +7¢ | KXAAAGASD-26DEC20-3.3450 | Above 3.3450 | YES | 2¢ | 32% | 9% | $0 |  |
| +7¢ | KXHIGHTNOLA-26DEC20-B62.5 | 62° to 63° | YES | 2¢ | 32% | 9% | $0 | center 61.54, market mean 58.02, lead 1d |
| +7¢ | KXHIGHTPHX-26DEC20-B73.5 | 73° to 74° | NO | 43¢ | 26% | 50% | $0 | center 74.37, market mean 74.3, lead 1d |
| +7¢ | KXHIGHTMIN-26DEC19-B44.5 | 44° to 45° | YES | 8¢ | 41% | 15% | $0 | center 43.45, market mean 42.6, lead 0d |
| +6¢ | KXHIGHTDAL-26DEC20-B69.5 | 69° to 70° | NO | 45¢ | 28% | 49% | $0 | center 68.06, market mean 68.86, lead 1d |
| +6¢ | KXHIGHTBOS-26DEC20-B38.5 | 38° to 39° | NO | 36¢ | 35% | 58% | $0 | center 38.84, market mean 39.21, lead 1d |
| +6¢ | KXHIGHDEN-26DEC20-T63 | 64° or above | NO | 24¢ | 50% | 70% | $0 | center 63.11, market mean 63.86, lead 1d |
| +6¢ | KXHIGHMIA-26DEC20-B70.5 | 70° to 71° | YES | 3¢ | 28% | 9% | $0 | center 71.89, market mean 73.96, lead 1d |
| +6¢ | KXHIGHAUS-26DEC19-T67 | 68° or above | YES | 3¢ | 29% | 9% | $0 | center 66.42, market mean 66.44, lead 0d |
| +6¢ | KXHIGHTOKC-26DEC20-B63.5 | 63° to 64° | NO | 43¢ | 32% | 51% | $0 | center 62.47, market mean 63.06, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC19-B62.5 | 62° to 63° | YES | 3¢ | 15% | 9% | $0 | center 61.69, market mean 59.09, lead 0d |
| +6¢ | KXHIGHTSFO-26DEC19-B60.5 | 60° to 61° | YES | 20¢ | 31% | 25% | $0 | center 61.69, market mean 59.09, lead 0d |
| +5¢ | KXHIGHPHIL-26DEC20-B47.5 | 47° to 48° | NO | 35¢ | 38% | 60% | $0 | center 46.78, market mean 46.93, lead 1d |
| +5¢ | KXHIGHTNOLA-26DEC20-T58 | 57° or below | NO | 64¢ | 3% | 31% | $0 | center 61.54, market mean 58.02, lead 1d |
| +5¢ | KXHIGHTHOU-26DEC20-B62.5 | 62° to 63° | NO | 65¢ | 19% | 30% | $100 | center 64.54, market mean 62.73, lead 1d |
| +4¢ | KXHIGHLAX-26DEC20-B74.5 | 74° to 75° | YES | 7¢ | 21% | 11% | $100 | center 72.22, market mean 70.56, lead 1d |
| +4¢ | KXHIGHNY-26DEC20-B41.5 | 41° to 42° | YES | 10¢ | 24% | 14% | $100 | center 43.67, market mean 43.97, lead 1d |
