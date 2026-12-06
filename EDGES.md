# Model vs. market

Scanned 2026-12-06 20:24 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +6¢ | KXHIGHNY-26DEC07-T66 | 65° or below | NO | 58¢ | 26% | 36% | $100 | center 66.96, market mean 65.83, lead 1d |
| +5¢ | KXHIGHTDAL-26DEC07-B54.5 | 54° to 55° | NO | 55¢ | 28% | 40% | $100 | center 53.53, market mean 55.1, lead 1d |
| +5¢ | KXHIGHNY-26DEC07-B68.5 | 68° to 69° | YES | 12¢ | 28% | 17% | $100 | center 66.96, market mean 65.83, lead 1d |
| +5¢ | KXHIGHAUS-26DEC07-B60.5 | 60° to 61° | NO | 44¢ | 41% | 51% | $100 | center 60.46, market mean 60.44, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +18¢ | KXHIGHTATL-26DEC06-B71.5 | 71° to 72° | NO | 6¢ | 16% | 76% | $0 | center 74.81, market mean 71.61, lead 0d |
| +12¢ | KXHIGHTLV-26DEC06-B56.5 | 56° to 57° | NO | 9¢ | 39% | 79% | $0 | center 56.42, market mean 56.46, lead 0d |
| +12¢ | KXHIGHDEN-26DEC06-B31.5 | 31° to 32° | NO | 27¢ | 24% | 62% | $0 | center 33.56, market mean 32.07, lead 0d |
| +12¢ | KXHIGHTATL-26DEC06-B73.5 | 73° to 74° | YES | 2¢ | 25% | 13% | $0 | center 74.81, market mean 71.61, lead 0d |
| +11¢ | KXHIGHAUS-26DEC06-B76.5 | 76° to 77° | YES | 3¢ | 26% | 14% | $0 | center 74.76, market mean 74.57, lead 0d |
| +11¢ | KXHIGHDEN-26DEC06-B35.5 | 35° to 36° | YES | 3¢ | 25% | 14% | $0 | center 33.56, market mean 32.07, lead 0d |
| +11¢ | KXHIGHTLV-26DEC06-B58.5 | 58° to 59° | YES | 2¢ | 24% | 13% | $0 | center 56.42, market mean 56.46, lead 0d |
| +10¢ | KXHIGHNY-26DEC06-B56.5 | 56° to 57° | YES | 7¢ | 27% | 17% | $0 | center 54.76, market mean 53.85, lead 0d |
| +9¢ | KXHIGHLAX-26DEC06-B65.5 | 65° to 66° | YES | 2¢ | 21% | 11% | $0 | center 67.87, market mean 68.33, lead 0d |
| +9¢ | KXHIGHTLV-26DEC06-B54.5 | 54° to 55° | YES | 6¢ | 26% | 15% | $0 | center 56.42, market mean 56.46, lead 0d |
| +9¢ | KXHIGHPHIL-26DEC06-B60.5 | 60° to 61° | YES | 2¢ | 21% | 11% | $0 | center 58.19, market mean 57.27, lead 0d |
| +9¢ | KXHIGHTPHX-26DEC06-B63.5 | 63° to 64° | YES | 11¢ | 32% | 20% | $0 | center 64.88, market mean 65.38, lead 0d |
| +9¢ | KXHIGHTSEA-26DEC07-B50.5 | 50° to 51° | NO | 34¢ | 28% | 57% | $0 | center 50.72, market mean 50.91, lead 1d |
| +8¢ | KXHIGHTPHX-26DEC06-B65.5 | 65° to 66° | NO | 19¢ | 38% | 73% | $0 | center 64.88, market mean 65.38, lead 0d |
| +8¢ | KXHIGHTBOS-26DEC06-B47.5 | 47° to 48° | YES | 2¢ | 35% | 10% | $0 | center 47.07, market mean 44.15, lead 0d |
| +8¢ | KXHIGHTNOLA-26DEC06-B83.5 | 83° to 84° | NO | 50¢ | 30% | 42% | $0 | center 82.4, market mean 82.55, lead 0d |
| +8¢ | KXHIGHAUS-26DEC06-B74.5 | 74° to 75° | NO | 5¢ | 58% | 87% | $0 | center 74.76, market mean 74.57, lead 0d |
| +7¢ | KXHIGHTSFO-26DEC06-B54.5 | 54° to 55° | YES | 2¢ | 33% | 9% | $0 | center 56.14, market mean 57.03, lead 0d |
| +7¢ | KXHIGHTSEA-26DEC06-B46.5 | 46° to 47° | NO | 40¢ | 30% | 53% | $0 | center 47.97, market mean 46.14, lead 0d |
| +7¢ | KXHIGHTSEA-26DEC06-B48.5 | 48° to 49° | YES | 7¢ | 37% | 14% | $0 | center 47.97, market mean 46.14, lead 0d |
| +7¢ | KXHIGHCHI-26DEC07-B43.5 | 43° to 44° | NO | 54¢ | 16% | 39% | $0 | center 40.83, market mean 42.55, lead 1d |
| +7¢ | KXHIGHTLV-26DEC07-B57.5 | 57° to 58° | NO | 26¢ | 35% | 67% | $0 | center 57.82, market mean 58.02, lead 1d |
| +7¢ | KXHIGHMIA-26DEC07-B86.5 | 86° to 87° | NO | 42¢ | 27% | 51% | $0 | center 84.76, market mean 85.79, lead 1d |
| +7¢ | KXHIGHTDC-26DEC06-B57.5 | 57° to 58° | NO | 59¢ | 9% | 34% | $0 | center 60.82, market mean 58.8, lead 0d |
| +7¢ | KXHIGHTPHX-26DEC06-B67.5 | 67° to 68° | YES | 4¢ | 18% | 11% | $0 | center 64.88, market mean 65.38, lead 0d |
| +7¢ | KXHIGHCHI-26DEC07-B39.5 | 39° to 40° | YES | 4¢ | 32% | 11% | $0 | center 40.83, market mean 42.55, lead 1d |
| +7¢ | KXHIGHTDC-26DEC06-B63.5 | 63° to 64° | YES | 2¢ | 16% | 9% | $0 | center 60.82, market mean 58.8, lead 0d |
| +6¢ | KXHIGHNY-26DEC06-T54 | 53° or below | NO | 58¢ | 27% | 36% | $0 | center 54.76, market mean 53.85, lead 0d |
| +6¢ | KXHIGHDEN-26DEC06-B33.5 | 33° to 34° | YES | 25¢ | 39% | 31% | $0 | center 33.56, market mean 32.07, lead 0d |
| +6¢ | KXHIGHLAX-26DEC06-B67.5 | 67° to 68° | NO | 46¢ | 39% | 48% | $0 | center 67.87, market mean 68.33, lead 0d |
| +6¢ | KXHIGHTSEA-26DEC06-T46 | 45° or below | NO | 74¢ | 11% | 20% | $0 | center 47.97, market mean 46.14, lead 0d |
| +6¢ | KXHIGHTHOU-26DEC07-B60.5 | 60° to 61° | NO | 56¢ | 19% | 38% | $0 | center 61.43, market mean 61.08, lead 1d |
| +6¢ | KXHIGHTOKC-26DEC07-B48.5 | 48° to 49° | NO | 38¢ | 30% | 56% | $0 | center 47.54, market mean 48.54, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC07-B60.5 | 60° to 61° | NO | 49¢ | 22% | 45% | $0 | center 58.29, market mean 59.73, lead 1d |
| +6¢ | KXHIGHTDC-26DEC06-B61.5 | 61° to 62° | YES | 8¢ | 37% | 14% | $0 | center 60.82, market mean 58.8, lead 0d |
| +5¢ | KXHIGHTBOS-26DEC06-B43.5 | 43° to 44° | NO | 41¢ | 10% | 54% | $0 | center 47.07, market mean 44.15, lead 0d |
| +5¢ | KXHIGHTDAL-26DEC07-B52.5 | 52° to 53° | YES | 8¢ | 33% | 13% | $0 | center 53.53, market mean 55.1, lead 1d |
| +5¢ | KXHIGHTSFO-26DEC06-B56.5 | 56° to 57° | NO | 31¢ | 39% | 64% | $0 | center 56.14, market mean 57.03, lead 0d |
| +4¢ | KXHIGHTPHX-26DEC07-B69.5 | 69° to 70° | NO | 51¢ | 35% | 45% | $100 | center 68.33, market mean 68.66, lead 1d |
| +4¢ | KXHIGHTSFO-26DEC07-B56.5 | 56° to 57° | YES | 11¢ | 27% | 15% | $100 | center 58.29, market mean 59.73, lead 1d |
