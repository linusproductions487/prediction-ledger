# Model vs. market

Scanned 2026-12-25 13:37 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXAAAGASM-26DEC31-3.36 | Above 3.36 | YES | 15¢ | 37% | 24% | $100 |  |
| +9¢ | KXAAAGASM-26DEC31-3.38 | Above 3.38 | YES | 5¢ | 24% | 14% | $100 |  |
| +9¢ | KXAAAGASW-26DEC28-3.3300 | Above 3.3300 | NO | 13¢ | 69% | 78% | $100 |  |
| +8¢ | KXAAAGASM-26DEC31-3.34 | Above 3.34 | YES | 34¢ | 51% | 42% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 2¢ | 14% | 8% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +18¢ | KXHIGHMIA-26DEC25-T67 | 66° or below | NO | 5¢ | 20% | 77% | $0 | center 69.25, market mean 65.74, lead 0d |
| +13¢ | KXHIGHNY-26DEC25-B55.5 | 55° to 56° | NO | 31¢ | 16% | 56% | $0 | center 57.58, market mean 54.95, lead 0d |
| +12¢ | KXHIGHTNOLA-26DEC25-B53.5 | 53° to 54° | NO | 40¢ | 36% | 48% | $0 | center 52.82, market mean 52.82, lead 0d |
| +11¢ | KXHIGHAUS-26DEC25-T61 | 60° or below | YES | 2¢ | 24% | 13% | $0 | center 61.81, market mean 63.03, lead 0d |
| +10¢ | KXHIGHTATL-26DEC25-B42.5 | 42° to 43° | YES | 2¢ | 23% | 12% | $0 | center 44.59, market mean 45.56, lead 0d |
| +10¢ | KXHIGHCHI-26DEC25-B37.5 | 37° to 38° | NO | 45¢ | 35% | 45% | $0 | center 36.8, market mean 36.7, lead 0d |
| +9¢ | KXHIGHTPHX-26DEC25-B66.5 | 66° to 67° | YES | 3¢ | 22% | 12% | $0 | center 64.1, market mean 63.55, lead 0d |
| +9¢ | KXHIGHTSFO-26DEC25-B59.5 | 59° to 60° | NO | 44¢ | 37% | 47% | $0 | center 58.82, market mean 59.63, lead 0d |
| +9¢ | KXHIGHAUS-26DEC25-B63.5 | 63° to 64° | NO | 33¢ | 29% | 58% | $0 | center 61.81, market mean 63.03, lead 0d |
| +9¢ | KXHIGHTHOU-26DEC25-B61.5 | 61° to 62° | NO | 28¢ | 34% | 63% | $0 | center 60.58, market mean 61.05, lead 0d |
| +9¢ | KXHIGHTLV-26DEC25-T50 | 49° or below | YES | 2¢ | 21% | 11% | $0 | center 52.26, market mean 51.93, lead 0d |
| +9¢ | KXHIGHTPHX-26DEC25-B64.5 | 64° to 65° | NO | 54¢ | 28% | 37% | $0 | center 64.1, market mean 63.55, lead 0d |
| +9¢ | KXHIGHTOKC-26DEC25-B53.5 | 53° to 54° | YES | 8¢ | 26% | 17% | $0 | center 55.12, market mean 56.15, lead 0d |
| +8¢ | KXAAAGASW-26DEC28-3.3500 | Above 3.3500 | YES | 6¢ | 41% | 14% | $0 |  |
| +8¢ | KXHIGHTDAL-26DEC25-B59.5 | 59° to 60° | YES | 12¢ | 29% | 20% | $0 | center 60.98, market mean 61.61, lead 0d |
| +8¢ | KXHIGHTSATX-26DEC25-B61.5 | 61° to 62° | NO | 32¢ | 34% | 60% | $0 | center 60.91, market mean 62.05, lead 0d |
| +8¢ | KXHIGHDEN-26DEC25-T50 | 49° or below | YES | 3¢ | 19% | 11% | $0 | center 51.43, market mean 52.34, lead 0d |
| +8¢ | KXHIGHTSEA-26DEC25-B49.5 | 49° to 50° | NO | 32¢ | 36% | 60% | $0 | center 48.73, market mean 49.24, lead 0d |
| +8¢ | KXHIGHTMIN-26DEC25-T31 | 30° or below | YES | 3¢ | 35% | 11% | $0 | center 31.76, market mean 33.73, lead 0d |
| +8¢ | KXHIGHTLV-26DEC25-B52.5 | 52° to 53° | NO | 46¢ | 23% | 47% | $0 | center 52.26, market mean 51.93, lead 0d |
| +7¢ | KXHIGHMIA-26DEC25-B67.5 | 67° to 68° | YES | 6¢ | 21% | 13% | $0 | center 69.25, market mean 65.74, lead 0d |
| +7¢ | KXHIGHTDAL-26DEC25-B61.5 | 61° to 62° | NO | 31¢ | 38% | 62% | $0 | center 60.98, market mean 61.61, lead 0d |
| +7¢ | KXHIGHTPHX-26DEC25-T62 | 61° or below | YES | 2¢ | 17% | 9% | $0 | center 64.1, market mean 63.55, lead 0d |
| +7¢ | KXHIGHTOKC-26DEC25-B57.5 | 57° to 58° | NO | 64¢ | 20% | 29% | $0 | center 55.12, market mean 56.15, lead 0d |
| +7¢ | KXHIGHTSATX-26DEC25-B59.5 | 59° to 60° | YES | 4¢ | 34% | 11% | $0 | center 60.91, market mean 62.05, lead 0d |
| +7¢ | KXHIGHNY-26DEC25-B57.5 | 57° to 58° | YES | 2¢ | 17% | 9% | $0 | center 57.58, market mean 54.95, lead 0d |
| +7¢ | KXHIGHNY-26DEC25-B53.5 | 53° to 54° | NO | 73¢ | 13% | 20% | $0 | center 57.58, market mean 54.95, lead 0d |
| +7¢ | KXHIGHTLV-26DEC25-B50.5 | 50° to 51° | NO | 63¢ | 23% | 30% | $0 | center 52.26, market mean 51.93, lead 0d |
| +7¢ | KXHIGHTNOLA-26DEC25-B55.5 | 55° to 56° | YES | 2¢ | 16% | 9% | $0 | center 52.82, market mean 52.82, lead 0d |
| +7¢ | KXHIGHTSATX-26DEC25-B63.5 | 63° to 64° | NO | 70¢ | 16% | 23% | $0 | center 60.91, market mean 62.05, lead 0d |
| +6¢ | KXHIGHTPHX-26DEC25-B62.5 | 62° to 63° | NO | 50¢ | 23% | 44% | $0 | center 64.1, market mean 63.55, lead 0d |
| +6¢ | KXHIGHCHI-26DEC25-B39.5 | 39° to 40° | YES | 3¢ | 16% | 9% | $0 | center 36.8, market mean 36.7, lead 0d |
| +6¢ | KXHIGHTATL-26DEC25-B46.5 | 46° to 47° | NO | 48¢ | 25% | 46% | $0 | center 44.59, market mean 45.56, lead 0d |
| +6¢ | KXHIGHTOKC-26DEC25-B55.5 | 55° to 56° | NO | 45¢ | 30% | 49% | $0 | center 55.12, market mean 56.15, lead 0d |
| +6¢ | KXHIGHTHOU-26DEC25-B63.5 | 63° to 64° | YES | 2¢ | 14% | 8% | $0 | center 60.58, market mean 61.05, lead 0d |
| +6¢ | KXHIGHDEN-26DEC25-B52.5 | 52° to 53° | NO | 58¢ | 31% | 37% | $0 | center 51.43, market mean 52.34, lead 0d |
| +5¢ | KXHIGHTMIN-26DEC25-B35.5 | 35° to 36° | NO | 75¢ | 13% | 20% | $0 | center 31.76, market mean 33.73, lead 0d |
| +5¢ | KXHIGHTSFO-26DEC25-B57.5 | 57° to 58° | YES | 21¢ | 32% | 26% | $0 | center 58.82, market mean 59.63, lead 0d |
