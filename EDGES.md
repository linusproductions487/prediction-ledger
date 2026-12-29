# Model vs. market

Scanned 2026-12-29 23:29 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXAAAGASW-27JAN04-3.3400 | Above 3.3400 | NO | 44¢ | 34% | 46% | $100 |  |
| +9¢ | KXHIGHTATL-26DEC30-B50.5 | 50° to 51° | NO | 49¢ | 30% | 42% | $100 | center 49.52, market mean 51.22, lead 1d |
| +8¢ | KXHIGHTATL-26DEC30-B48.5 | 48° to 49° | YES | 10¢ | 29% | 18% | $100 | center 49.52, market mean 51.22, lead 1d |
| +7¢ | KXHIGHTATL-26DEC30-B52.5 | 52° to 53° | NO | 66¢ | 16% | 27% | $100 | center 49.52, market mean 51.22, lead 1d |
| +6¢ | KXHIGHTHOU-26DEC30-B63.5 | 63° to 64° | NO | 57¢ | 24% | 37% | $100 | center 65.3, market mean 64.55, lead 1d |
| +5¢ | KXHIGHMIA-26DEC30-T67 | 66° or below | NO | 45¢ | 41% | 50% | $100 | center 67.22, market mean 66.75, lead 1d |
| +5¢ | KXHIGHTDAL-26DEC30-B63.5 | 63° to 64° | NO | 52¢ | 33% | 43% | $100 | center 62.69, market mean 62.72, lead 1d |
| +5¢ | KXHIGHNY-26DEC30-B40.5 | 40° to 41° | YES | 7¢ | 22% | 12% | $100 | center 42.91, market mean 43.12, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +18¢ | KXAAAGASD-26DEC30-3.3350 | Above 3.3350 | NO | 13¢ | 15% | 69% | $0 |  |
| +16¢ | KXHIGHTLV-26DEC29-B55.5 | 55° to 56° | NO | 12¢ | 17% | 72% | $0 | center 58.67, market mean 55.77, lead 0d |
| +16¢ | KXAAAGASD-26DEC30-3.3300 | Above 3.3300 | NO | 2¢ | 32% | 82% | $0 |  |
| +14¢ | KXAAAGASM-26DEC31-3.33 | Above 3.33 | NO | 5¢ | 35% | 80% | $0 |  |
| +13¢ | KXHIGHTMIN-26DEC29-B34.5 | 34° to 35° | NO | 2¢ | 44% | 85% | $0 | center 35.58, market mean 34.53, lead 0d |
| +12¢ | KXHIGHTNOLA-26DEC30-B58.5 | 58° to 59° | NO | 35¢ | 17% | 53% | $0 | center 58.68, market mean 58.25, lead 1d |
| +9¢ | KXHIGHTSEA-26DEC29-B51.5 | 51° to 52° | NO | 2¢ | 60% | 89% | $0 | center 51.8, market mean 51.49, lead 0d |
| +8¢ | KXHIGHTPHX-26DEC29-B71.5 | 71° to 72° | YES | 2¢ | 37% | 10% | $0 | center 69.8, market mean 69.49, lead 0d |
| +8¢ | KXHIGHTSFO-26DEC30-B60.5 | 60° to 61° | NO | 46¢ | 15% | 46% | $0 | center 57.57, market mean 59.98, lead 1d |
| +8¢ | KXHIGHLAX-26DEC30-B63.5 | 63° to 64° | NO | 43¢ | 23% | 49% | $0 | center 65.12, market mean 63.73, lead 1d |
| +8¢ | KXHIGHTSEA-26DEC29-B53.5 | 53° to 54° | YES | 2¢ | 35% | 10% | $0 | center 51.8, market mean 51.49, lead 0d |
| +8¢ | KXAAAGASW-27JAN04-3.3000 | Above 3.3000 | NO | 3¢ | 64% | 89% | $0 |  |
| +8¢ | KXAAAGASW-27JAN04-3.3200 | Above 3.3200 | NO | 18¢ | 49% | 74% | $0 |  |
| +7¢ | KXHIGHTPHX-26DEC30-B69.5 | 69° to 70° | NO | 34¢ | 33% | 59% | $0 | center 69.05, market mean 69.37, lead 1d |
| +7¢ | KXHIGHAUS-26DEC30-B67.5 | 67° to 68° | NO | 35¢ | 34% | 58% | $0 | center 67.57, market mean 67.6, lead 1d |
| +7¢ | KXHIGHTOKC-26DEC30-B58.5 | 58° to 59° | NO | 34¢ | 32% | 59% | $0 | center 57.37, market mean 58.02, lead 1d |
| +7¢ | KXAAAGASM-26DEC31-3.34 | Above 3.34 | NO | 48¢ | 17% | 45% | $0 |  |
| +7¢ | KXHIGHTSFO-26DEC30-B56.5 | 56° to 57° | YES | 3¢ | 32% | 10% | $0 | center 57.57, market mean 59.98, lead 1d |
| +6¢ | KXHIGHNY-26DEC30-B42.5 | 42° to 43° | NO | 35¢ | 39% | 59% | $0 | center 42.91, market mean 43.12, lead 1d |
| +6¢ | KXHIGHTLV-26DEC30-B62.5 | 62° to 63° | NO | 48¢ | 22% | 46% | $0 | center 63.37, market mean 62.57, lead 1d |
| +5¢ | KXHIGHTLV-26DEC29-B57.5 | 57° to 58° | YES | 11¢ | 23% | 16% | $0 | center 58.67, market mean 55.77, lead 0d |
| +5¢ | KXHIGHPHIL-26DEC30-B45.5 | 45° to 46° | NO | 38¢ | 34% | 57% | $0 | center 44.48, market mean 44.96, lead 1d |
| +5¢ | KXHIGHTSFO-26DEC29-B58.5 | 58° to 59° | NO | 42¢ | 44% | 53% | $0 | center 57.57, market mean 58.03, lead 0d |
| +5¢ | KXHIGHTDC-26DEC30-B48.5 | 48° to 49° | NO | 42¢ | 29% | 53% | $0 | center 47.01, market mean 48.04, lead 1d |
| +4¢ | KXHIGHTSEA-26DEC30-B47.5 | 47° to 48° | NO | 53¢ | 31% | 43% | $100 | center 47.3, market mean 47.32, lead 1d |
| +4¢ | KXHIGHCHI-26DEC30-B43.5 | 43° to 44° | NO | 52¢ | 34% | 44% | $100 | center 44.39, market mean 43.47, lead 1d |
| +4¢ | KXHIGHTSATX-26DEC30-B68.5 | 68° to 69° | NO | 56¢ | 29% | 40% | $100 | center 67.67, market mean 67.56, lead 1d |
| +2¢ | KXHIGHLAX-26DEC30-B67.5 | 67° to 68° | YES | 10¢ | 22% | 12% | $100 | center 65.12, market mean 63.73, lead 1d |
| +1¢ | KXHIGHTHOU-26DEC30-B65.5 | 65° to 66° | NO | 56¢ | 37% | 43% | $100 | center 65.3, market mean 64.55, lead 1d |
| +1¢ | KXHIGHCHI-26DEC30-B47.5 | 47° to 48° | YES | 6¢ | 13% | 7% | $100 | center 44.39, market mean 43.47, lead 1d |
| +0¢ | KXHIGHTMIN-26DEC30-B34.5 | 34° to 35° | NO | 61¢ | 33% | 39% | $100 | center 35.18, market mean 35.2, lead 1d |
| +0¢ | KXHIGHDEN-26DEC30-B55.5 | 55° to 56° | NO | 62¢ | 31% | 38% | $100 | center 55.4, market mean 55.93, lead 1d |
| +0¢ | KXHIGHTSATX-26DEC30-B70.5 | 70° to 71° | YES | 9¢ | 16% | 9% | $100 | center 67.67, market mean 67.56, lead 1d |
| -0¢ | KXHIGHTDC-26DEC30-B44.5 | 44° to 45° | YES | 10¢ | 18% | 10% | $100 | center 47.01, market mean 48.04, lead 1d |
| -0¢ | KXHIGHTBOS-26DEC30-B39.5 | 39° to 40° | NO | 60¢ | 32% | 40% | $100 | center 38.49, market mean 38.68, lead 1d |
| -0¢ | KXHIGHTHOU-26DEC30-B67.5 | 67° to 68° | YES | 13¢ | 23% | 13% | $100 | center 65.3, market mean 64.55, lead 1d |
| -1¢ | KXHIGHTNOLA-26DEC30-T56 | 55° or below | YES | 11¢ | 18% | 10% | $100 | center 58.68, market mean 58.25, lead 1d |
| -2¢ | KXHIGHTLV-26DEC30-B66.5 | 66° to 67° | YES | 12¢ | 19% | 10% | $100 | center 63.37, market mean 62.57, lead 1d |
| -2¢ | KXHIGHTBOS-26DEC30-T37 | 36° or below | YES | 11¢ | 17% | 9% | $100 | center 38.49, market mean 38.68, lead 1d |
| -2¢ | KXHIGHTDAL-26DEC30-B65.5 | 65° to 66° | YES | 13¢ | 17% | 11% | $100 | center 62.69, market mean 62.72, lead 1d |
