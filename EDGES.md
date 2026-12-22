# Model vs. market

Scanned 2026-12-22 00:28 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +6¢ | KXHIGHMIA-26DEC22-B78.5 | 78° to 79° | NO | 49¢ | 34% | 44% | $100 | center 79.4, market mean 79.02, lead 1d |
| +6¢ | KXHIGHDEN-26DEC22-B32.5 | 32° to 33° | NO | 64¢ | 20% | 30% | $100 | center 34.29, market mean 32.57, lead 1d |
| +6¢ | KXHIGHAUS-26DEC22-B74.5 | 74° to 75° | NO | 71¢ | 16% | 23% | $100 | center 75.91, market mean 73.3, lead 1d |
| +6¢ | KXHIGHCHI-26DEC22-B59.5 | 59° to 60° | NO | 64¢ | 20% | 30% | $100 | center 56.94, market mean 58.26, lead 1d |
| +6¢ | KXHIGHTSEA-26DEC22-B37.5 | 37° to 38° | NO | 65¢ | 22% | 29% | $100 | center 35.45, market mean 38.68, lead 1d |
| +6¢ | KXAAAGASW-26DEC28-3.3800 | Above 3.3800 | NO | 68¢ | 19% | 26% | $100 |  |
| +6¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | NO | 69¢ | 19% | 26% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +20¢ | KXAAAGASD-26DEC22-3.3450 | Above 3.3450 | NO | 3¢ | 15% | 77% | $0 |  |
| +16¢ | KXAAAGASD-26DEC22-3.3400 | Above 3.3400 | NO | 2¢ | 31% | 82% | $0 |  |
| +11¢ | KXHIGHTSEA-26DEC21-B41.5 | 41° to 42° | YES | 2¢ | 25% | 13% | $0 | center 39.5, market mean 39.55, lead 0d |
| +10¢ | KXHIGHTSEA-26DEC21-B39.5 | 39° to 40° | NO | 2¢ | 54% | 87% | $0 | center 39.5, market mean 39.55, lead 0d |
| +10¢ | KXHIGHTSATX-26DEC22-T72 | 71° or below | NO | 29¢ | 28% | 61% | $0 | center 74.32, market mean 71.38, lead 1d |
| +10¢ | KXHIGHTSFO-26DEC22-B55.5 | 55° to 56° | NO | 35¢ | 21% | 55% | $0 | center 53.24, market mean 55.0, lead 1d |
| +10¢ | KXAAAGASW-26DEC28-3.3400 | Above 3.3400 | NO | 20¢ | 40% | 70% | $0 |  |
| +9¢ | KXAAAGASW-26DEC28-3.3200 | Above 3.3200 | NO | 10¢ | 52% | 81% | $0 |  |
| +9¢ | KXHIGHTMIN-26DEC22-T41 | 40° or below | NO | 43¢ | 19% | 48% | $0 | center 43.8, market mean 40.7, lead 1d |
| +8¢ | KXHIGHTSFO-26DEC22-T53 | 52° or below | YES | 2¢ | 37% | 10% | $0 | center 53.24, market mean 55.0, lead 1d |
| +8¢ | KXAAAGASD-26DEC22-3.3500 | Above 3.3500 | NO | 59¢ | 6% | 33% | $0 |  |
| +7¢ | KXAAAGASW-26DEC28-3.3600 | Above 3.3600 | NO | 40¢ | 29% | 53% | $0 |  |
| +7¢ | KXHIGHTLV-26DEC22-B50.5 | 50° to 51° | NO | 34¢ | 36% | 59% | $0 | center 49.85, market mean 49.89, lead 1d |
| +7¢ | KXAAAGASW-26DEC28-3.3000 | Above 3.3000 | NO | 7¢ | 64% | 86% | $0 |  |
| +6¢ | KXHIGHTATL-26DEC22-B63.5 | 63° to 64° | NO | 44¢ | 29% | 50% | $0 | center 62.3, market mean 63.12, lead 1d |
| +6¢ | KXHIGHTDC-26DEC22-B54.5 | 54° to 55° | NO | 39¢ | 33% | 55% | $0 | center 53.66, market mean 54.63, lead 1d |
| +6¢ | KXHIGHTDAL-26DEC22-T75 | 76° or above | YES | 15¢ | 43% | 21% | $0 | center 75.07, market mean 73.87, lead 1d |
| +6¢ | KXHIGHTPHX-26DEC22-B60.5 | 60° to 61° | NO | 35¢ | 38% | 59% | $0 | center 61.06, market mean 60.93, lead 1d |
| +6¢ | KXHIGHPHIL-26DEC22-B49.5 | 49° to 50° | NO | 33¢ | 40% | 61% | $0 | center 49.2, market mean 49.64, lead 1d |
| +5¢ | KXHIGHTSEA-26DEC22-B39.5 | 39° to 40° | NO | 62¢ | 11% | 33% | $0 | center 35.45, market mean 38.68, lead 1d |
| +5¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 15¢ | 60% | 80% | $0 |  |
| +4¢ | KXHIGHTDAL-26DEC22-B74.5 | 74° to 75° | NO | 54¢ | 30% | 42% | $100 | center 75.07, market mean 73.87, lead 1d |
| +4¢ | KXHIGHNY-26DEC22-B47.5 | 47° to 48° | NO | 53¢ | 34% | 43% | $100 | center 46.66, market mean 46.61, lead 1d |
| +4¢ | KXHIGHAUS-26DEC22-B72.5 | 72° to 73° | NO | 76¢ | 13% | 20% | $100 | center 75.91, market mean 73.3, lead 1d |
| +3¢ | KXHIGHTDAL-26DEC22-B72.5 | 72° to 73° | NO | 72¢ | 19% | 25% | $100 | center 75.07, market mean 73.87, lead 1d |
| +2¢ | KXHIGHTHOU-26DEC22-B77.5 | 77° to 78° | NO | 58¢ | 28% | 40% | $100 | center 76.03, market mean 76.89, lead 1d |
| +2¢ | KXHIGHPHIL-26DEC22-B47.5 | 47° to 48° | YES | 18¢ | 27% | 20% | $100 | center 49.2, market mean 49.64, lead 1d |
| +2¢ | KXHIGHTBOS-26DEC22-B45.5 | 45° to 46° | YES | 9¢ | 18% | 11% | $100 | center 42.87, market mean 42.91, lead 1d |
| +2¢ | KXHIGHTOKC-26DEC22-B66.5 | 66° to 67° | NO | 58¢ | 32% | 40% | $100 | center 66.67, market mean 66.2, lead 1d |
| +2¢ | KXHIGHNY-26DEC22-B49.5 | 49° to 50° | YES | 7¢ | 15% | 9% | $100 | center 46.66, market mean 46.61, lead 1d |
| +1¢ | KXHIGHTMIN-26DEC22-B45.5 | 45° to 46° | YES | 9¢ | 19% | 10% | $100 | center 43.8, market mean 40.7, lead 1d |
| +1¢ | KXHIGHLAX-26DEC22-T61 | 60° or below | NO | 40¢ | 53% | 59% | $100 | center 60.34, market mean 60.36, lead 1d |
| +1¢ | KXHIGHTMIN-26DEC22-B43.5 | 43° to 44° | YES | 13¢ | 21% | 14% | $100 | center 43.8, market mean 40.7, lead 1d |
| +1¢ | KXHIGHCHI-26DEC22-B55.5 | 55° to 56° | YES | 21¢ | 28% | 22% | $100 | center 56.94, market mean 58.26, lead 1d |
| +0¢ | KXHIGHTDC-26DEC22-T52 | 51° or below | YES | 9¢ | 18% | 10% | $100 | center 53.66, market mean 54.63, lead 1d |
| +0¢ | KXHIGHDEN-26DEC22-T32 | 31° or below | NO | 71¢ | 22% | 29% | $100 | center 34.29, market mean 32.57, lead 1d |
| +0¢ | KXHIGHAUS-26DEC22-B78.5 | 78° to 79° | YES | 8¢ | 15% | 8% | $100 | center 75.91, market mean 73.3, lead 1d |
| +0¢ | KXHIGHDEN-26DEC22-B36.5 | 36° to 37° | YES | 13¢ | 20% | 13% | $100 | center 34.29, market mean 32.57, lead 1d |
| -0¢ | KXHIGHTSEA-26DEC22-B35.5 | 35° to 36° | YES | 17¢ | 27% | 17% | $100 | center 35.45, market mean 38.68, lead 1d |
| -1¢ | KXHIGHTLV-26DEC22-B52.5 | 52° to 53° | YES | 10¢ | 17% | 9% | $100 | center 49.85, market mean 49.89, lead 1d |
