# Model vs. market

Scanned 2026-12-25 21:38 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXAAAGASW-26DEC28-3.3300 | Above 3.3300 | NO | 10¢ | 69% | 80% | $100 |  |
| +8¢ | KXHIGHTATL-26DEC26-B53.5 | 53° to 54° | NO | 49¢ | 31% | 43% | $100 | center 52.59, market mean 54.13, lead 1d |
| +8¢ | KXAAAGASM-26DEC31-3.38 | Above 3.38 | YES | 8¢ | 24% | 16% | $100 |  |
| +8¢ | KXHIGHNY-26DEC26-B48.5 | 48° to 49° | NO | 64¢ | 16% | 28% | $100 | center 45.73, market mean 47.24, lead 1d |
| +7¢ | KXHIGHTATL-26DEC26-B51.5 | 51° to 52° | YES | 10¢ | 29% | 17% | $100 | center 52.59, market mean 54.13, lead 1d |
| +7¢ | KXAAAGASD-26DEC26-3.3550 | Above 3.3550 | YES | 5¢ | 19% | 12% | $100 |  |
| +7¢ | KXHIGHTSEA-26DEC26-B50.5 | 50° to 51° | NO | 69¢ | 12% | 24% | $100 | center 46.71, market mean 48.89, lead 1d |
| +6¢ | KXHIGHTHOU-26DEC26-B70.5 | 70° to 71° | NO | 62¢ | 24% | 32% | $100 | center 72.13, market mean 71.44, lead 1d |
| +6¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 9¢ | 78% | 85% | $100 |  |
| +6¢ | KXHIGHTATL-26DEC26-B55.5 | 55° to 56° | NO | 67¢ | 16% | 27% | $100 | center 52.59, market mean 54.13, lead 1d |
| +6¢ | KXHIGHNY-26DEC26-B46.5 | 46° to 47° | NO | 51¢ | 34% | 43% | $100 | center 45.73, market mean 47.24, lead 1d |
| +6¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 2¢ | 14% | 8% | $100 |  |
| +6¢ | KXHIGHMIA-26DEC26-B75.5 | 75° to 76° | NO | 48¢ | 37% | 46% | $100 | center 75.05, market mean 75.45, lead 1d |
| +6¢ | KXAAAGASM-26DEC31-3.36 | Above 3.36 | YES | 24¢ | 37% | 30% | $100 |  |
| +5¢ | KXHIGHTLV-26DEC26-B52.5 | 52° to 53° | NO | 61¢ | 22% | 34% | $100 | center 53.2, market mean 53.69, lead 1d |
| +5¢ | KXHIGHTBOS-26DEC26-B47.5 | 47° to 48° | NO | 56¢ | 28% | 39% | $100 | center 45.9, market mean 46.55, lead 1d |
| +5¢ | KXHIGHTSATX-26DEC26-B69.5 | 69° to 70° | YES | 10¢ | 26% | 15% | $100 | center 71.91, market mean 73.41, lead 1d |
| +5¢ | KXAAAGASM-26DEC31-3.32 | Above 3.32 | NO | 23¢ | 65% | 72% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +15¢ | KXHIGHTHOU-26DEC25-B59.5 | 59° to 60° | NO | 11¢ | 29% | 74% | $0 | center 60.8, market mean 59.76, lead 0d |
| +14¢ | KXHIGHTLV-26DEC25-B50.5 | 50° to 51° | NO | 17¢ | 26% | 69% | $0 | center 51.5, market mean 50.52, lead 0d |
| +13¢ | KXHIGHTSATX-26DEC25-B63.5 | 63° to 64° | NO | 3¢ | 43% | 84% | $0 | center 64.4, market mean 63.49, lead 0d |
| +12¢ | KXHIGHTSFO-26DEC25-B59.5 | 59° to 60° | YES | 11¢ | 35% | 23% | $0 | center 58.73, market mean 57.75, lead 0d |
| +12¢ | KXHIGHLAX-26DEC25-T67 | 66° or below | NO | 2¢ | 74% | 86% | $0 | center 65.03, market mean 65.65, lead 0d |
| +12¢ | KXHIGHDEN-26DEC25-B54.5 | 54° to 55° | NO | 6¢ | 44% | 83% | $0 | center 53.6, market mean 54.39, lead 0d |
| +12¢ | KXHIGHTSEA-26DEC25-B49.5 | 49° to 50° | NO | 4¢ | 48% | 84% | $0 | center 48.96, market mean 49.55, lead 0d |
| +11¢ | KXHIGHAUS-26DEC25-B63.5 | 63° to 64° | NO | 2¢ | 54% | 87% | $0 | center 63.0, market mean 63.55, lead 0d |
| +10¢ | KXHIGHTMIN-26DEC26-T36 | 37° or above | NO | 56¢ | 2% | 34% | $0 | center 32.11, market mean 36.13, lead 1d |
| +10¢ | KXHIGHTNOLA-26DEC25-B53.5 | 53° to 54° | NO | 2¢ | 58% | 88% | $0 | center 53.6, market mean 53.54, lead 0d |
| +10¢ | KXAAAGASD-26DEC26-3.3450 | Above 3.3450 | NO | 2¢ | 58% | 88% | $0 |  |
| +10¢ | KXHIGHTSFO-26DEC25-B57.5 | 57° to 58° | NO | 20¢ | 33% | 71% | $0 | center 58.73, market mean 57.75, lead 0d |
| +9¢ | KXHIGHTSATX-26DEC26-B73.5 | 73° to 74° | NO | 42¢ | 19% | 49% | $0 | center 71.91, market mean 73.41, lead 1d |
| +9¢ | KXHIGHTSEA-26DEC25-B51.5 | 51° to 52° | YES | 5¢ | 24% | 14% | $0 | center 48.96, market mean 49.55, lead 0d |
| +9¢ | KXHIGHDEN-26DEC25-B52.5 | 52° to 53° | YES | 6¢ | 25% | 15% | $0 | center 53.6, market mean 54.39, lead 0d |
| +8¢ | KXHIGHTHOU-26DEC25-B61.5 | 61° to 62° | YES | 11¢ | 50% | 19% | $0 | center 60.8, market mean 59.76, lead 0d |
| +8¢ | KXHIGHTDAL-26DEC25-B61.5 | 61° to 62° | NO | 5¢ | 56% | 87% | $0 | center 61.0, market mean 61.55, lead 0d |
| +8¢ | KXHIGHAUS-26DEC25-B65.5 | 65° to 66° | YES | 2¢ | 18% | 10% | $0 | center 63.0, market mean 63.55, lead 0d |
| +8¢ | KXHIGHAUS-26DEC26-B75.5 | 75° to 76° | NO | 40¢ | 28% | 52% | $0 | center 74.26, market mean 75.0, lead 1d |
| +8¢ | KXHIGHTDAL-26DEC25-B63.5 | 63° to 64° | YES | 2¢ | 17% | 10% | $0 | center 61.0, market mean 61.55, lead 0d |
| +7¢ | KXHIGHCHI-26DEC25-B35.5 | 35° to 36° | NO | 27¢ | 56% | 66% | $0 | center 35.6, market mean 36.05, lead 0d |
| +7¢ | KXHIGHTSFO-26DEC25-B61.5 | 61° to 62° | YES | 2¢ | 17% | 9% | $0 | center 58.73, market mean 57.75, lead 0d |
| +7¢ | KXHIGHTPHX-26DEC26-B68.5 | 68° to 69° | NO | 44¢ | 22% | 49% | $0 | center 68.05, market mean 68.72, lead 1d |
| +7¢ | KXAAAGASD-26DEC26-3.3500 | Above 3.3500 | NO | 34¢ | 37% | 59% | $0 |  |
| +7¢ | KXHIGHPHIL-26DEC26-B50.5 | 50° to 51° | NO | 44¢ | 24% | 49% | $0 | center 48.39, market mean 49.71, lead 1d |
| +7¢ | KXHIGHTLV-26DEC26-T52 | 51° or below | YES | 2¢ | 31% | 9% | $0 | center 53.2, market mean 53.69, lead 1d |
| +7¢ | KXHIGHTDC-26DEC26-B50.5 | 50° to 51° | NO | 39¢ | 33% | 54% | $0 | center 49.62, market mean 51.0, lead 1d |
| +7¢ | KXAAAGASW-26DEC28-3.3500 | Above 3.3500 | YES | 13¢ | 41% | 20% | $0 |  |
| +6¢ | KXHIGHTDAL-26DEC26-B69.5 | 69° to 70° | NO | 41¢ | 29% | 53% | $0 | center 68.33, market mean 69.14, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC26-B57.5 | 57° to 58° | YES | 2¢ | 29% | 8% | $0 | center 58.98, market mean 60.66, lead 1d |
| +6¢ | KXHIGHTLV-26DEC25-B52.5 | 52° to 53° | YES | 10¢ | 24% | 16% | $0 | center 51.5, market mean 50.52, lead 0d |
| +6¢ | KXHIGHNY-26DEC26-B44.5 | 44° to 45° | YES | 7¢ | 33% | 13% | $0 | center 45.73, market mean 47.24, lead 1d |
| +6¢ | KXHIGHTMIN-26DEC26-B35.5 | 35° to 36° | NO | 60¢ | 11% | 34% | $0 | center 32.11, market mean 36.13, lead 1d |
| +5¢ | KXHIGHTDC-26DEC26-B48.5 | 48° to 49° | YES | 6¢ | 30% | 11% | $0 | center 49.62, market mean 51.0, lead 1d |
| +5¢ | KXHIGHTLV-26DEC26-B54.5 | 54° to 55° | NO | 50¢ | 22% | 45% | $0 | center 53.2, market mean 53.69, lead 1d |
| +4¢ | KXHIGHDEN-26DEC26-B44.5 | 44° to 45° | NO | 57¢ | 28% | 39% | $100 | center 42.95, market mean 43.76, lead 1d |
| +4¢ | KXHIGHLAX-26DEC26-B69.5 | 69° to 70° | NO | 54¢ | 34% | 42% | $100 | center 69.33, market mean 70.4, lead 1d |
| +3¢ | KXHIGHDEN-26DEC26-T44 | 43° or below | YES | 49¢ | 59% | 52% | $100 | center 42.95, market mean 43.76, lead 1d |
| +3¢ | KXHIGHLAX-26DEC26-B71.5 | 71° to 72° | NO | 64¢ | 26% | 33% | $100 | center 69.33, market mean 70.4, lead 1d |
| +2¢ | KXHIGHTPHX-26DEC26-T66 | 65° or below | YES | 10¢ | 24% | 13% | $100 | center 68.05, market mean 68.72, lead 1d |
