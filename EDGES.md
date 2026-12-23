# Model vs. market

Scanned 2026-12-23 13:38 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXAAAGASW-26DEC28-3.4000 | Above 3.4000 | YES | 4¢ | 24% | 14% | $100 |  |
| +7¢ | KXAAAGASW-26DEC28-3.3400 | Above 3.3400 | YES | 56¢ | 71% | 63% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 19¢ | 33% | 26% | $100 |  |
| +5¢ | KXAAAGASW-26DEC28-3.4200 | Above 3.4200 | YES | 2¢ | 13% | 7% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXHIGHTOKC-26DEC23-T48 | 47° or below | NO | 5¢ | 43% | 83% | $0 | center 46.22, market mean 46.65, lead 0d |
| +11¢ | KXHIGHCHI-26DEC23-B56.5 | 56° to 57° | NO | 62¢ | 16% | 27% | $0 | center 59.31, market mean 57.63, lead 0d |
| +11¢ | KXHIGHLAX-26DEC23-B62.5 | 62° to 63° | NO | 40¢ | 38% | 49% | $0 | center 62.79, market mean 63.22, lead 0d |
| +11¢ | KXHIGHTLV-26DEC23-B46.5 | 46° to 47° | NO | 16¢ | 35% | 73% | $0 | center 47.22, market mean 46.76, lead 0d |
| +10¢ | KXHIGHTPHX-26DEC23-T54 | 53° or below | NO | 60¢ | 18% | 30% | $0 | center 55.34, market mean 53.96, lead 0d |
| +10¢ | KXHIGHTPHX-26DEC23-B54.5 | 54° to 55° | NO | 44¢ | 35% | 46% | $0 | center 55.34, market mean 53.96, lead 0d |
| +10¢ | KXHIGHLAX-26DEC23-T62 | 61° or below | YES | 5¢ | 26% | 15% | $0 | center 62.79, market mean 63.22, lead 0d |
| +10¢ | KXHIGHTATL-26DEC23-B69.5 | 69° to 70° | YES | 4¢ | 25% | 14% | $0 | center 67.6, market mean 65.77, lead 0d |
| +10¢ | KXHIGHTSFO-26DEC23-B54.5 | 54° to 55° | NO | 46¢ | 34% | 44% | $0 | center 53.59, market mean 53.95, lead 0d |
| +9¢ | KXHIGHTNOLA-26DEC23-B75.5 | 75° to 76° | NO | 62¢ | 18% | 29% | $0 | center 74.14, market mean 75.07, lead 0d |
| +8¢ | KXAAAGASW-26DEC28-3.3600 | Above 3.3600 | YES | 19¢ | 55% | 27% | $0 |  |
| +8¢ | KXHIGHMIA-26DEC23-B83.5 | 83° to 84° | NO | 50¢ | 33% | 42% | $0 | center 82.31, market mean 82.62, lead 0d |
| +8¢ | KXHIGHTLV-26DEC23-T46 | 45° or below | YES | 3¢ | 20% | 11% | $0 | center 47.22, market mean 46.76, lead 0d |
| +8¢ | KXAAAGASW-26DEC28-3.3800 | Above 3.3800 | YES | 6¢ | 38% | 14% | $0 |  |
| +8¢ | KXHIGHTBOS-26DEC23-B55.5 | 55° to 56° | YES | 8¢ | 23% | 15% | $0 | center 53.66, market mean 52.14, lead 0d |
| +8¢ | KXHIGHTLV-26DEC23-B48.5 | 48° to 49° | YES | 14¢ | 32% | 22% | $0 | center 47.22, market mean 46.76, lead 0d |
| +7¢ | KXHIGHTATL-26DEC23-T65 | 64° or below | NO | 79¢ | 6% | 14% | $0 | center 67.6, market mean 65.77, lead 0d |
| +7¢ | KXHIGHNY-26DEC23-B60.5 | 60° to 61° | NO | 49¢ | 36% | 44% | $0 | center 61.3, market mean 61.1, lead 0d |
| +7¢ | KXHIGHTHOU-26DEC23-B74.5 | 74° to 75° | YES | 2¢ | 31% | 9% | $0 | center 71.34, market mean 72.49, lead 0d |
| +6¢ | KXHIGHMIA-26DEC23-B79.5 | 79° to 80° | YES | 2¢ | 16% | 9% | $0 | center 82.31, market mean 82.62, lead 0d |
| +6¢ | KXHIGHCHI-26DEC23-B58.5 | 58° to 59° | NO | 51¢ | 36% | 43% | $0 | center 59.31, market mean 57.63, lead 0d |
| +6¢ | KXHIGHDEN-26DEC23-B26.5 | 26° to 27° | YES | 4¢ | 30% | 10% | $0 | center 25.08, market mean 23.17, lead 0d |
| +6¢ | KXHIGHDEN-26DEC23-B22.5 | 22° to 23° | NO | 55¢ | 18% | 39% | $0 | center 25.08, market mean 23.17, lead 0d |
| +6¢ | KXHIGHCHI-26DEC23-B60.5 | 60° to 61° | YES | 6¢ | 33% | 12% | $0 | center 59.31, market mean 57.63, lead 0d |
| +6¢ | KXHIGHTATL-26DEC23-B65.5 | 65° to 66° | NO | 50¢ | 23% | 44% | $0 | center 67.6, market mean 65.77, lead 0d |
| +6¢ | KXHIGHTBOS-26DEC23-T51 | 50° or below | NO | 79¢ | 7% | 15% | $0 | center 53.66, market mean 52.14, lead 0d |
| +6¢ | KXHIGHTSEA-26DEC23-B44.5 | 44° to 45° | NO | 53¢ | 34% | 41% | $0 | center 43.71, market mean 44.44, lead 0d |
| +6¢ | KXHIGHTNOLA-26DEC23-B71.5 | 71° to 72° | YES | 12¢ | 27% | 18% | $0 | center 74.14, market mean 75.07, lead 0d |
| +6¢ | KXHIGHPHIL-26DEC23-B67.5 | 67° to 68° | NO | 56¢ | 30% | 38% | $0 | center 66.72, market mean 66.47, lead 0d |
| +6¢ | KXHIGHPHIL-26DEC23-B69.5 | 69° to 70° | YES | 7¢ | 18% | 12% | $0 | center 66.72, market mean 66.47, lead 0d |
| +6¢ | KXHIGHTATL-26DEC23-B67.5 | 67° to 68° | YES | 26¢ | 38% | 31% | $0 | center 67.6, market mean 65.77, lead 0d |
| +5¢ | KXHIGHTPHX-26DEC23-B56.5 | 56° to 57° | YES | 9¢ | 33% | 14% | $0 | center 55.34, market mean 53.96, lead 0d |
| +5¢ | KXHIGHTDC-26DEC23-B67.5 | 67° to 68° | NO | 63¢ | 26% | 32% | $0 | center 65.78, market mean 66.04, lead 0d |
