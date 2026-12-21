# Model vs. market

Scanned 2026-12-21 21:38 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXAAAGASW-26DEC28-3.2800 | Above 3.2800 | NO | 2¢ | 74% | 86% | $100 |  |
| +7¢ | KXHIGHNY-26DEC22-B47.5 | 47° to 48° | NO | 53¢ | 31% | 40% | $100 | center 46.31, market mean 46.54, lead 1d |
| +6¢ | KXAAAGASW-26DEC28-3.3800 | Above 3.3800 | NO | 67¢ | 19% | 26% | $100 |  |
| +5¢ | KXHIGHTSEA-26DEC22-B37.5 | 37° to 38° | NO | 65¢ | 21% | 30% | $100 | center 35.1, market mean 38.63, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +20¢ | KXAAAGASD-26DEC22-3.3450 | Above 3.3450 | NO | 3¢ | 15% | 77% | $0 |  |
| +16¢ | KXAAAGASD-26DEC22-3.3400 | Above 3.3400 | NO | 2¢ | 31% | 82% | $0 |  |
| +15¢ | KXHIGHTSFO-26DEC21-B55.5 | 55° to 56° | NO | 5¢ | 30% | 80% | $0 | center 52.84, market mean 55.54, lead 0d |
| +14¢ | KXHIGHTHOU-26DEC21-B68.5 | 68° to 69° | NO | 9¢ | 24% | 77% | $0 | center 69.8, market mean 68.63, lead 0d |
| +14¢ | KXHIGHAUS-26DEC21-B71.5 | 71° to 72° | NO | 11¢ | 23% | 75% | $0 | center 73.21, market mean 71.73, lead 0d |
| +13¢ | KXHIGHTHOU-26DEC21-B70.5 | 70° to 71° | YES | 3¢ | 56% | 16% | $0 | center 69.8, market mean 68.63, lead 0d |
| +13¢ | KXHIGHCHI-26DEC21-B44.5 | 44° to 45° | NO | 6¢ | 39% | 81% | $0 | center 45.79, market mean 44.62, lead 0d |
| +11¢ | KXHIGHCHI-26DEC21-B46.5 | 46° to 47° | YES | 6¢ | 53% | 17% | $0 | center 45.79, market mean 44.62, lead 0d |
| +11¢ | KXHIGHTSATX-26DEC21-B70.5 | 70° to 71° | NO | 27¢ | 13% | 62% | $0 | center 72.72, market mean 70.91, lead 0d |
| +11¢ | KXHIGHTMIN-26DEC21-B37.5 | 37° to 38° | NO | 14¢ | 41% | 75% | $0 | center 38.65, market mean 37.88, lead 0d |
| +10¢ | KXHIGHTSEA-26DEC21-B39.5 | 39° to 40° | NO | 9¢ | 49% | 81% | $0 | center 38.65, market mean 39.68, lead 0d |
| +10¢ | KXHIGHTLV-26DEC21-B59.5 | 59° to 60° | NO | 23¢ | 29% | 68% | $0 | center 60.2, market mean 59.87, lead 0d |
| +9¢ | KXHIGHNY-26DEC21-B51.5 | 51° to 52° | NO | 3¢ | 58% | 88% | $0 | center 52.0, market mean 51.49, lead 0d |
| +9¢ | KXAAAGASW-26DEC28-3.3200 | Above 3.3200 | NO | 10¢ | 52% | 81% | $0 |  |
| +9¢ | KXHIGHNY-26DEC21-B53.5 | 53° to 54° | YES | 2¢ | 39% | 11% | $0 | center 52.0, market mean 51.49, lead 0d |
| +9¢ | KXAAAGASW-26DEC28-3.3400 | Above 3.3400 | NO | 24¢ | 40% | 67% | $0 |  |
| +8¢ | KXHIGHTSEA-26DEC22-B39.5 | 39° to 40° | NO | 59¢ | 7% | 33% | $0 | center 35.1, market mean 38.63, lead 1d |
| +8¢ | KXAAAGASD-26DEC22-3.3500 | Above 3.3500 | NO | 54¢ | 6% | 38% | $0 |  |
| +8¢ | KXHIGHTOKC-26DEC21-B69.5 | 69° to 70° | NO | 4¢ | 61% | 88% | $0 | center 69.8, market mean 69.53, lead 0d |
| +7¢ | KXHIGHPHIL-26DEC22-B49.5 | 49° to 50° | NO | 31¢ | 38% | 62% | $0 | center 48.65, market mean 49.71, lead 1d |
| +7¢ | KXHIGHTSFO-26DEC22-T53 | 52° or below | YES | 5¢ | 36% | 12% | $0 | center 53.29, market mean 54.72, lead 1d |
| +7¢ | KXHIGHTSFO-26DEC22-B55.5 | 55° to 56° | NO | 44¢ | 22% | 49% | $0 | center 53.29, market mean 54.72, lead 1d |
| +7¢ | KXHIGHTLV-26DEC22-B50.5 | 50° to 51° | NO | 34¢ | 37% | 59% | $0 | center 50.0, market mean 49.9, lead 1d |
| +7¢ | KXAAAGASW-26DEC28-3.3000 | Above 3.3000 | NO | 7¢ | 64% | 86% | $0 |  |
| +7¢ | KXHIGHTLV-26DEC21-B61.5 | 61° to 62° | YES | 19¢ | 51% | 26% | $0 | center 60.2, market mean 59.87, lead 0d |
| +7¢ | KXAAAGASW-26DEC28-3.3600 | Above 3.3600 | NO | 43¢ | 29% | 50% | $0 |  |
| +6¢ | KXHIGHTMIN-26DEC22-T41 | 40° or below | NO | 52¢ | 19% | 42% | $0 | center 43.8, market mean 40.9, lead 1d |
| +6¢ | KXHIGHCHI-26DEC22-B59.5 | 59° to 60° | NO | 57¢ | 16% | 37% | $0 | center 56.64, market mean 58.5, lead 1d |
| +6¢ | KXHIGHTBOS-26DEC22-B43.5 | 43° to 44° | NO | 36¢ | 33% | 58% | $0 | center 42.72, market mean 42.9, lead 1d |
| +6¢ | KXHIGHTSATX-26DEC22-T72 | 71° or below | NO | 36¢ | 29% | 58% | $0 | center 74.37, market mean 71.4, lead 1d |
| +6¢ | KXHIGHTPHX-26DEC21-B69.5 | 69° to 70° | NO | 40¢ | 42% | 54% | $0 | center 70.71, market mean 70.25, lead 0d |
| +6¢ | KXHIGHAUS-26DEC21-B73.5 | 73° to 74° | YES | 11¢ | 26% | 17% | $0 | center 73.21, market mean 71.73, lead 0d |
| +6¢ | KXHIGHTDC-26DEC22-B54.5 | 54° to 55° | NO | 40¢ | 33% | 54% | $0 | center 53.41, market mean 54.26, lead 1d |
| +5¢ | KXHIGHTATL-26DEC22-B63.5 | 63° to 64° | NO | 47¢ | 27% | 48% | $0 | center 61.95, market mean 63.17, lead 1d |
| +5¢ | KXHIGHTDAL-26DEC22-T75 | 76° or above | YES | 15¢ | 43% | 20% | $0 | center 75.07, market mean 73.75, lead 1d |
| +5¢ | KXHIGHTOKC-26DEC21-B71.5 | 71° to 72° | YES | 6¢ | 34% | 11% | $0 | center 69.8, market mean 69.53, lead 0d |
| +5¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 16¢ | 60% | 79% | $0 |  |
| +5¢ | KXHIGHPHIL-26DEC22-B47.5 | 47° to 48° | YES | 18¢ | 33% | 23% | $100 | center 48.65, market mean 49.71, lead 1d |
| +5¢ | KXHIGHTHOU-26DEC22-B77.5 | 77° to 78° | NO | 62¢ | 24% | 33% | $100 | center 75.58, market mean 76.67, lead 1d |
| +4¢ | KXHIGHAUS-26DEC22-B72.5 | 72° to 73° | NO | 76¢ | 13% | 20% | $100 | center 75.66, market mean 73.15, lead 1d |
