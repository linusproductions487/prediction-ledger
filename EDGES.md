# Model vs. market

Scanned 2026-12-24 21:37 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXAAAGASM-26DEC31-3.38 | Above 3.38 | YES | 6¢ | 30% | 18% | $100 |  |
| +11¢ | KXAAAGASD-26DEC25-3.3450 | Above 3.3450 | NO | 2¢ | 76% | 87% | $100 |  |
| +8¢ | KXAAAGASW-26DEC28-3.3200 | Above 3.3200 | NO | 5¢ | 76% | 86% | $100 |  |
| +7¢ | KXHIGHDEN-26DEC25-B54.5 | 54° to 55° | NO | 68¢ | 15% | 25% | $100 | center 51.38, market mean 53.02, lead 1d |
| +7¢ | KXHIGHTATL-26DEC25-B46.5 | 46° to 47° | NO | 61¢ | 21% | 32% | $100 | center 44.32, market mean 45.43, lead 1d |
| +7¢ | KXHIGHCHI-26DEC25-B37.5 | 37° to 38° | NO | 51¢ | 31% | 42% | $100 | center 36.49, market mean 37.27, lead 1d |
| +6¢ | KXHIGHMIA-26DEC25-B69.5 | 69° to 70° | NO | 73¢ | 13% | 21% | $100 | center 68.17, market mean 69.02, lead 1d |
| +5¢ | KXHIGHTLV-26DEC25-B50.5 | 50° to 51° | NO | 68¢ | 16% | 27% | $100 | center 53.01, market mean 51.93, lead 1d |
| +5¢ | KXHIGHAUS-26DEC25-T61 | 60° or below | YES | 9¢ | 26% | 14% | $100 | center 62.05, market mean 63.13, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +13¢ | KXHIGHTMIN-26DEC24-T17 | 16° or below | NO | 3¢ | 40% | 84% | $0 | center 16.74, market mean 15.7, lead 0d |
| +12¢ | KXHIGHTOKC-26DEC24-B42.5 | 42° to 43° | NO | 4¢ | 43% | 84% | $0 | center 42.8, market mean 42.63, lead 0d |
| +12¢ | KXHIGHTMIN-26DEC24-B17.5 | 17° to 18° | YES | 4¢ | 52% | 16% | $0 | center 16.74, market mean 15.7, lead 0d |
| +12¢ | KXAAAGASD-26DEC25-3.3500 | Above 3.3500 | YES | 9¢ | 57% | 21% | $0 |  |
| +11¢ | KXAAAGASW-26DEC28-3.3500 | Above 3.3500 | YES | 2¢ | 47% | 13% | $0 |  |
| +10¢ | KXHIGHLAX-26DEC24-B66.5 | 66° to 67° | NO | 5¢ | 50% | 85% | $0 | center 65.39, market mean 66.58, lead 0d |
| +10¢ | KXHIGHTDAL-26DEC24-T47 | 46° or below | NO | 8¢ | 43% | 82% | $0 | center 46.4, market mean 45.72, lead 0d |
| +10¢ | KXHIGHTSFO-26DEC24-B58.5 | 58° to 59° | YES | 17¢ | 38% | 27% | $0 | center 58.77, market mean 56.33, lead 0d |
| +10¢ | KXHIGHAUS-26DEC25-B63.5 | 63° to 64° | NO | 32¢ | 27% | 58% | $0 | center 62.05, market mean 63.13, lead 1d |
| +10¢ | KXHIGHTHOU-26DEC24-B51.5 | 51° to 52° | NO | 3¢ | 55% | 87% | $0 | center 51.8, market mean 51.54, lead 0d |
| +10¢ | KXHIGHTLV-26DEC24-B46.5 | 46° to 47° | NO | 20¢ | 28% | 70% | $0 | center 48.21, market mean 46.91, lead 0d |
| +9¢ | KXHIGHTPHX-26DEC24-B55.5 | 55° to 56° | NO | 49¢ | 31% | 42% | $0 | center 57.1, market mean 56.46, lead 0d |
| +9¢ | KXHIGHAUS-26DEC24-B54.5 | 54° to 55° | NO | 12¢ | 44% | 79% | $0 | center 55.35, market mean 54.69, lead 0d |
| +9¢ | KXHIGHTDAL-26DEC25-B61.5 | 61° to 62° | NO | 31¢ | 33% | 60% | $0 | center 61.18, market mean 61.57, lead 1d |
| +9¢ | KXAAAGASW-26DEC28-3.3400 | Above 3.3400 | YES | 22¢ | 58% | 31% | $0 |  |
| +8¢ | KXHIGHTSATX-26DEC24-B57.5 | 57° to 58° | NO | 6¢ | 58% | 86% | $0 | center 57.2, market mean 57.58, lead 0d |
| +8¢ | KXHIGHDEN-26DEC24-B44.5 | 44° to 45° | NO | 6¢ | 56% | 86% | $0 | center 44.6, market mean 44.54, lead 0d |
| +8¢ | KXHIGHTDAL-26DEC24-B47.5 | 47° to 48° | YES | 6¢ | 42% | 14% | $0 | center 46.4, market mean 45.72, lead 0d |
| +8¢ | KXHIGHPHIL-26DEC25-B47.5 | 47° to 48° | NO | 44¢ | 20% | 49% | $0 | center 46.25, market mean 47.31, lead 1d |
| +7¢ | KXHIGHLAX-26DEC24-B68.5 | 68° to 69° | YES | 4¢ | 20% | 11% | $0 | center 65.39, market mean 66.58, lead 0d |
| +7¢ | KXHIGHTLV-26DEC25-B52.5 | 52° to 53° | NO | 53¢ | 16% | 40% | $0 | center 53.01, market mean 51.93, lead 1d |
| +7¢ | KXHIGHAUS-26DEC24-B56.5 | 56° to 57° | YES | 6¢ | 35% | 13% | $0 | center 55.35, market mean 54.69, lead 0d |
| +6¢ | KXHIGHTOKC-26DEC24-B44.5 | 44° to 45° | YES | 4¢ | 35% | 11% | $0 | center 42.8, market mean 42.63, lead 0d |
| +6¢ | KXHIGHPHIL-26DEC25-T45 | 44° or below | YES | 4¢ | 31% | 10% | $0 | center 46.25, market mean 47.31, lead 1d |
| +6¢ | KXHIGHTPHX-26DEC25-B62.5 | 62° to 63° | NO | 47¢ | 26% | 47% | $0 | center 63.9, market mean 63.48, lead 1d |
| +6¢ | KXHIGHTNOLA-26DEC24-B50.5 | 50° to 51° | NO | 28¢ | 30% | 66% | $0 | center 51.8, market mean 50.83, lead 0d |
| +6¢ | KXHIGHNY-26DEC25-B55.5 | 55° to 56° | NO | 61¢ | 13% | 33% | $0 | center 53.97, market mean 55.18, lead 1d |
| +6¢ | KXHIGHTOKC-26DEC25-B55.5 | 55° to 56° | NO | 46¢ | 29% | 48% | $0 | center 55.93, market mean 56.1, lead 1d |
| +6¢ | KXHIGHTLV-26DEC24-B48.5 | 48° to 49° | YES | 22¢ | 39% | 28% | $0 | center 48.21, market mean 46.91, lead 0d |
| +6¢ | KXHIGHTSFO-26DEC24-B60.5 | 60° to 61° | YES | 2¢ | 27% | 8% | $0 | center 58.77, market mean 56.33, lead 0d |
| +6¢ | KXHIGHNY-26DEC25-T51 | 50° or below | YES | 3¢ | 28% | 9% | $0 | center 53.97, market mean 55.18, lead 1d |
| +6¢ | KXAAAGASM-26DEC31-3.34 | Above 3.34 | YES | 29¢ | 54% | 35% | $0 |  |
| +6¢ | KXHIGHDEN-26DEC24-B46.5 | 46° to 47° | YES | 6¢ | 35% | 12% | $0 | center 44.6, market mean 44.54, lead 0d |
| +6¢ | KXHIGHTBOS-26DEC25-B63.5 | 63° to 64° | NO | 55¢ | 16% | 40% | $0 | center 63.16, market mean 63.57, lead 1d |
| +5¢ | KXAAAGASM-26DEC31-3.36 | Above 3.36 | YES | 15¢ | 41% | 20% | $0 |  |
| +5¢ | KXHIGHTHOU-26DEC25-B61.5 | 61° to 62° | NO | 39¢ | 30% | 56% | $0 | center 61.34, market mean 61.03, lead 1d |
| +5¢ | KXHIGHMIA-26DEC25-T67 | 66° or below | YES | 26¢ | 41% | 31% | $100 | center 68.17, market mean 69.02, lead 1d |
| +4¢ | KXHIGHTATL-26DEC25-B42.5 | 42° to 43° | YES | 9¢ | 25% | 13% | $100 | center 44.32, market mean 45.43, lead 1d |
| +4¢ | KXHIGHTATL-26DEC25-B44.5 | 44° to 45° | NO | 54¢ | 31% | 42% | $100 | center 44.32, market mean 45.43, lead 1d |
| +3¢ | KXHIGHDEN-26DEC25-T50 | 49° or below | YES | 10¢ | 24% | 13% | $100 | center 51.38, market mean 53.02, lead 1d |
