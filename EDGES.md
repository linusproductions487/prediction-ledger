# Model vs. market

Scanned 2026-12-06 07:24 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| – | none this scan | | | | | | | |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXHIGHDEN-26DEC06-B35.5 | 35° to 36° | YES | 2¢ | 26% | 14% | $0 | center 33.89, market mean 31.93, lead 0d |
| +12¢ | KXHIGHTOKC-26DEC06-B62.5 | 62° to 63° | YES | 4¢ | 28% | 16% | $0 | center 59.55, market mean 60.53, lead 0d |
| +12¢ | KXHIGHTNOLA-26DEC06-B83.5 | 83° to 84° | NO | 58¢ | 18% | 30% | $0 | center 80.42, market mean 82.47, lead 0d |
| +11¢ | KXHIGHNY-26DEC06-B56.5 | 56° to 57° | YES | 10¢ | 32% | 21% | $0 | center 55.27, market mean 53.83, lead 0d |
| +11¢ | KXHIGHPHIL-26DEC06-B56.5 | 56° to 57° | NO | 54¢ | 24% | 35% | $0 | center 58.65, market mean 57.07, lead 0d |
| +10¢ | KXHIGHCHI-26DEC06-B52.5 | 52° to 53° | NO | 36¢ | 43% | 54% | $0 | center 52.55, market mean 52.49, lead 0d |
| +9¢ | KXHIGHTLV-26DEC06-B56.5 | 56° to 57° | NO | 27¢ | 34% | 64% | $0 | center 55.9, market mean 56.07, lead 1d |
| +9¢ | KXHIGHTBOS-26DEC06-B45.5 | 45° to 46° | NO | 31¢ | 25% | 60% | $0 | center 47.46, market mean 45.34, lead 0d |
| +9¢ | KXHIGHDEN-26DEC06-B31.5 | 31° to 32° | NO | 41¢ | 22% | 50% | $0 | center 33.89, market mean 31.93, lead 0d |
| +8¢ | KXHIGHPHIL-26DEC06-B60.5 | 60° to 61° | YES | 6¢ | 24% | 15% | $0 | center 58.65, market mean 57.07, lead 0d |
| +8¢ | KXHIGHMIA-26DEC06-B85.5 | 85° to 86° | NO | 28¢ | 36% | 64% | $0 | center 84.75, market mean 85.07, lead 0d |
| +8¢ | KXHIGHTHOU-26DEC06-B76.5 | 76° to 77° | YES | 30¢ | 48% | 38% | $0 | center 77.08, market mean 78.18, lead 0d |
| +8¢ | KXHIGHTPHX-26DEC06-B65.5 | 65° to 66° | NO | 52¢ | 31% | 40% | $0 | center 64.15, market mean 64.49, lead 0d |
| +8¢ | KXHIGHTSEA-26DEC06-B48.5 | 48° to 49° | NO | 38¢ | 27% | 54% | $0 | center 49.1, market mean 48.86, lead 1d |
| +8¢ | KXHIGHTSATX-26DEC06-B75.5 | 75° to 76° | NO | 27¢ | 37% | 65% | $0 | center 73.77, market mean 75.46, lead 0d |
| +8¢ | KXHIGHTHOU-26DEC06-B78.5 | 78° to 79° | NO | 46¢ | 38% | 46% | $0 | center 77.08, market mean 78.18, lead 0d |
| +7¢ | KXHIGHNY-26DEC06-T54 | 53° or below | NO | 49¢ | 19% | 44% | $0 | center 55.27, market mean 53.83, lead 0d |
| +7¢ | KXHIGHTPHX-26DEC06-B63.5 | 63° to 64° | NO | 48¢ | 36% | 45% | $0 | center 64.15, market mean 64.49, lead 0d |
| +7¢ | KXHIGHTMIN-26DEC06-B42.5 | 42° to 43° | NO | 26¢ | 39% | 67% | $0 | center 43.62, market mean 43.04, lead 0d |
| +7¢ | KXHIGHTSFO-26DEC06-B56.5 | 56° to 57° | NO | 32¢ | 38% | 61% | $0 | center 56.26, market mean 56.6, lead 1d |
| +7¢ | KXHIGHTATL-26DEC06-B75.5 | 75° to 76° | NO | 59¢ | 26% | 34% | $0 | center 75.65, market mean 74.85, lead 0d |
| +7¢ | KXHIGHTNOLA-26DEC06-B77.5 | 77° to 78° | YES | 4¢ | 19% | 11% | $0 | center 80.42, market mean 82.47, lead 0d |
| +7¢ | KXHIGHLAX-26DEC06-B67.5 | 67° to 68° | NO | 32¢ | 39% | 61% | $0 | center 67.83, market mean 67.96, lead 1d |
| +7¢ | KXHIGHTMIN-26DEC06-B46.5 | 46° to 47° | YES | 3¢ | 17% | 10% | $0 | center 43.62, market mean 43.04, lead 0d |
| +7¢ | KXHIGHTOKC-26DEC06-B60.5 | 60° to 61° | NO | 5¢ | 65% | 88% | $0 | center 59.55, market mean 60.53, lead 0d |
| +7¢ | KXHIGHTBOS-26DEC06-T48 | 49° or above | YES | 2¢ | 30% | 9% | $0 | center 47.46, market mean 45.34, lead 0d |
| +6¢ | KXHIGHTBOS-26DEC06-B43.5 | 43° to 44° | NO | 81¢ | 6% | 13% | $0 | center 47.46, market mean 45.34, lead 0d |
| +6¢ | KXHIGHAUS-26DEC06-B72.5 | 72° to 73° | YES | 2¢ | 27% | 8% | $0 | center 74.45, market mean 75.06, lead 0d |
| +6¢ | KXHIGHTMIN-26DEC06-B44.5 | 44° to 45° | YES | 26¢ | 41% | 32% | $0 | center 43.62, market mean 43.04, lead 0d |
| +6¢ | KXHIGHAUS-26DEC06-B74.5 | 74° to 75° | NO | 30¢ | 41% | 64% | $0 | center 74.45, market mean 75.06, lead 0d |
| +5¢ | KXHIGHMIA-26DEC06-B87.5 | 87° to 88° | YES | 5¢ | 16% | 10% | $0 | center 84.75, market mean 85.07, lead 0d |
| +5¢ | KXHIGHTBOS-26DEC06-B47.5 | 47° to 48° | YES | 12¢ | 38% | 17% | $0 | center 47.46, market mean 45.34, lead 0d |
| +5¢ | KXHIGHTSATX-26DEC06-B73.5 | 73° to 74° | YES | 19¢ | 52% | 24% | $0 | center 73.77, market mean 75.46, lead 0d |
| +3¢ | KXHIGHLAX-26DEC06-B65.5 | 65° to 66° | YES | 10¢ | 21% | 13% | $100 | center 67.83, market mean 67.96, lead 1d |
| +2¢ | KXHIGHTLV-26DEC06-B58.5 | 58° to 59° | YES | 9¢ | 18% | 11% | $100 | center 55.9, market mean 56.07, lead 1d |
| +2¢ | KXHIGHTLV-26DEC06-T54 | 53° or below | YES | 6¢ | 14% | 8% | $100 | center 55.9, market mean 56.07, lead 1d |
| +1¢ | KXHIGHTSFO-26DEC06-B54.5 | 54° to 55° | YES | 20¢ | 28% | 21% | $100 | center 56.26, market mean 56.6, lead 1d |
| -5¢ | KXHIGHTSEA-26DEC06-B52.5 | 52° to 53° | YES | 13¢ | 14% | 8% | $100 | center 49.1, market mean 48.86, lead 1d |
