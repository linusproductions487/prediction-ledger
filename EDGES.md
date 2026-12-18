# Model vs. market

Scanned 2026-12-18 12:34 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +8¢ | KXAAAGASW-26DEC21-3.3500 | Above 3.3500 | YES | 21¢ | 39% | 29% | $100 |  |
| +7¢ | KXAAAGASM-26DEC31-3.20 | Above 3.20 | NO | 2¢ | 84% | 91% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXHIGHLAX-26DEC18-B77.5 | 77° to 78° | NO | 44¢ | 34% | 45% | $0 | center 77.16, market mean 77.37, lead 0d |
| +10¢ | KXHIGHTPHX-26DEC18-B71.5 | 71° to 72° | NO | 32¢ | 24% | 57% | $0 | center 71.23, market mean 71.84, lead 0d |
| +10¢ | KXHIGHAUS-26DEC18-T69 | 70° or above | YES | 4¢ | 24% | 14% | $0 | center 68.11, market mean 67.58, lead 0d |
| +10¢ | KXHIGHTOKC-26DEC18-B48.5 | 48° to 49° | YES | 3¢ | 23% | 13% | $0 | center 50.64, market mean 51.04, lead 0d |
| +9¢ | KXHIGHPHIL-26DEC18-B47.5 | 47° to 48° | NO | 44¢ | 37% | 47% | $0 | center 47.95, market mean 48.34, lead 0d |
| +9¢ | KXHIGHDEN-26DEC18-B50.5 | 50° to 51° | NO | 47¢ | 33% | 44% | $0 | center 49.91, market mean 50.44, lead 0d |
| +9¢ | KXHIGHMIA-26DEC18-B75.5 | 75° to 76° | NO | 45¢ | 36% | 46% | $0 | center 76.17, market mean 76.03, lead 0d |
| +9¢ | KXHIGHTSEA-26DEC18-B48.5 | 48° to 49° | NO | 43¢ | 36% | 48% | $0 | center 49.82, market mean 49.43, lead 0d |
| +9¢ | KXHIGHCHI-26DEC18-B34.5 | 34° to 35° | NO | 24¢ | 39% | 67% | $0 | center 35.24, market mean 34.95, lead 0d |
| +9¢ | KXHIGHTATL-26DEC18-B55.5 | 55° to 56° | NO | 55¢ | 27% | 36% | $0 | center 53.75, market mean 54.28, lead 0d |
| +9¢ | KXHIGHTMIN-26DEC18-B27.5 | 27° to 28° | NO | 43¢ | 39% | 48% | $0 | center 27.67, market mean 27.11, lead 0d |
| +8¢ | KXHIGHTHOU-26DEC18-B65.5 | 65° to 66° | NO | 55¢ | 27% | 37% | $0 | center 63.62, market mean 64.77, lead 0d |
| +8¢ | KXAAAGASW-26DEC21-3.3300 | Above 3.3300 | NO | 8¢ | 58% | 84% | $0 |  |
| +8¢ | KXHIGHTNOLA-26DEC18-B62.5 | 62° to 63° | NO | 52¢ | 15% | 40% | $0 | center 62.05, market mean 61.41, lead 0d |
| +8¢ | KXHIGHTBOS-26DEC18-B44.5 | 44° to 45° | NO | 29¢ | 38% | 63% | $0 | center 44.68, market mean 44.68, lead 0d |
| +8¢ | KXHIGHPHIL-26DEC18-B45.5 | 45° to 46° | YES | 3¢ | 19% | 11% | $0 | center 47.95, market mean 48.34, lead 0d |
| +8¢ | KXHIGHTDC-26DEC18-B47.5 | 47° to 48° | YES | 3¢ | 19% | 11% | $0 | center 49.98, market mean 50.31, lead 0d |
| +8¢ | KXHIGHPHIL-26DEC18-B49.5 | 49° to 50° | NO | 55¢ | 29% | 37% | $0 | center 47.95, market mean 48.34, lead 0d |
| +7¢ | KXHIGHTSEA-26DEC18-B52.5 | 52° to 53° | YES | 4¢ | 19% | 11% | $0 | center 49.82, market mean 49.43, lead 0d |
| +7¢ | KXHIGHTLV-26DEC18-B63.5 | 63° to 64° | NO | 38¢ | 30% | 55% | $0 | center 62.39, market mean 62.94, lead 0d |
| +7¢ | KXHIGHTOKC-26DEC18-B50.5 | 50° to 51° | NO | 32¢ | 38% | 61% | $0 | center 50.64, market mean 51.04, lead 0d |
| +7¢ | KXHIGHTDC-26DEC18-B49.5 | 49° to 50° | NO | 46¢ | 37% | 47% | $0 | center 49.98, market mean 50.31, lead 0d |
| +7¢ | KXHIGHTHOU-26DEC18-B61.5 | 61° to 62° | YES | 6¢ | 21% | 13% | $0 | center 63.62, market mean 64.77, lead 0d |
| +7¢ | KXHIGHNY-26DEC18-B46.5 | 46° to 47° | NO | 32¢ | 37% | 61% | $0 | center 47.0, market mean 46.82, lead 0d |
| +7¢ | KXHIGHTNOLA-26DEC18-T63 | 64° or above | YES | 3¢ | 31% | 10% | $0 | center 62.05, market mean 61.41, lead 0d |
| +6¢ | KXHIGHTPHX-26DEC18-B69.5 | 69° to 70° | YES | 8¢ | 21% | 14% | $0 | center 71.23, market mean 71.84, lead 0d |
| +6¢ | KXHIGHTDAL-26DEC18-B60.5 | 60° to 61° | NO | 34¢ | 37% | 60% | $0 | center 60.03, market mean 60.59, lead 0d |
| +6¢ | KXHIGHTSFO-26DEC18-B61.5 | 61° to 62° | NO | 63¢ | 23% | 31% | $0 | center 60.87, market mean 60.55, lead 0d |
| +6¢ | KXHIGHAUS-26DEC18-B68.5 | 68° to 69° | NO | 48¢ | 39% | 46% | $0 | center 68.11, market mean 67.58, lead 0d |
| +6¢ | KXHIGHAUS-26DEC18-B66.5 | 66° to 67° | NO | 60¢ | 27% | 34% | $0 | center 68.11, market mean 67.58, lead 0d |
| +6¢ | KXAAAGASW-26DEC21-3.3600 | Above 3.3600 | YES | 4¢ | 30% | 10% | $0 |  |
| +6¢ | KXHIGHTSATX-26DEC18-B66.5 | 66° to 67° | NO | 50¢ | 37% | 44% | $0 | center 66.97, market mean 66.93, lead 0d |
| +6¢ | KXHIGHTMIN-26DEC18-B29.5 | 29° to 30° | YES | 13¢ | 25% | 19% | $0 | center 27.67, market mean 27.11, lead 0d |
| +6¢ | KXHIGHTDAL-26DEC18-B58.5 | 58° to 59° | YES | 16¢ | 30% | 22% | $0 | center 60.03, market mean 60.59, lead 0d |
| +5¢ | KXHIGHTBOS-26DEC18-B42.5 | 42° to 43° | YES | 11¢ | 22% | 16% | $0 | center 44.68, market mean 44.68, lead 0d |
| +5¢ | KXHIGHTATL-26DEC18-B51.5 | 51° to 52° | YES | 10¢ | 22% | 15% | $0 | center 53.75, market mean 54.28, lead 0d |
| +5¢ | KXHIGHTLV-26DEC18-B65.5 | 65° to 66° | YES | 4¢ | 15% | 9% | $0 | center 62.39, market mean 62.94, lead 0d |
| +5¢ | KXHIGHTSFO-26DEC18-B63.5 | 63° to 64° | YES | 11¢ | 22% | 16% | $0 | center 60.87, market mean 60.55, lead 0d |
