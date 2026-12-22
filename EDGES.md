# Model vs. market

Scanned 2026-12-22 21:38 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXHIGHLAX-26DEC23-B62.5 | 62° to 63° | NO | 40¢ | 37% | 48% | $100 | center 62.89, market mean 63.24, lead 1d |
| +11¢ | KXAAAGASW-26DEC28-3.3600 | Above 3.3600 | NO | 31¢ | 47% | 58% | $100 |  |
| +10¢ | KXAAAGASW-26DEC28-3.3200 | Above 3.3200 | NO | 5¢ | 73% | 85% | $100 |  |
| +8¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 8¢ | 75% | 84% | $100 |  |
| +6¢ | KXHIGHAUS-26DEC23-B63.5 | 63° to 64° | NO | 67¢ | 16% | 27% | $100 | center 61.79, market mean 62.93, lead 1d |
| +6¢ | KXAAAGASW-26DEC28-3.4000 | Above 3.4000 | YES | 10¢ | 22% | 16% | $100 |  |
| +6¢ | KXHIGHTBOS-26DEC23-B51.5 | 51° to 52° | NO | 71¢ | 13% | 23% | $100 | center 54.73, market mean 52.42, lead 1d |
| +6¢ | KXHIGHDEN-26DEC23-T22 | 21° or below | NO | 83¢ | 4% | 11% | $100 | center 25.28, market mean 22.99, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +16¢ | KXHIGHTNOLA-26DEC22-B70.5 | 70° to 71° | NO | 4¢ | 27% | 80% | $0 | center 72.26, market mean 70.63, lead 0d |
| +15¢ | KXHIGHTDAL-26DEC22-B72.5 | 72° to 73° | NO | 7¢ | 27% | 78% | $0 | center 74.17, market mean 72.53, lead 0d |
| +15¢ | KXAAAGASD-26DEC23-3.3550 | Above 3.3550 | NO | 2¢ | 38% | 83% | $0 |  |
| +14¢ | KXHIGHCHI-26DEC22-B57.5 | 57° to 58° | NO | 9¢ | 29% | 77% | $0 | center 59.08, market mean 57.59, lead 0d |
| +14¢ | KXHIGHDEN-26DEC22-T32 | 31° or below | NO | 4¢ | 36% | 82% | $0 | center 32.38, market mean 30.65, lead 0d |
| +12¢ | KXHIGHLAX-26DEC22-B61.5 | 61° to 62° | NO | 2¢ | 48% | 86% | $0 | center 61.14, market mean 61.61, lead 0d |
| +12¢ | KXHIGHLAX-26DEC22-B63.5 | 63° to 64° | YES | 2¢ | 26% | 14% | $0 | center 61.14, market mean 61.61, lead 0d |
| +11¢ | KXHIGHTLV-26DEC22-B50.5 | 50° to 51° | NO | 6¢ | 42% | 83% | $0 | center 50.92, market mean 50.55, lead 0d |
| +11¢ | KXHIGHTSATX-26DEC22-T72 | 71° or below | NO | 8¢ | 40% | 81% | $0 | center 72.46, market mean 70.76, lead 0d |
| +11¢ | KXAAAGASD-26DEC23-3.3600 | Above 3.3600 | NO | 33¢ | 20% | 56% | $0 |  |
| +10¢ | KXHIGHAUS-26DEC22-B76.5 | 76° to 77° | YES | 2¢ | 23% | 12% | $0 | center 74.64, market mean 74.19, lead 0d |
| +10¢ | KXHIGHTSEA-26DEC22-B37.5 | 37° to 38° | NO | 8¢ | 49% | 82% | $0 | center 36.51, market mean 37.59, lead 0d |
| +9¢ | KXHIGHAUS-26DEC22-B74.5 | 74° to 75° | NO | 25¢ | 26% | 66% | $0 | center 74.64, market mean 74.19, lead 0d |
| +8¢ | KXHIGHMIA-26DEC23-B83.5 | 83° to 84° | NO | 31¢ | 32% | 61% | $0 | center 82.23, market mean 82.98, lead 1d |
| +8¢ | KXHIGHTNOLA-26DEC22-B72.5 | 72° to 73° | YES | 2¢ | 18% | 10% | $0 | center 72.26, market mean 70.63, lead 0d |
| +8¢ | KXHIGHTHOU-26DEC23-B72.5 | 72° to 73° | NO | 49¢ | 20% | 44% | $0 | center 70.4, market mean 72.2, lead 1d |
| +7¢ | KXHIGHPHIL-26DEC23-B67.5 | 67° to 68° | NO | 55¢ | 14% | 38% | $0 | center 64.13, market mean 66.83, lead 1d |
| +7¢ | KXHIGHTLV-26DEC22-B52.5 | 52° to 53° | YES | 2¢ | 32% | 9% | $0 | center 50.92, market mean 50.55, lead 0d |
| +7¢ | KXHIGHTMIN-26DEC23-B33.5 | 33° to 34° | NO | 41¢ | 28% | 52% | $0 | center 33.37, market mean 33.12, lead 1d |
| +7¢ | KXHIGHTOKC-26DEC23-T48 | 47° or below | NO | 38¢ | 27% | 55% | $0 | center 51.13, market mean 47.41, lead 1d |
| +7¢ | KXHIGHTLV-26DEC23-B46.5 | 46° to 47° | NO | 29¢ | 38% | 64% | $0 | center 46.42, market mean 46.26, lead 1d |
| +7¢ | KXHIGHTSATX-26DEC23-B62.5 | 62° to 63° | NO | 44¢ | 27% | 49% | $0 | center 62.31, market mean 62.56, lead 1d |
| +7¢ | KXHIGHTSFO-26DEC22-B55.5 | 55° to 56° | NO | 37¢ | 24% | 56% | $0 | center 53.29, market mean 54.92, lead 0d |
| +7¢ | KXHIGHDEN-26DEC23-B22.5 | 22° to 23° | NO | 55¢ | 17% | 38% | $0 | center 25.28, market mean 22.99, lead 1d |
| +6¢ | KXHIGHTPHX-26DEC22-B62.5 | 62° to 63° | NO | 3¢ | 70% | 91% | $0 | center 62.6, market mean 62.53, lead 0d |
| +6¢ | KXHIGHCHI-26DEC22-B59.5 | 59° to 60° | YES | 8¢ | 37% | 14% | $0 | center 59.08, market mean 57.59, lead 0d |
| +6¢ | KXHIGHTDAL-26DEC23-B60.5 | 60° to 61° | NO | 60¢ | 13% | 34% | $0 | center 60.57, market mean 60.88, lead 1d |
| +6¢ | KXHIGHDEN-26DEC23-B26.5 | 26° to 27° | YES | 4¢ | 30% | 10% | $0 | center 25.28, market mean 22.99, lead 1d |
| +6¢ | KXHIGHTSEA-26DEC22-B39.5 | 39° to 40° | YES | 8¢ | 21% | 14% | $0 | center 36.51, market mean 37.59, lead 0d |
| +6¢ | KXHIGHTSFO-26DEC23-B54.5 | 54° to 55° | NO | 42¢ | 30% | 52% | $0 | center 53.39, market mean 54.18, lead 1d |
| +5¢ | KXAAAGASW-26DEC28-3.3400 | Above 3.3400 | NO | 15¢ | 60% | 80% | $0 |  |
| +5¢ | KXHIGHTATL-26DEC23-B65.5 | 65° to 66° | NO | 64¢ | 23% | 31% | $100 | center 67.61, market mean 65.55, lead 1d |
| +4¢ | KXHIGHLAX-26DEC23-T62 | 61° or below | YES | 10¢ | 25% | 14% | $100 | center 62.89, market mean 63.24, lead 1d |
| +4¢ | KXHIGHTBOS-26DEC23-B55.5 | 55° to 56° | YES | 18¢ | 33% | 22% | $100 | center 54.73, market mean 52.42, lead 1d |
| +4¢ | KXHIGHCHI-26DEC23-B56.5 | 56° to 57° | NO | 63¢ | 25% | 33% | $100 | center 58.63, market mean 57.81, lead 1d |
| +4¢ | KXHIGHTATL-26DEC23-B69.5 | 69° to 70° | YES | 9¢ | 23% | 13% | $100 | center 67.61, market mean 65.55, lead 1d |
| +4¢ | KXHIGHTDAL-26DEC23-T58 | 57° or below | YES | 16¢ | 31% | 20% | $100 | center 60.57, market mean 60.88, lead 1d |
| +3¢ | KXHIGHTPHX-26DEC23-B56.5 | 56° to 57° | YES | 12¢ | 26% | 15% | $100 | center 54.59, market mean 53.77, lead 1d |
| +3¢ | KXHIGHTATL-26DEC23-T65 | 64° or below | NO | 76¢ | 10% | 21% | $100 | center 67.61, market mean 65.55, lead 1d |
| +3¢ | KXHIGHTSFO-26DEC23-T52 | 51° or below | YES | 8¢ | 20% | 11% | $100 | center 53.39, market mean 54.18, lead 1d |
