# Model vs. market

Scanned 2026-12-26 21:43 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +8¢ | KXHIGHLAX-26DEC27-B71.5 | 71° to 72° | NO | 53¢ | 28% | 39% | $100 | center 72.17, market mean 71.77, lead 1d |
| +7¢ | KXHIGHTOKC-26DEC27-B56.5 | 56° to 57° | NO | 64¢ | 17% | 29% | $100 | center 53.78, market mean 55.35, lead 1d |
| +7¢ | KXHIGHPHIL-26DEC27-B50.5 | 50° to 51° | YES | 11¢ | 30% | 18% | $100 | center 49.39, market mean 47.21, lead 1d |
| +6¢ | KXHIGHNY-26DEC27-B46.5 | 46° to 47° | NO | 56¢ | 27% | 38% | $100 | center 47.46, market mean 47.48, lead 1d |
| +5¢ | KXHIGHTHOU-26DEC27-B61.5 | 61° to 62° | YES | 9¢ | 26% | 14% | $100 | center 63.46, market mean 64.07, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +20¢ | KXHIGHTNOLA-26DEC26-T61 | 60° or below | NO | 2¢ | 17% | 78% | $0 | center 61.73, market mean 59.67, lead 0d |
| +13¢ | KXAAAGASD-26DEC27-3.3500 | Above 3.3500 | YES | 2¢ | 56% | 15% | $0 |  |
| +13¢ | KXAAAGASW-26DEC28-3.3400 | Above 3.3400 | YES | 18¢ | 74% | 31% | $0 |  |
| +13¢ | KXHIGHTSATX-26DEC26-B73.5 | 73° to 74° | NO | 5¢ | 40% | 82% | $0 | center 73.4, market mean 73.55, lead 0d |
| +13¢ | KXAAAGASW-26DEC28-3.3500 | Above 3.3500 | YES | 2¢ | 54% | 15% | $0 |  |
| +12¢ | KXHIGHTSEA-26DEC26-B50.5 | 50° to 51° | NO | 3¢ | 44% | 85% | $0 | center 47.09, market mean 50.43, lead 0d |
| +12¢ | KXHIGHTPHX-26DEC26-B68.5 | 68° to 69° | NO | 21¢ | 23% | 67% | $0 | center 68.73, market mean 68.91, lead 0d |
| +12¢ | KXHIGHTMIN-26DEC27-T34 | 35° or above | NO | 22¢ | 24% | 66% | $0 | center 30.55, market mean 34.94, lead 1d |
| +12¢ | KXHIGHAUS-26DEC26-B77.5 | 77° to 78° | YES | 2¢ | 26% | 14% | $0 | center 75.66, market mean 75.49, lead 0d |
| +10¢ | KXHIGHAUS-26DEC26-B75.5 | 75° to 76° | NO | 4¢ | 50% | 86% | $0 | center 75.66, market mean 75.49, lead 0d |
| +10¢ | KXHIGHNY-26DEC26-B46.5 | 46° to 47° | NO | 2¢ | 55% | 88% | $0 | center 46.21, market mean 46.53, lead 0d |
| +10¢ | KXAAAGASM-26DEC31-3.34 | Above 3.34 | YES | 18¢ | 61% | 28% | $0 |  |
| +10¢ | KXAAAGASD-26DEC27-3.3450 | Above 3.3450 | YES | 19¢ | 76% | 29% | $0 |  |
| +10¢ | KXHIGHCHI-26DEC26-B43.5 | 43° to 44° | NO | 18¢ | 30% | 72% | $0 | center 44.6, market mean 43.78, lead 0d |
| +10¢ | KXHIGHAUS-26DEC27-B63.5 | 63° to 64° | NO | 28¢ | 32% | 62% | $0 | center 62.76, market mean 63.63, lead 1d |
| +9¢ | KXHIGHTSATX-26DEC27-B64.5 | 64° to 65° | NO | 28¢ | 34% | 63% | $0 | center 64.29, market mean 64.88, lead 1d |
| +9¢ | KXAAAGASM-26DEC31-3.32 | Above 3.32 | YES | 40¢ | 76% | 49% | $0 |  |
| +9¢ | KXAAAGASM-26DEC31-3.36 | Above 3.36 | YES | 8¢ | 44% | 17% | $0 |  |
| +8¢ | KXHIGHTSFO-26DEC26-B61.5 | 61° to 62° | YES | 27¢ | 48% | 35% | $0 | center 59.51, market mean 59.96, lead 0d |
| +8¢ | KXHIGHTLV-26DEC27-B59.5 | 59° to 60° | NO | 34¢ | 29% | 58% | $0 | center 58.13, market mean 59.12, lead 1d |
| +8¢ | KXHIGHTNOLA-26DEC26-B61.5 | 61° to 62° | YES | 2¢ | 37% | 10% | $0 | center 61.73, market mean 59.67, lead 0d |
| +8¢ | KXHIGHTLV-26DEC26-B54.5 | 54° to 55° | NO | 10¢ | 50% | 82% | $0 | center 53.08, market mean 54.47, lead 0d |
| +8¢ | KXHIGHTDAL-26DEC27-B59.5 | 59° to 60° | NO | 32¢ | 31% | 60% | $0 | center 58.67, market mean 59.12, lead 1d |
| +8¢ | KXHIGHTNOLA-26DEC27-B61.5 | 61° to 62° | NO | 40¢ | 20% | 52% | $0 | center 60.83, market mean 61.21, lead 1d |
| +7¢ | KXHIGHCHI-26DEC26-B45.5 | 45° to 46° | YES | 17¢ | 56% | 24% | $0 | center 44.6, market mean 43.78, lead 0d |
| +7¢ | KXHIGHDEN-26DEC26-B44.5 | 44° to 45° | NO | 3¢ | 66% | 90% | $0 | center 44.6, market mean 44.63, lead 0d |
| +7¢ | KXHIGHTHOU-26DEC27-B63.5 | 63° to 64° | NO | 36¢ | 35% | 57% | $0 | center 63.46, market mean 64.07, lead 1d |
| +7¢ | KXHIGHTPHX-26DEC27-B69.5 | 69° to 70° | NO | 55¢ | 17% | 38% | $0 | center 69.83, market mean 70.59, lead 1d |
| +6¢ | KXHIGHTOKC-26DEC27-B52.5 | 52° to 53° | YES | 3¢ | 30% | 9% | $0 | center 53.78, market mean 55.35, lead 1d |
| +6¢ | KXHIGHTSATX-26DEC26-B75.5 | 75° to 76° | YES | 7¢ | 22% | 13% | $0 | center 73.4, market mean 73.55, lead 0d |
| +6¢ | KXHIGHPHIL-26DEC27-B46.5 | 46° to 47° | NO | 57¢ | 16% | 37% | $0 | center 49.39, market mean 47.21, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC26-B59.5 | 59° to 60° | NO | 25¢ | 38% | 69% | $0 | center 59.51, market mean 59.96, lead 0d |
| +6¢ | KXAAAGASM-26DEC31-3.38 | Above 3.38 | YES | 2¢ | 28% | 8% | $0 |  |
| +6¢ | KXHIGHDEN-26DEC26-B46.5 | 46° to 47° | YES | 4¢ | 31% | 10% | $0 | center 44.6, market mean 44.63, lead 0d |
| +6¢ | KXHIGHTSEA-26DEC27-B51.5 | 51° to 52° | NO | 49¢ | 25% | 45% | $0 | center 49.74, market mean 51.19, lead 1d |
| +6¢ | KXHIGHMIA-26DEC27-B80.5 | 80° to 81° | NO | 52¢ | 23% | 42% | $0 | center 79.06, market mean 80.19, lead 1d |
| +6¢ | KXHIGHTPHX-26DEC27-B71.5 | 71° to 72° | NO | 56¢ | 17% | 38% | $0 | center 69.83, market mean 70.59, lead 1d |
| +5¢ | KXHIGHTLV-26DEC26-B52.5 | 52° to 53° | YES | 7¢ | 32% | 12% | $0 | center 53.08, market mean 54.47, lead 0d |
| +5¢ | KXHIGHTBOS-26DEC27-B47.5 | 47° to 48° | NO | 60¢ | 25% | 35% | $100 | center 49.34, market mean 48.57, lead 1d |
| +4¢ | KXHIGHTATL-26DEC27-T47 | 46° or below | NO | 21¢ | 63% | 74% | $100 | center 45.63, market mean 45.9, lead 1d |
