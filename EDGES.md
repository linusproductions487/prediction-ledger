# Model vs. market

Scanned 2026-12-27 05:36 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXHIGHTSEA-26DEC27-B51.5 | 51° to 52° | NO | 53¢ | 26% | 38% | $100 | center 49.74, market mean 51.17, lead 1d |
| +9¢ | KXHIGHLAX-26DEC27-B71.5 | 71° to 72° | NO | 52¢ | 27% | 39% | $100 | center 71.82, market mean 72.14, lead 1d |
| +7¢ | KXHIGHLAX-26DEC27-T71 | 70° or below | YES | 15¢ | 33% | 22% | $100 | center 71.82, market mean 72.14, lead 1d |
| +5¢ | KXHIGHCHI-26DEC27-B46.5 | 46° to 47° | NO | 59¢ | 27% | 36% | $100 | center 44.8, market mean 45.44, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXAAAGASW-26DEC28-3.3500 | Above 3.3500 | YES | 5¢ | 54% | 17% | $0 |  |
| +11¢ | KXHIGHTATL-26DEC27-T47 | 46° or below | NO | 11¢ | 66% | 78% | $0 | center 45.23, market mean 45.8, lead 0d |
| +11¢ | KXAAAGASW-26DEC28-3.3400 | Above 3.3400 | YES | 29¢ | 74% | 40% | $0 |  |
| +10¢ | KXHIGHPHIL-26DEC27-B46.5 | 46° to 47° | NO | 62¢ | 18% | 28% | $0 | center 49.19, market mean 46.83, lead 0d |
| +10¢ | KXHIGHNY-26DEC27-B50.5 | 50° to 51° | YES | 5¢ | 25% | 15% | $0 | center 48.71, market mean 47.3, lead 0d |
| +9¢ | KXHIGHTBOS-26DEC27-B51.5 | 51° to 52° | YES | 5¢ | 24% | 14% | $0 | center 49.49, market mean 48.61, lead 0d |
| +9¢ | KXHIGHTMIN-26DEC27-T34 | 35° or above | NO | 16¢ | 43% | 75% | $0 | center 33.8, market mean 35.02, lead 1d |
| +9¢ | KXHIGHTDC-26DEC27-B50.5 | 50° to 51° | YES | 5¢ | 24% | 14% | $0 | center 48.64, market mean 46.62, lead 0d |
| +9¢ | KXAAAGASM-26DEC31-3.34 | Above 3.34 | YES | 23¢ | 61% | 32% | $0 |  |
| +9¢ | KXHIGHTSATX-26DEC27-B64.5 | 64° to 65° | NO | 28¢ | 34% | 63% | $0 | center 64.54, market mean 64.62, lead 1d |
| +9¢ | KXHIGHAUS-26DEC27-B63.5 | 63° to 64° | NO | 29¢ | 34% | 62% | $0 | center 63.01, market mean 63.43, lead 1d |
| +9¢ | KXHIGHPHIL-26DEC27-T46 | 45° or below | NO | 76¢ | 6% | 15% | $0 | center 49.19, market mean 46.83, lead 0d |
| +9¢ | KXAAAGASM-26DEC31-3.36 | Above 3.36 | YES | 8¢ | 44% | 17% | $0 |  |
| +8¢ | KXHIGHTOKC-26DEC27-B54.5 | 54° to 55° | NO | 31¢ | 33% | 60% | $0 | center 53.83, market mean 54.84, lead 1d |
| +8¢ | KXHIGHNY-26DEC27-B46.5 | 46° to 47° | NO | 44¢ | 21% | 48% | $0 | center 48.71, market mean 47.3, lead 0d |
| +8¢ | KXHIGHTDC-26DEC27-B44.5 | 44° to 45° | NO | 77¢ | 5% | 15% | $0 | center 48.64, market mean 46.62, lead 0d |
| +8¢ | KXHIGHTLV-26DEC27-B59.5 | 59° to 60° | NO | 37¢ | 29% | 55% | $0 | center 58.13, market mean 58.82, lead 1d |
| +8¢ | KXHIGHTNOLA-26DEC27-B61.5 | 61° to 62° | NO | 41¢ | 27% | 51% | $0 | center 61.23, market mean 61.11, lead 1d |
| +8¢ | KXHIGHTBOS-26DEC27-B47.5 | 47° to 48° | NO | 58¢ | 24% | 34% | $0 | center 49.49, market mean 48.61, lead 0d |
| +8¢ | KXHIGHTDAL-26DEC27-B59.5 | 59° to 60° | NO | 37¢ | 31% | 55% | $0 | center 58.67, market mean 59.05, lead 1d |
| +7¢ | KXHIGHTHOU-26DEC27-B63.5 | 63° to 64° | NO | 32¢ | 35% | 61% | $0 | center 63.51, market mean 63.98, lead 1d |
| +7¢ | KXAAAGASW-26DEC28-3.3600 | Above 3.3600 | YES | 2¢ | 33% | 9% | $0 |  |
| +7¢ | KXHIGHTDC-26DEC27-B46.5 | 46° to 47° | NO | 60¢ | 23% | 33% | $0 | center 48.64, market mean 46.62, lead 0d |
| +7¢ | KXHIGHTPHX-26DEC27-B69.5 | 69° to 70° | NO | 50¢ | 19% | 43% | $0 | center 69.58, market mean 70.41, lead 1d |
| +6¢ | KXHIGHTATL-26DEC27-B47.5 | 47° to 48° | YES | 9¢ | 22% | 15% | $0 | center 45.23, market mean 45.8, lead 0d |
| +6¢ | KXAAAGASM-26DEC31-3.32 | Above 3.32 | YES | 50¢ | 76% | 56% | $0 |  |
| +6¢ | KXHIGHPHIL-26DEC27-B50.5 | 50° to 51° | YES | 4¢ | 30% | 10% | $0 | center 49.19, market mean 46.83, lead 0d |
| +6¢ | KXHIGHMIA-26DEC27-B78.5 | 78° to 79° | NO | 65¢ | 22% | 29% | $0 | center 79.06, market mean 79.66, lead 0d |
| +6¢ | KXHIGHMIA-26DEC27-B80.5 | 80° to 81° | NO | 54¢ | 21% | 40% | $0 | center 79.06, market mean 79.66, lead 0d |
| +6¢ | KXAAAGASM-26DEC31-3.38 | Above 3.38 | YES | 3¢ | 28% | 9% | $0 |  |
| +5¢ | KXHIGHTDC-26DEC27-B48.5 | 48° to 49° | YES | 25¢ | 38% | 30% | $0 | center 48.64, market mean 46.62, lead 0d |
| +5¢ | KXHIGHTSFO-26DEC27-T56 | 55° or below | NO | 70¢ | 16% | 25% | $100 | center 57.66, market mean 56.45, lead 1d |
| +4¢ | KXHIGHTLV-26DEC27-T57 | 56° or below | YES | 8¢ | 24% | 12% | $100 | center 58.13, market mean 58.82, lead 1d |
| +3¢ | KXHIGHTOKC-26DEC27-B52.5 | 52° to 53° | YES | 14¢ | 29% | 17% | $100 | center 53.83, market mean 54.84, lead 1d |
| +2¢ | KXHIGHTSFO-26DEC27-B60.5 | 60° to 61° | YES | 8¢ | 17% | 10% | $100 | center 57.66, market mean 56.45, lead 1d |
| +1¢ | KXHIGHCHI-26DEC27-B42.5 | 42° to 43° | YES | 12¢ | 21% | 13% | $100 | center 44.8, market mean 45.44, lead 1d |
| +1¢ | KXHIGHAUS-26DEC27-T61 | 60° or below | YES | 6¢ | 13% | 7% | $100 | center 63.01, market mean 63.43, lead 1d |
| +1¢ | KXHIGHTSEA-26DEC27-B47.5 | 47° to 48° | YES | 11¢ | 21% | 12% | $100 | center 49.74, market mean 51.17, lead 1d |
| +0¢ | KXHIGHTHOU-26DEC27-B61.5 | 61° to 62° | YES | 15¢ | 25% | 16% | $100 | center 63.51, market mean 63.98, lead 1d |
| -0¢ | KXHIGHTDAL-26DEC27-B55.5 | 55° to 56° | YES | 8¢ | 14% | 8% | $100 | center 58.67, market mean 59.05, lead 1d |
