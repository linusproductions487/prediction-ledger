# Model vs. market

Scanned 2027-01-02 05:59 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +9¢ | KXHIGHLAX-27JAN02-T62 | 61° or below | YES | 16¢ | 37% | 25% | $100 | center 62.15, market mean 62.81, lead 1d |
| +8¢ | KXAAAGASM-27JAN31-3.90 | Above $3.90 | NO | 81¢ | 0% | 11% | $100 |  |
| +7¢ | KXAAAGASM-27JAN31-3.20 | Above $3.20 | NO | 7¢ | 79% | 86% | $100 |  |
| +6¢ | KXHIGHTOKC-27JAN02-B68.5 | 68° to 69° | NO | 59¢ | 23% | 35% | $100 | center 66.85, market mean 67.83, lead 1d |
| +6¢ | KXAAAGASM-27JAN31-4.00 | Above $4.00 | NO | 88¢ | 0% | 6% | $100 |  |
| +5¢ | KXHIGHCHI-27JAN02-B40.5 | 40° to 41° | NO | 54¢ | 30% | 41% | $100 | center 42.1, market mean 41.19, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXHIGHMIA-27JAN02-B74.5 | 74° to 75° | NO | 22¢ | 32% | 67% | $0 | center 73.27, market mean 74.52, lead 0d |
| +11¢ | KXHIGHTSFO-27JAN02-B56.5 | 56° to 57° | NO | 24¢ | 30% | 65% | $0 | center 55.19, market mean 56.78, lead 1d |
| +11¢ | KXAAAGASM-27JAN31-3.50 | Above $3.50 | NO | 38¢ | 14% | 51% | $0 |  |
| +10¢ | KXHIGHTDAL-27JAN02-B74.5 | 74° to 75° | NO | 36¢ | 20% | 53% | $0 | center 76.31, market mean 75.05, lead 1d |
| +10¢ | KXHIGHTHOU-27JAN02-B77.5 | 77° to 78° | NO | 20¢ | 36% | 70% | $0 | center 77.21, market mean 77.3, lead 1d |
| +10¢ | KXHIGHTDC-27JAN02-T45 | 44° or below | YES | 19¢ | 40% | 29% | $0 | center 44.89, market mean 45.51, lead 0d |
| +10¢ | KXHIGHTMIN-27JAN02-T37 | 36° or below | NO | 17¢ | 41% | 73% | $0 | center 37.0, market mean 35.91, lead 1d |
| +10¢ | KXAAAGASW-27JAN04-3.3300 | Above 3.3300 | NO | 10¢ | 50% | 80% | $0 |  |
| +9¢ | KXAAAGASM-27JAN31-3.40 | Above $3.40 | NO | 29¢ | 32% | 62% | $0 |  |
| +9¢ | KXAAAGASM-27JAN31-3.60 | Above $3.60 | NO | 55¢ | 4% | 36% | $0 |  |
| +9¢ | KXAAAGASW-27JAN04-3.3400 | Above 3.3400 | NO | 26¢ | 35% | 65% | $0 |  |
| +9¢ | KXHIGHPHIL-27JAN02-B43.5 | 43° to 44° | NO | 43¢ | 38% | 48% | $0 | center 43.59, market mean 43.07, lead 0d |
| +8¢ | KXHIGHNY-27JAN02-B44.5 | 44° to 45° | YES | 4¢ | 21% | 12% | $0 | center 42.21, market mean 41.94, lead 0d |
| +8¢ | KXHIGHAUS-27JAN02-B77.5 | 77° to 78° | NO | 44¢ | 18% | 48% | $0 | center 79.18, market mean 78.34, lead 1d |
| +8¢ | KXHIGHTATL-27JAN02-B63.5 | 63° to 64° | NO | 65¢ | 18% | 27% | $0 | center 60.61, market mean 62.39, lead 0d |
| +8¢ | KXAAAGASW-27JAN04-3.3200 | Above 3.3200 | NO | 2¢ | 65% | 90% | $0 |  |
| +8¢ | KXHIGHTDC-27JAN02-B45.5 | 45° to 46° | NO | 29¢ | 38% | 63% | $0 | center 44.89, market mean 45.51, lead 0d |
| +8¢ | KXHIGHTBOS-27JAN02-B39.5 | 39° to 40° | NO | 47¢ | 35% | 45% | $0 | center 39.12, market mean 38.93, lead 0d |
| +7¢ | KXHIGHPHIL-27JAN02-B45.5 | 45° to 46° | YES | 10¢ | 25% | 17% | $0 | center 43.59, market mean 43.07, lead 0d |
| +7¢ | KXAAAGASM-27JAN31-3.70 | Above $3.70 | NO | 67¢ | 1% | 26% | $0 |  |
| +7¢ | KXHIGHLAX-27JAN02-B62.5 | 62° to 63° | NO | 34¢ | 37% | 59% | $0 | center 62.15, market mean 62.81, lead 1d |
| +7¢ | KXHIGHTLV-27JAN02-B55.5 | 55° to 56° | NO | 44¢ | 26% | 49% | $0 | center 54.23, market mean 55.3, lead 1d |
| +7¢ | KXAAAGASM-27JAN31-3.30 | Above $3.30 | NO | 13¢ | 57% | 80% | $0 |  |
| +7¢ | KXHIGHNY-27JAN02-B42.5 | 42° to 43° | NO | 39¢ | 33% | 54% | $0 | center 42.21, market mean 41.94, lead 0d |
| +6¢ | KXHIGHTSFO-27JAN02-B54.5 | 54° to 55° | YES | 6¢ | 33% | 12% | $0 | center 55.19, market mean 56.78, lead 1d |
| +6¢ | KXHIGHTBOS-27JAN02-B41.5 | 41° to 42° | YES | 8¢ | 21% | 14% | $0 | center 39.12, market mean 38.93, lead 0d |
| +6¢ | KXHIGHMIA-27JAN02-B72.5 | 72° to 73° | YES | 11¢ | 36% | 17% | $0 | center 73.27, market mean 74.52, lead 0d |
| +5¢ | KXHIGHTATL-27JAN02-B57.5 | 57° to 58° | YES | 4¢ | 15% | 9% | $0 | center 60.61, market mean 62.39, lead 0d |
| +4¢ | KXHIGHCHI-27JAN02-B44.5 | 44° to 45° | YES | 7¢ | 21% | 11% | $100 | center 42.1, market mean 41.19, lead 1d |
| +4¢ | KXHIGHAUS-27JAN02-T77 | 76° or below | YES | 10¢ | 23% | 14% | $100 | center 79.18, market mean 78.34, lead 1d |
| +3¢ | KXHIGHTHOU-27JAN02-B79.5 | 79° to 80° | YES | 10¢ | 21% | 13% | $100 | center 77.21, market mean 77.3, lead 1d |
| +2¢ | KXHIGHTMIN-27JAN02-B37.5 | 37° to 38° | YES | 21¢ | 33% | 23% | $100 | center 37.0, market mean 35.91, lead 1d |
| +2¢ | KXHIGHTPHX-27JAN02-B68.5 | 68° to 69° | NO | 83¢ | 6% | 15% | $100 | center 64.75, market mean 65.99, lead 1d |
| +2¢ | KXHIGHAUS-27JAN02-B79.5 | 79° to 80° | NO | 70¢ | 21% | 28% | $100 | center 79.18, market mean 78.34, lead 1d |
| +2¢ | KXHIGHTSATX-27JAN02-B76.5 | 76° to 77° | NO | 58¢ | 28% | 40% | $100 | center 77.14, market mean 77.4, lead 1d |
| +2¢ | KXHIGHTLV-27JAN02-T53 | 52° or below | YES | 12¢ | 26% | 14% | $100 | center 54.23, market mean 55.3, lead 1d |
| +1¢ | KXHIGHAUS-27JAN02-B81.5 | 81° to 82° | YES | 13¢ | 24% | 14% | $100 | center 79.18, market mean 78.34, lead 1d |
| +0¢ | KXHIGHTSATX-27JAN02-B74.5 | 74° to 75° | YES | 12¢ | 20% | 12% | $100 | center 77.14, market mean 77.4, lead 1d |
| -0¢ | KXHIGHTHOU-27JAN02-B75.5 | 75° to 76° | YES | 20¢ | 27% | 20% | $100 | center 77.21, market mean 77.3, lead 1d |
| -1¢ | KXHIGHTPHX-27JAN02-B64.5 | 64° to 65° | YES | 35¢ | 40% | 34% | $100 | center 64.75, market mean 65.99, lead 1d |
