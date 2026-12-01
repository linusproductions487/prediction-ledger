# Model vs. market

Scanned 2026-12-01 01:53 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +6¢ | KXHIGHNY-26DEC01-B46.5 | 46° to 47° | YES | 14¢ | 31% | 20% | $100 | center 47.48, market mean 48.8, lead 1d |
| +5¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 41¢ | 47% | 54% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +13¢ | KXAAAGASD-26DEC01-3.4850 | Above 3.4850 | YES | 38¢ | 97% | 51% | $0 |  |
| +12¢ | KXHIGHTNOLA-26DEC01-B63.5 | 63° to 64° | NO | 41¢ | 9% | 47% | $0 | center 62.96, market mean 63.9, lead 1d |
| +10¢ | KXHIGHTBOS-26DEC01-B45.5 | 45° to 46° | NO | 27¢ | 26% | 63% | $0 | center 43.96, market mean 45.59, lead 1d |
| +10¢ | KXHIGHTATL-26DEC01-B62.5 | 62° to 63° | NO | 43¢ | 15% | 47% | $0 | center 59.49, market mean 61.98, lead 1d |
| +10¢ | KXHIGHTSEA-26DEC01-B50.5 | 50° to 51° | NO | 35¢ | 25% | 56% | $0 | center 50.28, market mean 50.91, lead 1d |
| +9¢ | KXHIGHTNOLA-26DEC01-T61 | 60° or below | YES | 2¢ | 39% | 11% | $0 | center 62.96, market mean 63.9, lead 1d |
| +8¢ | KXHIGHLAX-26DEC01-B65.5 | 65° to 66° | NO | 43¢ | 23% | 50% | $0 | center 64.91, market mean 65.17, lead 1d |
| +7¢ | KXHIGHMIA-26DEC01-B86.5 | 86° to 87° | NO | 61¢ | 8% | 32% | $0 | center 82.98, market mean 85.17, lead 1d |
| +7¢ | KXHIGHMIA-26DEC01-B82.5 | 82° to 83° | YES | 9¢ | 39% | 16% | $0 | center 82.98, market mean 85.17, lead 1d |
| +7¢ | KXHIGHTSATX-26DEC01-B72.5 | 72° to 73° | NO | 38¢ | 32% | 55% | $0 | center 73.16, market mean 72.98, lead 1d |
| +6¢ | KXHIGHNY-26DEC01-B48.5 | 48° to 49° | NO | 39¢ | 31% | 55% | $0 | center 47.48, market mean 48.8, lead 1d |
| +6¢ | KXHIGHTHOU-26DEC01-B74.5 | 74° to 75° | NO | 38¢ | 34% | 56% | $0 | center 74.33, market mean 74.39, lead 1d |
| +6¢ | KXHIGHTDC-26DEC01-B52.5 | 52° to 53° | NO | 54¢ | 19% | 40% | $0 | center 49.91, market mean 51.42, lead 1d |
| +6¢ | KXHIGHTPHX-26DEC01-B81.5 | 81° to 82° | NO | 39¢ | 36% | 55% | $0 | center 80.59, market mean 81.77, lead 1d |
| +6¢ | KXHIGHTATL-26DEC01-B58.5 | 58° to 59° | YES | 4¢ | 31% | 10% | $0 | center 59.49, market mean 61.98, lead 1d |
| +5¢ | KXHIGHTBOS-26DEC01-B43.5 | 43° to 44° | YES | 14¢ | 31% | 19% | $100 | center 43.96, market mean 45.59, lead 1d |
| +5¢ | KXHIGHTNOLA-26DEC01-B65.5 | 65° to 66° | NO | 79¢ | 8% | 16% | $100 | center 62.96, market mean 63.9, lead 1d |
| +5¢ | KXHIGHTSFO-26DEC01-B60.5 | 60° to 61° | YES | 18¢ | 35% | 23% | $100 | center 61.59, market mean 62.86, lead 1d |
| +5¢ | KXHIGHTPHX-26DEC01-B79.5 | 79° to 80° | YES | 19¢ | 33% | 24% | $100 | center 80.59, market mean 81.77, lead 1d |
| +4¢ | KXHIGHCHI-26DEC01-B46.5 | 46° to 47° | NO | 53¢ | 35% | 43% | $100 | center 46.46, market mean 45.85, lead 1d |
| +4¢ | KXHIGHTSFO-26DEC01-B62.5 | 62° to 63° | NO | 48¢ | 37% | 48% | $100 | center 61.59, market mean 62.86, lead 1d |
| +4¢ | KXHIGHPHIL-26DEC01-B49.5 | 49° to 50° | NO | 50¢ | 35% | 46% | $100 | center 49.09, market mean 50.1, lead 1d |
| +3¢ | KXHIGHMIA-26DEC01-B84.5 | 84° to 85° | NO | 58¢ | 30% | 39% | $100 | center 82.98, market mean 85.17, lead 1d |
| +3¢ | KXHIGHPHIL-26DEC01-B47.5 | 47° to 48° | YES | 12¢ | 27% | 15% | $100 | center 49.09, market mean 50.1, lead 1d |
| +3¢ | KXHIGHAUS-26DEC01-B71.5 | 71° to 72° | YES | 12¢ | 25% | 15% | $100 | center 73.36, market mean 74.29, lead 1d |
| +3¢ | KXHIGHPHIL-26DEC01-B51.5 | 51° to 52° | NO | 68¢ | 20% | 29% | $100 | center 49.09, market mean 50.1, lead 1d |
| +3¢ | KXHIGHTSEA-26DEC01-T48 | 47° or below | YES | 7¢ | 18% | 10% | $100 | center 50.28, market mean 50.91, lead 1d |
| +2¢ | KXHIGHTDC-26DEC01-B48.5 | 48° to 49° | YES | 13¢ | 25% | 15% | $100 | center 49.91, market mean 51.42, lead 1d |
| +2¢ | KXHIGHLAX-26DEC01-T63 | 62° or below | YES | 9¢ | 20% | 11% | $100 | center 64.91, market mean 65.17, lead 1d |
| +2¢ | KXHIGHDEN-26DEC01-B58.5 | 58° to 59° | NO | 66¢ | 24% | 32% | $100 | center 57.67, market mean 58.69, lead 1d |
| +2¢ | KXHIGHTBOS-26DEC01-B41.5 | 41° to 42° | YES | 9¢ | 20% | 11% | $100 | center 43.96, market mean 45.59, lead 1d |
| +1¢ | KXHIGHCHI-26DEC01-B48.5 | 48° to 49° | YES | 15¢ | 23% | 16% | $100 | center 46.46, market mean 45.85, lead 1d |
| +1¢ | KXHIGHTDC-26DEC01-T48 | 47° or below | YES | 9¢ | 19% | 10% | $100 | center 49.91, market mean 51.42, lead 1d |
| +1¢ | KXHIGHAUS-26DEC01-B75.5 | 75° to 76° | NO | 68¢ | 22% | 31% | $100 | center 73.36, market mean 74.29, lead 1d |
| +1¢ | KXHIGHMIA-26DEC01-B80.5 | 80° to 81° | YES | 9¢ | 18% | 10% | $100 | center 82.98, market mean 85.17, lead 1d |
| +1¢ | KXHIGHTOKC-26DEC01-B66.5 | 66° to 67° | YES | 11¢ | 20% | 12% | $100 | center 64.32, market mean 62.59, lead 1d |
| +0¢ | KXHIGHNY-26DEC01-B44.5 | 44° to 45° | YES | 8¢ | 15% | 8% | $100 | center 47.48, market mean 48.8, lead 1d |
| +0¢ | KXHIGHTMIN-26DEC01-B47.5 | 47° to 48° | NO | 56¢ | 33% | 44% | $100 | center 47.87, market mean 47.75, lead 1d |
| -0¢ | KXHIGHTATL-26DEC01-B56.5 | 56° to 57° | YES | 8¢ | 14% | 8% | $100 | center 59.49, market mean 61.98, lead 1d |
| -0¢ | KXHIGHTLV-26DEC01-B62.5 | 62° to 63° | YES | 14¢ | 21% | 14% | $100 | center 64.62, market mean 65.03, lead 1d |
