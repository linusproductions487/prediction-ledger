# Model vs. market

Scanned 2026-12-08 01:54 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXHIGHTMIN-26DEC08-B47.5 | 47° to 48° | NO | 67¢ | 12% | 23% | $100 | center 44.17, market mean 46.01, lead 1d |
| +7¢ | KXHIGHTSFO-26DEC08-B62.5 | 62° to 63° | NO | 49¢ | 32% | 44% | $100 | center 61.13, market mean 62.13, lead 1d |
| +6¢ | KXHIGHMIA-26DEC08-B83.5 | 83° to 84° | YES | 13¢ | 30% | 19% | $100 | center 84.99, market mean 85.63, lead 1d |
| +6¢ | KXHIGHCHI-26DEC08-B43.5 | 43° to 44° | YES | 7¢ | 24% | 13% | $100 | center 45.46, market mean 47.19, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXHIGHTSEA-26DEC07-B52.5 | 52° to 53° | YES | 2¢ | 25% | 13% | $0 | center 50.48, market mean 50.55, lead 0d |
| +11¢ | KXHIGHAUS-26DEC08-T56 | 55° or below | NO | 38¢ | 14% | 51% | $0 | center 59.39, market mean 55.8, lead 1d |
| +10¢ | KXHIGHTSEA-26DEC07-B50.5 | 50° to 51° | NO | 3¢ | 55% | 87% | $0 | center 50.48, market mean 50.55, lead 0d |
| +10¢ | KXHIGHTATL-26DEC08-B62.5 | 62° to 63° | NO | 45¢ | 9% | 45% | $0 | center 58.48, market mean 62.36, lead 1d |
| +9¢ | KXHIGHLAX-26DEC08-B72.5 | 72° to 73° | NO | 43¢ | 20% | 48% | $0 | center 72.13, market mean 72.72, lead 1d |
| +9¢ | KXHIGHTSATX-26DEC08-T58 | 57° or below | NO | 29¢ | 32% | 62% | $0 | center 59.47, market mean 57.38, lead 1d |
| +8¢ | KXHIGHTPHX-26DEC08-B68.5 | 68° to 69° | NO | 31¢ | 34% | 61% | $0 | center 69.16, market mean 68.81, lead 1d |
| +8¢ | KXHIGHNY-26DEC08-B49.5 | 49° to 50° | NO | 36¢ | 31% | 56% | $0 | center 48.41, market mean 49.12, lead 1d |
| +8¢ | KXHIGHCHI-26DEC08-B47.5 | 47° to 48° | NO | 43¢ | 24% | 49% | $0 | center 45.46, market mean 47.19, lead 1d |
| +8¢ | KXHIGHMIA-26DEC08-B85.5 | 85° to 86° | NO | 27¢ | 37% | 65% | $0 | center 84.99, market mean 85.63, lead 1d |
| +8¢ | KXHIGHTDAL-26DEC08-B57.5 | 57° to 58° | NO | 43¢ | 20% | 49% | $0 | center 56.78, market mean 57.37, lead 1d |
| +7¢ | KXHIGHTBOS-26DEC08-B48.5 | 48° to 49° | NO | 32¢ | 34% | 61% | $0 | center 48.11, market mean 48.37, lead 1d |
| +7¢ | KXHIGHTOKC-26DEC08-B54.5 | 54° to 55° | NO | 45¢ | 25% | 48% | $0 | center 52.79, market mean 53.86, lead 1d |
| +7¢ | KXHIGHTATL-26DEC08-B58.5 | 58° to 59° | YES | 3¢ | 31% | 10% | $0 | center 58.48, market mean 62.36, lead 1d |
| +6¢ | KXHIGHPHIL-26DEC08-B51.5 | 51° to 52° | NO | 47¢ | 20% | 47% | $0 | center 49.05, market mean 50.58, lead 1d |
| +6¢ | KXHIGHTMIN-26DEC08-B43.5 | 43° to 44° | YES | 8¢ | 34% | 14% | $0 | center 44.17, market mean 46.01, lead 1d |
| +6¢ | KXHIGHPHIL-26DEC08-B47.5 | 47° to 48° | YES | 3¢ | 28% | 9% | $0 | center 49.05, market mean 50.58, lead 1d |
| +6¢ | KXHIGHTLV-26DEC08-B58.5 | 58° to 59° | NO | 46¢ | 25% | 48% | $0 | center 60.37, market mean 59.41, lead 1d |
| +5¢ | KXHIGHTMIN-26DEC08-B45.5 | 45° to 46° | NO | 45¢ | 30% | 50% | $0 | center 44.17, market mean 46.01, lead 1d |
| +5¢ | KXHIGHTATL-26DEC08-T63 | 64° or above | NO | 84¢ | 2% | 11% | $100 | center 58.48, market mean 62.36, lead 1d |
| +4¢ | KXHIGHTBOS-26DEC08-B46.5 | 46° to 47° | YES | 16¢ | 27% | 20% | $100 | center 48.11, market mean 48.37, lead 1d |
| +3¢ | KXHIGHDEN-26DEC08-B40.5 | 40° to 41° | NO | 67¢ | 21% | 30% | $100 | center 39.15, market mean 40.43, lead 1d |
| +3¢ | KXHIGHLAX-26DEC08-T75 | 76° or above | YES | 9¢ | 19% | 12% | $100 | center 72.13, market mean 72.72, lead 1d |
| +2¢ | KXHIGHTHOU-26DEC08-B58.5 | 58° to 59° | NO | 65¢ | 23% | 33% | $100 | center 60.89, market mean 58.32, lead 1d |
| +2¢ | KXHIGHAUS-26DEC08-B60.5 | 60° to 61° | YES | 10¢ | 21% | 12% | $100 | center 59.39, market mean 55.8, lead 1d |
| +2¢ | KXHIGHNY-26DEC08-B45.5 | 45° to 46° | YES | 7¢ | 16% | 9% | $100 | center 48.41, market mean 49.12, lead 1d |
| +2¢ | KXHIGHCHI-26DEC08-B45.5 | 45° to 46° | YES | 31¢ | 40% | 33% | $100 | center 45.46, market mean 47.19, lead 1d |
| +1¢ | KXHIGHTBOS-26DEC08-T49 | 50° or above | YES | 19¢ | 27% | 20% | $100 | center 48.11, market mean 48.37, lead 1d |
| +1¢ | KXHIGHTDC-26DEC08-B49.5 | 49° to 50° | YES | 11¢ | 22% | 12% | $100 | center 51.64, market mean 52.76, lead 1d |
| +1¢ | KXHIGHTHOU-26DEC08-B62.5 | 62° to 63° | YES | 10¢ | 21% | 11% | $100 | center 60.89, market mean 58.32, lead 1d |
| +1¢ | KXHIGHNY-26DEC08-B47.5 | 47° to 48° | YES | 26¢ | 33% | 27% | $100 | center 48.41, market mean 49.12, lead 1d |
| +1¢ | KXHIGHTMIN-26DEC08-B41.5 | 41° to 42° | YES | 9¢ | 18% | 10% | $100 | center 44.17, market mean 46.01, lead 1d |
| +0¢ | KXHIGHTDAL-26DEC08-B53.5 | 53° to 54° | YES | 9¢ | 17% | 9% | $100 | center 56.78, market mean 57.37, lead 1d |
| +0¢ | KXHIGHAUS-26DEC08-B62.5 | 62° to 63° | YES | 8¢ | 15% | 8% | $100 | center 59.39, market mean 55.8, lead 1d |
| -0¢ | KXHIGHLAX-26DEC08-B68.5 | 68° to 69° | YES | 8¢ | 14% | 8% | $100 | center 72.13, market mean 72.72, lead 1d |
| -0¢ | KXHIGHTSEA-26DEC08-B56.5 | 56° to 57° | YES | 15¢ | 22% | 15% | $100 | center 54.48, market mean 53.92, lead 1d |
| -0¢ | KXHIGHTSFO-26DEC08-B58.5 | 58° to 59° | YES | 10¢ | 17% | 10% | $100 | center 61.13, market mean 62.13, lead 1d |
| -0¢ | KXHIGHDEN-26DEC08-B36.5 | 36° to 37° | YES | 10¢ | 17% | 10% | $100 | center 39.15, market mean 40.43, lead 1d |
| -1¢ | KXHIGHTOKC-26DEC08-B50.5 | 50° to 51° | YES | 13¢ | 21% | 12% | $100 | center 52.79, market mean 53.86, lead 1d |
| -2¢ | KXHIGHTSATX-26DEC08-B62.5 | 62° to 63° | YES | 10¢ | 14% | 8% | $100 | center 59.47, market mean 57.38, lead 1d |
