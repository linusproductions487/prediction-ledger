# Model vs. market

Scanned 2026-12-25 05:52 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXAAAGASM-26DEC31-3.36 | Above 3.36 | YES | 18¢ | 41% | 29% | $100 |  |
| +11¢ | KXAAAGASM-26DEC31-3.38 | Above 3.38 | YES | 7¢ | 30% | 18% | $100 |  |
| +11¢ | KXAAAGASW-26DEC28-3.3400 | Above 3.3400 | YES | 36¢ | 58% | 47% | $100 |  |
| +10¢ | KXAAAGASW-26DEC28-3.3200 | Above 3.3200 | NO | 2¢ | 76% | 87% | $100 |  |
| +9¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 2¢ | 20% | 11% | $100 |  |
| +8¢ | KXAAAGASM-26DEC31-3.34 | Above 3.34 | YES | 37¢ | 54% | 45% | $100 |  |
| +6¢ | KXHIGHTPHX-26DEC25-B64.5 | 64° to 65° | NO | 54¢ | 28% | 40% | $100 | center 63.75, market mean 63.66, lead 1d |
| +6¢ | KXHIGHTLV-26DEC25-B52.5 | 52° to 53° | NO | 60¢ | 23% | 34% | $100 | center 53.16, market mean 51.77, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC25-B59.5 | 59° to 60° | NO | 49¢ | 33% | 45% | $100 | center 58.72, market mean 59.38, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +15¢ | KXHIGHNY-26DEC25-B55.5 | 55° to 56° | NO | 21¢ | 13% | 64% | $0 | center 56.02, market mean 55.2, lead 0d |
| +14¢ | KXHIGHPHIL-26DEC25-B47.5 | 47° to 48° | NO | 19¢ | 19% | 67% | $0 | center 48.25, market mean 47.84, lead 0d |
| +14¢ | KXHIGHMIA-26DEC25-T67 | 66° or below | NO | 6¢ | 35% | 80% | $0 | center 68.07, market mean 65.68, lead 0d |
| +11¢ | KXHIGHTATL-26DEC25-B42.5 | 42° to 43° | YES | 3¢ | 26% | 14% | $0 | center 44.42, market mean 45.65, lead 0d |
| +10¢ | KXHIGHAUS-26DEC25-B63.5 | 63° to 64° | NO | 34¢ | 25% | 56% | $0 | center 61.7, market mean 63.11, lead 1d |
| +10¢ | KXHIGHMIA-26DEC25-B67.5 | 67° to 68° | YES | 3¢ | 24% | 13% | $0 | center 68.07, market mean 65.68, lead 0d |
| +10¢ | KXAAAGASW-26DEC28-3.3500 | Above 3.3500 | YES | 7¢ | 47% | 17% | $0 |  |
| +9¢ | KXHIGHTDAL-26DEC25-B61.5 | 61° to 62° | NO | 31¢ | 32% | 60% | $0 | center 61.03, market mean 61.63, lead 1d |
| +7¢ | KXHIGHTHOU-26DEC25-B61.5 | 61° to 62° | NO | 37¢ | 32% | 56% | $0 | center 60.94, market mean 60.98, lead 1d |
| +7¢ | KXHIGHDEN-26DEC25-T50 | 49° or below | YES | 3¢ | 33% | 10% | $0 | center 50.58, market mean 52.7, lead 1d |
| +7¢ | KXHIGHAUS-26DEC25-T61 | 60° or below | YES | 2¢ | 31% | 9% | $0 | center 61.7, market mean 63.11, lead 1d |
| +7¢ | KXHIGHTSATX-26DEC25-B59.5 | 59° to 60° | YES | 2¢ | 31% | 9% | $0 | center 60.68, market mean 62.39, lead 1d |
| +7¢ | KXHIGHTDC-26DEC25-B43.5 | 43° to 44° | NO | 46¢ | 36% | 47% | $0 | center 42.76, market mean 42.76, lead 0d |
| +7¢ | KXHIGHTATL-26DEC25-B46.5 | 46° to 47° | NO | 45¢ | 22% | 48% | $0 | center 44.42, market mean 45.65, lead 0d |
| +7¢ | KXHIGHTNOLA-26DEC25-B53.5 | 53° to 54° | NO | 38¢ | 31% | 55% | $0 | center 52.65, market mean 52.91, lead 1d |
| +6¢ | KXHIGHTBOS-26DEC25-B63.5 | 63° to 64° | NO | 70¢ | 16% | 24% | $0 | center 62.51, market mean 62.12, lead 0d |
| +6¢ | KXHIGHTDC-26DEC25-B45.5 | 45° to 46° | YES | 3¢ | 16% | 9% | $0 | center 42.76, market mean 42.76, lead 0d |
| +6¢ | KXHIGHTSEA-26DEC25-B49.5 | 49° to 50° | NO | 39¢ | 30% | 55% | $0 | center 48.68, market mean 49.24, lead 1d |
| +6¢ | KXHIGHTLV-26DEC25-B50.5 | 50° to 51° | NO | 56¢ | 19% | 38% | $0 | center 53.16, market mean 51.77, lead 1d |
| +5¢ | KXHIGHNY-26DEC25-B57.5 | 57° to 58° | YES | 2¢ | 13% | 7% | $0 | center 56.02, market mean 55.2, lead 0d |
| +5¢ | KXHIGHTOKC-26DEC25-B55.5 | 55° to 56° | NO | 58¢ | 27% | 37% | $100 | center 56.38, market mean 56.36, lead 1d |
| +4¢ | KXHIGHTPHX-26DEC25-B62.5 | 62° to 63° | NO | 61¢ | 26% | 35% | $100 | center 63.75, market mean 63.66, lead 1d |
| +2¢ | KXHIGHDEN-26DEC25-B54.5 | 54° to 55° | NO | 78¢ | 9% | 20% | $100 | center 50.58, market mean 52.7, lead 1d |
| +2¢ | KXHIGHTPHX-26DEC25-T62 | 61° or below | YES | 9¢ | 20% | 11% | $100 | center 63.75, market mean 63.66, lead 1d |
| +2¢ | KXHIGHTDAL-26DEC25-B59.5 | 59° to 60° | YES | 17¢ | 27% | 19% | $100 | center 61.03, market mean 61.63, lead 1d |
| +1¢ | KXHIGHCHI-26DEC25-B37.5 | 37° to 38° | NO | 61¢ | 29% | 38% | $100 | center 36.14, market mean 36.89, lead 1d |
| +1¢ | KXHIGHTSFO-26DEC25-T57 | 56° or below | YES | 8¢ | 16% | 9% | $100 | center 58.72, market mean 59.38, lead 1d |
| +0¢ | KXHIGHDEN-26DEC25-B52.5 | 52° to 53° | NO | 67¢ | 23% | 33% | $100 | center 50.58, market mean 52.7, lead 1d |
| -0¢ | KXAAAGASW-26DEC28-3.3300 | Above 3.3300 | NO | 25¢ | 68% | 75% | $100 |  |
| -1¢ | KXHIGHTLV-26DEC25-T50 | 49° or below | YES | 9¢ | 15% | 8% | $100 | center 53.16, market mean 51.77, lead 1d |
| -1¢ | KXHIGHTLV-26DEC25-B54.5 | 54° to 55° | YES | 14¢ | 19% | 13% | $100 | center 53.16, market mean 51.77, lead 1d |
| -2¢ | KXHIGHTHOU-26DEC25-B63.5 | 63° to 64° | YES | 13¢ | 18% | 11% | $100 | center 60.94, market mean 60.98, lead 1d |
| -2¢ | KXHIGHTSEA-26DEC25-B45.5 | 45° to 46° | YES | 10¢ | 14% | 8% | $100 | center 48.68, market mean 49.24, lead 1d |
| -2¢ | KXHIGHTOKC-26DEC25-B53.5 | 53° to 54° | YES | 13¢ | 17% | 11% | $100 | center 56.38, market mean 56.36, lead 1d |
| -3¢ | KXHIGHTOKC-26DEC25-B59.5 | 59° to 60° | YES | 11¢ | 15% | 8% | $100 | center 56.38, market mean 56.36, lead 1d |
| -3¢ | KXHIGHTMIN-26DEC25-T31 | 30° or below | YES | 14¢ | 18% | 11% | $100 | center 33.39, market mean 34.25, lead 1d |
| -3¢ | KXHIGHCHI-26DEC25-T35 | 34° or below | YES | 15¢ | 22% | 12% | $100 | center 36.14, market mean 36.89, lead 1d |
| -3¢ | KXHIGHTDAL-26DEC25-T59 | 58° or below | YES | 11¢ | 14% | 8% | $100 | center 61.03, market mean 61.63, lead 1d |
| -4¢ | KXHIGHTPHX-26DEC25-B66.5 | 66° to 67° | YES | 14¢ | 19% | 11% | $100 | center 63.75, market mean 63.66, lead 1d |
| -5¢ | KXHIGHTNOLA-26DEC25-B55.5 | 55° to 56° | YES | 13¢ | 15% | 8% | $100 | center 52.65, market mean 52.91, lead 1d |
