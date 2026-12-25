# Model vs. market

Scanned 2026-12-25 22:48 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXAAAGASW-26DEC28-3.3300 | Above 3.3300 | NO | 8¢ | 69% | 81% | $100 |  |
| +8¢ | KXHIGHTATL-26DEC26-B53.5 | 53° to 54° | NO | 49¢ | 31% | 43% | $100 | center 52.59, market mean 54.17, lead 1d |
| +8¢ | KXAAAGASM-26DEC31-3.38 | Above 3.38 | YES | 8¢ | 24% | 16% | $100 |  |
| +7¢ | KXHIGHMIA-26DEC26-B75.5 | 75° to 76° | NO | 45¢ | 37% | 48% | $100 | center 75.05, market mean 75.45, lead 1d |
| +7¢ | KXHIGHTSEA-26DEC26-B50.5 | 50° to 51° | NO | 69¢ | 12% | 24% | $100 | center 46.71, market mean 48.87, lead 1d |
| +7¢ | KXHIGHTATL-26DEC26-B55.5 | 55° to 56° | NO | 66¢ | 16% | 27% | $100 | center 52.59, market mean 54.17, lead 1d |
| +6¢ | KXHIGHTBOS-26DEC26-B47.5 | 47° to 48° | NO | 54¢ | 28% | 40% | $100 | center 45.9, market mean 46.54, lead 1d |
| +6¢ | KXAAAGASD-26DEC26-3.3500 | Above 3.3500 | NO | 48¢ | 37% | 46% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 9¢ | 78% | 85% | $100 |  |
| +6¢ | KXAAAGASD-26DEC26-3.3550 | Above 3.3550 | YES | 6¢ | 19% | 12% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 2¢ | 14% | 8% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.36 | Above 3.36 | YES | 24¢ | 37% | 30% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.32 | Above 3.32 | NO | 22¢ | 65% | 72% | $100 |  |
| +5¢ | KXHIGHTMIN-26DEC26-B33.5 | 33° to 34° | YES | 16¢ | 33% | 21% | $100 | center 32.61, market mean 36.36, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +15¢ | KXHIGHTLV-26DEC25-B50.5 | 50° to 51° | NO | 6¢ | 31% | 79% | $0 | center 51.15, market mean 50.74, lead 0d |
| +13¢ | KXHIGHTSATX-26DEC25-B63.5 | 63° to 64° | NO | 5¢ | 37% | 82% | $0 | center 64.4, market mean 63.5, lead 0d |
| +12¢ | KXHIGHTPHX-26DEC25-B64.5 | 64° to 65° | NO | 5¢ | 42% | 83% | $0 | center 64.4, market mean 64.63, lead 0d |
| +12¢ | KXHIGHTMIN-26DEC26-T36 | 37° or above | NO | 46¢ | 4% | 42% | $0 | center 32.61, market mean 36.36, lead 1d |
| +11¢ | KXHIGHDEN-26DEC25-B54.5 | 54° to 55° | NO | 6¢ | 44% | 83% | $0 | center 53.6, market mean 54.43, lead 0d |
| +10¢ | KXHIGHTLV-26DEC25-B52.5 | 52° to 53° | YES | 7¢ | 28% | 17% | $0 | center 51.15, market mean 50.74, lead 0d |
| +10¢ | KXAAAGASD-26DEC26-3.3450 | Above 3.3450 | NO | 2¢ | 58% | 88% | $0 |  |
| +9¢ | KXHIGHTSATX-26DEC26-B73.5 | 73° to 74° | NO | 41¢ | 20% | 50% | $0 | center 72.01, market mean 73.41, lead 1d |
| +9¢ | KXHIGHTSFO-26DEC25-B57.5 | 57° to 58° | NO | 18¢ | 38% | 73% | $0 | center 58.73, market mean 57.45, lead 0d |
| +8¢ | KXHIGHTSEA-26DEC25-B49.5 | 49° to 50° | NO | 4¢ | 63% | 88% | $0 | center 49.01, market mean 49.53, lead 0d |
| +8¢ | KXHIGHCHI-26DEC25-B37.5 | 37° to 38° | YES | 17¢ | 34% | 25% | $0 | center 35.6, market mean 35.89, lead 0d |
| +7¢ | KXHIGHAUS-26DEC26-B75.5 | 75° to 76° | NO | 40¢ | 30% | 53% | $0 | center 74.46, market mean 75.0, lead 1d |
| +7¢ | KXHIGHTSFO-26DEC26-B61.5 | 61° to 62° | NO | 49¢ | 19% | 44% | $0 | center 59.03, market mean 60.75, lead 1d |
| +7¢ | KXHIGHTLV-26DEC25-B54.5 | 54° to 55° | YES | 3¢ | 18% | 10% | $0 | center 51.15, market mean 50.74, lead 0d |
| +7¢ | KXHIGHTSFO-26DEC25-B59.5 | 59° to 60° | YES | 6¢ | 38% | 13% | $0 | center 58.73, market mean 57.45, lead 0d |
| +7¢ | KXHIGHTDC-26DEC26-B50.5 | 50° to 51° | NO | 38¢ | 33% | 55% | $0 | center 49.62, market mean 50.95, lead 1d |
| +7¢ | KXHIGHTPHX-26DEC26-B68.5 | 68° to 69° | NO | 41¢ | 23% | 52% | $0 | center 68.05, market mean 68.77, lead 1d |
| +7¢ | KXHIGHTLV-26DEC26-T52 | 51° or below | YES | 2¢ | 30% | 9% | $0 | center 53.2, market mean 53.68, lead 1d |
| +6¢ | KXHIGHNY-26DEC26-B44.5 | 44° to 45° | YES | 6¢ | 33% | 12% | $0 | center 45.73, market mean 47.28, lead 1d |
| +6¢ | KXAAAGASW-26DEC28-3.3500 | Above 3.3500 | YES | 13¢ | 41% | 19% | $0 |  |
| +6¢ | KXHIGHTLV-26DEC26-B54.5 | 54° to 55° | NO | 50¢ | 22% | 44% | $0 | center 53.2, market mean 53.68, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC26-B57.5 | 57° to 58° | YES | 2¢ | 28% | 8% | $0 | center 59.03, market mean 60.75, lead 1d |
| +6¢ | KXHIGHCHI-26DEC25-B35.5 | 35° to 36° | NO | 17¢ | 57% | 77% | $0 | center 35.6, market mean 35.89, lead 0d |
| +6¢ | KXHIGHNY-26DEC26-B48.5 | 48° to 49° | NO | 59¢ | 16% | 35% | $0 | center 45.73, market mean 47.28, lead 1d |
| +6¢ | KXHIGHTATL-26DEC26-B51.5 | 51° to 52° | YES | 4¢ | 29% | 10% | $0 | center 52.59, market mean 54.17, lead 1d |
| +6¢ | KXHIGHTPHX-26DEC25-B66.5 | 66° to 67° | YES | 7¢ | 34% | 13% | $0 | center 64.4, market mean 64.63, lead 0d |
| +5¢ | KXHIGHTDC-26DEC26-B48.5 | 48° to 49° | YES | 6¢ | 30% | 11% | $0 | center 49.62, market mean 50.95, lead 1d |
| +5¢ | KXHIGHTNOLA-26DEC26-B61.5 | 61° to 62° | NO | 64¢ | 20% | 31% | $100 | center 63.17, market mean 61.39, lead 1d |
| +5¢ | KXHIGHDEN-26DEC26-B44.5 | 44° to 45° | NO | 59¢ | 27% | 36% | $100 | center 42.9, market mean 43.66, lead 1d |
| +4¢ | KXHIGHLAX-26DEC26-B69.5 | 69° to 70° | NO | 52¢ | 34% | 43% | $100 | center 69.33, market mean 70.29, lead 1d |
| +4¢ | KXHIGHNY-26DEC26-B46.5 | 46° to 47° | NO | 53¢ | 34% | 43% | $100 | center 45.73, market mean 47.28, lead 1d |
| +4¢ | KXHIGHLAX-26DEC26-B71.5 | 71° to 72° | NO | 63¢ | 26% | 33% | $100 | center 69.33, market mean 70.29, lead 1d |
| +4¢ | KXHIGHTSATX-26DEC26-B69.5 | 69° to 70° | YES | 11¢ | 25% | 15% | $100 | center 72.01, market mean 73.41, lead 1d |
| +3¢ | KXHIGHTLV-26DEC26-B52.5 | 52° to 53° | NO | 63¢ | 23% | 34% | $100 | center 53.2, market mean 53.68, lead 1d |
| +3¢ | KXHIGHLAX-26DEC26-B67.5 | 67° to 68° | YES | 12¢ | 25% | 15% | $100 | center 69.33, market mean 70.29, lead 1d |
| +2¢ | KXHIGHPHIL-26DEC26-B46.5 | 46° to 47° | YES | 11¢ | 25% | 14% | $100 | center 48.39, market mean 49.62, lead 1d |
| +2¢ | KXHIGHTPHX-26DEC26-T66 | 65° or below | YES | 10¢ | 23% | 12% | $100 | center 68.05, market mean 68.77, lead 1d |
| +2¢ | KXHIGHTOKC-26DEC26-B54.5 | 54° to 55° | NO | 65¢ | 24% | 33% | $100 | center 54.12, market mean 54.19, lead 1d |
| +2¢ | KXHIGHTBOS-26DEC26-B43.5 | 43° to 44° | YES | 10¢ | 20% | 12% | $100 | center 45.9, market mean 46.54, lead 1d |
| +2¢ | KXHIGHTHOU-26DEC26-B70.5 | 70° to 71° | NO | 67¢ | 23% | 32% | $100 | center 72.13, market mean 71.32, lead 1d |
