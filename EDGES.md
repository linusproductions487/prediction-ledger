# Model vs. market

Scanned 2026-12-23 21:38 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +8¢ | KXHIGHTMIN-26DEC24-B17.5 | 17° to 18° | NO | 46¢ | 33% | 46% | $100 | center 18.4, market mean 17.23, lead 1d |
| +8¢ | KXHIGHAUS-26DEC24-B54.5 | 54° to 55° | NO | 66¢ | 15% | 26% | $100 | center 57.25, market mean 55.64, lead 1d |
| +7¢ | KXHIGHTSEA-26DEC24-B46.5 | 46° to 47° | NO | 52¢ | 31% | 41% | $100 | center 46.95, market mean 47.05, lead 1d |
| +6¢ | KXHIGHTDC-26DEC24-B68.5 | 68° to 69° | NO | 51¢ | 31% | 43% | $100 | center 69.58, market mean 68.47, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC24-B58.5 | 58° to 59° | NO | 49¢ | 35% | 45% | $100 | center 58.35, market mean 57.98, lead 1d |
| +6¢ | KXHIGHLAX-26DEC24-T64 | 63° or below | YES | 9¢ | 27% | 15% | $100 | center 65.15, market mean 65.41, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +15¢ | KXAAAGASD-26DEC24-3.3550 | Above 3.3550 | YES | 13¢ | 75% | 28% | $0 |  |
| +14¢ | KXHIGHPHIL-26DEC23-B65.5 | 65° to 66° | NO | 7¢ | 30% | 78% | $0 | center 67.12, market mean 65.63, lead 0d |
| +14¢ | KXHIGHLAX-26DEC23-B62.5 | 62° to 63° | NO | 3¢ | 40% | 83% | $0 | center 62.8, market mean 62.6, lead 0d |
| +13¢ | KXHIGHTLV-26DEC23-B46.5 | 46° to 47° | NO | 9¢ | 36% | 78% | $0 | center 47.28, market mean 46.69, lead 0d |
| +13¢ | KXAAAGASD-26DEC24-3.3600 | Above 3.3600 | YES | 3¢ | 56% | 16% | $0 |  |
| +12¢ | KXHIGHTDC-26DEC23-B65.5 | 65° to 66° | NO | 6¢ | 40% | 82% | $0 | center 66.68, market mean 65.61, lead 0d |
| +11¢ | KXAAAGASW-26DEC28-3.3600 | Above 3.3600 | YES | 9¢ | 55% | 20% | $0 |  |
| +11¢ | KXHIGHDEN-26DEC23-B24.5 | 24° to 25° | NO | 2¢ | 53% | 87% | $0 | center 24.9, market mean 24.6, lead 0d |
| +11¢ | KXHIGHTSEA-26DEC23-B44.5 | 44° to 45° | NO | 13¢ | 41% | 76% | $0 | center 43.7, market mean 44.7, lead 0d |
| +10¢ | KXAAAGASW-26DEC28-3.3500 | Above 3.3500 | YES | 20¢ | 63% | 30% | $0 |  |
| +10¢ | KXAAAGASW-26DEC28-3.3700 | Above 3.3700 | YES | 5¢ | 46% | 15% | $0 |  |
| +10¢ | KXHIGHCHI-26DEC23-B58.5 | 58° to 59° | NO | 2¢ | 57% | 88% | $0 | center 57.9, market mean 58.53, lead 0d |
| +9¢ | KXHIGHTDC-26DEC23-B67.5 | 67° to 68° | YES | 6¢ | 47% | 15% | $0 | center 66.68, market mean 65.61, lead 0d |
| +9¢ | KXHIGHTPHX-26DEC23-B54.5 | 54° to 55° | NO | 10¢ | 45% | 81% | $0 | center 54.61, market mean 54.68, lead 0d |
| +9¢ | KXHIGHTATL-26DEC23-B65.5 | 65° to 66° | NO | 17¢ | 35% | 74% | $0 | center 67.0, market mean 65.86, lead 0d |
| +9¢ | KXHIGHTPHX-26DEC24-B55.5 | 55° to 56° | NO | 36¢ | 27% | 55% | $0 | center 57.16, market mean 56.32, lead 1d |
| +8¢ | KXAAAGASW-26DEC28-3.3800 | Above 3.3800 | YES | 3¢ | 38% | 11% | $0 |  |
| +8¢ | KXHIGHTOKC-26DEC24-B42.5 | 42° to 43° | NO | 34¢ | 34% | 58% | $0 | center 43.02, market mean 42.21, lead 1d |
| +7¢ | KXHIGHMIA-26DEC24-B85.5 | 85° to 86° | NO | 30¢ | 37% | 63% | $0 | center 85.81, market mean 85.74, lead 1d |
| +7¢ | KXHIGHTPHX-26DEC23-B56.5 | 56° to 57° | YES | 9¢ | 27% | 16% | $0 | center 54.61, market mean 54.68, lead 0d |
| +7¢ | KXAAAGASW-26DEC28-3.3400 | Above 3.3400 | YES | 41¢ | 71% | 48% | $0 |  |
| +7¢ | KXHIGHLAX-26DEC24-B64.5 | 64° to 65° | NO | 44¢ | 27% | 49% | $0 | center 65.15, market mean 65.41, lead 1d |
| +7¢ | KXHIGHTBOS-26DEC23-B53.5 | 53° to 54° | YES | 27¢ | 45% | 34% | $0 | center 52.86, market mean 51.51, lead 0d |
| +7¢ | KXHIGHTHOU-26DEC24-B49.5 | 49° to 50° | YES | 2¢ | 30% | 9% | $0 | center 51.54, market mean 52.25, lead 1d |
| +6¢ | KXHIGHCHI-26DEC24-T30 | 29° or below | NO | 24¢ | 49% | 70% | $0 | center 29.66, market mean 29.12, lead 1d |
| +6¢ | KXHIGHTATL-26DEC24-T63 | 62° or below | YES | 13¢ | 45% | 20% | $0 | center 63.3, market mean 64.4, lead 1d |
| +6¢ | KXHIGHTLV-26DEC24-B46.5 | 46° to 47° | NO | 46¢ | 22% | 48% | $0 | center 48.28, market mean 46.46, lead 1d |
| +6¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 6¢ | 33% | 12% | $0 |  |
| +6¢ | KXHIGHTSFO-26DEC23-B52.5 | 52° to 53° | YES | 20¢ | 35% | 26% | $0 | center 52.75, market mean 54.31, lead 0d |
| +6¢ | KXHIGHAUS-26DEC24-B58.5 | 58° to 59° | YES | 7¢ | 33% | 13% | $0 | center 57.25, market mean 55.64, lead 1d |
| +6¢ | KXHIGHTHOU-26DEC24-B51.5 | 51° to 52° | NO | 37¢ | 34% | 57% | $0 | center 51.54, market mean 52.25, lead 1d |
| +6¢ | KXHIGHTNOLA-26DEC24-B50.5 | 50° to 51° | NO | 43¢ | 31% | 51% | $0 | center 49.74, market mean 50.39, lead 1d |
| +6¢ | KXHIGHNY-26DEC23-B62.5 | 62° to 63° | NO | 9¢ | 62% | 85% | $0 | center 62.1, market mean 62.57, lead 0d |
| +6¢ | KXHIGHPHIL-26DEC23-B67.5 | 67° to 68° | YES | 7¢ | 35% | 13% | $0 | center 67.12, market mean 65.63, lead 0d |
| +6¢ | KXHIGHTATL-26DEC24-B65.5 | 65° to 66° | NO | 59¢ | 12% | 35% | $0 | center 63.3, market mean 64.4, lead 1d |
| +6¢ | KXHIGHTDAL-26DEC24-T47 | 46° or below | NO | 56¢ | 16% | 38% | $0 | center 48.82, market mean 46.8, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC23-B54.5 | 54° to 55° | NO | 34¢ | 49% | 60% | $0 | center 52.75, market mean 54.31, lead 0d |
| +6¢ | KXHIGHTBOS-26DEC23-B55.5 | 55° to 56° | YES | 2¢ | 14% | 8% | $0 | center 52.86, market mean 51.51, lead 0d |
| +6¢ | KXHIGHTLV-26DEC23-B48.5 | 48° to 49° | YES | 7¢ | 33% | 12% | $0 | center 47.28, market mean 46.69, lead 0d |
| +5¢ | KXHIGHTDAL-26DEC24-B49.5 | 49° to 50° | YES | 7¢ | 31% | 12% | $0 | center 48.82, market mean 46.8, lead 1d |
