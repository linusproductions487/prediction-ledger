# Model vs. market

Scanned 2026-12-24 22:47 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXAAAGASM-26DEC31-3.38 | Above 3.38 | YES | 7¢ | 30% | 18% | $100 |  |
| +10¢ | KXAAAGASD-26DEC25-3.3450 | Above 3.3450 | NO | 3¢ | 76% | 87% | $100 |  |
| +10¢ | KXAAAGASM-26DEC31-3.34 | Above 3.34 | YES | 32¢ | 54% | 42% | $100 |  |
| +9¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 2¢ | 20% | 11% | $100 |  |
| +8¢ | KXAAAGASW-26DEC28-3.3200 | Above 3.3200 | NO | 5¢ | 76% | 86% | $100 |  |
| +7¢ | KXHIGHTATL-26DEC25-B46.5 | 46° to 47° | NO | 61¢ | 21% | 32% | $100 | center 44.32, market mean 45.42, lead 1d |
| +7¢ | KXHIGHTATL-26DEC25-B44.5 | 44° to 45° | NO | 51¢ | 31% | 42% | $100 | center 44.32, market mean 45.42, lead 1d |
| +6¢ | KXHIGHCHI-26DEC25-B37.5 | 37° to 38° | NO | 52¢ | 31% | 42% | $100 | center 36.49, market mean 37.36, lead 1d |
| +5¢ | KXHIGHNY-26DEC25-T51 | 50° or below | YES | 10¢ | 27% | 15% | $100 | center 53.97, market mean 55.49, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +13¢ | KXHIGHTLV-26DEC24-B46.5 | 46° to 47° | NO | 13¢ | 29% | 74% | $0 | center 48.21, market mean 46.76, lead 0d |
| +12¢ | KXAAAGASD-26DEC25-3.3500 | Above 3.3500 | YES | 9¢ | 57% | 21% | $0 |  |
| +10¢ | KXHIGHTNOLA-26DEC24-B50.5 | 50° to 51° | NO | 13¢ | 30% | 77% | $0 | center 51.8, market mean 50.63, lead 0d |
| +10¢ | KXAAAGASW-26DEC28-3.3500 | Above 3.3500 | YES | 4¢ | 47% | 14% | $0 |  |
| +9¢ | KXHIGHTDAL-26DEC25-B61.5 | 61° to 62° | NO | 28¢ | 33% | 63% | $0 | center 61.18, market mean 61.62, lead 1d |
| +9¢ | KXHIGHTNOLA-26DEC24-B52.5 | 52° to 53° | YES | 12¢ | 59% | 21% | $0 | center 51.8, market mean 50.63, lead 0d |
| +9¢ | KXHIGHTLV-26DEC24-B48.5 | 48° to 49° | YES | 10¢ | 49% | 19% | $0 | center 48.21, market mean 46.76, lead 0d |
| +9¢ | KXAAAGASW-26DEC28-3.3400 | Above 3.3400 | YES | 22¢ | 58% | 31% | $0 |  |
| +8¢ | KXHIGHDEN-26DEC24-B44.5 | 44° to 45° | NO | 5¢ | 57% | 87% | $0 | center 44.6, market mean 44.5, lead 0d |
| +8¢ | KXHIGHTLV-26DEC25-B52.5 | 52° to 53° | NO | 48¢ | 17% | 44% | $0 | center 53.01, market mean 51.94, lead 1d |
| +8¢ | KXHIGHNY-26DEC25-B55.5 | 55° to 56° | NO | 54¢ | 13% | 38% | $0 | center 53.97, market mean 55.49, lead 1d |
| +8¢ | KXHIGHAUS-26DEC25-B63.5 | 63° to 64° | NO | 38¢ | 29% | 54% | $0 | center 62.35, market mean 63.1, lead 1d |
| +8¢ | KXHIGHTPHX-26DEC24-B55.5 | 55° to 56° | NO | 19¢ | 37% | 73% | $0 | center 56.75, market mean 55.89, lead 0d |
| +7¢ | KXHIGHTSFO-26DEC24-B58.5 | 58° to 59° | YES | 15¢ | 52% | 22% | $0 | center 58.77, market mean 56.09, lead 0d |
| +7¢ | KXHIGHDEN-26DEC24-B46.5 | 46° to 47° | YES | 3¢ | 35% | 10% | $0 | center 44.6, market mean 44.5, lead 0d |
| +7¢ | KXHIGHPHIL-26DEC25-T45 | 44° or below | YES | 2¢ | 30% | 9% | $0 | center 46.25, market mean 47.6, lead 1d |
| +7¢ | KXHIGHTBOS-26DEC25-B63.5 | 63° to 64° | NO | 53¢ | 16% | 40% | $0 | center 63.26, market mean 63.52, lead 1d |
| +6¢ | KXHIGHTPHX-26DEC25-B62.5 | 62° to 63° | NO | 46¢ | 27% | 48% | $0 | center 63.9, market mean 63.5, lead 1d |
| +6¢ | KXHIGHTOKC-26DEC25-B55.5 | 55° to 56° | NO | 46¢ | 29% | 48% | $0 | center 55.93, market mean 56.16, lead 1d |
| +5¢ | KXAAAGASM-26DEC31-3.36 | Above 3.36 | YES | 15¢ | 41% | 20% | $0 |  |
| +5¢ | KXHIGHTHOU-26DEC25-B61.5 | 61° to 62° | NO | 38¢ | 30% | 57% | $0 | center 61.34, market mean 61.07, lead 1d |
| +5¢ | KXHIGHMIA-26DEC25-B69.5 | 69° to 70° | NO | 75¢ | 13% | 20% | $100 | center 68.02, market mean 68.83, lead 1d |
| +5¢ | KXHIGHPHIL-26DEC25-B47.5 | 47° to 48° | NO | 63¢ | 21% | 32% | $100 | center 46.25, market mean 47.6, lead 1d |
| +5¢ | KXHIGHTLV-26DEC25-T50 | 49° or below | YES | 9¢ | 24% | 14% | $100 | center 53.01, market mean 51.94, lead 1d |
| +4¢ | KXHIGHTATL-26DEC25-B42.5 | 42° to 43° | YES | 9¢ | 25% | 13% | $100 | center 44.32, market mean 45.42, lead 1d |
| +4¢ | KXAAAGASM-26DEC31-3.32 | Above 3.32 | YES | 56¢ | 66% | 60% | $100 |  |
| +4¢ | KXHIGHNY-26DEC25-B57.5 | 57° to 58° | NO | 78¢ | 12% | 18% | $100 | center 53.97, market mean 55.49, lead 1d |
| +4¢ | KXHIGHTLV-26DEC25-B50.5 | 50° to 51° | NO | 71¢ | 16% | 25% | $100 | center 53.01, market mean 51.94, lead 1d |
| +3¢ | KXHIGHAUS-26DEC25-T61 | 60° or below | YES | 9¢ | 22% | 12% | $100 | center 62.35, market mean 63.1, lead 1d |
| +3¢ | KXHIGHMIA-26DEC25-T67 | 66° or below | YES | 31¢ | 42% | 34% | $100 | center 68.02, market mean 68.83, lead 1d |
| +2¢ | KXHIGHDEN-26DEC25-B54.5 | 54° to 55° | NO | 73¢ | 18% | 24% | $100 | center 51.73, market mean 52.88, lead 1d |
| +2¢ | KXHIGHTSATX-26DEC25-B59.5 | 59° to 60° | YES | 11¢ | 25% | 13% | $100 | center 61.63, market mean 62.5, lead 1d |
| +2¢ | KXHIGHTHOU-26DEC25-B63.5 | 63° to 64° | YES | 10¢ | 19% | 12% | $100 | center 61.34, market mean 61.07, lead 1d |
| +1¢ | KXHIGHTDAL-26DEC25-B59.5 | 59° to 60° | YES | 17¢ | 26% | 18% | $100 | center 61.18, market mean 61.62, lead 1d |
| +1¢ | KXHIGHTBOS-26DEC25-T66 | 67° or above | YES | 13¢ | 26% | 14% | $100 | center 63.26, market mean 63.52, lead 1d |
| +1¢ | KXHIGHDEN-26DEC25-T50 | 49° or below | YES | 11¢ | 20% | 12% | $100 | center 51.73, market mean 52.88, lead 1d |
| -0¢ | KXHIGHCHI-26DEC25-T35 | 34° or below | YES | 10¢ | 17% | 10% | $100 | center 36.49, market mean 37.36, lead 1d |
| -0¢ | KXHIGHTOKC-26DEC25-B53.5 | 53° to 54° | YES | 13¢ | 20% | 13% | $100 | center 55.93, market mean 56.16, lead 1d |
| -1¢ | KXHIGHTPHX-26DEC25-B66.5 | 66° to 67° | YES | 12¢ | 19% | 11% | $100 | center 63.9, market mean 63.5, lead 1d |
| -2¢ | KXHIGHNY-26DEC25-T58 | 59° or above | YES | 16¢ | 22% | 14% | $100 | center 53.97, market mean 55.49, lead 1d |
