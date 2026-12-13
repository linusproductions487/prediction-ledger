# Model vs. market

Scanned 2026-12-13 21:37 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXAAAGASM-26DEC31-3.50 | Above 3.50 | YES | 4¢ | 24% | 14% | $100 |  |
| +9¢ | KXHIGHTPHX-26DEC14-B63.5 | 63° to 64° | NO | 50¢ | 29% | 41% | $100 | center 63.34, market mean 62.68, lead 1d |
| +6¢ | KXHIGHCHI-26DEC14-B37.5 | 37° to 38° | NO | 61¢ | 21% | 33% | $100 | center 39.89, market mean 38.19, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXHIGHTLV-26DEC14-B57.5 | 57° to 58° | NO | 32¢ | 25% | 58% | $0 | center 57.72, market mean 57.95, lead 1d |
| +10¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 9¢ | 49% | 19% | $0 |  |
| +9¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | YES | 33¢ | 74% | 42% | $0 |  |
| +9¢ | KXHIGHTOKC-26DEC14-B47.5 | 47° to 48° | NO | 41¢ | 22% | 50% | $0 | center 48.67, market mean 47.84, lead 1d |
| +8¢ | KXHIGHTSATX-26DEC14-B56.5 | 56° to 57° | NO | 27¢ | 36% | 65% | $0 | center 56.01, market mean 56.33, lead 1d |
| +8¢ | KXHIGHMIA-26DEC14-B85.5 | 85° to 86° | NO | 25¢ | 39% | 67% | $0 | center 85.59, market mean 85.34, lead 1d |
| +8¢ | KXAAAGASD-26DEC14-3.4150 | Above 3.4150 | NO | 13¢ | 53% | 79% | $0 |  |
| +8¢ | KXHIGHLAX-26DEC13-B70.5 | 70° to 71° | YES | 2¢ | 19% | 10% | $0 | center 67.36, market mean 68.55, lead 0d |
| +8¢ | KXAAAGASD-26DEC14-3.4200 | Above 3.4200 | YES | 2¢ | 34% | 10% | $0 |  |
| +8¢ | KXAAAGASW-26DEC14-3.4200 | Above 3.4200 | YES | 2¢ | 34% | 10% | $0 |  |
| +8¢ | KXHIGHTPHX-26DEC13-B62.5 | 62° to 63° | YES | 23¢ | 42% | 30% | $0 | center 62.84, market mean 61.09, lead 0d |
| +7¢ | KXHIGHTSEA-26DEC13-B49.5 | 49° to 50° | NO | 50¢ | 35% | 43% | $0 | center 48.64, market mean 48.47, lead 0d |
| +7¢ | KXHIGHTPHX-26DEC13-T62 | 61° or below | NO | 29¢ | 21% | 64% | $0 | center 62.84, market mean 61.09, lead 0d |
| +7¢ | KXHIGHDEN-26DEC14-B36.5 | 36° to 37° | NO | 37¢ | 34% | 56% | $0 | center 35.82, market mean 36.28, lead 1d |
| +7¢ | KXHIGHAUS-26DEC14-B56.5 | 56° to 57° | NO | 46¢ | 25% | 47% | $0 | center 54.62, market mean 55.73, lead 1d |
| +7¢ | KXHIGHTDAL-26DEC14-B50.5 | 50° to 51° | NO | 41¢ | 31% | 52% | $0 | center 51.11, market mean 51.13, lead 1d |
| +7¢ | KXHIGHTSFO-26DEC13-B59.5 | 59° to 60° | NO | 67¢ | 16% | 26% | $0 | center 56.66, market mean 58.28, lead 0d |
| +6¢ | KXHIGHTLV-26DEC14-T57 | 56° or below | YES | 8¢ | 35% | 14% | $0 | center 57.72, market mean 57.95, lead 1d |
| +6¢ | KXHIGHLAX-26DEC14-B72.5 | 72° to 73° | NO | 38¢ | 35% | 56% | $0 | center 72.96, market mean 72.65, lead 1d |
| +6¢ | KXHIGHTPHX-26DEC13-B64.5 | 64° to 65° | YES | 3¢ | 29% | 9% | $0 | center 62.84, market mean 61.09, lead 0d |
| +6¢ | KXHIGHTLV-26DEC13-B52.5 | 52° to 53° | YES | 2¢ | 28% | 8% | $0 | center 50.82, market mean 49.19, lead 0d |
| +6¢ | KXHIGHTSEA-26DEC14-B52.5 | 52° to 53° | NO | 43¢ | 30% | 51% | $0 | center 52.59, market mean 53.22, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC14-B61.5 | 61° to 62° | NO | 41¢ | 34% | 53% | $0 | center 60.91, market mean 60.98, lead 1d |
| +6¢ | KXHIGHTBOS-26DEC14-B61.5 | 61° to 62° | NO | 39¢ | 35% | 55% | $0 | center 61.57, market mean 61.31, lead 1d |
| +6¢ | KXHIGHTHOU-26DEC14-T57 | 56° or below | NO | 30¢ | 40% | 64% | $0 | center 57.56, market mean 56.2, lead 1d |
| +5¢ | KXHIGHTATL-26DEC14-B64.5 | 64° to 65° | NO | 64¢ | 11% | 31% | $0 | center 68.3, market mean 65.51, lead 1d |
| +5¢ | KXHIGHAUS-26DEC14-B52.5 | 52° to 53° | YES | 7¢ | 22% | 12% | $100 | center 54.62, market mean 55.73, lead 1d |
| +4¢ | KXHIGHMIA-26DEC14-B87.5 | 87° to 88° | YES | 13¢ | 25% | 17% | $100 | center 85.59, market mean 85.34, lead 1d |
| +4¢ | KXHIGHTPHX-26DEC14-B61.5 | 61° to 62° | NO | 63¢ | 23% | 33% | $100 | center 63.34, market mean 62.68, lead 1d |
| +4¢ | KXHIGHTATL-26DEC14-B68.5 | 68° to 69° | YES | 17¢ | 29% | 21% | $100 | center 68.3, market mean 65.51, lead 1d |
| +4¢ | KXHIGHPHIL-26DEC14-B64.5 | 64° to 65° | NO | 48¢ | 39% | 48% | $100 | center 65.0, market mean 64.68, lead 1d |
| +3¢ | KXHIGHCHI-26DEC14-B41.5 | 41° to 42° | YES | 13¢ | 27% | 16% | $100 | center 39.89, market mean 38.19, lead 1d |
| +3¢ | KXHIGHTOKC-26DEC14-B49.5 | 49° to 50° | YES | 33¢ | 45% | 36% | $100 | center 48.67, market mean 47.84, lead 1d |
| +2¢ | KXHIGHTSEA-26DEC14-B50.5 | 50° to 51° | YES | 12¢ | 22% | 14% | $100 | center 52.59, market mean 53.22, lead 1d |
| +2¢ | KXHIGHTATL-26DEC14-B70.5 | 70° to 71° | YES | 10¢ | 21% | 11% | $100 | center 68.3, market mean 65.51, lead 1d |
| +1¢ | KXHIGHTOKC-26DEC14-B51.5 | 51° to 52° | YES | 9¢ | 18% | 10% | $100 | center 48.67, market mean 47.84, lead 1d |
| +1¢ | KXHIGHTPHX-26DEC14-B65.5 | 65° to 66° | YES | 11¢ | 21% | 12% | $100 | center 63.34, market mean 62.68, lead 1d |
| +0¢ | KXHIGHTATL-26DEC14-T64 | 63° or below | NO | 90¢ | 4% | 10% | $100 | center 68.3, market mean 65.51, lead 1d |
| +0¢ | KXHIGHTDC-26DEC14-B63.5 | 63° to 64° | NO | 61¢ | 30% | 39% | $100 | center 64.38, market mean 63.99, lead 1d |
| -0¢ | KXHIGHTNOLA-26DEC14-B69.5 | 69° to 70° | NO | 67¢ | 23% | 33% | $100 | center 68.62, market mean 68.57, lead 1d |
