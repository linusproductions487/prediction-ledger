# Model vs. market

Scanned 2026-12-11 09:10 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| – | none this scan | | | | | | | |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXHIGHTMIN-26DEC11-B47.5 | 47° to 48° | NO | 39¢ | 37% | 49% | $0 | center 48.04, market mean 48.14, lead 0d |
| +12¢ | KXHIGHDEN-26DEC11-T62 | 63° or above | NO | 71¢ | 5% | 17% | $0 | center 59.41, market mean 61.22, lead 0d |
| +11¢ | KXHIGHTNOLA-26DEC11-B61.5 | 61° to 62° | NO | 29¢ | 24% | 60% | $0 | center 61.75, market mean 61.97, lead 0d |
| +11¢ | KXHIGHTATL-26DEC11-B50.5 | 50° to 51° | YES | 2¢ | 24% | 13% | $0 | center 52.55, market mean 53.94, lead 0d |
| +10¢ | KXHIGHTDAL-26DEC11-B70.5 | 70° to 71° | NO | 27¢ | 31% | 63% | $0 | center 69.12, market mean 70.51, lead 0d |
| +10¢ | KXHIGHTSFO-26DEC11-B57.5 | 57° to 58° | NO | 46¢ | 35% | 45% | $0 | center 56.56, market mean 56.8, lead 0d |
| +9¢ | KXHIGHTHOU-26DEC11-B68.5 | 68° to 69° | NO | 24¢ | 38% | 67% | $0 | center 68.6, market mean 68.75, lead 0d |
| +9¢ | KXHIGHTATL-26DEC11-B54.5 | 54° to 55° | NO | 34¢ | 24% | 57% | $0 | center 52.55, market mean 53.94, lead 0d |
| +9¢ | KXHIGHMIA-26DEC11-B71.5 | 71° to 72° | NO | 24¢ | 35% | 67% | $0 | center 70.91, market mean 71.91, lead 0d |
| +9¢ | KXHIGHAUS-26DEC11-B69.5 | 69° to 70° | NO | 49¢ | 33% | 42% | $0 | center 68.37, market mean 68.77, lead 0d |
| +8¢ | KXHIGHDEN-26DEC11-B61.5 | 61° to 62° | NO | 59¢ | 24% | 33% | $0 | center 59.41, market mean 61.22, lead 0d |
| +8¢ | KXHIGHTPHX-26DEC11-B71.5 | 71° to 72° | NO | 30¢ | 30% | 62% | $0 | center 72.31, market mean 71.87, lead 0d |
| +8¢ | KXHIGHDEN-26DEC11-B57.5 | 57° to 58° | YES | 7¢ | 24% | 15% | $0 | center 59.41, market mean 61.22, lead 0d |
| +8¢ | KXHIGHTHOU-26DEC11-B66.5 | 66° to 67° | YES | 8¢ | 24% | 16% | $0 | center 68.6, market mean 68.75, lead 0d |
| +8¢ | KXHIGHTDAL-26DEC11-B66.5 | 66° to 67° | YES | 2¢ | 18% | 10% | $0 | center 69.12, market mean 70.51, lead 0d |
| +8¢ | KXHIGHTOKC-26DEC11-B66.5 | 66° to 67° | NO | 69¢ | 14% | 24% | $0 | center 63.54, market mean 65.03, lead 0d |
| +7¢ | KXHIGHTBOS-26DEC11-B48.5 | 48° to 49° | YES | 4¢ | 19% | 11% | $0 | center 45.91, market mean 44.87, lead 0d |
| +7¢ | KXHIGHTSEA-26DEC11-B46.5 | 46° to 47° | NO | 46¢ | 36% | 47% | $0 | center 45.76, market mean 45.86, lead 0d |
| +7¢ | KXHIGHDEN-26DEC11-B59.5 | 59° to 60° | YES | 25¢ | 40% | 32% | $0 | center 59.41, market mean 61.22, lead 0d |
| +7¢ | KXHIGHTOKC-26DEC11-B62.5 | 62° to 63° | YES | 5¢ | 35% | 12% | $0 | center 63.54, market mean 65.03, lead 0d |
| +7¢ | KXHIGHTBOS-26DEC11-B44.5 | 44° to 45° | NO | 41¢ | 30% | 52% | $0 | center 45.91, market mean 44.87, lead 0d |
| +7¢ | KXHIGHTDC-26DEC11-B52.5 | 52° to 53° | NO | 35¢ | 35% | 58% | $0 | center 53.31, market mean 52.97, lead 0d |
| +7¢ | KXHIGHPHIL-26DEC11-B53.5 | 53° to 54° | YES | 2¢ | 16% | 9% | $0 | center 50.73, market mean 50.16, lead 0d |
| +7¢ | KXHIGHTOKC-26DEC11-B64.5 | 64° to 65° | NO | 39¢ | 33% | 54% | $0 | center 63.54, market mean 65.03, lead 0d |
| +6¢ | KXHIGHNY-26DEC11-B49.5 | 49° to 50° | NO | 39¢ | 33% | 55% | $0 | center 50.51, market mean 49.76, lead 0d |
| +6¢ | KXHIGHTSATX-26DEC11-B67.5 | 67° to 68° | NO | 41¢ | 31% | 52% | $0 | center 68.36, market mean 68.02, lead 0d |
| +6¢ | KXHIGHTNOLA-26DEC11-B59.5 | 59° to 60° | YES | 3¢ | 30% | 9% | $0 | center 61.75, market mean 61.97, lead 0d |
| +6¢ | KXHIGHTMIN-26DEC11-B45.5 | 45° to 46° | YES | 5¢ | 18% | 11% | $0 | center 48.04, market mean 48.14, lead 0d |
| +6¢ | KXHIGHAUS-26DEC11-T67 | 66° or below | YES | 4¢ | 17% | 10% | $0 | center 68.37, market mean 68.77, lead 0d |
| +6¢ | KXHIGHTSFO-26DEC11-T55 | 54° or below | YES | 2¢ | 15% | 8% | $0 | center 56.56, market mean 56.8, lead 0d |
| +6¢ | KXHIGHCHI-26DEC11-T41 | 40° or below | YES | 2¢ | 15% | 8% | $0 | center 42.61, market mean 43.33, lead 0d |
| +6¢ | KXHIGHPHIL-26DEC11-B49.5 | 49° to 50° | NO | 39¢ | 32% | 55% | $0 | center 50.73, market mean 50.16, lead 0d |
| +6¢ | KXHIGHTATL-26DEC11-B52.5 | 52° to 53° | YES | 25¢ | 39% | 31% | $0 | center 52.55, market mean 53.94, lead 0d |
| +6¢ | KXHIGHTDAL-26DEC11-B68.5 | 68° to 69° | YES | 11¢ | 37% | 17% | $0 | center 69.12, market mean 70.51, lead 0d |
| +6¢ | KXHIGHTSEA-26DEC11-B48.5 | 48° to 49° | YES | 4¢ | 16% | 10% | $0 | center 45.76, market mean 45.86, lead 0d |
| +6¢ | KXHIGHTSATX-26DEC11-B71.5 | 71° to 72° | YES | 2¢ | 14% | 8% | $0 | center 68.36, market mean 68.02, lead 0d |
| +6¢ | KXHIGHTOKC-26DEC11-B60.5 | 60° to 61° | YES | 2¢ | 14% | 8% | $0 | center 63.54, market mean 65.03, lead 0d |
| +6¢ | KXHIGHTPHX-26DEC11-B69.5 | 69° to 70° | YES | 6¢ | 18% | 12% | $0 | center 72.31, market mean 71.87, lead 0d |
| +6¢ | KXHIGHTLV-26DEC11-B58.5 | 58° to 59° | NO | 40¢ | 33% | 54% | $0 | center 59.39, market mean 58.85, lead 0d |
| +6¢ | KXHIGHTLV-26DEC11-B62.5 | 62° to 63° | YES | 2¢ | 14% | 8% | $0 | center 59.39, market mean 58.85, lead 0d |
