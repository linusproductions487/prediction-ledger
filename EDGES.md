# Model vs. market

Scanned 2026-12-23 22:51 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +9¢ | KXAAAGASW-26DEC28-3.3300 | Above 3.3300 | YES | 58¢ | 77% | 67% | $100 |  |
| +8¢ | KXHIGHTMIN-26DEC24-B17.5 | 17° to 18° | NO | 47¢ | 34% | 45% | $100 | center 18.4, market mean 17.19, lead 1d |
| +6¢ | KXHIGHCHI-26DEC24-T30 | 29° or below | NO | 32¢ | 49% | 62% | $100 | center 29.66, market mean 29.17, lead 1d |
| +6¢ | KXHIGHAUS-26DEC24-B54.5 | 54° to 55° | NO | 66¢ | 18% | 28% | $100 | center 57.0, market mean 55.51, lead 1d |
| +6¢ | KXHIGHTSEA-26DEC24-B46.5 | 46° to 47° | NO | 53¢ | 32% | 41% | $100 | center 46.65, market mean 47.05, lead 1d |
| +5¢ | KXHIGHLAX-26DEC24-T64 | 63° or below | YES | 10¢ | 27% | 15% | $100 | center 65.15, market mean 65.27, lead 1d |
| +5¢ | KXHIGHTOKC-26DEC24-B44.5 | 44° to 45° | YES | 12¢ | 28% | 17% | $100 | center 43.02, market mean 42.1, lead 1d |
| +5¢ | KXHIGHTSFO-26DEC24-B58.5 | 58° to 59° | NO | 52¢ | 35% | 43% | $100 | center 58.35, market mean 57.95, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +15¢ | KXAAAGASD-26DEC24-3.3550 | Above 3.3550 | YES | 13¢ | 75% | 28% | $0 |  |
| +15¢ | KXHIGHPHIL-26DEC23-B65.5 | 65° to 66° | NO | 4¢ | 31% | 81% | $0 | center 67.12, market mean 65.55, lead 0d |
| +14¢ | KXHIGHTATL-26DEC23-B65.5 | 65° to 66° | NO | 5¢ | 34% | 81% | $0 | center 67.0, market mean 65.62, lead 0d |
| +14¢ | KXHIGHTLV-26DEC23-B46.5 | 46° to 47° | NO | 3¢ | 41% | 83% | $0 | center 47.23, market mean 46.63, lead 0d |
| +12¢ | KXHIGHTDC-26DEC23-B67.5 | 67° to 68° | YES | 4¢ | 53% | 16% | $0 | center 66.68, market mean 65.59, lead 0d |
| +12¢ | KXAAAGASW-26DEC28-3.3600 | Above 3.3600 | YES | 6¢ | 55% | 18% | $0 |  |
| +12¢ | KXAAAGASW-26DEC28-3.3500 | Above 3.3500 | YES | 14¢ | 63% | 25% | $0 |  |
| +11¢ | KXHIGHTPHX-26DEC23-B56.5 | 56° to 57° | YES | 4¢ | 27% | 15% | $0 | center 54.46, market mean 54.65, lead 0d |
| +11¢ | KXHIGHTPHX-26DEC23-B54.5 | 54° to 55° | NO | 3¢ | 52% | 86% | $0 | center 54.46, market mean 54.65, lead 0d |
| +10¢ | KXHIGHPHIL-26DEC23-B67.5 | 67° to 68° | YES | 2¢ | 45% | 12% | $0 | center 67.12, market mean 65.55, lead 0d |
| +10¢ | KXHIGHTATL-26DEC23-B67.5 | 67° to 68° | YES | 3¢ | 48% | 14% | $0 | center 67.0, market mean 65.62, lead 0d |
| +10¢ | KXAAAGASW-26DEC28-3.3700 | Above 3.3700 | YES | 3¢ | 46% | 13% | $0 |  |
| +10¢ | KXHIGHNY-26DEC23-B62.5 | 62° to 63° | NO | 7¢ | 71% | 83% | $0 | center 62.1, market mean 62.54, lead 0d |
| +10¢ | KXHIGHTDC-26DEC23-B65.5 | 65° to 66° | NO | 9¢ | 42% | 81% | $0 | center 66.68, market mean 65.59, lead 0d |
| +9¢ | KXHIGHTPHX-26DEC24-B55.5 | 55° to 56° | NO | 35¢ | 26% | 56% | $0 | center 57.16, market mean 56.28, lead 1d |
| +9¢ | KXAAAGASW-26DEC28-3.3400 | Above 3.3400 | YES | 32¢ | 71% | 41% | $0 |  |
| +9¢ | KXHIGHTLV-26DEC24-B46.5 | 46° to 47° | NO | 36¢ | 23% | 55% | $0 | center 48.28, market mean 46.43, lead 1d |
| +8¢ | KXHIGHMIA-26DEC24-B85.5 | 85° to 86° | NO | 29¢ | 38% | 63% | $0 | center 85.81, market mean 85.89, lead 1d |
| +8¢ | KXHIGHTLV-26DEC23-B48.5 | 48° to 49° | YES | 3¢ | 36% | 11% | $0 | center 47.23, market mean 46.63, lead 0d |
| +8¢ | KXHIGHTHOU-26DEC24-B51.5 | 51° to 52° | NO | 35¢ | 32% | 57% | $0 | center 51.54, market mean 52.25, lead 1d |
| +8¢ | KXHIGHTOKC-26DEC24-B42.5 | 42° to 43° | NO | 34¢ | 34% | 58% | $0 | center 43.02, market mean 42.1, lead 1d |
| +7¢ | KXHIGHLAX-26DEC24-B64.5 | 64° to 65° | NO | 42¢ | 26% | 51% | $0 | center 65.15, market mean 65.27, lead 1d |
| +7¢ | KXHIGHTHOU-26DEC24-B49.5 | 49° to 50° | YES | 2¢ | 32% | 9% | $0 | center 51.54, market mean 52.25, lead 1d |
| +7¢ | KXHIGHTATL-26DEC24-T63 | 62° or below | YES | 13¢ | 47% | 20% | $0 | center 62.9, market mean 64.41, lead 1d |
| +7¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 4¢ | 33% | 11% | $0 |  |
| +7¢ | KXHIGHTSEA-26DEC23-B44.5 | 44° to 45° | NO | 16¢ | 45% | 77% | $0 | center 44.1, market mean 44.69, lead 0d |
| +7¢ | KXHIGHTDAL-26DEC24-T47 | 46° or below | NO | 50¢ | 18% | 43% | $0 | center 48.72, market mean 46.7, lead 1d |
| +6¢ | KXHIGHTDC-26DEC24-B68.5 | 68° to 69° | NO | 42¢ | 32% | 52% | $0 | center 69.58, market mean 68.39, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC23-B52.5 | 52° to 53° | NO | 32¢ | 31% | 62% | $0 | center 53.6, market mean 53.15, lead 0d |
| +6¢ | KXHIGHTSATX-26DEC24-B57.5 | 57° to 58° | NO | 42¢ | 33% | 52% | $0 | center 56.83, market mean 56.99, lead 1d |
| +6¢ | KXHIGHTDAL-26DEC24-B49.5 | 49° to 50° | YES | 6¢ | 31% | 12% | $0 | center 48.72, market mean 46.7, lead 1d |
| +6¢ | KXHIGHTATL-26DEC24-B65.5 | 65° to 66° | NO | 59¢ | 11% | 35% | $0 | center 62.9, market mean 64.41, lead 1d |
| +5¢ | KXHIGHTBOS-26DEC23-B53.5 | 53° to 54° | YES | 21¢ | 35% | 26% | $0 | center 52.26, market mean 51.52, lead 0d |
| +4¢ | KXHIGHNY-26DEC24-B62.5 | 62° to 63° | NO | 63¢ | 24% | 33% | $100 | center 64.5, market mean 63.82, lead 1d |
| +4¢ | KXHIGHTHOU-26DEC24-B53.5 | 53° to 54° | NO | 70¢ | 18% | 26% | $100 | center 51.54, market mean 52.25, lead 1d |
| +4¢ | KXHIGHAUS-26DEC24-B58.5 | 58° to 59° | YES | 13¢ | 29% | 17% | $100 | center 57.0, market mean 55.51, lead 1d |
| +4¢ | KXHIGHPHIL-26DEC24-B67.5 | 67° to 68° | NO | 51¢ | 35% | 45% | $100 | center 67.37, market mean 67.0, lead 1d |
| +4¢ | KXHIGHDEN-26DEC24-B44.5 | 44° to 45° | NO | 62¢ | 28% | 34% | $100 | center 42.95, market mean 43.51, lead 1d |
| +3¢ | KXHIGHMIA-26DEC24-B83.5 | 83° to 84° | YES | 9¢ | 21% | 12% | $100 | center 85.81, market mean 85.89, lead 1d |
| +3¢ | KXHIGHTMIN-26DEC24-B19.5 | 19° to 20° | YES | 18¢ | 31% | 21% | $100 | center 18.4, market mean 17.19, lead 1d |
