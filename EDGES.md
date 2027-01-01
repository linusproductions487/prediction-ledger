# Model vs. market

Scanned 2027-01-01 19:46 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +8¢ | KXHIGHMIA-27JAN02-B72.5 | 72° to 73° | YES | 14¢ | 34% | 22% | $100 | center 73.02, market mean 74.48, lead 1d |
| +8¢ | KXAAAGASM-27JAN31-3.40 | Above $3.40 | NO | 52¢ | 32% | 40% | $100 |  |
| +7¢ | KXAAAGASD-27JAN02-3.3400 | Above $3.3400 | YES | 5¢ | 20% | 12% | $100 |  |
| +7¢ | KXAAAGASM-27JAN31-3.50 | Above $3.50 | NO | 71¢ | 14% | 22% | $100 |  |
| +6¢ | KXHIGHCHI-27JAN02-B40.5 | 40° to 41° | NO | 53¢ | 29% | 41% | $100 | center 42.2, market mean 41.01, lead 1d |
| +6¢ | KXHIGHTDAL-27JAN02-B74.5 | 74° to 75° | NO | 65¢ | 19% | 29% | $100 | center 76.11, market mean 75.27, lead 1d |
| +5¢ | KXAAAGASM-27JAN31-3.60 | Above $3.60 | NO | 83¢ | 4% | 12% | $100 |  |
| +5¢ | KXHIGHCHI-27JAN02-B44.5 | 44° to 45° | YES | 6¢ | 21% | 11% | $100 | center 42.2, market mean 41.01, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +16¢ | KXHIGHCHI-27JAN01-B43.5 | 43° to 44° | NO | 7¢ | 27% | 78% | $0 | center 44.6, market mean 43.7, lead 0d |
| +14¢ | KXHIGHTMIN-27JAN01-T36 | 35° or below | NO | 3¢ | 39% | 83% | $0 | center 35.8, market mean 34.65, lead 0d |
| +14¢ | KXHIGHTSEA-27JAN01-B47.5 | 47° to 48° | YES | 5¢ | 61% | 19% | $0 | center 47.09, market mean 49.64, lead 0d |
| +13¢ | KXHIGHLAX-27JAN01-B63.5 | 63° to 64° | NO | 2¢ | 46% | 85% | $0 | center 63.75, market mean 63.55, lead 0d |
| +12¢ | KXHIGHTHOU-27JAN01-B78.5 | 78° to 79° | NO | 4¢ | 43% | 84% | $0 | center 76.51, market mean 78.51, lead 0d |
| +12¢ | KXHIGHTBOS-27JAN01-B41.5 | 41° to 42° | NO | 3¢ | 44% | 85% | $0 | center 41.32, market mean 41.55, lead 0d |
| +12¢ | KXHIGHNY-27JAN01-B44.5 | 44° to 45° | NO | 3¢ | 48% | 85% | $0 | center 44.1, market mean 44.55, lead 0d |
| +12¢ | KXHIGHTDAL-27JAN01-B77.5 | 77° to 78° | NO | 12¢ | 39% | 77% | $0 | center 77.51, market mean 77.63, lead 0d |
| +11¢ | KXHIGHMIA-27JAN02-B74.5 | 74° to 75° | NO | 23¢ | 28% | 66% | $0 | center 73.02, market mean 74.48, lead 1d |
| +11¢ | KXHIGHTBOS-27JAN01-B43.5 | 43° to 44° | YES | 2¢ | 25% | 13% | $0 | center 41.32, market mean 41.55, lead 0d |
| +11¢ | KXHIGHTHOU-27JAN02-B77.5 | 77° to 78° | NO | 23¢ | 32% | 66% | $0 | center 76.51, market mean 77.19, lead 1d |
| +11¢ | KXHIGHTDC-27JAN01-B51.5 | 51° to 52° | YES | 2¢ | 24% | 13% | $0 | center 49.49, market mean 49.39, lead 0d |
| +10¢ | KXHIGHTMIN-27JAN02-T37 | 36° or below | NO | 17¢ | 38% | 72% | $0 | center 37.2, market mean 35.95, lead 1d |
| +10¢ | KXHIGHCHI-27JAN01-B45.5 | 45° to 46° | YES | 7¢ | 49% | 17% | $0 | center 44.6, market mean 43.7, lead 0d |
| +10¢ | KXHIGHTSATX-27JAN01-B81.5 | 81° to 82° | NO | 36¢ | 16% | 54% | $0 | center 77.99, market mean 80.9, lead 0d |
| +10¢ | KXHIGHTSEA-27JAN01-B49.5 | 49° to 50° | NO | 21¢ | 31% | 69% | $0 | center 47.09, market mean 49.64, lead 0d |
| +10¢ | KXHIGHTSATX-27JAN01-B79.5 | 79° to 80° | YES | 29¢ | 50% | 39% | $0 | center 77.99, market mean 80.9, lead 0d |
| +10¢ | KXHIGHNY-27JAN01-B46.5 | 46° to 47° | YES | 2¢ | 22% | 12% | $0 | center 44.1, market mean 44.55, lead 0d |
| +9¢ | KXHIGHTLV-27JAN01-B61.5 | 61° to 62° | NO | 42¢ | 38% | 49% | $0 | center 60.48, market mean 61.48, lead 0d |
| +9¢ | KXHIGHTSFO-27JAN02-B56.5 | 56° to 57° | NO | 25¢ | 31% | 66% | $0 | center 55.39, market mean 56.79, lead 1d |
| +9¢ | KXHIGHAUS-27JAN01-B78.5 | 78° to 79° | NO | 36¢ | 20% | 55% | $0 | center 79.63, market mean 78.76, lead 0d |
| +9¢ | KXHIGHTSFO-27JAN01-B53.5 | 53° to 54° | NO | 41¢ | 40% | 50% | $0 | center 53.54, market mean 54.08, lead 0d |
| +9¢ | KXHIGHLAX-27JAN01-B65.5 | 65° to 66° | YES | 2¢ | 39% | 11% | $0 | center 63.75, market mean 63.55, lead 0d |
| +9¢ | KXHIGHTNOLA-27JAN01-B70.5 | 70° to 71° | NO | 21¢ | 37% | 70% | $0 | center 70.6, market mean 70.82, lead 0d |
| +9¢ | KXHIGHTDC-27JAN01-B49.5 | 49° to 50° | NO | 8¢ | 56% | 83% | $0 | center 49.49, market mean 49.39, lead 0d |
| +9¢ | KXHIGHTHOU-27JAN01-B80.5 | 80° to 81° | YES | 3¢ | 21% | 12% | $0 | center 76.51, market mean 78.51, lead 0d |
| +9¢ | KXAAAGASD-27JAN02-3.3300 | Above $3.3300 | NO | 3¢ | 61% | 88% | $0 |  |
| +8¢ | KXHIGHLAX-27JAN02-T62 | 61° or below | YES | 2¢ | 37% | 10% | $0 | center 62.15, market mean 63.25, lead 1d |
| +8¢ | KXHIGHTSFO-27JAN01-B51.5 | 51° to 52° | YES | 8¢ | 26% | 16% | $0 | center 53.54, market mean 54.08, lead 0d |
| +8¢ | KXAAAGASW-27JAN04-3.3300 | Above 3.3300 | NO | 13¢ | 50% | 79% | $0 |  |
| +8¢ | KXHIGHTDAL-27JAN01-B79.5 | 79° to 80° | YES | 9¢ | 25% | 17% | $0 | center 77.51, market mean 77.63, lead 0d |
| +8¢ | KXHIGHTPHX-27JAN01-B76.5 | 76° to 77° | NO | 23¢ | 37% | 69% | $0 | center 75.25, market mean 76.43, lead 0d |
| +8¢ | KXHIGHDEN-27JAN01-B61.5 | 61° to 62° | NO | 37¢ | 30% | 55% | $0 | center 59.54, market mean 62.13, lead 0d |
| +7¢ | KXHIGHMIA-27JAN01-B74.5 | 74° to 75° | NO | 15¢ | 51% | 78% | $0 | center 75.2, market mean 74.69, lead 0d |
| +7¢ | KXHIGHMIA-27JAN01-B76.5 | 76° to 77° | YES | 12¢ | 41% | 19% | $0 | center 75.2, market mean 74.69, lead 0d |
| +7¢ | KXHIGHNY-27JAN02-B42.5 | 42° to 43° | NO | 40¢ | 31% | 53% | $0 | center 42.16, market mean 41.97, lead 1d |
| +6¢ | KXHIGHTLV-27JAN01-T62 | 63° or above | YES | 24¢ | 40% | 31% | $0 | center 60.48, market mean 61.48, lead 0d |
| +6¢ | KXHIGHTLV-27JAN02-B55.5 | 55° to 56° | NO | 40¢ | 26% | 53% | $0 | center 54.78, market mean 55.37, lead 1d |
| +6¢ | KXHIGHAUS-27JAN02-B77.5 | 77° to 78° | NO | 53¢ | 18% | 41% | $0 | center 78.88, market mean 77.78, lead 1d |
| +6¢ | KXHIGHTBOS-27JAN02-B39.5 | 39° to 40° | NO | 43¢ | 31% | 51% | $0 | center 40.47, market mean 39.28, lead 1d |
