# Model vs. market

Scanned 2026-11-29 07:17 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +7¢ | KXHIGHLAX-26NOV29-B74.5 | 74° to 75° | YES | 12¢ | 30% | 19% | $100 | center 72.64, market mean 72.03, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +13¢ | KXHIGHTMIN-26NOV29-B40.5 | 40° to 41° | NO | 8¢ | 38% | 79% | $0 | center 38.8, market mean 40.54, lead 0d |
| +12¢ | KXHIGHTSATX-26NOV29-B64.5 | 64° to 65° | NO | 38¢ | 38% | 50% | $0 | center 64.23, market mean 65.08, lead 0d |
| +11¢ | KXHIGHPHIL-26NOV29-B55.5 | 55° to 56° | YES | 15¢ | 38% | 26% | $0 | center 55.56, market mean 57.64, lead 0d |
| +11¢ | KXHIGHTOKC-26NOV29-B53.5 | 53° to 54° | YES | 18¢ | 41% | 29% | $0 | center 52.43, market mean 51.97, lead 0d |
| +11¢ | KXHIGHAUS-26NOV29-B64.5 | 64° to 65° | NO | 41¢ | 37% | 48% | $0 | center 64.05, market mean 65.18, lead 0d |
| +11¢ | KXHIGHTNOLA-26NOV29-B75.5 | 75° to 76° | NO | 52¢ | 26% | 37% | $0 | center 74.77, market mean 74.99, lead 0d |
| +10¢ | KXHIGHPHIL-26NOV29-B53.5 | 53° to 54° | YES | 2¢ | 23% | 12% | $0 | center 55.56, market mean 57.64, lead 0d |
| +10¢ | KXHIGHTDAL-26NOV29-B63.5 | 63° to 64° | NO | 15¢ | 32% | 75% | $0 | center 63.88, market mean 63.85, lead 0d |
| +10¢ | KXHIGHNY-26NOV29-B55.5 | 55° to 56° | NO | 49¢ | 30% | 41% | $0 | center 54.09, market mean 55.76, lead 0d |
| +10¢ | KXHIGHTPHX-26NOV29-T77 | 76° or below | YES | 6¢ | 26% | 16% | $0 | center 77.91, market mean 78.32, lead 0d |
| +10¢ | KXHIGHTSATX-26NOV29-B62.5 | 62° to 63° | YES | 7¢ | 29% | 17% | $0 | center 64.23, market mean 65.08, lead 0d |
| +10¢ | KXHIGHNY-26NOV29-T53 | 52° or below | YES | 2¢ | 22% | 12% | $0 | center 54.09, market mean 55.76, lead 0d |
| +9¢ | KXHIGHAUS-26NOV29-B66.5 | 66° to 67° | NO | 63¢ | 18% | 28% | $0 | center 64.05, market mean 65.18, lead 0d |
| +9¢ | KXHIGHTHOU-26NOV29-B71.5 | 71° to 72° | NO | 60¢ | 19% | 31% | $0 | center 68.81, market mean 70.54, lead 0d |
| +9¢ | KXHIGHNY-26NOV29-B53.5 | 53° to 54° | YES | 18¢ | 37% | 27% | $0 | center 54.09, market mean 55.76, lead 0d |
| +9¢ | KXHIGHLAX-26NOV29-B72.5 | 72° to 73° | NO | 41¢ | 22% | 50% | $0 | center 72.64, market mean 72.03, lead 1d |
| +9¢ | KXHIGHTPHX-26NOV29-B77.5 | 77° to 78° | NO | 47¢ | 35% | 44% | $0 | center 77.91, market mean 78.32, lead 0d |
| +8¢ | KXHIGHNY-26NOV29-B57.5 | 57° to 58° | NO | 72¢ | 10% | 19% | $0 | center 54.09, market mean 55.76, lead 0d |
| +8¢ | KXHIGHPHIL-26NOV29-B57.5 | 57° to 58° | NO | 40¢ | 25% | 52% | $0 | center 55.56, market mean 57.64, lead 0d |
| +8¢ | KXHIGHDEN-26NOV29-B50.5 | 50° to 51° | NO | 48¢ | 34% | 44% | $0 | center 49.42, market mean 50.07, lead 0d |
| +8¢ | KXHIGHTBOS-26NOV29-B57.5 | 57° to 58° | NO | 53¢ | 14% | 39% | $0 | center 54.5, market mean 56.39, lead 0d |
| +8¢ | KXHIGHTSEA-26NOV29-B49.5 | 49° to 50° | NO | 45¢ | 23% | 47% | $0 | center 49.48, market mean 49.4, lead 1d |
| +7¢ | KXHIGHTOKC-26NOV29-B51.5 | 51° to 52° | NO | 23¢ | 41% | 70% | $0 | center 52.43, market mean 51.97, lead 0d |
| +7¢ | KXHIGHCHI-26NOV29-B48.5 | 48° to 49° | NO | 57¢ | 28% | 36% | $0 | center 46.91, market mean 47.36, lead 0d |
| +7¢ | KXHIGHTDC-26NOV29-B57.5 | 57° to 58° | YES | 5¢ | 19% | 12% | $0 | center 60.08, market mean 61.13, lead 0d |
| +7¢ | KXHIGHTBOS-26NOV29-B53.5 | 53° to 54° | YES | 6¢ | 34% | 13% | $0 | center 54.5, market mean 56.39, lead 0d |
| +6¢ | KXHIGHPHIL-26NOV29-B59.5 | 59° to 60° | NO | 78¢ | 6% | 15% | $0 | center 55.56, market mean 57.64, lead 0d |
| +6¢ | KXHIGHMIA-26NOV29-B77.5 | 77° to 78° | YES | 4¢ | 17% | 10% | $0 | center 80.17, market mean 80.44, lead 0d |
| +6¢ | KXHIGHTLV-26NOV29-B64.5 | 64° to 65° | NO | 48¢ | 26% | 46% | $0 | center 65.32, market mean 64.7, lead 1d |
| +6¢ | KXHIGHCHI-26NOV29-B44.5 | 44° to 45° | YES | 7¢ | 20% | 13% | $0 | center 46.91, market mean 47.36, lead 0d |
| +6¢ | KXHIGHAUS-26NOV29-B62.5 | 62° to 63° | YES | 6¢ | 31% | 12% | $0 | center 64.05, market mean 65.18, lead 0d |
| +6¢ | KXHIGHDEN-26NOV29-B46.5 | 46° to 47° | YES | 2¢ | 14% | 8% | $0 | center 49.42, market mean 50.07, lead 0d |
| +6¢ | KXHIGHTDC-26NOV29-B61.5 | 61° to 62° | NO | 44¢ | 31% | 50% | $0 | center 60.08, market mean 61.13, lead 0d |
| +6¢ | KXHIGHTATL-26NOV29-T63 | 62° or below | NO | 29¢ | 58% | 65% | $0 | center 62.13, market mean 62.24, lead 0d |
| +6¢ | KXHIGHTOKC-26NOV29-B55.5 | 55° to 56° | YES | 4¢ | 16% | 10% | $0 | center 52.43, market mean 51.97, lead 0d |
| +5¢ | KXHIGHMIA-26NOV29-B79.5 | 79° to 80° | NO | 51¢ | 36% | 44% | $0 | center 80.17, market mean 80.44, lead 0d |
| +1¢ | KXHIGHTSEA-26NOV29-T47 | 46° or below | YES | 9¢ | 18% | 10% | $100 | center 49.48, market mean 49.4, lead 1d |
| -0¢ | KXHIGHTSFO-26NOV29-B66.5 | 66° to 67° | NO | 56¢ | 37% | 44% | $100 | center 65.38, market mean 65.66, lead 1d |
| -0¢ | KXHIGHTLV-26NOV29-B68.5 | 68° to 69° | YES | 9¢ | 15% | 9% | $100 | center 65.32, market mean 64.7, lead 1d |
