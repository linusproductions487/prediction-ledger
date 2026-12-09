# Model vs. market

Scanned 2026-12-09 03:41 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +9¢ | KXHIGHTSATX-26DEC09-B66.5 | 66° to 67° | NO | 64¢ | 16% | 27% | $100 | center 68.05, market mean 66.65, lead 1d |
| +8¢ | KXHIGHNY-26DEC09-B50.5 | 50° to 51° | NO | 45¢ | 35% | 47% | $100 | center 50.42, market mean 51.03, lead 1d |
| +6¢ | KXHIGHTDAL-26DEC09-B66.5 | 66° to 67° | NO | 76¢ | 11% | 18% | $100 | center 62.83, market mean 64.74, lead 1d |
| +5¢ | KXHIGHLAX-26DEC09-B74.5 | 74° to 75° | NO | 68¢ | 20% | 27% | $100 | center 74.6, market mean 75.8, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXHIGHTOKC-26DEC09-B57.5 | 57° to 58° | NO | 33¢ | 24% | 57% | $0 | center 55.64, market mean 57.29, lead 1d |
| +10¢ | KXHIGHTLV-26DEC09-B61.5 | 61° to 62° | NO | 27¢ | 29% | 63% | $0 | center 61.69, market mean 61.91, lead 1d |
| +9¢ | KXHIGHTSEA-26DEC09-B54.5 | 54° to 55° | NO | 32¢ | 28% | 59% | $0 | center 54.11, market mean 54.73, lead 1d |
| +9¢ | KXHIGHTBOS-26DEC09-B51.5 | 51° to 52° | NO | 31¢ | 31% | 60% | $0 | center 50.48, market mean 51.31, lead 1d |
| +9¢ | KXHIGHTSATX-26DEC09-T69 | 70° or above | YES | 3¢ | 39% | 12% | $0 | center 68.05, market mean 66.65, lead 1d |
| +9¢ | KXHIGHTPHX-26DEC09-B69.5 | 69° to 70° | NO | 34¢ | 30% | 57% | $0 | center 68.52, market mean 68.8, lead 1d |
| +7¢ | KXHIGHCHI-26DEC09-B47.5 | 47° to 48° | NO | 31¢ | 37% | 62% | $0 | center 46.77, market mean 47.45, lead 1d |
| +7¢ | KXHIGHLAX-26DEC09-B76.5 | 76° to 77° | NO | 54¢ | 17% | 39% | $0 | center 74.6, market mean 75.8, lead 1d |
| +6¢ | KXHIGHDEN-26DEC09-B47.5 | 47° to 48° | NO | 48¢ | 23% | 45% | $0 | center 45.57, market mean 47.14, lead 1d |
| +6¢ | KXHIGHTLV-26DEC09-T61 | 60° or below | YES | 6¢ | 33% | 12% | $0 | center 61.69, market mean 61.91, lead 1d |
| +6¢ | KXHIGHTDAL-26DEC09-B64.5 | 64° to 65° | NO | 43¢ | 24% | 51% | $0 | center 62.83, market mean 64.74, lead 1d |
| +6¢ | KXHIGHPHIL-26DEC09-B52.5 | 52° to 53° | NO | 33¢ | 35% | 61% | $0 | center 51.69, market mean 52.54, lead 1d |
| +6¢ | KXHIGHMIA-26DEC09-B85.5 | 85° to 86° | NO | 43¢ | 30% | 51% | $0 | center 84.73, market mean 84.78, lead 1d |
| +5¢ | KXHIGHTSFO-26DEC09-B60.5 | 60° to 61° | NO | 58¢ | 27% | 37% | $100 | center 62.7, market mean 61.19, lead 1d |
| +4¢ | KXHIGHAUS-26DEC09-B67.5 | 67° to 68° | NO | 68¢ | 20% | 28% | $100 | center 67.26, market mean 67.36, lead 1d |
| +4¢ | KXHIGHTHOU-26DEC09-B57.5 | 57° to 58° | NO | 72¢ | 15% | 24% | $100 | center 60.77, market mean 58.64, lead 1d |
| +4¢ | KXHIGHTDAL-26DEC09-B62.5 | 62° to 63° | YES | 17¢ | 31% | 21% | $100 | center 62.83, market mean 64.74, lead 1d |
| +4¢ | KXHIGHDEN-26DEC09-B43.5 | 43° to 44° | YES | 9¢ | 23% | 13% | $100 | center 45.57, market mean 47.14, lead 1d |
| +3¢ | KXHIGHTDAL-26DEC09-B60.5 | 60° to 61° | YES | 8¢ | 21% | 11% | $100 | center 62.83, market mean 64.74, lead 1d |
| +3¢ | KXHIGHTSFO-26DEC09-B64.5 | 64° to 65° | YES | 13¢ | 26% | 16% | $100 | center 62.7, market mean 61.19, lead 1d |
| +3¢ | KXHIGHPHIL-26DEC09-B50.5 | 50° to 51° | YES | 19¢ | 32% | 22% | $100 | center 51.69, market mean 52.54, lead 1d |
| +3¢ | KXHIGHNY-26DEC09-B48.5 | 48° to 49° | YES | 14¢ | 25% | 17% | $100 | center 50.42, market mean 51.03, lead 1d |
| +3¢ | KXHIGHTATL-26DEC09-B54.5 | 54° to 55° | NO | 60¢ | 29% | 37% | $100 | center 56.21, market mean 55.1, lead 1d |
| +2¢ | KXHIGHCHI-26DEC09-B45.5 | 45° to 46° | YES | 22¢ | 32% | 24% | $100 | center 46.77, market mean 47.45, lead 1d |
| +2¢ | KXHIGHTOKC-26DEC09-B53.5 | 53° to 54° | YES | 10¢ | 23% | 12% | $100 | center 55.64, market mean 57.29, lead 1d |
| +2¢ | KXHIGHTMIN-26DEC09-B44.5 | 44° to 45° | NO | 55¢ | 33% | 43% | $100 | center 43.58, market mean 44.68, lead 1d |
| +2¢ | KXHIGHTDC-26DEC09-B54.5 | 54° to 55° | NO | 65¢ | 24% | 33% | $100 | center 56.36, market mean 55.56, lead 1d |
| +1¢ | KXHIGHMIA-26DEC09-B87.5 | 87° to 88° | YES | 9¢ | 17% | 10% | $100 | center 84.73, market mean 84.78, lead 1d |
| +1¢ | KXHIGHLAX-26DEC09-B72.5 | 72° to 73° | YES | 11¢ | 19% | 12% | $100 | center 74.6, market mean 75.8, lead 1d |
| +1¢ | KXHIGHTDC-26DEC09-B56.5 | 56° to 57° | NO | 59¢ | 32% | 40% | $100 | center 56.36, market mean 55.56, lead 1d |
| +1¢ | KXHIGHTDC-26DEC09-B58.5 | 58° to 59° | YES | 11¢ | 22% | 12% | $100 | center 56.36, market mean 55.56, lead 1d |
| +1¢ | KXHIGHTBOS-26DEC09-B47.5 | 47° to 48° | YES | 7¢ | 15% | 8% | $100 | center 50.48, market mean 51.31, lead 1d |
| +1¢ | KXHIGHTSEA-26DEC09-B52.5 | 52° to 53° | YES | 15¢ | 24% | 16% | $100 | center 54.11, market mean 54.73, lead 1d |
| +1¢ | KXHIGHTBOS-26DEC09-B49.5 | 49° to 50° | YES | 23¢ | 31% | 24% | $100 | center 50.48, market mean 51.31, lead 1d |
| -0¢ | KXHIGHTNOLA-26DEC09-B63.5 | 63° to 64° | YES | 11¢ | 20% | 11% | $100 | center 60.42, market mean 59.38, lead 1d |
| -0¢ | KXHIGHMIA-26DEC09-B81.5 | 81° to 82° | YES | 8¢ | 14% | 8% | $100 | center 84.73, market mean 84.78, lead 1d |
| -0¢ | KXHIGHTMIN-26DEC09-B42.5 | 42° to 43° | YES | 25¢ | 33% | 25% | $100 | center 43.58, market mean 44.68, lead 1d |
| -0¢ | KXHIGHTPHX-26DEC09-B71.5 | 71° to 72° | YES | 9¢ | 16% | 9% | $100 | center 68.52, market mean 68.8, lead 1d |
| -1¢ | KXHIGHTPHX-26DEC09-B65.5 | 65° to 66° | YES | 10¢ | 15% | 9% | $100 | center 68.52, market mean 68.8, lead 1d |
| -1¢ | KXHIGHTMIN-26DEC09-T42 | 41° or below | YES | 10¢ | 16% | 9% | $100 | center 43.58, market mean 44.68, lead 1d |
