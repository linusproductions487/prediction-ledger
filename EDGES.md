# Model vs. market

Scanned 2026-12-30 06:09 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +7¢ | KXHIGHDEN-26DEC30-B55.5 | 55° to 56° | NO | 57¢ | 26% | 36% | $100 | center 55.3, market mean 56.21, lead 1d |
| +6¢ | KXHIGHLAX-26DEC30-B67.5 | 67° to 68° | YES | 5¢ | 21% | 11% | $100 | center 65.22, market mean 63.71, lead 1d |
| +6¢ | KXHIGHTLV-26DEC30-B60.5 | 60° to 61° | NO | 65¢ | 18% | 29% | $100 | center 63.37, market mean 62.12, lead 1d |
| +5¢ | KXAAAGASW-27JAN04-3.3600 | Above 3.3600 | NO | 68¢ | 22% | 27% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +15¢ | KXAAAGASM-26DEC31-3.33 | Above 3.33 | NO | 4¢ | 35% | 81% | $0 |  |
| +11¢ | KXHIGHTATL-26DEC30-B48.5 | 48° to 49° | YES | 11¢ | 33% | 22% | $0 | center 49.67, market mean 51.05, lead 0d |
| +11¢ | KXHIGHNY-26DEC30-B42.5 | 42° to 43° | NO | 40¢ | 38% | 49% | $0 | center 42.76, market mean 43.17, lead 0d |
| +11¢ | KXHIGHTNOLA-26DEC30-T56 | 55° or below | YES | 2¢ | 24% | 13% | $0 | center 58.78, market mean 58.1, lead 0d |
| +10¢ | KXAAAGASM-26DEC31-3.34 | Above 3.34 | NO | 38¢ | 17% | 52% | $0 |  |
| +10¢ | KXHIGHLAX-26DEC30-B63.5 | 63° to 64° | NO | 38¢ | 23% | 52% | $0 | center 65.22, market mean 63.71, lead 1d |
| +9¢ | KXHIGHTOKC-26DEC30-B58.5 | 58° to 59° | NO | 28¢ | 33% | 63% | $0 | center 57.37, market mean 58.07, lead 0d |
| +9¢ | KXHIGHTATL-26DEC30-B52.5 | 52° to 53° | NO | 66¢ | 15% | 25% | $0 | center 49.67, market mean 51.05, lead 0d |
| +9¢ | KXHIGHTDC-26DEC30-B48.5 | 48° to 49° | NO | 32¢ | 29% | 59% | $0 | center 46.96, market mean 48.07, lead 0d |
| +9¢ | KXHIGHNY-26DEC30-B40.5 | 40° to 41° | YES | 4¢ | 22% | 13% | $0 | center 42.76, market mean 43.17, lead 0d |
| +9¢ | KXHIGHTDAL-26DEC30-B61.5 | 61° to 62° | NO | 50¢ | 32% | 41% | $0 | center 62.74, market mean 62.53, lead 0d |
| +8¢ | KXHIGHTDC-26DEC30-B44.5 | 44° to 45° | YES | 2¢ | 19% | 10% | $0 | center 46.96, market mean 48.07, lead 0d |
| +8¢ | KXAAAGASW-27JAN04-3.3200 | Above 3.3200 | NO | 16¢ | 49% | 76% | $0 |  |
| +8¢ | KXAAAGASW-27JAN04-3.3000 | Above 3.3000 | NO | 3¢ | 64% | 89% | $0 |  |
| +7¢ | KXHIGHPHIL-26DEC30-B45.5 | 45° to 46° | NO | 33¢ | 34% | 60% | $0 | center 44.48, market mean 45.0, lead 0d |
| +7¢ | KXHIGHTATL-26DEC30-B50.5 | 50° to 51° | NO | 49¢ | 35% | 44% | $0 | center 49.67, market mean 51.05, lead 0d |
| +7¢ | KXHIGHTSFO-26DEC30-B60.5 | 60° to 61° | NO | 54¢ | 15% | 39% | $0 | center 57.57, market mean 59.84, lead 1d |
| +7¢ | KXHIGHTSATX-26DEC30-B66.5 | 66° to 67° | NO | 33¢ | 35% | 60% | $0 | center 67.57, market mean 67.17, lead 0d |
| +7¢ | KXHIGHTNOLA-26DEC30-B58.5 | 58° to 59° | NO | 47¢ | 14% | 46% | $0 | center 58.78, market mean 58.1, lead 0d |
| +6¢ | KXHIGHMIA-26DEC30-B69.5 | 69° to 70° | YES | 5¢ | 18% | 11% | $0 | center 67.12, market mean 66.3, lead 0d |
| +6¢ | KXAAAGASW-27JAN04-3.3400 | Above 3.3400 | NO | 37¢ | 34% | 57% | $0 |  |
| +6¢ | KXHIGHAUS-26DEC30-B67.5 | 67° to 68° | NO | 35¢ | 38% | 59% | $0 | center 67.47, market mean 67.43, lead 0d |
| +6¢ | KXHIGHTSEA-26DEC30-B47.5 | 47° to 48° | NO | 42¢ | 31% | 52% | $0 | center 47.5, market mean 47.63, lead 1d |
| +6¢ | KXHIGHTOKC-26DEC30-B54.5 | 54° to 55° | YES | 2¢ | 15% | 8% | $0 | center 57.37, market mean 58.07, lead 0d |
| +6¢ | KXHIGHTHOU-26DEC30-B67.5 | 67° to 68° | YES | 2¢ | 15% | 8% | $0 | center 64.65, market mean 64.32, lead 0d |
| +6¢ | KXHIGHTBOS-26DEC30-B41.5 | 41° to 42° | YES | 2¢ | 15% | 8% | $0 | center 38.64, market mean 38.5, lead 0d |
| +6¢ | KXHIGHTSFO-26DEC30-B56.5 | 56° to 57° | YES | 6¢ | 32% | 12% | $0 | center 57.57, market mean 59.84, lead 1d |
| +6¢ | KXHIGHCHI-26DEC30-B45.5 | 45° to 46° | YES | 6¢ | 18% | 12% | $0 | center 42.94, market mean 42.44, lead 0d |
| +6¢ | KXHIGHTHOU-26DEC30-T63 | 62° or below | YES | 2¢ | 14% | 8% | $0 | center 64.65, market mean 64.32, lead 0d |
| +6¢ | KXHIGHTHOU-26DEC30-B63.5 | 63° to 64° | NO | 40¢ | 34% | 54% | $0 | center 64.65, market mean 64.32, lead 0d |
| +6¢ | KXHIGHPHIL-26DEC30-B41.5 | 41° to 42° | YES | 2¢ | 14% | 8% | $0 | center 44.48, market mean 45.0, lead 0d |
| +6¢ | KXHIGHTSATX-26DEC30-B70.5 | 70° to 71° | YES | 2¢ | 14% | 8% | $0 | center 67.57, market mean 67.17, lead 0d |
| +6¢ | KXHIGHTMIN-26DEC30-B38.5 | 38° to 39° | YES | 4¢ | 16% | 10% | $0 | center 35.73, market mean 34.66, lead 0d |
| +6¢ | KXHIGHCHI-26DEC30-B41.5 | 41° to 42° | NO | 58¢ | 30% | 36% | $0 | center 42.94, market mean 42.44, lead 0d |
| +6¢ | KXHIGHMIA-26DEC30-T67 | 66° or below | NO | 33¢ | 42% | 61% | $0 | center 67.12, market mean 66.3, lead 0d |
| +6¢ | KXHIGHTBOS-26DEC30-T37 | 36° or below | YES | 2¢ | 13% | 7% | $0 | center 38.64, market mean 38.5, lead 0d |
| +5¢ | KXHIGHTSATX-26DEC30-B64.5 | 64° to 65° | YES | 2¢ | 13% | 7% | $0 | center 67.57, market mean 67.17, lead 0d |
| +5¢ | KXHIGHTDC-26DEC30-B46.5 | 46° to 47° | YES | 26¢ | 37% | 31% | $0 | center 46.96, market mean 48.07, lead 0d |
| +5¢ | KXHIGHTDAL-26DEC30-B65.5 | 65° to 66° | YES | 5¢ | 16% | 10% | $0 | center 62.74, market mean 62.53, lead 0d |
| +3¢ | KXHIGHTLV-26DEC30-B66.5 | 66° to 67° | YES | 7¢ | 19% | 10% | $100 | center 63.37, market mean 62.12, lead 1d |
