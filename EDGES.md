# Model vs. market

Scanned 2026-12-31 06:08 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXAAAGASW-27JAN04-3.3600 | Above 3.3600 | YES | 13¢ | 34% | 23% | $100 |  |
| +10¢ | KXAAAGASW-27JAN04-3.3200 | Above 3.3200 | NO | 9¢ | 69% | 81% | $100 |  |
| +8¢ | KXAAAGASW-27JAN04-3.3800 | Above 3.3800 | YES | 2¢ | 20% | 11% | $100 |  |
| +6¢ | KXHIGHLAX-26DEC31-B66.5 | 66° to 67° | YES | 13¢ | 28% | 19% | $100 | center 65.38, market mean 64.27, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXHIGHTDC-26DEC31-B46.5 | 46° to 47° | YES | 2¢ | 26% | 14% | $0 | center 48.31, market mean 49.16, lead 0d |
| +11¢ | KXHIGHTNOLA-26DEC31-B62.5 | 62° to 63° | NO | 29¢ | 27% | 60% | $0 | center 63.02, market mean 62.75, lead 0d |
| +10¢ | KXHIGHTSFO-26DEC31-B58.5 | 58° to 59° | NO | 35¢ | 18% | 55% | $0 | center 55.8, market mean 58.12, lead 1d |
| +10¢ | KXHIGHTMIN-26DEC31-B40.5 | 40° to 41° | YES | 2¢ | 23% | 12% | $0 | center 38.42, market mean 36.09, lead 0d |
| +10¢ | KXHIGHPHIL-26DEC31-B44.5 | 44° to 45° | YES | 2¢ | 23% | 12% | $0 | center 46.62, market mean 47.9, lead 0d |
| +10¢ | KXHIGHTBOS-26DEC31-B40.5 | 40° to 41° | NO | 55¢ | 25% | 36% | $0 | center 39.73, market mean 39.94, lead 0d |
| +9¢ | KXHIGHMIA-26DEC31-T70 | 69° or below | YES | 2¢ | 21% | 11% | $0 | center 71.03, market mean 73.26, lead 0d |
| +9¢ | KXHIGHTOKC-26DEC31-B67.5 | 67° to 68° | YES | 4¢ | 23% | 13% | $0 | center 65.39, market mean 64.19, lead 0d |
| +9¢ | KXHIGHCHI-26DEC31-B44.5 | 44° to 45° | NO | 45¢ | 36% | 46% | $0 | center 45.3, market mean 44.16, lead 0d |
| +9¢ | KXHIGHCHI-26DEC31-B46.5 | 46° to 47° | YES | 13¢ | 32% | 22% | $0 | center 45.3, market mean 44.16, lead 0d |
| +9¢ | KXHIGHTATL-26DEC31-B53.5 | 53° to 54° | NO | 36¢ | 26% | 55% | $0 | center 52.1, market mean 53.85, lead 0d |
| +9¢ | KXHIGHTBOS-26DEC31-T38 | 37° or below | YES | 3¢ | 21% | 12% | $0 | center 39.73, market mean 39.94, lead 0d |
| +9¢ | KXHIGHMIA-26DEC31-B74.5 | 74° to 75° | NO | 53¢ | 9% | 38% | $0 | center 71.03, market mean 73.26, lead 0d |
| +9¢ | KXHIGHPHIL-26DEC31-B48.5 | 48° to 49° | NO | 31¢ | 26% | 60% | $0 | center 46.62, market mean 47.9, lead 0d |
| +8¢ | KXHIGHLAX-26DEC31-B64.5 | 64° to 65° | NO | 38¢ | 28% | 54% | $0 | center 65.38, market mean 64.27, lead 1d |
| +8¢ | KXHIGHTHOU-26DEC31-B71.5 | 71° to 72° | NO | 60¢ | 24% | 32% | $0 | center 73.08, market mean 72.25, lead 0d |
| +8¢ | KXHIGHTHOU-26DEC31-B75.5 | 75° to 76° | YES | 3¢ | 19% | 11% | $0 | center 73.08, market mean 72.25, lead 0d |
| +8¢ | KXHIGHAUS-26DEC31-B73.5 | 73° to 74° | NO | 62¢ | 22% | 30% | $0 | center 74.67, market mean 72.89, lead 0d |
| +8¢ | KXHIGHTHOU-26DEC31-B73.5 | 73° to 74° | NO | 58¢ | 27% | 35% | $0 | center 73.08, market mean 72.25, lead 0d |
| +7¢ | KXHIGHNY-26DEC31-B42.5 | 42° to 43° | YES | 12¢ | 27% | 19% | $0 | center 44.03, market mean 45.38, lead 0d |
| +7¢ | KXHIGHTNOLA-26DEC31-B60.5 | 60° to 61° | YES | 12¢ | 28% | 19% | $0 | center 63.02, market mean 62.75, lead 0d |
| +7¢ | KXHIGHTATL-26DEC31-B51.5 | 51° to 52° | YES | 9¢ | 39% | 16% | $0 | center 52.1, market mean 53.85, lead 0d |
| +7¢ | KXHIGHTMIN-26DEC31-B36.5 | 36° to 37° | NO | 59¢ | 25% | 34% | $0 | center 38.42, market mean 36.09, lead 0d |
| +7¢ | KXHIGHNY-26DEC31-B44.5 | 44° to 45° | NO | 65¢ | 21% | 28% | $0 | center 44.03, market mean 45.38, lead 0d |
| +7¢ | KXHIGHAUS-26DEC31-T73 | 72° or below | NO | 49¢ | 23% | 44% | $0 | center 74.67, market mean 72.89, lead 0d |
| +7¢ | KXHIGHTSFO-26DEC31-B54.5 | 54° to 55° | YES | 2¢ | 30% | 9% | $0 | center 55.8, market mean 58.12, lead 1d |
| +7¢ | KXHIGHTDC-26DEC31-B48.5 | 48° to 49° | NO | 34¢ | 38% | 59% | $0 | center 48.31, market mean 49.16, lead 0d |
| +6¢ | KXHIGHNY-26DEC31-B46.5 | 46° to 47° | NO | 53¢ | 18% | 41% | $0 | center 44.03, market mean 45.38, lead 0d |
| +6¢ | KXHIGHTNOLA-26DEC31-B66.5 | 66° to 67° | YES | 2¢ | 15% | 8% | $0 | center 63.02, market mean 62.75, lead 0d |
| +6¢ | KXHIGHMIA-26DEC31-B70.5 | 70° to 71° | YES | 12¢ | 37% | 18% | $0 | center 71.03, market mean 73.26, lead 0d |
| +6¢ | KXHIGHCHI-26DEC31-T44 | 43° or below | NO | 68¢ | 19% | 26% | $0 | center 45.3, market mean 44.16, lead 0d |
| +5¢ | KXHIGHTDAL-26DEC31-B70.5 | 70° to 71° | YES | 6¢ | 17% | 11% | $0 | center 68.03, market mean 67.3, lead 0d |
| +5¢ | KXHIGHTMIN-26DEC31-B38.5 | 38° to 39° | YES | 14¢ | 38% | 19% | $0 | center 38.42, market mean 36.09, lead 0d |
| +5¢ | KXHIGHAUS-26DEC31-B75.5 | 75° to 76° | YES | 15¢ | 26% | 20% | $0 | center 74.67, market mean 72.89, lead 0d |
| +5¢ | KXHIGHTATL-26DEC31-B55.5 | 55° to 56° | NO | 79¢ | 10% | 16% | $0 | center 52.1, market mean 53.85, lead 0d |
| +5¢ | KXHIGHDEN-26DEC31-B59.5 | 59° to 60° | NO | 65¢ | 20% | 30% | $100 | center 59.06, market mean 60.31, lead 1d |
| +4¢ | KXHIGHTSEA-26DEC31-B48.5 | 48° to 49° | NO | 59¢ | 28% | 37% | $100 | center 47.2, market mean 47.75, lead 1d |
| +3¢ | KXHIGHTPHX-26DEC31-B71.5 | 71° to 72° | NO | 55¢ | 34% | 42% | $100 | center 70.33, market mean 70.64, lead 1d |
| +2¢ | KXHIGHTSEA-26DEC31-B44.5 | 44° to 45° | YES | 10¢ | 18% | 12% | $100 | center 47.2, market mean 47.75, lead 1d |
| +1¢ | KXHIGHTLV-26DEC31-B62.5 | 62° to 63° | NO | 71¢ | 19% | 28% | $100 | center 62.48, market mean 61.82, lead 1d |
