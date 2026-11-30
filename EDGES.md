# Model vs. market

Scanned 2026-11-30 21:38 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXAAAGASW-26DEC07-3.4200 | Above 3.4200 | NO | 27¢ | 52% | 63% | $100 |  |
| +9¢ | KXHIGHNY-26DEC01-B50.5 | 50° to 51° | NO | 63¢ | 16% | 28% | $100 | center 47.63, market mean 49.14, lead 1d |
| +8¢ | KXAAAGASW-26DEC07-3.4600 | Above 3.4600 | NO | 65¢ | 18% | 27% | $100 |  |
| +7¢ | KXHIGHNY-26DEC01-B46.5 | 46° to 47° | YES | 11¢ | 30% | 18% | $100 | center 47.63, market mean 49.14, lead 1d |
| +7¢ | KXAAAGASW-26DEC07-3.4000 | Above 3.4000 | NO | 16¢ | 70% | 77% | $100 |  |
| +6¢ | KXHIGHTBOS-26DEC01-B43.5 | 43° to 44° | YES | 14¢ | 32% | 21% | $100 | center 44.11, market mean 45.73, lead 1d |
| +6¢ | KXHIGHNY-26DEC01-B48.5 | 48° to 49° | NO | 52¢ | 32% | 42% | $100 | center 47.63, market mean 49.14, lead 1d |
| +5¢ | KXHIGHTNOLA-26DEC01-B65.5 | 65° to 66° | NO | 76¢ | 7% | 19% | $100 | center 62.96, market mean 63.87, lead 1d |
| +5¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 42¢ | 47% | 53% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +16¢ | KXAAAGASD-26DEC01-3.4900 | Above 3.4900 | YES | 7¢ | 73% | 23% | $0 |  |
| +14¢ | KXHIGHTSFO-26NOV30-B61.5 | 61° to 62° | NO | 5¢ | 38% | 81% | $0 | center 61.54, market mean 61.63, lead 0d |
| +13¢ | KXHIGHTHOU-26NOV30-B63.5 | 63° to 64° | NO | 3¢ | 41% | 84% | $0 | center 64.23, market mean 63.56, lead 0d |
| +12¢ | KXHIGHAUS-26NOV30-B64.5 | 64° to 65° | NO | 5¢ | 44% | 83% | $0 | center 64.21, market mean 64.6, lead 0d |
| +11¢ | KXHIGHTATL-26DEC01-B62.5 | 62° to 63° | NO | 42¢ | 12% | 47% | $0 | center 59.14, market mean 61.99, lead 1d |
| +11¢ | KXHIGHTNOLA-26DEC01-B63.5 | 63° to 64° | NO | 47¢ | 8% | 42% | $0 | center 62.96, market mean 63.87, lead 1d |
| +10¢ | KXHIGHTSFO-26NOV30-B63.5 | 63° to 64° | YES | 6¢ | 49% | 16% | $0 | center 61.54, market mean 61.63, lead 0d |
| +10¢ | KXHIGHTBOS-26DEC01-B45.5 | 45° to 46° | NO | 34¢ | 25% | 56% | $0 | center 44.11, market mean 45.73, lead 1d |
| +10¢ | KXHIGHLAX-26NOV30-B67.5 | 67° to 68° | NO | 31¢ | 23% | 59% | $0 | center 69.66, market mean 68.14, lead 0d |
| +9¢ | KXHIGHTSEA-26DEC01-B50.5 | 50° to 51° | NO | 36¢ | 26% | 55% | $0 | center 50.38, market mean 50.97, lead 1d |
| +9¢ | KXHIGHTPHX-26NOV30-B74.5 | 74° to 75° | YES | 4¢ | 42% | 13% | $0 | center 75.69, market mean 76.61, lead 0d |
| +9¢ | KXHIGHTNOLA-26DEC01-T61 | 60° or below | YES | 3¢ | 41% | 12% | $0 | center 62.96, market mean 63.87, lead 1d |
| +9¢ | KXHIGHTDC-26DEC01-B52.5 | 52° to 53° | NO | 36¢ | 19% | 55% | $0 | center 49.96, market mean 51.9, lead 1d |
| +9¢ | KXAAAGASD-26DEC01-3.4850 | Above 3.4850 | YES | 60¢ | 97% | 69% | $0 |  |
| +8¢ | KXHIGHTPHX-26NOV30-B76.5 | 76° to 77° | NO | 14¢ | 49% | 78% | $0 | center 75.69, market mean 76.61, lead 0d |
| +8¢ | KXHIGHLAX-26DEC01-B65.5 | 65° to 66° | NO | 44¢ | 19% | 48% | $0 | center 64.86, market mean 65.44, lead 1d |
| +8¢ | KXHIGHTOKC-26NOV30-B57.5 | 57° to 58° | NO | 6¢ | 59% | 86% | $0 | center 57.32, market mean 57.6, lead 0d |
| +8¢ | KXHIGHTHOU-26DEC01-B74.5 | 74° to 75° | NO | 35¢ | 33% | 57% | $0 | center 74.33, market mean 74.57, lead 1d |
| +7¢ | KXHIGHAUS-26NOV30-B66.5 | 66° to 67° | YES | 5¢ | 20% | 12% | $0 | center 64.21, market mean 64.6, lead 0d |
| +7¢ | KXHIGHTPHX-26DEC01-B81.5 | 81° to 82° | NO | 38¢ | 33% | 55% | $0 | center 80.49, market mean 81.38, lead 1d |
| +7¢ | KXHIGHTATL-26DEC01-B58.5 | 58° to 59° | YES | 4¢ | 33% | 11% | $0 | center 59.14, market mean 61.99, lead 1d |
| +6¢ | KXAAAGASW-26DEC07-3.4400 | Above 3.4400 | NO | 39¢ | 34% | 55% | $0 |  |
| +6¢ | KXHIGHPHIL-26DEC01-B47.5 | 47° to 48° | YES | 3¢ | 28% | 9% | $0 | center 48.94, market mean 50.35, lead 1d |
| +6¢ | KXHIGHTHOU-26NOV30-B65.5 | 65° to 66° | YES | 3¢ | 29% | 9% | $0 | center 64.23, market mean 63.56, lead 0d |
| +6¢ | KXHIGHTOKC-26NOV30-B59.5 | 59° to 60° | YES | 6¢ | 19% | 12% | $0 | center 57.32, market mean 57.6, lead 0d |
| +6¢ | KXHIGHMIA-26DEC01-B86.5 | 86° to 87° | NO | 62¢ | 10% | 32% | $0 | center 83.18, market mean 84.97, lead 1d |
| +5¢ | KXHIGHDEN-26NOV30-B61.5 | 61° to 62° | NO | 38¢ | 51% | 57% | $0 | center 60.8, market mean 60.67, lead 0d |
| +5¢ | KXHIGHDEN-26NOV30-B59.5 | 59° to 60° | NO | 63¢ | 25% | 32% | $0 | center 60.8, market mean 60.67, lead 0d |
| +4¢ | KXHIGHCHI-26DEC01-B46.5 | 46° to 47° | NO | 56¢ | 31% | 40% | $100 | center 46.11, market mean 45.77, lead 1d |
| +4¢ | KXHIGHLAX-26DEC01-T63 | 62° or below | YES | 9¢ | 23% | 13% | $100 | center 64.86, market mean 65.44, lead 1d |
| +3¢ | KXHIGHTDC-26DEC01-B48.5 | 48° to 49° | YES | 12¢ | 25% | 15% | $100 | center 49.96, market mean 51.9, lead 1d |
| +3¢ | KXHIGHAUS-26DEC01-B71.5 | 71° to 72° | YES | 12¢ | 25% | 15% | $100 | center 73.36, market mean 74.32, lead 1d |
| +2¢ | KXHIGHTATL-26DEC01-B56.5 | 56° to 57° | YES | 8¢ | 19% | 10% | $100 | center 59.14, market mean 61.99, lead 1d |
| +2¢ | KXHIGHTSFO-26DEC01-B60.5 | 60° to 61° | YES | 22¢ | 35% | 24% | $100 | center 61.54, market mean 62.82, lead 1d |
| +2¢ | KXHIGHNY-26DEC01-B44.5 | 44° to 45° | YES | 6¢ | 14% | 8% | $100 | center 47.63, market mean 49.14, lead 1d |
| +2¢ | KXHIGHMIA-26DEC01-B84.5 | 84° to 85° | NO | 59¢ | 32% | 39% | $100 | center 83.18, market mean 84.97, lead 1d |
| +2¢ | KXHIGHDEN-26DEC01-B58.5 | 58° to 59° | NO | 66¢ | 25% | 33% | $100 | center 57.67, market mean 58.92, lead 1d |
| +1¢ | KXHIGHAUS-26DEC01-B75.5 | 75° to 76° | NO | 67¢ | 22% | 32% | $100 | center 73.36, market mean 74.32, lead 1d |
| +1¢ | KXHIGHMIA-26DEC01-B80.5 | 80° to 81° | YES | 8¢ | 16% | 9% | $100 | center 83.18, market mean 84.97, lead 1d |
| +1¢ | KXHIGHTMIN-26DEC01-B47.5 | 47° to 48° | NO | 56¢ | 34% | 43% | $100 | center 47.47, market mean 47.69, lead 1d |
