# Model vs. market

Scanned 2027-01-02 13:33 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXAAAGASM-27JAN31-3.90 | Above $3.90 | NO | 78¢ | 0% | 11% | $100 |  |
| +8¢ | KXAAAGASM-27JAN31-4.00 | Above $4.00 | NO | 83¢ | 0% | 9% | $100 |  |
| +6¢ | KXAAAGASD-27JAN03-3.3400 | Above $3.3400 | YES | 7¢ | 21% | 13% | $100 |  |
| +6¢ | KXAAAGASM-27JAN31-3.20 | Above $3.20 | NO | 8¢ | 80% | 86% | $100 |  |
| +5¢ | KXAAAGASM-27JAN31-4.10 | Above $4.10 | NO | 89¢ | 0% | 6% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +14¢ | KXHIGHTPHX-27JAN02-B66.5 | 66° to 67° | NO | 12¢ | 29% | 74% | $0 | center 65.75, market mean 66.65, lead 0d |
| +12¢ | KXAAAGASM-27JAN31-3.50 | Above $3.50 | NO | 33¢ | 13% | 55% | $0 |  |
| +12¢ | KXHIGHLAX-27JAN02-T62 | 61° or below | YES | 13¢ | 37% | 25% | $0 | center 62.15, market mean 62.78, lead 0d |
| +12¢ | KXAAAGASM-27JAN31-3.60 | Above $3.60 | NO | 47¢ | 4% | 41% | $0 |  |
| +12¢ | KXHIGHAUS-27JAN02-T77 | 76° or below | YES | 6¢ | 30% | 18% | $0 | center 78.59, market mean 78.59, lead 0d |
| +12¢ | KXHIGHTBOS-27JAN02-B37.5 | 37° to 38° | NO | 51¢ | 26% | 38% | $0 | center 39.4, market mean 38.57, lead 0d |
| +11¢ | KXHIGHMIA-27JAN02-B72.5 | 72° to 73° | YES | 8¢ | 31% | 19% | $0 | center 73.84, market mean 74.72, lead 0d |
| +10¢ | KXAAAGASM-27JAN31-3.40 | Above $3.40 | NO | 21¢ | 32% | 68% | $0 |  |
| +10¢ | KXHIGHTNOLA-27JAN02-B70.5 | 70° to 71° | YES | 2¢ | 23% | 12% | $0 | center 72.8, market mean 73.42, lead 0d |
| +10¢ | KXHIGHAUS-27JAN02-B79.5 | 79° to 80° | NO | 55¢ | 23% | 35% | $0 | center 78.59, market mean 78.59, lead 0d |
| +10¢ | KXHIGHTHOU-27JAN02-B77.5 | 77° to 78° | NO | 18¢ | 38% | 72% | $0 | center 77.24, market mean 77.49, lead 0d |
| +10¢ | KXHIGHTSFO-27JAN02-B56.5 | 56° to 57° | NO | 23¢ | 34% | 67% | $0 | center 55.39, market mean 56.73, lead 0d |
| +9¢ | KXHIGHTNOLA-27JAN02-B74.5 | 74° to 75° | NO | 55¢ | 26% | 36% | $0 | center 72.8, market mean 73.42, lead 0d |
| +9¢ | KXAAAGASM-27JAN31-3.70 | Above $3.70 | NO | 61¢ | 1% | 30% | $0 |  |
| +9¢ | KXHIGHNY-27JAN02-B42.5 | 42° to 43° | NO | 29¢ | 35% | 62% | $0 | center 41.86, market mean 42.21, lead 0d |
| +9¢ | KXHIGHCHI-27JAN02-B42.5 | 42° to 43° | NO | 52¢ | 30% | 39% | $0 | center 41.54, market mean 41.46, lead 0d |
| +9¢ | KXAAAGASW-27JAN04-3.3300 | Above 3.3300 | NO | 9¢ | 55% | 82% | $0 |  |
| +8¢ | KXHIGHTBOS-27JAN02-B41.5 | 41° to 42° | YES | 5¢ | 22% | 13% | $0 | center 39.4, market mean 38.57, lead 0d |
| +8¢ | KXHIGHTDC-27JAN02-B45.5 | 45° to 46° | NO | 44¢ | 37% | 48% | $0 | center 44.68, market mean 45.3, lead 0d |
| +8¢ | KXHIGHMIA-27JAN02-B74.5 | 74° to 75° | NO | 28¢ | 36% | 64% | $0 | center 73.84, market mean 74.72, lead 0d |
| +8¢ | KXHIGHAUS-27JAN02-B81.5 | 81° to 82° | YES | 6¢ | 23% | 14% | $0 | center 78.59, market mean 78.59, lead 0d |
| +8¢ | KXHIGHTOKC-27JAN02-B64.5 | 64° to 65° | YES | 5¢ | 21% | 13% | $0 | center 66.53, market mean 68.21, lead 0d |
| +8¢ | KXHIGHTHOU-27JAN02-B75.5 | 75° to 76° | YES | 10¢ | 27% | 18% | $0 | center 77.24, market mean 77.49, lead 0d |
| +7¢ | KXAAAGASM-27JAN31-3.30 | Above $3.30 | NO | 12¢ | 58% | 81% | $0 |  |
| +7¢ | KXHIGHTSATX-27JAN02-B74.5 | 74° to 75° | YES | 2¢ | 17% | 9% | $0 | center 77.22, market mean 77.94, lead 0d |
| +7¢ | KXAAAGASM-27JAN31-3.80 | Above $3.80 | NO | 70¢ | 0% | 23% | $0 |  |
| +7¢ | KXHIGHTSEA-27JAN02-B43.5 | 43° to 44° | NO | 53¢ | 32% | 40% | $0 | center 44.69, market mean 44.5, lead 0d |
| +7¢ | KXHIGHTDAL-27JAN02-B76.5 | 76° to 77° | NO | 63¢ | 22% | 30% | $0 | center 76.41, market mean 75.51, lead 0d |
| +7¢ | KXHIGHLAX-27JAN02-B62.5 | 62° to 63° | NO | 34¢ | 38% | 59% | $0 | center 62.15, market mean 62.78, lead 0d |
| +7¢ | KXHIGHTNOLA-27JAN02-B72.5 | 72° to 73° | NO | 49¢ | 37% | 44% | $0 | center 72.8, market mean 73.42, lead 0d |
| +7¢ | KXHIGHTMIN-27JAN02-T37 | 36° or below | NO | 32¢ | 35% | 61% | $0 | center 37.25, market mean 36.21, lead 0d |
| +7¢ | KXHIGHCHI-27JAN02-B44.5 | 44° to 45° | YES | 2¢ | 16% | 9% | $0 | center 41.54, market mean 41.46, lead 0d |
| +7¢ | KXHIGHTSFO-27JAN02-B54.5 | 54° to 55° | YES | 7¢ | 35% | 14% | $0 | center 55.39, market mean 56.73, lead 0d |
| +6¢ | KXHIGHTOKC-27JAN02-B68.5 | 68° to 69° | NO | 52¢ | 21% | 42% | $0 | center 66.53, market mean 68.21, lead 0d |
| +6¢ | KXHIGHPHIL-27JAN02-B43.5 | 43° to 44° | NO | 35¢ | 38% | 59% | $0 | center 43.21, market mean 43.19, lead 0d |
| +6¢ | KXHIGHTATL-27JAN02-B63.5 | 63° to 64° | NO | 66¢ | 21% | 28% | $0 | center 61.37, market mean 62.71, lead 0d |
| +6¢ | KXHIGHNY-27JAN02-B40.5 | 40° to 41° | YES | 21¢ | 33% | 27% | $0 | center 41.86, market mean 42.21, lead 0d |
| +6¢ | KXHIGHTLV-27JAN02-T53 | 52° or below | YES | 8¢ | 20% | 14% | $0 | center 54.83, market mean 54.59, lead 0d |
| +6¢ | KXHIGHTLV-27JAN02-B53.5 | 53° to 54° | NO | 62¢ | 24% | 32% | $0 | center 54.83, market mean 54.59, lead 0d |
| +6¢ | KXHIGHAUS-27JAN02-B77.5 | 77° to 78° | NO | 59¢ | 15% | 36% | $0 | center 78.59, market mean 78.59, lead 0d |
