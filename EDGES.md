# Model vs. market

Scanned 2026-12-29 14:55 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXAAAGASW-27JAN04-3.2800 | Above 3.2800 | NO | 2¢ | 77% | 88% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.34 | Above 3.34 | NO | 66¢ | 17% | 28% | $100 |  |
| +6¢ | KXAAAGASD-26DEC30-3.3400 | Above 3.3400 | NO | 80¢ | 5% | 14% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXHIGHTDC-26DEC29-B47.5 | 47° to 48° | YES | 7¢ | 30% | 18% | $0 | center 48.91, market mean 50.07, lead 0d |
| +11¢ | KXHIGHTATL-26DEC29-B47.5 | 47° to 48° | NO | 43¢ | 34% | 46% | $0 | center 47.62, market mean 47.89, lead 0d |
| +10¢ | KXAAAGASD-26DEC30-3.3250 | Above 3.3250 | NO | 3¢ | 53% | 86% | $0 |  |
| +10¢ | KXHIGHPHIL-26DEC29-B48.5 | 48° to 49° | NO | 40¢ | 39% | 50% | $0 | center 48.43, market mean 48.16, lead 0d |
| +10¢ | KXAAAGASM-26DEC31-3.33 | Above 3.33 | NO | 17¢ | 35% | 73% | $0 |  |
| +10¢ | KXHIGHNY-26DEC29-B48.5 | 48° to 49° | YES | 4¢ | 24% | 14% | $0 | center 46.56, market mean 45.72, lead 0d |
| +10¢ | KXHIGHTMIN-26DEC29-B34.5 | 34° to 35° | NO | 14¢ | 42% | 76% | $0 | center 34.98, market mean 34.73, lead 0d |
| +10¢ | KXHIGHLAX-26DEC29-B62.5 | 62° to 63° | NO | 31¢ | 28% | 59% | $0 | center 64.18, market mean 63.09, lead 0d |
| +9¢ | KXHIGHTSATX-26DEC29-B59.5 | 59° to 60° | NO | 38¢ | 41% | 53% | $0 | center 60.12, market mean 60.02, lead 0d |
| +9¢ | KXHIGHTSFO-26DEC29-B58.5 | 58° to 59° | NO | 45¢ | 35% | 46% | $0 | center 57.62, market mean 58.22, lead 0d |
| +9¢ | KXHIGHLAX-26DEC29-B66.5 | 66° to 67° | YES | 2¢ | 21% | 11% | $0 | center 64.18, market mean 63.09, lead 0d |
| +9¢ | KXAAAGASM-26DEC31-3.32 | Above 3.32 | NO | 5¢ | 58% | 86% | $0 |  |
| +9¢ | KXHIGHTLV-26DEC29-B59.5 | 59° to 60° | NO | 43¢ | 19% | 48% | $0 | center 59.94, market mean 59.31, lead 0d |
| +9¢ | KXHIGHTMIN-26DEC29-B36.5 | 36° to 37° | YES | 13¢ | 33% | 22% | $0 | center 34.98, market mean 34.73, lead 0d |
| +9¢ | KXHIGHTDC-26DEC29-B49.5 | 49° to 50° | NO | 43¢ | 38% | 48% | $0 | center 48.91, market mean 50.07, lead 0d |
| +8¢ | KXHIGHTOKC-26DEC29-B55.5 | 55° to 56° | NO | 32¢ | 33% | 60% | $0 | center 56.42, market mean 55.99, lead 0d |
| +8¢ | KXHIGHNY-26DEC29-T46 | 45° or below | NO | 54¢ | 30% | 38% | $0 | center 46.56, market mean 45.72, lead 0d |
| +8¢ | KXAAAGASW-27JAN04-3.3000 | Above 3.3000 | NO | 4¢ | 64% | 88% | $0 |  |
| +7¢ | KXHIGHTPHX-26DEC29-B65.5 | 65° to 66° | YES | 3¢ | 18% | 10% | $0 | center 68.05, market mean 68.09, lead 0d |
| +7¢ | KXAAAGASW-27JAN04-3.3200 | Above 3.3200 | NO | 18¢ | 49% | 75% | $0 |  |
| +7¢ | KXHIGHTATL-26DEC29-T47 | 46° or below | YES | 15¢ | 30% | 22% | $0 | center 47.62, market mean 47.89, lead 0d |
| +7¢ | KXHIGHTDC-26DEC29-B51.5 | 51° to 52° | NO | 68¢ | 18% | 25% | $0 | center 48.91, market mean 50.07, lead 0d |
| +7¢ | KXAAAGASD-26DEC30-3.3350 | Above 3.3350 | NO | 43¢ | 15% | 50% | $0 |  |
| +7¢ | KXHIGHPHIL-26DEC29-B50.5 | 50° to 51° | YES | 10¢ | 24% | 17% | $0 | center 48.43, market mean 48.16, lead 0d |
| +6¢ | KXHIGHTHOU-26DEC29-B61.5 | 61° to 62° | NO | 34¢ | 39% | 60% | $0 | center 61.55, market mean 61.17, lead 0d |
| +6¢ | KXHIGHTSATX-26DEC29-T59 | 58° or below | YES | 9¢ | 22% | 15% | $0 | center 60.12, market mean 60.02, lead 0d |
| +6¢ | KXHIGHTNOLA-26DEC29-B58.5 | 58° to 59° | YES | 6¢ | 33% | 12% | $0 | center 59.73, market mean 61.35, lead 0d |
| +6¢ | KXHIGHTDAL-26DEC29-B57.5 | 57° to 58° | NO | 40¢ | 35% | 54% | $0 | center 58.34, market mean 58.05, lead 0d |
| +6¢ | KXHIGHTSFO-26DEC29-T56 | 55° or below | YES | 2¢ | 14% | 8% | $0 | center 57.62, market mean 58.22, lead 0d |
| +6¢ | KXAAAGASW-27JAN04-3.3400 | Above 3.3400 | NO | 39¢ | 34% | 55% | $0 |  |
| +6¢ | KXHIGHTSEA-26DEC29-B47.5 | 47° to 48° | YES | 2¢ | 14% | 8% | $0 | center 50.53, market mean 50.81, lead 0d |
| +6¢ | KXHIGHTPHX-26DEC29-B67.5 | 67° to 68° | NO | 35¢ | 36% | 59% | $0 | center 68.05, market mean 68.09, lead 0d |
| +6¢ | KXHIGHTNOLA-26DEC29-B62.5 | 62° to 63° | NO | 54¢ | 16% | 40% | $0 | center 59.73, market mean 61.35, lead 0d |
| +6¢ | KXHIGHCHI-26DEC29-B42.5 | 42° to 43° | NO | 35¢ | 38% | 59% | $0 | center 42.59, market mean 42.73, lead 0d |
| +6¢ | KXHIGHAUS-26DEC29-B58.5 | 58° to 59° | NO | 50¢ | 35% | 44% | $0 | center 59.72, market mean 59.55, lead 0d |
| +6¢ | KXAAAGASD-26DEC30-3.3300 | Above 3.3300 | NO | 27¢ | 32% | 68% | $0 |  |
| +5¢ | KXHIGHTHOU-26DEC29-B63.5 | 63° to 64° | YES | 8¢ | 19% | 13% | $0 | center 61.55, market mean 61.17, lead 0d |
| +5¢ | KXHIGHAUS-26DEC29-T58 | 57° or below | YES | 2¢ | 13% | 7% | $0 | center 59.72, market mean 59.55, lead 0d |
| +5¢ | KXHIGHLAX-26DEC29-B64.5 | 64° to 65° | YES | 26¢ | 38% | 31% | $0 | center 64.18, market mean 63.09, lead 0d |
| +5¢ | KXHIGHDEN-26DEC29-B48.5 | 48° to 49° | YES | 3¢ | 13% | 8% | $0 | center 45.45, market mean 44.53, lead 0d |
