# Model vs. market

Scanned 2026-12-29 21:38 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXAAAGASW-27JAN04-3.3400 | Above 3.3400 | NO | 44¢ | 34% | 46% | $100 |  |
| +7¢ | KXHIGHTATL-26DEC30-B48.5 | 48° to 49° | YES | 11¢ | 29% | 18% | $100 | center 49.52, market mean 51.25, lead 1d |
| +6¢ | KXHIGHNY-26DEC30-B40.5 | 40° to 41° | YES | 7¢ | 24% | 13% | $100 | center 42.71, market mean 43.16, lead 1d |
| +6¢ | KXHIGHTATL-26DEC30-B52.5 | 52° to 53° | NO | 66¢ | 16% | 28% | $100 | center 49.52, market mean 51.25, lead 1d |
| +6¢ | KXHIGHTDAL-26DEC30-B63.5 | 63° to 64° | NO | 52¢ | 31% | 42% | $100 | center 62.64, market mean 62.7, lead 1d |
| +6¢ | KXHIGHCHI-26DEC30-B43.5 | 43° to 44° | NO | 49¢ | 35% | 45% | $100 | center 44.34, market mean 43.55, lead 1d |
| +5¢ | KXHIGHTHOU-26DEC30-B63.5 | 63° to 64° | NO | 58¢ | 24% | 37% | $100 | center 65.3, market mean 64.52, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +17¢ | KXAAAGASD-26DEC30-3.3350 | Above 3.3350 | NO | 14¢ | 15% | 69% | $0 |  |
| +15¢ | KXAAAGASM-26DEC31-3.33 | Above 3.33 | NO | 3¢ | 35% | 82% | $0 |  |
| +14¢ | KXHIGHDEN-26DEC29-B44.5 | 44° to 45° | NO | 2¢ | 39% | 84% | $0 | center 45.35, market mean 44.55, lead 0d |
| +14¢ | KXHIGHTMIN-26DEC29-B34.5 | 34° to 35° | NO | 2¢ | 42% | 84% | $0 | center 35.58, market mean 34.53, lead 0d |
| +14¢ | KXHIGHTLV-26DEC29-B55.5 | 55° to 56° | NO | 28¢ | 15% | 58% | $0 | center 58.87, market mean 56.09, lead 0d |
| +13¢ | KXHIGHTHOU-26DEC29-B61.5 | 61° to 62° | NO | 3¢ | 42% | 84% | $0 | center 61.45, market mean 61.54, lead 0d |
| +13¢ | KXHIGHTSATX-26DEC29-B59.5 | 59° to 60° | NO | 5¢ | 39% | 82% | $0 | center 59.87, market mean 59.66, lead 0d |
| +12¢ | KXHIGHCHI-26DEC29-B42.5 | 42° to 43° | NO | 2¢ | 48% | 86% | $0 | center 43.49, market mean 42.53, lead 0d |
| +12¢ | KXHIGHTNOLA-26DEC30-B58.5 | 58° to 59° | NO | 37¢ | 13% | 51% | $0 | center 58.23, market mean 58.35, lead 1d |
| +12¢ | KXHIGHTSEA-26DEC29-B53.5 | 53° to 54° | YES | 3¢ | 27% | 15% | $0 | center 50.45, market mean 51.51, lead 0d |
| +11¢ | KXHIGHTDAL-26DEC29-B57.5 | 57° to 58° | NO | 5¢ | 50% | 84% | $0 | center 58.24, market mean 57.61, lead 0d |
| +10¢ | KXHIGHTATL-26DEC29-B47.5 | 47° to 48° | NO | 5¢ | 49% | 85% | $0 | center 48.2, market mean 47.63, lead 0d |
| +10¢ | KXHIGHAUS-26DEC29-B60.5 | 60° to 61° | YES | 2¢ | 43% | 12% | $0 | center 59.62, market mean 58.17, lead 0d |
| +10¢ | KXHIGHTATL-26DEC29-B49.5 | 49° to 50° | YES | 3¢ | 44% | 13% | $0 | center 48.2, market mean 47.63, lead 0d |
| +10¢ | KXHIGHTSFO-26DEC29-B58.5 | 58° to 59° | NO | 42¢ | 37% | 48% | $0 | center 57.92, market mean 58.01, lead 0d |
| +10¢ | KXHIGHPHIL-26DEC30-B45.5 | 45° to 46° | NO | 31¢ | 30% | 60% | $0 | center 43.98, market mean 45.13, lead 1d |
| +9¢ | KXAAAGASM-26DEC31-3.34 | Above 3.34 | NO | 40¢ | 17% | 51% | $0 |  |
| +9¢ | KXHIGHLAX-26DEC29-T62 | 61° or below | NO | 43¢ | 7% | 48% | $0 | center 64.27, market mean 61.36, lead 0d |
| +9¢ | KXHIGHAUS-26DEC29-B58.5 | 58° to 59° | NO | 26¢ | 29% | 65% | $0 | center 59.62, market mean 58.17, lead 0d |
| +8¢ | KXHIGHDEN-26DEC29-B46.5 | 46° to 47° | YES | 2¢ | 37% | 10% | $0 | center 45.35, market mean 44.55, lead 0d |
| +8¢ | KXHIGHTDAL-26DEC29-B59.5 | 59° to 60° | YES | 5¢ | 40% | 13% | $0 | center 58.24, market mean 57.61, lead 0d |
| +8¢ | KXHIGHTDC-26DEC30-B48.5 | 48° to 49° | NO | 37¢ | 30% | 55% | $0 | center 47.11, market mean 48.14, lead 1d |
| +8¢ | KXAAAGASW-27JAN04-3.3000 | Above 3.3000 | NO | 3¢ | 64% | 89% | $0 |  |
| +8¢ | KXAAAGASW-27JAN04-3.3200 | Above 3.3200 | NO | 18¢ | 49% | 74% | $0 |  |
| +8¢ | KXHIGHTLV-26DEC30-B62.5 | 62° to 63° | NO | 44¢ | 22% | 48% | $0 | center 63.22, market mean 62.64, lead 1d |
| +8¢ | KXHIGHTPHX-26DEC30-B69.5 | 69° to 70° | NO | 35¢ | 33% | 57% | $0 | center 69.0, market mean 69.29, lead 1d |
| +7¢ | KXHIGHAUS-26DEC30-B67.5 | 67° to 68° | NO | 35¢ | 35% | 58% | $0 | center 67.47, market mean 67.72, lead 1d |
| +7¢ | KXHIGHTSATX-26DEC29-B61.5 | 61° to 62° | YES | 5¢ | 20% | 12% | $0 | center 59.87, market mean 59.66, lead 0d |
| +7¢ | KXHIGHTSFO-26DEC30-B56.5 | 56° to 57° | YES | 2¢ | 32% | 9% | $0 | center 57.57, market mean 59.91, lead 1d |
| +7¢ | KXHIGHTSFO-26DEC30-B60.5 | 60° to 61° | NO | 49¢ | 15% | 44% | $0 | center 57.57, market mean 59.91, lead 1d |
| +7¢ | KXHIGHLAX-26DEC30-B63.5 | 63° to 64° | NO | 45¢ | 25% | 48% | $0 | center 64.67, market mean 63.67, lead 1d |
| +6¢ | KXHIGHTOKC-26DEC30-B58.5 | 58° to 59° | NO | 38¢ | 31% | 56% | $0 | center 57.22, market mean 57.93, lead 1d |
| +6¢ | KXHIGHTLV-26DEC29-B59.5 | 59° to 60° | YES | 2¢ | 29% | 8% | $0 | center 58.87, market mean 56.09, lead 0d |
| +6¢ | KXHIGHNY-26DEC30-B42.5 | 42° to 43° | NO | 37¢ | 38% | 57% | $0 | center 42.71, market mean 43.16, lead 1d |
| +6¢ | KXHIGHMIA-26DEC30-T67 | 66° or below | NO | 41¢ | 31% | 53% | $0 | center 68.62, market mean 66.68, lead 1d |
| +6¢ | KXHIGHTSEA-26DEC29-B51.5 | 51° to 52° | NO | 5¢ | 69% | 90% | $0 | center 50.45, market mean 51.51, lead 0d |
| +4¢ | KXHIGHTATL-26DEC30-B50.5 | 50° to 51° | NO | 54¢ | 30% | 42% | $100 | center 49.52, market mean 51.25, lead 1d |
| +4¢ | KXHIGHTSATX-26DEC30-B68.5 | 68° to 69° | NO | 57¢ | 28% | 39% | $100 | center 67.42, market mean 67.53, lead 1d |
| +3¢ | KXHIGHTSEA-26DEC30-B47.5 | 47° to 48° | NO | 54¢ | 31% | 43% | $100 | center 47.85, market mean 47.36, lead 1d |
| +2¢ | KXHIGHTHOU-26DEC30-B65.5 | 65° to 66° | NO | 55¢ | 37% | 43% | $100 | center 65.3, market mean 64.52, lead 1d |
