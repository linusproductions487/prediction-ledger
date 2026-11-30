# Model vs. market

Scanned 2026-11-30 08:07 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| – | none this scan | | | | | | | |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXHIGHNY-26NOV30-B59.5 | 59° to 60° | NO | 39¢ | 37% | 49% | $0 | center 60.11, market mean 59.27, lead 0d |
| +10¢ | KXHIGHTHOU-26NOV30-B65.5 | 65° to 66° | NO | 59¢ | 19% | 31% | $0 | center 63.28, market mean 64.42, lead 0d |
| +10¢ | KXHIGHMIA-26NOV30-B81.5 | 81° to 82° | YES | 5¢ | 25% | 15% | $0 | center 83.39, market mean 84.73, lead 0d |
| +10¢ | KXHIGHLAX-26NOV30-B71.5 | 71° to 72° | YES | 10¢ | 30% | 20% | $0 | center 69.88, market mean 68.9, lead 0d |
| +9¢ | KXHIGHTDAL-26NOV30-B62.5 | 62° to 63° | NO | 33¢ | 29% | 58% | $0 | center 60.92, market mean 61.94, lead 0d |
| +9¢ | KXHIGHNY-26NOV30-B61.5 | 61° to 62° | YES | 12¢ | 30% | 21% | $0 | center 60.11, market mean 59.27, lead 0d |
| +9¢ | KXHIGHLAX-26NOV30-B67.5 | 67° to 68° | NO | 63¢ | 19% | 28% | $0 | center 69.88, market mean 68.9, lead 0d |
| +9¢ | KXHIGHTSATX-26NOV30-B61.5 | 61° to 62° | YES | 2¢ | 20% | 11% | $0 | center 64.12, market mean 63.92, lead 0d |
| +9¢ | KXHIGHTMIN-26NOV30-B38.5 | 38° to 39° | NO | 36¢ | 27% | 55% | $0 | center 40.17, market mean 39.14, lead 0d |
| +8¢ | KXHIGHTHOU-26NOV30-B63.5 | 63° to 64° | NO | 48¢ | 34% | 43% | $0 | center 63.28, market mean 64.42, lead 0d |
| +8¢ | KXHIGHTDAL-26NOV30-B58.5 | 58° to 59° | YES | 2¢ | 19% | 10% | $0 | center 60.92, market mean 61.94, lead 0d |
| +8¢ | KXHIGHTDC-26NOV30-B58.5 | 58° to 59° | YES | 7¢ | 24% | 15% | $0 | center 60.58, market mean 61.77, lead 0d |
| +8¢ | KXHIGHTMIN-26NOV30-B42.5 | 42° to 43° | YES | 4¢ | 21% | 12% | $0 | center 40.17, market mean 39.14, lead 0d |
| +8¢ | KXHIGHTATL-26NOV30-B56.5 | 56° to 57° | NO | 28¢ | 38% | 64% | $0 | center 57.11, market mean 56.82, lead 0d |
| +8¢ | KXHIGHTOKC-26NOV30-B57.5 | 57° to 58° | NO | 32¢ | 36% | 60% | $0 | center 56.77, market mean 57.89, lead 0d |
| +8¢ | KXHIGHCHI-26NOV30-B41.5 | 41° to 42° | NO | 53¢ | 31% | 39% | $0 | center 42.78, market mean 42.34, lead 0d |
| +7¢ | KXHIGHAUS-26NOV30-B64.5 | 64° to 65° | NO | 31¢ | 37% | 62% | $0 | center 64.32, market mean 64.95, lead 0d |
| +7¢ | KXHIGHCHI-26NOV30-B45.5 | 45° to 46° | YES | 2¢ | 17% | 9% | $0 | center 42.78, market mean 42.34, lead 0d |
| +7¢ | KXHIGHTSFO-26NOV30-B63.5 | 63° to 64° | NO | 48¢ | 24% | 45% | $0 | center 61.45, market mean 62.62, lead 0d |
| +6¢ | KXHIGHPHIL-26NOV30-B60.5 | 60° to 61° | NO | 47¢ | 37% | 47% | $0 | center 61.01, market mean 61.05, lead 0d |
| +6¢ | KXHIGHTHOU-26NOV30-B61.5 | 61° to 62° | YES | 3¢ | 32% | 9% | $0 | center 63.28, market mean 64.42, lead 0d |
| +6¢ | KXHIGHTNOLA-26NOV30-B57.5 | 57° to 58° | NO | 55¢ | 18% | 39% | $0 | center 57.55, market mean 58.41, lead 0d |
| +6¢ | KXHIGHMIA-26NOV30-B85.5 | 85° to 86° | NO | 51¢ | 23% | 43% | $0 | center 83.39, market mean 84.73, lead 0d |
| +6¢ | KXHIGHAUS-26NOV30-B62.5 | 62° to 63° | YES | 6¢ | 33% | 12% | $0 | center 64.32, market mean 64.95, lead 0d |
| +6¢ | KXHIGHTSEA-26NOV30-B51.5 | 51° to 52° | YES | 23¢ | 36% | 29% | $0 | center 52.35, market mean 53.21, lead 0d |
| +6¢ | KXHIGHTSEA-26NOV30-B53.5 | 53° to 54° | NO | 40¢ | 33% | 54% | $0 | center 52.35, market mean 53.21, lead 0d |
| +6¢ | KXHIGHTPHX-26NOV30-T74 | 73° or below | YES | 2¢ | 15% | 8% | $0 | center 75.6, market mean 75.95, lead 0d |
| +6¢ | KXHIGHTDC-26NOV30-B62.5 | 62° to 63° | NO | 50¢ | 25% | 44% | $0 | center 60.58, market mean 61.77, lead 0d |
| +6¢ | KXHIGHTLV-26NOV30-B68.5 | 68° to 69° | NO | 49¢ | 21% | 45% | $0 | center 67.08, market mean 68.09, lead 0d |
| +6¢ | KXHIGHTSATX-26NOV30-B63.5 | 63° to 64° | NO | 27¢ | 43% | 67% | $0 | center 64.12, market mean 63.92, lead 0d |
| +6¢ | KXHIGHLAX-26NOV30-B69.5 | 69° to 70° | NO | 50¢ | 36% | 44% | $0 | center 69.88, market mean 68.9, lead 0d |
| +6¢ | KXHIGHTBOS-26NOV30-T57 | 56° or below | YES | 2¢ | 14% | 8% | $0 | center 58.71, market mean 59.45, lead 0d |
| +6¢ | KXHIGHTSEA-26NOV30-B49.5 | 49° to 50° | YES | 3¢ | 15% | 9% | $0 | center 52.35, market mean 53.21, lead 0d |
| +6¢ | KXHIGHTNOLA-26NOV30-B55.5 | 55° to 56° | YES | 7¢ | 34% | 13% | $0 | center 57.55, market mean 58.41, lead 0d |
| +5¢ | KXHIGHTPHX-26NOV30-B76.5 | 76° to 77° | NO | 39¢ | 35% | 56% | $0 | center 75.6, market mean 75.95, lead 0d |
| +5¢ | KXHIGHTBOS-26NOV30-B57.5 | 57° to 58° | YES | 22¢ | 33% | 27% | $0 | center 58.71, market mean 59.45, lead 0d |
| +5¢ | KXHIGHTLV-26NOV30-B64.5 | 64° to 65° | YES | 4¢ | 15% | 9% | $0 | center 67.08, market mean 68.09, lead 0d |
| +5¢ | KXHIGHTLV-26NOV30-B66.5 | 66° to 67° | NO | 73¢ | 16% | 22% | $0 | center 67.08, market mean 68.09, lead 0d |
