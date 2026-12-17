# Model vs. market

Scanned 2026-12-17 21:59 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXAAAGASW-26DEC21-3.3600 | Above 3.3600 | YES | 10¢ | 30% | 20% | $100 |  |
| +9¢ | KXAAAGASW-26DEC21-3.3500 | Above 3.3500 | YES | 21¢ | 39% | 30% | $100 |  |
| +8¢ | KXHIGHLAX-26DEC18-B77.5 | 77° to 78° | NO | 52¢ | 27% | 39% | $100 | center 77.21, market mean 77.73, lead 1d |
| +8¢ | KXAAAGASW-26DEC21-3.3700 | Above 3.3700 | YES | 4¢ | 22% | 12% | $100 |  |
| +8¢ | KXAAAGASD-26DEC18-3.3650 | Above 3.3650 | YES | 3¢ | 19% | 11% | $100 |  |
| +8¢ | KXHIGHTMIN-26DEC18-B27.5 | 27° to 28° | NO | 57¢ | 23% | 35% | $100 | center 28.07, market mean 27.12, lead 1d |
| +7¢ | KXAAAGASM-26DEC31-3.20 | Above 3.20 | NO | 2¢ | 84% | 91% | $100 |  |
| +7¢ | KXHIGHTOKC-26DEC18-B50.5 | 50° to 51° | NO | 50¢ | 31% | 43% | $100 | center 49.44, market mean 50.99, lead 1d |
| +6¢ | KXHIGHTOKC-26DEC18-B48.5 | 48° to 49° | YES | 14¢ | 32% | 20% | $100 | center 49.44, market mean 50.99, lead 1d |
| +6¢ | KXAAAGASW-26DEC21-3.3800 | Above 3.3800 | YES | 3¢ | 16% | 9% | $100 |  |
| +6¢ | KXHIGHTATL-26DEC18-B55.5 | 55° to 56° | NO | 65¢ | 18% | 29% | $100 | center 52.65, market mean 54.7, lead 1d |
| +5¢ | KXHIGHTATL-26DEC18-B51.5 | 51° to 52° | YES | 11¢ | 26% | 16% | $100 | center 52.65, market mean 54.7, lead 1d |
| +5¢ | KXHIGHTSFO-26DEC18-T59 | 58° or below | NO | 63¢ | 24% | 32% | $100 | center 60.77, market mean 59.33, lead 1d |
| +5¢ | KXHIGHAUS-26DEC18-B64.5 | 64° to 65° | YES | 12¢ | 26% | 17% | $100 | center 66.31, market mean 67.1, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +16¢ | KXHIGHTATL-26DEC17-B50.5 | 50° to 51° | NO | 3¢ | 30% | 81% | $0 | center 51.95, market mean 50.59, lead 0d |
| +16¢ | KXHIGHTPHX-26DEC17-B73.5 | 73° to 74° | NO | 3¢ | 29% | 81% | $0 | center 72.43, market mean 73.47, lead 0d |
| +13¢ | KXHIGHTSATX-26DEC17-B65.5 | 65° to 66° | NO | 2¢ | 43% | 85% | $0 | center 64.4, market mean 65.49, lead 0d |
| +13¢ | KXHIGHCHI-26DEC17-B34.5 | 34° to 35° | NO | 4¢ | 41% | 83% | $0 | center 35.69, market mean 34.61, lead 0d |
| +13¢ | KXHIGHMIA-26DEC17-B74.5 | 74° to 75° | NO | 2¢ | 45% | 85% | $0 | center 75.17, market mean 74.53, lead 0d |
| +12¢ | KXHIGHTHOU-26DEC17-B63.5 | 63° to 64° | NO | 2¢ | 48% | 86% | $0 | center 63.97, market mean 63.49, lead 0d |
| +12¢ | KXHIGHTOKC-26DEC17-B51.5 | 51° to 52° | NO | 2¢ | 48% | 86% | $0 | center 52.44, market mean 51.57, lead 0d |
| +12¢ | KXHIGHCHI-26DEC17-B36.5 | 36° to 37° | YES | 2¢ | 50% | 14% | $0 | center 35.69, market mean 34.61, lead 0d |
| +11¢ | KXHIGHAUS-26DEC17-B61.5 | 61° to 62° | NO | 2¢ | 54% | 87% | $0 | center 61.96, market mean 61.55, lead 0d |
| +10¢ | KXHIGHTSFO-26DEC17-B59.5 | 59° to 60° | NO | 30¢ | 21% | 60% | $0 | center 58.77, market mean 59.35, lead 0d |
| +9¢ | KXHIGHTOKC-26DEC17-B53.5 | 53° to 54° | YES | 3¢ | 41% | 12% | $0 | center 52.44, market mean 51.57, lead 0d |
| +9¢ | KXHIGHTPHX-26DEC18-B71.5 | 71° to 72° | NO | 38¢ | 24% | 53% | $0 | center 71.38, market mean 71.71, lead 1d |
| +8¢ | KXHIGHNY-26DEC18-B46.5 | 46° to 47° | NO | 29¢ | 36% | 63% | $0 | center 47.0, market mean 46.49, lead 1d |
| +8¢ | KXHIGHTDAL-26DEC18-B60.5 | 60° to 61° | NO | 35¢ | 30% | 57% | $0 | center 59.83, market mean 60.39, lead 1d |
| +8¢ | KXHIGHCHI-26DEC18-B34.5 | 34° to 35° | NO | 35¢ | 32% | 57% | $0 | center 33.64, market mean 34.33, lead 1d |
| +8¢ | KXHIGHTLV-26DEC17-B59.5 | 59° to 60° | NO | 32¢ | 36% | 60% | $0 | center 58.49, market mean 58.89, lead 0d |
| +8¢ | KXAAAGASW-26DEC21-3.3200 | Above 3.3200 | NO | 2¢ | 67% | 91% | $0 |  |
| +7¢ | KXHIGHTBOS-26DEC18-B44.5 | 44° to 45° | NO | 36¢ | 32% | 57% | $0 | center 45.58, market mean 44.74, lead 1d |
| +7¢ | KXHIGHTLV-26DEC18-B63.5 | 63° to 64° | NO | 42¢ | 29% | 51% | $0 | center 62.29, market mean 63.07, lead 1d |
| +6¢ | KXHIGHAUS-26DEC17-B63.5 | 63° to 64° | YES | 2¢ | 29% | 8% | $0 | center 61.96, market mean 61.55, lead 0d |
| +6¢ | KXHIGHTSFO-26DEC17-B57.5 | 57° to 58° | YES | 20¢ | 34% | 26% | $0 | center 58.77, market mean 59.35, lead 0d |
| +6¢ | KXAAAGASW-26DEC21-3.3300 | Above 3.3300 | NO | 16¢ | 58% | 78% | $0 |  |
| +6¢ | KXHIGHTHOU-26DEC17-B65.5 | 65° to 66° | YES | 2¢ | 27% | 8% | $0 | center 63.97, market mean 63.49, lead 0d |
| +5¢ | KXHIGHTSEA-26DEC18-B50.5 | 50° to 51° | NO | 55¢ | 30% | 40% | $100 | center 49.87, market mean 49.99, lead 1d |
| +5¢ | KXHIGHTOKC-26DEC18-B52.5 | 52° to 53° | NO | 72¢ | 14% | 23% | $100 | center 49.44, market mean 50.99, lead 1d |
| +5¢ | KXHIGHMIA-26DEC18-B77.5 | 77° to 78° | NO | 58¢ | 31% | 37% | $100 | center 76.22, market mean 76.55, lead 1d |
| +4¢ | KXHIGHTMIN-26DEC18-T30 | 31° or above | YES | 9¢ | 24% | 13% | $100 | center 28.07, market mean 27.12, lead 1d |
| +3¢ | KXHIGHTDC-26DEC18-B51.5 | 51° to 52° | NO | 58¢ | 30% | 39% | $100 | center 50.33, market mean 50.5, lead 1d |
| +3¢ | KXHIGHTPHX-26DEC18-T69 | 68° or below | YES | 7¢ | 19% | 10% | $100 | center 71.38, market mean 71.71, lead 1d |
| +3¢ | KXHIGHAUS-26DEC18-B66.5 | 66° to 67° | NO | 55¢ | 34% | 42% | $100 | center 66.31, market mean 67.1, lead 1d |
| +3¢ | KXHIGHNY-26DEC18-B48.5 | 48° to 49° | YES | 17¢ | 27% | 20% | $100 | center 47.0, market mean 46.49, lead 1d |
| +3¢ | KXHIGHCHI-26DEC18-B32.5 | 32° to 33° | YES | 24¢ | 34% | 27% | $100 | center 33.64, market mean 34.33, lead 1d |
| +2¢ | KXHIGHTSFO-26DEC18-B63.5 | 63° to 64° | YES | 8¢ | 18% | 10% | $100 | center 60.77, market mean 59.33, lead 1d |
| +2¢ | KXHIGHLAX-26DEC18-T75 | 74° or below | YES | 7¢ | 17% | 9% | $100 | center 77.21, market mean 77.73, lead 1d |
| +2¢ | KXHIGHTOKC-26DEC18-B46.5 | 46° to 47° | YES | 6¢ | 15% | 8% | $100 | center 49.44, market mean 50.99, lead 1d |
| +1¢ | KXHIGHTLV-26DEC18-T61 | 60° or below | YES | 11¢ | 23% | 12% | $100 | center 62.29, market mean 63.07, lead 1d |
| +1¢ | KXHIGHAUS-26DEC18-B68.5 | 68° to 69° | NO | 72¢ | 20% | 27% | $100 | center 66.31, market mean 67.1, lead 1d |
| +0¢ | KXHIGHTSEA-26DEC18-T48 | 47° or below | YES | 9¢ | 18% | 10% | $100 | center 49.87, market mean 49.99, lead 1d |
| +0¢ | KXHIGHCHI-26DEC18-B30.5 | 30° to 31° | YES | 7¢ | 13% | 7% | $100 | center 33.64, market mean 34.33, lead 1d |
| +0¢ | KXHIGHMIA-26DEC18-T75 | 74° or below | YES | 14¢ | 20% | 14% | $100 | center 76.22, market mean 76.55, lead 1d |
