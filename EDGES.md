# Model vs. market

Scanned 2026-12-07 21:37 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +7¢ | KXHIGHCHI-26DEC08-B49.5 | 49° to 50° | NO | 81¢ | 4% | 12% | $100 | center 45.11, market mean 47.52, lead 1d |
| +6¢ | KXHIGHTMIN-26DEC08-B45.5 | 45° to 46° | NO | 58¢ | 23% | 35% | $100 | center 43.47, market mean 46.17, lead 1d |
| +6¢ | KXHIGHTATL-26DEC08-T63 | 64° or above | NO | 82¢ | 4% | 12% | $100 | center 58.28, market mean 62.41, lead 1d |
| +6¢ | KXHIGHDEN-26DEC08-B40.5 | 40° to 41° | NO | 63¢ | 20% | 31% | $100 | center 39.15, market mean 40.46, lead 1d |
| +5¢ | KXHIGHMIA-26DEC08-B83.5 | 83° to 84° | YES | 14¢ | 30% | 19% | $100 | center 84.99, market mean 85.51, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +14¢ | KXHIGHTSATX-26DEC07-B62.5 | 62° to 63° | NO | 2¢ | 41% | 84% | $0 | center 62.77, market mean 62.53, lead 0d |
| +13¢ | KXHIGHTDAL-26DEC07-B54.5 | 54° to 55° | NO | 2¢ | 45% | 85% | $0 | center 54.23, market mean 54.49, lead 0d |
| +12¢ | KXHIGHTHOU-26DEC07-B60.5 | 60° to 61° | NO | 4¢ | 43% | 84% | $0 | center 61.24, market mean 60.59, lead 0d |
| +12¢ | KXHIGHTLV-26DEC07-B57.5 | 57° to 58° | NO | 8¢ | 39% | 80% | $0 | center 58.22, market mean 57.71, lead 0d |
| +11¢ | KXHIGHTPHX-26DEC07-B69.5 | 69° to 70° | NO | 5¢ | 48% | 84% | $0 | center 68.56, market mean 69.53, lead 0d |
| +11¢ | KXHIGHAUS-26DEC07-B58.5 | 58° to 59° | NO | 27¢ | 16% | 62% | $0 | center 61.34, market mean 58.22, lead 0d |
| +11¢ | KXHIGHLAX-26DEC07-B71.5 | 71° to 72° | YES | 16¢ | 39% | 27% | $0 | center 70.13, market mean 69.75, lead 0d |
| +10¢ | KXHIGHLAX-26DEC08-B72.5 | 72° to 73° | NO | 37¢ | 20% | 53% | $0 | center 71.78, market mean 72.69, lead 1d |
| +10¢ | KXHIGHTMIN-26DEC07-B45.5 | 45° to 46° | NO | 2¢ | 57% | 88% | $0 | center 44.6, market mean 45.43, lead 0d |
| +10¢ | KXHIGHTSEA-26DEC07-B52.5 | 52° to 53° | YES | 7¢ | 29% | 17% | $0 | center 50.48, market mean 50.62, lead 0d |
| +10¢ | KXHIGHTATL-26DEC08-B62.5 | 62° to 63° | NO | 44¢ | 10% | 46% | $0 | center 58.28, market mean 62.41, lead 1d |
| +10¢ | KXHIGHTSATX-26DEC08-T58 | 57° or below | NO | 36¢ | 20% | 54% | $0 | center 60.42, market mean 57.52, lead 1d |
| +10¢ | KXHIGHAUS-26DEC08-T56 | 55° or below | NO | 41¢ | 18% | 49% | $0 | center 59.39, market mean 55.99, lead 1d |
| +9¢ | KXHIGHMIA-26DEC08-B85.5 | 85° to 86° | NO | 22¢ | 37% | 69% | $0 | center 84.99, market mean 85.51, lead 1d |
| +9¢ | KXHIGHLAX-26DEC07-B69.5 | 69° to 70° | NO | 16¢ | 46% | 75% | $0 | center 70.13, market mean 69.75, lead 0d |
| +9¢ | KXHIGHCHI-26DEC08-B47.5 | 47° to 48° | NO | 43¢ | 20% | 48% | $0 | center 45.11, market mean 47.52, lead 1d |
| +9¢ | KXHIGHNY-26DEC08-B49.5 | 49° to 50° | NO | 33¢ | 31% | 58% | $0 | center 48.41, market mean 49.35, lead 1d |
| +8¢ | KXHIGHTPHX-26DEC08-B68.5 | 68° to 69° | NO | 32¢ | 33% | 60% | $0 | center 69.06, market mean 68.74, lead 1d |
| +8¢ | KXHIGHDEN-26DEC07-B43.5 | 43° to 44° | NO | 18¢ | 37% | 74% | $0 | center 42.8, market mean 43.15, lead 0d |
| +8¢ | KXHIGHTDAL-26DEC07-B56.5 | 56° to 57° | YES | 2¢ | 18% | 10% | $0 | center 54.23, market mean 54.49, lead 0d |
| +8¢ | KXHIGHTSEA-26DEC07-B50.5 | 50° to 51° | NO | 11¢ | 46% | 81% | $0 | center 50.48, market mean 50.62, lead 0d |
| +8¢ | KXHIGHTSFO-26DEC07-B60.5 | 60° to 61° | NO | 35¢ | 20% | 57% | $0 | center 57.93, market mean 59.99, lead 0d |
| +7¢ | KXHIGHTOKC-26DEC07-B50.5 | 50° to 51° | YES | 2¢ | 17% | 9% | $0 | center 48.2, market mean 48.49, lead 0d |
| +7¢ | KXHIGHTMIN-26DEC07-B43.5 | 43° to 44° | YES | 3¢ | 33% | 10% | $0 | center 44.6, market mean 45.43, lead 0d |
| +7¢ | KXHIGHTBOS-26DEC08-B48.5 | 48° to 49° | NO | 33¢ | 33% | 60% | $0 | center 47.86, market mean 48.37, lead 1d |
| +7¢ | KXHIGHTDAL-26DEC08-B57.5 | 57° to 58° | NO | 39¢ | 26% | 54% | $0 | center 56.58, market mean 57.35, lead 1d |
| +6¢ | KXHIGHPHIL-26DEC08-B47.5 | 47° to 48° | YES | 3¢ | 30% | 9% | $0 | center 48.85, market mean 50.43, lead 1d |
| +6¢ | KXHIGHCHI-26DEC08-B43.5 | 43° to 44° | YES | 2¢ | 29% | 8% | $0 | center 45.11, market mean 47.52, lead 1d |
| +6¢ | KXHIGHTMIN-26DEC08-B43.5 | 43° to 44° | YES | 9¢ | 36% | 15% | $0 | center 43.47, market mean 46.17, lead 1d |
| +5¢ | KXHIGHPHIL-26DEC08-B51.5 | 51° to 52° | NO | 53¢ | 18% | 42% | $0 | center 48.85, market mean 50.43, lead 1d |
| +5¢ | KXHIGHTMIN-26DEC08-B47.5 | 47° to 48° | NO | 61¢ | 7% | 34% | $0 | center 43.47, market mean 46.17, lead 1d |
| +5¢ | KXHIGHTDC-26DEC08-B53.5 | 53° to 54° | NO | 54¢ | 29% | 41% | $100 | center 52.29, market mean 52.93, lead 1d |
| +5¢ | KXHIGHCHI-26DEC08-B45.5 | 45° to 46° | YES | 24¢ | 39% | 29% | $100 | center 45.11, market mean 47.52, lead 1d |
| +5¢ | KXHIGHTLV-26DEC08-B58.5 | 58° to 59° | NO | 57¢ | 26% | 38% | $100 | center 60.27, market mean 59.51, lead 1d |
| +4¢ | KXHIGHTATL-26DEC08-B58.5 | 58° to 59° | YES | 10¢ | 26% | 14% | $100 | center 58.28, market mean 62.41, lead 1d |
| +3¢ | KXHIGHTMIN-26DEC08-B41.5 | 41° to 42° | YES | 10¢ | 24% | 13% | $100 | center 43.47, market mean 46.17, lead 1d |
| +3¢ | KXHIGHNY-26DEC08-B47.5 | 47° to 48° | YES | 21¢ | 32% | 24% | $100 | center 48.41, market mean 49.35, lead 1d |
| +3¢ | KXHIGHNY-26DEC08-B45.5 | 45° to 46° | YES | 6¢ | 16% | 9% | $100 | center 48.41, market mean 49.35, lead 1d |
| +3¢ | KXHIGHLAX-26DEC08-T75 | 76° or above | YES | 6¢ | 16% | 9% | $100 | center 71.78, market mean 72.69, lead 1d |
| +2¢ | KXHIGHTHOU-26DEC08-B58.5 | 58° to 59° | NO | 66¢ | 24% | 32% | $100 | center 60.14, market mean 58.06, lead 1d |
