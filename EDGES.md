# Model vs. market

Scanned 2026-12-04 20:44 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXAAAGASW-26DEC07-3.4600 | Above 3.4600 | NO | 3¢ | 76% | 87% | $100 |  |
| +9¢ | KXHIGHNY-26DEC05-B65.5 | 65° to 66° | NO | 47¢ | 32% | 44% | $100 | center 66.41, market mean 66.16, lead 1d |
| +8¢ | KXAAAGASM-26DEC31-3.50 | Above 3.50 | YES | 28¢ | 45% | 35% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 51¢ | 65% | 57% | $100 |  |
| +5¢ | KXHIGHTDAL-26DEC05-B79.5 | 79° to 80° | NO | 63¢ | 21% | 32% | $100 | center 77.27, market mean 78.74, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +16¢ | KXAAAGASD-26DEC05-3.4850 | Above 3.4850 | YES | 2¢ | 69% | 18% | $0 |  |
| +15¢ | KXHIGHTDC-26DEC04-B58.5 | 58° to 59° | NO | 18¢ | 4% | 67% | $0 | center 62.46, market mean 58.73, lead 0d |
| +15¢ | KXHIGHTDAL-26DEC04-B74.5 | 74° to 75° | NO | 5¢ | 35% | 80% | $0 | center 74.12, market mean 74.66, lead 0d |
| +14¢ | KXHIGHTHOU-26DEC04-T86 | 87° or above | YES | 4¢ | 63% | 18% | $0 | center 86.0, market mean 85.47, lead 0d |
| +14¢ | KXHIGHTHOU-26DEC04-B85.5 | 85° to 86° | NO | 6¢ | 37% | 80% | $0 | center 86.0, market mean 85.47, lead 0d |
| +13¢ | KXHIGHTMIN-26DEC04-B46.5 | 46° to 47° | NO | 3¢ | 42% | 84% | $0 | center 47.66, market mean 46.63, lead 0d |
| +12¢ | KXHIGHLAX-26DEC04-B65.5 | 65° to 66° | NO | 7¢ | 41% | 81% | $0 | center 65.11, market mean 65.49, lead 0d |
| +11¢ | KXHIGHTLV-26DEC04-B58.5 | 58° to 59° | NO | 7¢ | 41% | 82% | $0 | center 58.34, market mean 58.56, lead 0d |
| +11¢ | KXHIGHTATL-26DEC04-T68 | 67° or below | NO | 25¢ | 16% | 64% | $0 | center 70.89, market mean 66.98, lead 0d |
| +11¢ | KXHIGHTMIN-26DEC04-B48.5 | 48° to 49° | YES | 3¢ | 48% | 14% | $0 | center 47.66, market mean 46.63, lead 0d |
| +11¢ | KXHIGHNY-26DEC04-B60.5 | 60° to 61° | YES | 6¢ | 28% | 17% | $0 | center 58.46, market mean 58.62, lead 0d |
| +10¢ | KXAAAGASD-26DEC05-3.4800 | Above 3.4800 | YES | 39¢ | 83% | 49% | $0 |  |
| +10¢ | KXAAAGASW-26DEC07-3.4900 | Above 3.4900 | YES | 2¢ | 42% | 12% | $0 |  |
| +9¢ | KXHIGHDEN-26DEC04-B48.5 | 48° to 49° | NO | 29¢ | 26% | 62% | $0 | center 49.68, market mean 49.02, lead 0d |
| +9¢ | KXHIGHTLV-26DEC04-B60.5 | 60° to 61° | YES | 5¢ | 24% | 14% | $0 | center 58.34, market mean 58.56, lead 0d |
| +9¢ | KXHIGHTPHX-26DEC05-B64.5 | 64° to 65° | NO | 44¢ | 19% | 47% | $0 | center 62.2, market mean 64.64, lead 1d |
| +9¢ | KXHIGHTOKC-26DEC04-B63.5 | 63° to 64° | NO | 11¢ | 47% | 80% | $0 | center 63.45, market mean 63.69, lead 0d |
| +9¢ | KXHIGHTSATX-26DEC04-B82.5 | 82° to 83° | NO | 8¢ | 55% | 83% | $0 | center 82.8, market mean 82.55, lead 0d |
| +9¢ | KXHIGHNY-26DEC04-B58.5 | 58° to 59° | NO | 8¢ | 52% | 83% | $0 | center 58.46, market mean 58.62, lead 0d |
| +8¢ | KXHIGHTDAL-26DEC04-B76.5 | 76° to 77° | YES | 5¢ | 23% | 13% | $0 | center 74.12, market mean 74.66, lead 0d |
| +8¢ | KXHIGHLAX-26DEC04-B67.5 | 67° to 68° | YES | 4¢ | 22% | 12% | $0 | center 65.11, market mean 65.49, lead 0d |
| +8¢ | KXHIGHTMIN-26DEC05-B44.5 | 44° to 45° | NO | 45¢ | 21% | 47% | $0 | center 46.91, market mean 44.41, lead 1d |
| +8¢ | KXHIGHTSFO-26DEC05-B60.5 | 60° to 61° | NO | 41¢ | 25% | 51% | $0 | center 58.61, market mean 60.13, lead 1d |
| +8¢ | KXHIGHTPHX-26DEC04-B66.5 | 66° to 67° | NO | 30¢ | 31% | 62% | $0 | center 67.5, market mean 67.14, lead 0d |
| +7¢ | KXHIGHDEN-26DEC04-T51 | 52° or above | YES | 3¢ | 35% | 10% | $0 | center 49.68, market mean 49.02, lead 0d |
| +7¢ | KXHIGHMIA-26DEC05-B84.5 | 84° to 85° | NO | 33¢ | 37% | 60% | $0 | center 84.55, market mean 85.09, lead 1d |
| +7¢ | KXHIGHTSEA-26DEC05-B48.5 | 48° to 49° | NO | 44¢ | 27% | 49% | $0 | center 48.73, market mean 48.36, lead 1d |
| +7¢ | KXAAAGASW-26DEC07-3.4800 | Above 3.4800 | YES | 24¢ | 54% | 31% | $0 |  |
| +7¢ | KXHIGHTSEA-26DEC04-B48.5 | 48° to 49° | NO | 24¢ | 40% | 69% | $0 | center 48.73, market mean 48.57, lead 0d |
| +7¢ | KXHIGHTOKC-26DEC04-B65.5 | 65° to 66° | YES | 10¢ | 25% | 17% | $0 | center 63.45, market mean 63.69, lead 0d |
| +7¢ | KXHIGHTPHX-26DEC04-B70.5 | 70° to 71° | YES | 5¢ | 19% | 12% | $0 | center 67.5, market mean 67.14, lead 0d |
| +6¢ | KXHIGHAUS-26DEC05-B83.5 | 83° to 84° | NO | 46¢ | 27% | 48% | $0 | center 83.64, market mean 83.4, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC04-B59.5 | 59° to 60° | NO | 41¢ | 45% | 53% | $0 | center 58.86, market mean 60.27, lead 0d |
| +6¢ | KXHIGHTSEA-26DEC04-B50.5 | 50° to 51° | YES | 14¢ | 28% | 20% | $0 | center 48.73, market mean 48.57, lead 0d |
| +5¢ | KXHIGHCHI-26DEC05-B56.5 | 56° to 57° | NO | 45¢ | 29% | 50% | $0 | center 55.36, market mean 55.91, lead 1d |
| +5¢ | KXHIGHAUS-26DEC04-B82.5 | 82° to 83° | NO | 40¢ | 47% | 55% | $0 | center 82.79, market mean 83.35, lead 0d |
| +5¢ | KXHIGHCHI-26DEC04-T58 | 57° or below | NO | 44¢ | 29% | 51% | $0 | center 57.96, market mean 57.49, lead 0d |
| +5¢ | KXHIGHLAX-26DEC04-B63.5 | 63° to 64° | YES | 6¢ | 32% | 11% | $0 | center 65.11, market mean 65.49, lead 0d |
| +5¢ | KXHIGHTNOLA-26DEC05-B80.5 | 80° to 81° | NO | 63¢ | 11% | 32% | $0 | center 79.3, market mean 79.93, lead 1d |
| +5¢ | KXHIGHTMIN-26DEC05-B48.5 | 48° to 49° | YES | 10¢ | 27% | 15% | $100 | center 46.91, market mean 44.41, lead 1d |
