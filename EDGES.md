# Model vs. market

Scanned 2026-12-21 15:00 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +9¢ | KXAAAGASD-26DEC22-3.3300 | Above 3.3300 | NO | 9¢ | 72% | 82% | $100 |  |
| +7¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 27¢ | 60% | 66% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXHIGHTDC-26DEC21-T59 | 60° or above | NO | 69¢ | 7% | 19% | $0 | center 56.56, market mean 58.57, lead 0d |
| +11¢ | KXHIGHPHIL-26DEC21-B54.5 | 54° to 55° | NO | 42¢ | 35% | 47% | $0 | center 53.6, market mean 54.63, lead 0d |
| +10¢ | KXHIGHTATL-26DEC21-B58.5 | 58° to 59° | YES | 2¢ | 23% | 12% | $0 | center 60.55, market mean 62.07, lead 0d |
| +10¢ | KXHIGHTDC-26DEC21-B56.5 | 56° to 57° | YES | 15¢ | 37% | 25% | $0 | center 56.56, market mean 58.57, lead 0d |
| +10¢ | KXHIGHTDC-26DEC21-B54.5 | 54° to 55° | YES | 4¢ | 23% | 13% | $0 | center 56.56, market mean 58.57, lead 0d |
| +9¢ | KXHIGHTOKC-26DEC21-B65.5 | 65° to 66° | NO | 57¢ | 25% | 34% | $0 | center 67.47, market mean 66.69, lead 0d |
| +9¢ | KXHIGHTSATX-26DEC21-T70 | 69° or below | NO | 61¢ | 18% | 30% | $0 | center 72.72, market mean 70.32, lead 0d |
| +9¢ | KXHIGHPHIL-26DEC21-B52.5 | 52° to 53° | YES | 14¢ | 32% | 23% | $0 | center 53.6, market mean 54.63, lead 0d |
| +9¢ | KXHIGHNY-26DEC21-B51.5 | 51° to 52° | NO | 43¢ | 38% | 48% | $0 | center 51.51, market mean 51.86, lead 0d |
| +9¢ | KXHIGHTDAL-26DEC21-B68.5 | 68° to 69° | NO | 63¢ | 18% | 28% | $0 | center 71.22, market mean 69.44, lead 0d |
| +9¢ | KXHIGHTSFO-26DEC21-B53.5 | 53° to 54° | NO | 28¢ | 36% | 63% | $0 | center 52.63, market mean 53.49, lead 0d |
| +8¢ | KXHIGHTSEA-26DEC21-B37.5 | 37° to 38° | YES | 12¢ | 31% | 21% | $0 | center 38.56, market mean 40.08, lead 0d |
| +8¢ | KXHIGHTSEA-26DEC21-B39.5 | 39° to 40° | NO | 51¢ | 32% | 41% | $0 | center 38.56, market mean 40.08, lead 0d |
| +8¢ | KXHIGHTLV-26DEC21-B63.5 | 63° to 64° | YES | 2¢ | 19% | 10% | $0 | center 60.28, market mean 60.78, lead 0d |
| +8¢ | KXHIGHTPHX-26DEC21-T69 | 68° or below | YES | 8¢ | 26% | 16% | $0 | center 69.81, market mean 70.26, lead 0d |
| +8¢ | KXHIGHTSFO-26DEC21-B51.5 | 51° to 52° | YES | 16¢ | 33% | 24% | $0 | center 52.63, market mean 53.49, lead 0d |
| +8¢ | KXHIGHLAX-26DEC21-B66.5 | 66° to 67° | YES | 6¢ | 23% | 14% | $0 | center 64.17, market mean 63.9, lead 0d |
| +8¢ | KXHIGHTMIN-26DEC21-B39.5 | 39° to 40° | NO | 46¢ | 38% | 46% | $0 | center 39.2, market mean 38.85, lead 0d |
| +8¢ | KXHIGHTATL-26DEC21-B62.5 | 62° to 63° | NO | 40¢ | 25% | 52% | $0 | center 60.55, market mean 62.07, lead 0d |
| +7¢ | KXHIGHMIA-26DEC21-B76.5 | 76° to 77° | NO | 37¢ | 32% | 56% | $0 | center 75.45, market mean 76.5, lead 0d |
| +7¢ | KXHIGHTSATX-26DEC21-B74.5 | 74° to 75° | YES | 5¢ | 20% | 12% | $0 | center 72.72, market mean 70.32, lead 0d |
| +7¢ | KXHIGHTSEA-26DEC21-B41.5 | 41° to 42° | NO | 66¢ | 19% | 27% | $0 | center 38.56, market mean 40.08, lead 0d |
| +7¢ | KXHIGHTPHX-26DEC21-B69.5 | 69° to 70° | NO | 46¢ | 38% | 47% | $0 | center 69.81, market mean 70.26, lead 0d |
| +7¢ | KXHIGHAUS-26DEC21-T71 | 70° or below | NO | 41¢ | 28% | 52% | $0 | center 72.76, market mean 70.51, lead 0d |
| +7¢ | KXHIGHTDC-26DEC21-B58.5 | 58° to 59° | NO | 58¢ | 26% | 35% | $0 | center 56.56, market mean 58.57, lead 0d |
| +7¢ | KXHIGHTNOLA-26DEC21-B68.5 | 68° to 69° | NO | 46¢ | 25% | 47% | $0 | center 69.18, market mean 68.06, lead 0d |
| +7¢ | KXHIGHCHI-26DEC21-B46.5 | 46° to 47° | NO | 36¢ | 36% | 57% | $0 | center 45.69, market mean 46.28, lead 0d |
| +7¢ | KXHIGHAUS-26DEC21-B73.5 | 73° to 74° | YES | 6¢ | 20% | 13% | $0 | center 72.76, market mean 70.51, lead 0d |
| +6¢ | KXHIGHTBOS-26DEC21-B48.5 | 48° to 49° | NO | 36¢ | 35% | 58% | $0 | center 47.62, market mean 48.2, lead 0d |
| +6¢ | KXHIGHTHOU-26DEC21-B68.5 | 68° to 69° | NO | 60¢ | 25% | 34% | $0 | center 68.73, market mean 68.1, lead 0d |
| +6¢ | KXHIGHDEN-26DEC21-B64.5 | 64° to 65° | NO | 45¢ | 28% | 49% | $0 | center 64.19, market mean 64.65, lead 0d |
| +6¢ | KXHIGHNY-26DEC21-B49.5 | 49° to 50° | YES | 12¢ | 24% | 18% | $0 | center 51.51, market mean 51.86, lead 0d |
| +6¢ | KXHIGHTATL-26DEC21-B60.5 | 60° to 61° | YES | 27¢ | 39% | 33% | $0 | center 60.55, market mean 62.07, lead 0d |
| +5¢ | KXHIGHDEN-26DEC21-B60.5 | 60° to 61° | YES | 2¢ | 13% | 7% | $0 | center 64.19, market mean 64.65, lead 0d |
| +5¢ | KXHIGHTOKC-26DEC21-B69.5 | 69° to 70° | YES | 11¢ | 24% | 16% | $0 | center 67.47, market mean 66.69, lead 0d |
| +5¢ | KXHIGHTSATX-26DEC21-B70.5 | 70° to 71° | NO | 70¢ | 18% | 25% | $0 | center 72.72, market mean 70.32, lead 0d |
| +5¢ | KXHIGHAUS-26DEC21-B71.5 | 71° to 72° | NO | 68¢ | 19% | 27% | $0 | center 72.76, market mean 70.51, lead 0d |
| +5¢ | KXHIGHTBOS-26DEC21-B44.5 | 44° to 45° | YES | 2¢ | 12% | 7% | $0 | center 47.62, market mean 48.2, lead 0d |
