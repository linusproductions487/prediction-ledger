# Model vs. market

Scanned 2027-01-01 21:38 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXHIGHTOKC-27JAN02-B68.5 | 68° to 69° | NO | 60¢ | 19% | 30% | $100 | center 66.4, market mean 67.19, lead 1d |
| +8¢ | KXAAAGASM-27JAN31-3.40 | Above $3.40 | NO | 51¢ | 32% | 41% | $100 |  |
| +8¢ | KXAAAGASD-27JAN02-3.3400 | Above $3.3400 | YES | 3¢ | 20% | 11% | $100 |  |
| +7¢ | KXAAAGASM-27JAN31-3.50 | Above $3.50 | NO | 70¢ | 14% | 23% | $100 |  |
| +7¢ | KXAAAGASW-27JAN04-3.3400 | Above 3.3400 | NO | 48¢ | 35% | 45% | $100 |  |
| +7¢ | KXAAAGASM-27JAN31-3.60 | Above $3.60 | NO | 81¢ | 4% | 12% | $100 |  |
| +5¢ | KXHIGHCHI-27JAN02-B44.5 | 44° to 45° | YES | 6¢ | 21% | 11% | $100 | center 42.2, market mean 40.95, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +17¢ | KXHIGHAUS-27JAN01-B80.5 | 80° to 81° | NO | 4¢ | 27% | 79% | $0 | center 79.63, market mean 80.51, lead 0d |
| +17¢ | KXHIGHDEN-27JAN01-B63.5 | 63° to 64° | NO | 5¢ | 23% | 78% | $0 | center 62.6, market mean 63.38, lead 0d |
| +14¢ | KXHIGHTNOLA-27JAN01-B70.5 | 70° to 71° | NO | 3¢ | 36% | 83% | $0 | center 70.7, market mean 70.49, lead 0d |
| +14¢ | KXHIGHTHOU-27JAN01-B78.5 | 78° to 79° | NO | 2¢ | 41% | 84% | $0 | center 78.1, market mean 78.47, lead 0d |
| +14¢ | KXHIGHCHI-27JAN01-B45.5 | 45° to 46° | YES | 2¢ | 58% | 16% | $0 | center 44.6, market mean 43.61, lead 0d |
| +12¢ | KXHIGHTMIN-27JAN01-T36 | 35° or below | NO | 2¢ | 47% | 86% | $0 | center 35.5, market mean 34.65, lead 0d |
| +12¢ | KXHIGHMIA-27JAN02-B74.5 | 74° to 75° | NO | 24¢ | 28% | 64% | $0 | center 72.97, market mean 74.54, lead 1d |
| +12¢ | KXHIGHTOKC-27JAN01-B65.5 | 65° to 66° | NO | 8¢ | 37% | 80% | $0 | center 65.4, market mean 65.61, lead 0d |
| +11¢ | KXHIGHPHIL-27JAN01-B45.5 | 45° to 46° | NO | 12¢ | 41% | 77% | $0 | center 46.74, market mean 45.82, lead 0d |
| +11¢ | KXHIGHTATL-27JAN01-B58.5 | 58° to 59° | NO | 2¢ | 51% | 87% | $0 | center 59.0, market mean 58.5, lead 0d |
| +11¢ | KXHIGHTHOU-27JAN02-B77.5 | 77° to 78° | NO | 20¢ | 33% | 69% | $0 | center 76.51, market mean 77.27, lead 1d |
| +11¢ | KXHIGHTSATX-27JAN01-B81.5 | 81° to 82° | NO | 9¢ | 39% | 80% | $0 | center 82.4, market mean 81.52, lead 0d |
| +11¢ | KXHIGHTSATX-27JAN01-T82 | 83° or above | YES | 9¢ | 61% | 20% | $0 | center 82.4, market mean 81.52, lead 0d |
| +10¢ | KXHIGHTDAL-27JAN01-B77.5 | 77° to 78° | NO | 5¢ | 51% | 85% | $0 | center 77.86, market mean 77.5, lead 0d |
| +10¢ | KXHIGHTSFO-27JAN01-B51.5 | 51° to 52° | YES | 12¢ | 33% | 21% | $0 | center 52.99, market mean 53.8, lead 0d |
| +9¢ | KXAAAGASD-27JAN02-3.3300 | Above $3.3300 | NO | 2¢ | 61% | 89% | $0 |  |
| +9¢ | KXAAAGASW-27JAN04-3.3300 | Above 3.3300 | NO | 14¢ | 50% | 77% | $0 |  |
| +8¢ | KXHIGHAUS-27JAN02-B77.5 | 77° to 78° | NO | 49¢ | 16% | 42% | $0 | center 78.88, market mean 78.06, lead 1d |
| +8¢ | KXHIGHLAX-27JAN02-T62 | 61° or below | YES | 2¢ | 37% | 10% | $0 | center 62.15, market mean 63.11, lead 1d |
| +8¢ | KXHIGHTLV-27JAN01-T62 | 63° or above | YES | 10¢ | 47% | 18% | $0 | center 60.68, market mean 61.22, lead 0d |
| +8¢ | KXHIGHTSFO-27JAN01-B53.5 | 53° to 54° | NO | 38¢ | 42% | 54% | $0 | center 52.99, market mean 53.8, lead 0d |
| +8¢ | KXHIGHTMIN-27JAN02-T37 | 36° or below | NO | 18¢ | 43% | 74% | $0 | center 36.9, market mean 35.9, lead 1d |
| +8¢ | KXHIGHTATL-27JAN01-B60.5 | 60° to 61° | YES | 3¢ | 38% | 11% | $0 | center 59.0, market mean 58.5, lead 0d |
| +8¢ | KXHIGHTDC-27JAN02-B45.5 | 45° to 46° | NO | 32¢ | 35% | 60% | $0 | center 45.94, market mean 45.88, lead 1d |
| +8¢ | KXHIGHTLV-27JAN02-B55.5 | 55° to 56° | NO | 43¢ | 26% | 50% | $0 | center 54.43, market mean 55.32, lead 1d |
| +7¢ | KXHIGHNY-27JAN02-B42.5 | 42° to 43° | NO | 39¢ | 29% | 54% | $0 | center 42.16, market mean 41.98, lead 1d |
| +7¢ | KXHIGHLAX-27JAN02-B62.5 | 62° to 63° | NO | 30¢ | 37% | 63% | $0 | center 62.15, market mean 63.11, lead 1d |
| +7¢ | KXHIGHTDAL-27JAN01-B79.5 | 79° to 80° | YES | 3¢ | 34% | 10% | $0 | center 77.86, market mean 77.5, lead 0d |
| +7¢ | KXHIGHTLV-27JAN01-B61.5 | 61° to 62° | NO | 30¢ | 34% | 63% | $0 | center 60.68, market mean 61.22, lead 0d |
| +7¢ | KXHIGHTSFO-27JAN02-B56.5 | 56° to 57° | NO | 30¢ | 31% | 63% | $0 | center 55.34, market mean 56.86, lead 1d |
| +6¢ | KXHIGHTSFO-27JAN02-B54.5 | 54° to 55° | YES | 6¢ | 32% | 12% | $0 | center 55.34, market mean 56.86, lead 1d |
| +6¢ | KXHIGHTNOLA-27JAN01-B72.5 | 72° to 73° | YES | 2¢ | 28% | 8% | $0 | center 70.7, market mean 70.49, lead 0d |
| +6¢ | KXHIGHMIA-27JAN02-B72.5 | 72° to 73° | YES | 9¢ | 34% | 15% | $0 | center 72.97, market mean 74.54, lead 1d |
| +6¢ | KXHIGHPHIL-27JAN01-B47.5 | 47° to 48° | YES | 15¢ | 44% | 20% | $0 | center 46.74, market mean 45.82, lead 0d |
| +5¢ | KXHIGHTDAL-27JAN02-B74.5 | 74° to 75° | NO | 54¢ | 18% | 41% | $0 | center 76.16, market mean 75.25, lead 1d |
| +5¢ | KXHIGHCHI-27JAN02-B40.5 | 40° to 41° | NO | 45¢ | 30% | 50% | $0 | center 42.2, market mean 40.95, lead 1d |
| +5¢ | KXHIGHTSEA-27JAN02-B45.5 | 45° to 46° | NO | 42¢ | 29% | 53% | $0 | center 44.34, market mean 45.08, lead 1d |
| +4¢ | KXHIGHTDC-27JAN02-T45 | 44° or below | YES | 12¢ | 25% | 16% | $100 | center 45.94, market mean 45.88, lead 1d |
| +4¢ | KXHIGHNY-27JAN02-B44.5 | 44° to 45° | YES | 7¢ | 20% | 12% | $100 | center 42.16, market mean 41.98, lead 1d |
| +4¢ | KXHIGHTHOU-27JAN02-B75.5 | 75° to 76° | YES | 19¢ | 32% | 23% | $100 | center 76.51, market mean 77.27, lead 1d |
