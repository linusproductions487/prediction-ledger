# Model vs. market

Scanned 2026-12-04 21:37 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXAAAGASW-26DEC07-3.4600 | Above 3.4600 | NO | 2¢ | 76% | 87% | $100 |  |
| +10¢ | KXHIGHNY-26DEC05-B65.5 | 65° to 66° | NO | 46¢ | 32% | 44% | $100 | center 66.41, market mean 66.16, lead 1d |
| +8¢ | KXHIGHTATL-26DEC05-B77.5 | 77° to 78° | NO | 59¢ | 22% | 33% | $100 | center 75.49, market mean 76.76, lead 1d |
| +7¢ | KXAAAGASM-26DEC31-3.50 | Above 3.50 | YES | 28¢ | 45% | 35% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 51¢ | 65% | 57% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +20¢ | KXHIGHTATL-26DEC04-T68 | 67° or below | NO | 4¢ | 15% | 76% | $0 | center 70.89, market mean 66.68, lead 0d |
| +17¢ | KXHIGHTDC-26DEC04-B60.5 | 60° to 61° | NO | 5¢ | 23% | 78% | $0 | center 62.41, market mean 60.6, lead 0d |
| +16¢ | KXAAAGASD-26DEC05-3.4850 | Above 3.4850 | YES | 3¢ | 69% | 19% | $0 |  |
| +14¢ | KXHIGHTDAL-26DEC04-B74.5 | 74° to 75° | NO | 3¢ | 40% | 83% | $0 | center 74.12, market mean 74.65, lead 0d |
| +14¢ | KXHIGHTHOU-26DEC04-T86 | 87° or above | YES | 7¢ | 63% | 21% | $0 | center 86.0, market mean 85.53, lead 0d |
| +13¢ | KXHIGHTHOU-26DEC04-B85.5 | 85° to 86° | NO | 7¢ | 37% | 80% | $0 | center 86.0, market mean 85.53, lead 0d |
| +12¢ | KXHIGHDEN-26DEC04-B48.5 | 48° to 49° | NO | 15¢ | 25% | 73% | $0 | center 49.73, market mean 48.64, lead 0d |
| +12¢ | KXAAAGASD-26DEC05-3.4800 | Above 3.4800 | YES | 33¢ | 83% | 45% | $0 |  |
| +11¢ | KXHIGHTMIN-26DEC04-B48.5 | 48° to 49° | YES | 2¢ | 48% | 13% | $0 | center 47.66, market mean 46.61, lead 0d |
| +11¢ | KXHIGHTDC-26DEC04-B62.5 | 62° to 63° | YES | 5¢ | 52% | 16% | $0 | center 62.41, market mean 60.6, lead 0d |
| +10¢ | KXHIGHTLV-26DEC04-B58.5 | 58° to 59° | NO | 9¢ | 41% | 80% | $0 | center 58.14, market mean 58.46, lead 0d |
| +10¢ | KXHIGHTDAL-26DEC04-B76.5 | 76° to 77° | YES | 5¢ | 26% | 15% | $0 | center 74.12, market mean 74.65, lead 0d |
| +10¢ | KXHIGHTLV-26DEC04-B60.5 | 60° to 61° | YES | 2¢ | 22% | 12% | $0 | center 58.14, market mean 58.46, lead 0d |
| +10¢ | KXAAAGASW-26DEC07-3.4900 | Above 3.4900 | YES | 2¢ | 42% | 12% | $0 |  |
| +9¢ | KXHIGHDEN-26DEC04-B50.5 | 50° to 51° | YES | 10¢ | 30% | 19% | $0 | center 49.73, market mean 48.64, lead 0d |
| +9¢ | KXHIGHNY-26DEC04-B58.5 | 58° to 59° | NO | 11¢ | 51% | 80% | $0 | center 59.0, market mean 58.68, lead 0d |
| +9¢ | KXHIGHLAX-26DEC04-B67.5 | 67° to 68° | YES | 3¢ | 22% | 12% | $0 | center 65.11, market mean 65.34, lead 0d |
| +9¢ | KXHIGHTSATX-26DEC04-B82.5 | 82° to 83° | NO | 4¢ | 56% | 87% | $0 | center 82.7, market mean 82.55, lead 0d |
| +9¢ | KXHIGHLAX-26DEC04-B63.5 | 63° to 64° | YES | 13¢ | 32% | 22% | $0 | center 65.11, market mean 65.34, lead 0d |
| +9¢ | KXHIGHLAX-26DEC04-B65.5 | 65° to 66° | NO | 18¢ | 41% | 73% | $0 | center 65.11, market mean 65.34, lead 0d |
| +9¢ | KXHIGHTSEA-26DEC04-B48.5 | 48° to 49° | NO | 22¢ | 40% | 69% | $0 | center 48.73, market mean 48.44, lead 0d |
| +8¢ | KXHIGHTPHX-26DEC05-B64.5 | 64° to 65° | NO | 44¢ | 19% | 48% | $0 | center 62.2, market mean 64.7, lead 1d |
| +8¢ | KXHIGHTPHX-26DEC04-B70.5 | 70° to 71° | YES | 3¢ | 19% | 11% | $0 | center 67.4, market mean 66.91, lead 0d |
| +8¢ | KXAAAGASW-26DEC07-3.4800 | Above 3.4800 | YES | 22¢ | 54% | 30% | $0 |  |
| +7¢ | KXHIGHNY-26DEC04-B60.5 | 60° to 61° | YES | 9¢ | 41% | 16% | $0 | center 59.0, market mean 58.68, lead 0d |
| +7¢ | KXHIGHTATL-26DEC04-B68.5 | 68° to 69° | YES | 3¢ | 18% | 10% | $0 | center 70.89, market mean 66.68, lead 0d |
| +7¢ | KXHIGHTOKC-26DEC04-B63.5 | 63° to 64° | NO | 16¢ | 48% | 77% | $0 | center 63.45, market mean 63.79, lead 0d |
| +7¢ | KXHIGHTSEA-26DEC04-B50.5 | 50° to 51° | YES | 11¢ | 28% | 18% | $0 | center 48.73, market mean 48.44, lead 0d |
| +7¢ | KXHIGHTSEA-26DEC05-B48.5 | 48° to 49° | NO | 44¢ | 27% | 49% | $0 | center 48.83, market mean 48.38, lead 1d |
| +7¢ | KXHIGHTMIN-26DEC05-B44.5 | 44° to 45° | NO | 50¢ | 21% | 43% | $0 | center 46.91, market mean 44.21, lead 1d |
| +6¢ | KXHIGHCHI-26DEC04-T58 | 57° or below | NO | 36¢ | 29% | 57% | $0 | center 57.96, market mean 57.27, lead 0d |
| +6¢ | KXHIGHTSFO-26DEC04-B61.5 | 61° to 62° | YES | 19¢ | 46% | 25% | $0 | center 58.91, market mean 59.95, lead 0d |
| +6¢ | KXHIGHTPHX-26DEC04-B66.5 | 66° to 67° | NO | 27¢ | 31% | 67% | $0 | center 67.4, market mean 66.91, lead 0d |
| +6¢ | KXHIGHTHOU-26DEC05-B81.5 | 81° to 82° | NO | 40¢ | 33% | 54% | $0 | center 80.63, market mean 81.95, lead 1d |
| +6¢ | KXHIGHMIA-26DEC05-B84.5 | 84° to 85° | NO | 35¢ | 37% | 60% | $0 | center 84.55, market mean 85.1, lead 1d |
| +6¢ | KXHIGHTMIN-26DEC05-B46.5 | 46° to 47° | YES | 10¢ | 35% | 16% | $0 | center 46.91, market mean 44.21, lead 1d |
| +5¢ | KXHIGHCHI-26DEC05-B56.5 | 56° to 57° | NO | 45¢ | 29% | 50% | $0 | center 55.36, market mean 55.97, lead 1d |
| +5¢ | KXHIGHTSFO-26DEC05-B60.5 | 60° to 61° | NO | 47¢ | 25% | 48% | $0 | center 58.61, market mean 60.06, lead 1d |
| +5¢ | KXHIGHTMIN-26DEC05-T44 | 43° or below | NO | 67¢ | 5% | 28% | $0 | center 46.91, market mean 44.21, lead 1d |
| +5¢ | KXHIGHLAX-26DEC05-B65.5 | 65° to 66° | NO | 47¢ | 39% | 48% | $100 | center 65.81, market mean 66.22, lead 1d |
