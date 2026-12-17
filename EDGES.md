# Model vs. market

Scanned 2026-12-17 21:38 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXAAAGASW-26DEC21-3.3600 | Above 3.3600 | YES | 10¢ | 30% | 20% | $100 |  |
| +9¢ | KXAAAGASW-26DEC21-3.3500 | Above 3.3500 | YES | 21¢ | 39% | 30% | $100 |  |
| +8¢ | KXAAAGASW-26DEC21-3.3700 | Above 3.3700 | YES | 4¢ | 22% | 12% | $100 |  |
| +8¢ | KXHIGHTMIN-26DEC18-B27.5 | 27° to 28° | NO | 56¢ | 25% | 36% | $100 | center 28.07, market mean 27.11, lead 1d |
| +7¢ | KXAAAGASD-26DEC18-3.3650 | Above 3.3650 | YES | 4¢ | 19% | 11% | $100 |  |
| +7¢ | KXAAAGASM-26DEC31-3.20 | Above 3.20 | NO | 2¢ | 84% | 91% | $100 |  |
| +6¢ | KXHIGHTOKC-26DEC18-B48.5 | 48° to 49° | YES | 14¢ | 32% | 20% | $100 | center 49.44, market mean 51.01, lead 1d |
| +6¢ | KXHIGHTOKC-26DEC18-B52.5 | 52° to 53° | NO | 70¢ | 14% | 24% | $100 | center 49.44, market mean 51.01, lead 1d |
| +6¢ | KXHIGHTOKC-26DEC18-B50.5 | 50° to 51° | NO | 51¢ | 32% | 43% | $100 | center 49.44, market mean 51.01, lead 1d |
| +6¢ | KXAAAGASW-26DEC21-3.3800 | Above 3.3800 | YES | 3¢ | 16% | 9% | $100 |  |
| +5¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 31¢ | 58% | 64% | $100 |  |
| +5¢ | KXHIGHTATL-26DEC18-B55.5 | 55° to 56° | NO | 65¢ | 18% | 30% | $100 | center 52.65, market mean 54.73, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +15¢ | KXHIGHTATL-26DEC17-B50.5 | 50° to 51° | NO | 7¢ | 28% | 78% | $0 | center 51.95, market mean 50.69, lead 0d |
| +14¢ | KXHIGHTMIN-26DEC17-B34.5 | 34° to 35° | NO | 7¢ | 30% | 79% | $0 | center 35.6, market mean 34.56, lead 0d |
| +13¢ | KXHIGHCHI-26DEC17-B34.5 | 34° to 35° | NO | 4¢ | 41% | 83% | $0 | center 35.69, market mean 34.63, lead 0d |
| +12¢ | KXHIGHMIA-26DEC17-B74.5 | 74° to 75° | NO | 2¢ | 46% | 85% | $0 | center 75.17, market mean 74.53, lead 0d |
| +11¢ | KXHIGHCHI-26DEC17-B36.5 | 36° to 37° | YES | 3¢ | 50% | 14% | $0 | center 35.69, market mean 34.63, lead 0d |
| +11¢ | KXHIGHLAX-26DEC17-B76.5 | 76° to 77° | NO | 17¢ | 32% | 72% | $0 | center 75.21, market mean 76.19, lead 0d |
| +11¢ | KXHIGHTHOU-26DEC17-B63.5 | 63° to 64° | NO | 3¢ | 49% | 86% | $0 | center 63.92, market mean 63.49, lead 0d |
| +11¢ | KXHIGHTOKC-26DEC17-B51.5 | 51° to 52° | NO | 4¢ | 48% | 85% | $0 | center 52.44, market mean 51.57, lead 0d |
| +10¢ | KXHIGHAUS-26DEC17-B61.5 | 61° to 62° | NO | 3¢ | 52% | 86% | $0 | center 62.11, market mean 61.55, lead 0d |
| +10¢ | KXHIGHLAX-26DEC17-B74.5 | 74° to 75° | YES | 16¢ | 37% | 26% | $0 | center 75.21, market mean 76.19, lead 0d |
| +10¢ | KXHIGHTMIN-26DEC17-B36.5 | 36° to 37° | YES | 7¢ | 54% | 17% | $0 | center 35.6, market mean 34.56, lead 0d |
| +10¢ | KXHIGHTOKC-26DEC17-B53.5 | 53° to 54° | YES | 3¢ | 43% | 13% | $0 | center 52.44, market mean 51.57, lead 0d |
| +9¢ | KXHIGHTPHX-26DEC17-B73.5 | 73° to 74° | NO | 27¢ | 28% | 64% | $0 | center 72.43, market mean 73.02, lead 0d |
| +9¢ | KXHIGHTLV-26DEC17-B59.5 | 59° to 60° | NO | 22¢ | 35% | 69% | $0 | center 58.29, market mean 59.17, lead 0d |
| +8¢ | KXHIGHNY-26DEC18-B46.5 | 46° to 47° | NO | 29¢ | 36% | 63% | $0 | center 47.0, market mean 46.49, lead 1d |
| +8¢ | KXHIGHTDAL-26DEC18-B60.5 | 60° to 61° | NO | 35¢ | 28% | 57% | $0 | center 59.33, market mean 60.39, lead 1d |
| +8¢ | KXHIGHTSATX-26DEC17-B65.5 | 65° to 66° | NO | 12¢ | 46% | 80% | $0 | center 64.4, market mean 65.35, lead 0d |
| +8¢ | KXHIGHCHI-26DEC18-B34.5 | 34° to 35° | NO | 35¢ | 31% | 57% | $0 | center 33.64, market mean 34.36, lead 1d |
| +8¢ | KXHIGHTLV-26DEC17-B57.5 | 57° to 58° | YES | 21¢ | 39% | 29% | $0 | center 58.29, market mean 59.17, lead 0d |
| +7¢ | KXHIGHAUS-26DEC17-B63.5 | 63° to 64° | YES | 2¢ | 33% | 9% | $0 | center 62.11, market mean 61.55, lead 0d |
| +7¢ | KXHIGHTNOLA-26DEC18-B60.5 | 60° to 61° | NO | 41¢ | 23% | 52% | $0 | center 60.75, market mean 60.77, lead 1d |
| +7¢ | KXHIGHTPHX-26DEC18-B71.5 | 71° to 72° | NO | 42¢ | 23% | 51% | $0 | center 71.58, market mean 71.73, lead 1d |
| +6¢ | KXHIGHTSATX-26DEC17-B63.5 | 63° to 64° | YES | 10¢ | 45% | 16% | $0 | center 64.4, market mean 65.35, lead 0d |
| +6¢ | KXHIGHTBOS-26DEC18-B44.5 | 44° to 45° | NO | 37¢ | 32% | 57% | $0 | center 45.58, market mean 44.77, lead 1d |
| +6¢ | KXHIGHTSATX-26DEC18-B66.5 | 66° to 67° | NO | 46¢ | 27% | 48% | $0 | center 65.77, market mean 65.83, lead 1d |
| +6¢ | KXHIGHTLV-26DEC18-B63.5 | 63° to 64° | NO | 43¢ | 28% | 51% | $0 | center 62.29, market mean 63.11, lead 1d |
| +6¢ | KXHIGHLAX-26DEC18-B77.5 | 77° to 78° | NO | 48¢ | 27% | 46% | $0 | center 77.21, market mean 77.68, lead 1d |
| +6¢ | KXHIGHTHOU-26DEC17-B65.5 | 65° to 66° | YES | 2¢ | 27% | 8% | $0 | center 63.92, market mean 63.49, lead 0d |
| +6¢ | KXHIGHTATL-26DEC17-B52.5 | 52° to 53° | YES | 8¢ | 37% | 14% | $0 | center 51.95, market mean 50.69, lead 0d |
| +6¢ | KXAAAGASD-26DEC18-3.3600 | Above 3.3600 | NO | 39¢ | 35% | 55% | $0 |  |
| +5¢ | KXHIGHTNOLA-26DEC17-B63.5 | 63° to 64° | NO | 16¢ | 51% | 79% | $0 | center 64.4, market mean 63.69, lead 0d |
| +5¢ | KXHIGHTSFO-26DEC17-B59.5 | 59° to 60° | NO | 40¢ | 23% | 55% | $0 | center 58.77, market mean 59.27, lead 0d |
| +5¢ | KXAAAGASW-26DEC21-3.3300 | Above 3.3300 | NO | 18¢ | 58% | 77% | $0 |  |
| +5¢ | KXHIGHTATL-26DEC18-B51.5 | 51° to 52° | YES | 11¢ | 25% | 16% | $100 | center 52.65, market mean 54.73, lead 1d |
| +5¢ | KXHIGHMIA-26DEC18-B77.5 | 77° to 78° | NO | 58¢ | 30% | 37% | $100 | center 76.22, market mean 76.59, lead 1d |
| +4¢ | KXHIGHNY-26DEC18-B48.5 | 48° to 49° | YES | 16¢ | 27% | 20% | $100 | center 47.0, market mean 46.49, lead 1d |
| +4¢ | KXHIGHTSEA-26DEC18-B50.5 | 50° to 51° | NO | 56¢ | 30% | 40% | $100 | center 49.87, market mean 49.97, lead 1d |
| +3¢ | KXHIGHAUS-26DEC18-B66.5 | 66° to 67° | NO | 55¢ | 34% | 42% | $100 | center 66.36, market mean 67.03, lead 1d |
| +3¢ | KXHIGHTSFO-26DEC18-T59 | 58° or below | NO | 66¢ | 23% | 31% | $100 | center 60.77, market mean 59.32, lead 1d |
| +3¢ | KXHIGHAUS-26DEC18-B64.5 | 64° to 65° | YES | 15¢ | 25% | 18% | $100 | center 66.36, market mean 67.03, lead 1d |
