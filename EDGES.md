# Model vs. market

Scanned 2026-12-04 07:51 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +8¢ | KXAAAGASW-26DEC07-3.5200 | Above 3.5200 | YES | 2¢ | 18% | 10% | $100 |  |
| +8¢ | KXHIGHLAX-26DEC04-B63.5 | 63° to 64° | YES | 18¢ | 36% | 26% | $100 | center 64.44, market mean 65.74, lead 1d |
| +6¢ | KXAAAGASM-26DEC31-3.50 | Above 3.50 | YES | 38¢ | 49% | 43% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXHIGHTATL-26DEC04-B72.5 | 72° to 73° | YES | 3¢ | 27% | 15% | $0 | center 71.48, market mean 67.88, lead 0d |
| +11¢ | KXAAAGASW-26DEC07-3.5000 | Above 3.5000 | YES | 7¢ | 53% | 18% | $0 |  |
| +11¢ | KXHIGHMIA-26DEC04-B82.5 | 82° to 83° | YES | 2¢ | 24% | 13% | $0 | center 84.49, market mean 85.28, lead 0d |
| +11¢ | KXHIGHTDC-26DEC04-B64.5 | 64° to 65° | YES | 10¢ | 33% | 21% | $0 | center 63.2, market mean 61.5, lead 0d |
| +10¢ | KXHIGHTATL-26DEC04-T68 | 67° or below | NO | 51¢ | 5% | 39% | $0 | center 71.48, market mean 67.88, lead 0d |
| +10¢ | KXHIGHMIA-26DEC04-B84.5 | 84° to 85° | NO | 42¢ | 39% | 49% | $0 | center 84.49, market mean 85.28, lead 0d |
| +9¢ | KXHIGHTSEA-26DEC04-B48.5 | 48° to 49° | NO | 28¢ | 27% | 63% | $0 | center 48.81, market mean 48.49, lead 1d |
| +9¢ | KXHIGHTDAL-26DEC04-B74.5 | 74° to 75° | NO | 53¢ | 28% | 38% | $0 | center 75.8, market mean 75.27, lead 0d |
| +9¢ | KXHIGHTNOLA-26DEC04-B78.5 | 78° to 79° | YES | 5¢ | 23% | 14% | $0 | center 80.92, market mean 83.16, lead 0d |
| +8¢ | KXHIGHNY-26DEC04-B58.5 | 58° to 59° | NO | 44¢ | 38% | 47% | $0 | center 58.33, market mean 58.27, lead 0d |
| +8¢ | KXHIGHDEN-26DEC04-B50.5 | 50° to 51° | NO | 64¢ | 18% | 28% | $0 | center 48.73, market mean 50.19, lead 0d |
| +8¢ | KXHIGHTATL-26DEC04-B70.5 | 70° to 71° | YES | 12¢ | 30% | 20% | $0 | center 71.48, market mean 67.88, lead 0d |
| +8¢ | KXAAAGASW-26DEC07-3.4800 | Above 3.4800 | YES | 50¢ | 85% | 58% | $0 |  |
| +8¢ | KXHIGHPHIL-26DEC04-B62.5 | 62° to 63° | NO | 46¢ | 35% | 46% | $0 | center 61.46, market mean 62.14, lead 0d |
| +8¢ | KXHIGHCHI-26DEC04-B60.5 | 60° to 61° | YES | 8¢ | 25% | 16% | $0 | center 58.54, market mean 58.05, lead 0d |
| +8¢ | KXHIGHTSATX-26DEC04-B82.5 | 82° to 83° | NO | 28¢ | 39% | 64% | $0 | center 82.79, market mean 82.62, lead 0d |
| +8¢ | KXHIGHTNOLA-26DEC04-T83 | 84° or above | NO | 44¢ | 22% | 48% | $0 | center 80.92, market mean 83.16, lead 0d |
| +8¢ | KXHIGHAUS-26DEC04-B80.5 | 80° to 81° | YES | 5¢ | 21% | 13% | $0 | center 82.81, market mean 83.69, lead 0d |
| +7¢ | KXHIGHTOKC-26DEC04-B65.5 | 65° to 66° | NO | 57¢ | 27% | 36% | $0 | center 64.2, market mean 64.48, lead 0d |
| +7¢ | KXHIGHTHOU-26DEC04-B79.5 | 79° to 80° | YES | 5¢ | 20% | 12% | $0 | center 81.93, market mean 83.39, lead 0d |
| +7¢ | KXHIGHTATL-26DEC04-B68.5 | 68° to 69° | NO | 66¢ | 18% | 27% | $0 | center 71.48, market mean 67.88, lead 0d |
| +6¢ | KXHIGHLAX-26DEC04-B65.5 | 65° to 66° | NO | 39¢ | 34% | 55% | $0 | center 64.44, market mean 65.74, lead 1d |
| +6¢ | KXHIGHCHI-26DEC04-B58.5 | 58° to 59° | NO | 48¢ | 39% | 46% | $0 | center 58.54, market mean 58.05, lead 0d |
| +6¢ | KXHIGHTOKC-26DEC04-B61.5 | 61° to 62° | YES | 6¢ | 18% | 12% | $0 | center 64.2, market mean 64.48, lead 0d |
| +6¢ | KXHIGHTDAL-26DEC04-B78.5 | 78° to 79° | YES | 6¢ | 18% | 12% | $0 | center 75.8, market mean 75.27, lead 0d |
| +5¢ | KXHIGHTLV-26DEC04-B58.5 | 58° to 59° | NO | 34¢ | 32% | 61% | $0 | center 57.79, market mean 58.5, lead 1d |
| +5¢ | KXHIGHTMIN-26DEC04-B50.5 | 50° to 51° | YES | 4¢ | 15% | 9% | $0 | center 47.69, market mean 47.55, lead 0d |
| +5¢ | KXHIGHTMIN-26DEC04-B46.5 | 46° to 47° | NO | 51¢ | 33% | 44% | $0 | center 47.69, market mean 47.55, lead 0d |
| +5¢ | KXHIGHTDC-26DEC04-B60.5 | 60° to 61° | NO | 67¢ | 17% | 28% | $0 | center 63.2, market mean 61.5, lead 0d |
| -1¢ | KXHIGHTSEA-26DEC04-B50.5 | 50° to 51° | YES | 18¢ | 23% | 17% | $100 | center 48.81, market mean 48.49, lead 1d |
| -2¢ | KXHIGHTLV-26DEC04-T56 | 55° or below | YES | 11¢ | 16% | 9% | $100 | center 57.79, market mean 58.5, lead 1d |
