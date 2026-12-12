# Model vs. market

Scanned 2026-12-12 21:38 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXAAAGASM-26DEC31-3.50 | Above 3.50 | YES | 4¢ | 27% | 15% | $100 |  |
| +10¢ | KXHIGHTOKC-26DEC13-T42 | 41° or below | NO | 71¢ | 8% | 19% | $100 | center 45.27, market mean 42.61, lead 1d |
| +7¢ | KXHIGHTDC-26DEC13-B57.5 | 57° to 58° | NO | 49¢ | 33% | 44% | $100 | center 57.73, market mean 57.09, lead 1d |
| +6¢ | KXHIGHTNOLA-26DEC13-T67 | 66° or below | NO | 74¢ | 10% | 19% | $100 | center 70.62, market mean 68.07, lead 1d |
| +6¢ | KXHIGHTPHX-26DEC13-T62 | 61° or below | NO | 58¢ | 29% | 36% | $100 | center 62.62, market mean 61.93, lead 1d |
| +6¢ | KXHIGHTLV-26DEC13-T50 | 49° or below | NO | 59¢ | 23% | 35% | $100 | center 51.03, market mean 49.77, lead 1d |
| +6¢ | KXHIGHTLV-26DEC13-B52.5 | 52° to 53° | YES | 11¢ | 29% | 17% | $100 | center 51.03, market mean 49.77, lead 1d |
| +6¢ | KXHIGHAUS-26DEC13-B62.5 | 62° to 63° | NO | 63¢ | 20% | 32% | $100 | center 63.48, market mean 62.23, lead 1d |
| +5¢ | KXHIGHLAX-26DEC13-B68.5 | 68° to 69° | NO | 54¢ | 32% | 41% | $100 | center 68.05, market mean 67.77, lead 1d |
| +5¢ | KXHIGHTBOS-26DEC13-B51.5 | 51° to 52° | NO | 54¢ | 31% | 41% | $100 | center 50.41, market mean 50.53, lead 1d |
| +5¢ | KXHIGHTDAL-26DEC13-B53.5 | 53° to 54° | NO | 71¢ | 12% | 24% | $100 | center 56.96, market mean 53.69, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +17¢ | KXHIGHTHOU-26DEC12-B75.5 | 75° to 76° | NO | 5¢ | 24% | 78% | $0 | center 75.61, market mean 75.53, lead 0d |
| +14¢ | KXHIGHTLV-26DEC12-B53.5 | 53° to 54° | NO | 2¢ | 38% | 83% | $0 | center 54.68, market mean 53.63, lead 0d |
| +14¢ | KXHIGHLAX-26DEC12-B67.5 | 67° to 68° | NO | 6¢ | 35% | 80% | $0 | center 68.85, market mean 67.7, lead 0d |
| +13¢ | KXHIGHTOKC-26DEC12-B54.5 | 54° to 55° | NO | 15¢ | 26% | 72% | $0 | center 56.32, market mean 54.84, lead 0d |
| +13¢ | KXHIGHTNOLA-26DEC12-B68.5 | 68° to 69° | NO | 11¢ | 21% | 76% | $0 | center 69.8, market mean 68.53, lead 0d |
| +11¢ | KXHIGHTSFO-26DEC12-B57.5 | 57° to 58° | NO | 10¢ | 41% | 79% | $0 | center 56.55, market mean 57.57, lead 0d |
| +11¢ | KXAAAGASD-26DEC13-3.4250 | Above 3.4250 | YES | 4¢ | 50% | 15% | $0 |  |
| +11¢ | KXHIGHTSEA-26DEC12-B43.5 | 43° to 44° | NO | 9¢ | 45% | 80% | $0 | center 43.56, market mean 43.67, lead 0d |
| +10¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 9¢ | 50% | 19% | $0 |  |
| +10¢ | KXHIGHTOKC-26DEC12-B56.5 | 56° to 57° | YES | 14¢ | 54% | 24% | $0 | center 56.32, market mean 54.84, lead 0d |
| +9¢ | KXHIGHDEN-26DEC12-B34.5 | 34° to 35° | YES | 8¢ | 28% | 17% | $0 | center 35.7, market mean 36.29, lead 0d |
| +9¢ | KXHIGHTLV-26DEC12-B55.5 | 55° to 56° | YES | 3¢ | 40% | 12% | $0 | center 54.68, market mean 53.63, lead 0d |
| +9¢ | KXHIGHTSATX-26DEC13-T68 | 67° or below | NO | 16¢ | 46% | 75% | $0 | center 67.91, market mean 66.9, lead 1d |
| +9¢ | KXHIGHTATL-26DEC13-T57 | 56° or below | NO | 34¢ | 23% | 57% | $0 | center 58.89, market mean 56.42, lead 1d |
| +9¢ | KXAAAGASW-26DEC14-3.4200 | Above 3.4200 | YES | 10¢ | 47% | 19% | $0 |  |
| +9¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | YES | 35¢ | 73% | 44% | $0 |  |
| +9¢ | KXHIGHPHIL-26DEC13-B56.5 | 56° to 57° | NO | 25¢ | 35% | 66% | $0 | center 55.56, market mean 56.69, lead 1d |
| +9¢ | KXAAAGASW-26DEC14-3.4250 | Above 3.4250 | YES | 2¢ | 38% | 11% | $0 |  |
| +8¢ | KXHIGHTSEA-26DEC12-B45.5 | 45° to 46° | YES | 10¢ | 29% | 18% | $0 | center 43.56, market mean 43.67, lead 0d |
| +8¢ | KXHIGHTSFO-26DEC12-B55.5 | 55° to 56° | YES | 5¢ | 40% | 13% | $0 | center 56.55, market mean 57.57, lead 0d |
| +8¢ | KXHIGHTSFO-26DEC13-B57.5 | 57° to 58° | NO | 32¢ | 33% | 60% | $0 | center 56.85, market mean 57.7, lead 1d |
| +8¢ | KXHIGHLAX-26DEC12-B69.5 | 69° to 70° | YES | 7¢ | 41% | 15% | $0 | center 68.85, market mean 67.7, lead 0d |
| +7¢ | KXHIGHTNOLA-26DEC12-B70.5 | 70° to 71° | YES | 6¢ | 43% | 13% | $0 | center 69.8, market mean 68.53, lead 0d |
| +7¢ | KXAAAGASD-26DEC13-3.4200 | Above 3.4200 | NO | 2¢ | 67% | 91% | $0 |  |
| +7¢ | KXHIGHMIA-26DEC13-B81.5 | 81° to 82° | NO | 37¢ | 33% | 56% | $0 | center 82.66, market mean 82.2, lead 1d |
| +7¢ | KXHIGHNY-26DEC13-B55.5 | 55° to 56° | NO | 38¢ | 32% | 55% | $0 | center 54.4, market mean 55.0, lead 1d |
| +7¢ | KXHIGHTPHX-26DEC12-B66.5 | 66° to 67° | NO | 38¢ | 23% | 55% | $0 | center 68.72, market mean 67.26, lead 0d |
| +7¢ | KXHIGHCHI-26DEC13-B44.5 | 44° to 45° | NO | 51¢ | 20% | 42% | $0 | center 45.82, market mean 44.78, lead 1d |
| +6¢ | KXHIGHAUS-26DEC12-B78.5 | 78° to 79° | NO | 12¢ | 53% | 82% | $0 | center 79.0, market mean 78.67, lead 0d |
| +6¢ | KXHIGHPHIL-26DEC13-B54.5 | 54° to 55° | YES | 7¢ | 33% | 13% | $0 | center 55.56, market mean 56.69, lead 1d |
| +6¢ | KXHIGHDEN-26DEC12-B36.5 | 36° to 37° | NO | 9¢ | 61% | 85% | $0 | center 35.7, market mean 36.29, lead 0d |
| +6¢ | KXHIGHDEN-26DEC13-B34.5 | 34° to 35° | NO | 36¢ | 35% | 58% | $0 | center 34.3, market mean 34.95, lead 1d |
| +5¢ | KXHIGHTSEA-26DEC13-B47.5 | 47° to 48° | NO | 49¢ | 23% | 46% | $0 | center 49.51, market mean 48.2, lead 1d |
| +5¢ | KXHIGHAUS-26DEC12-B80.5 | 80° to 81° | YES | 10¢ | 38% | 15% | $0 | center 79.0, market mean 78.67, lead 0d |
| +4¢ | KXHIGHLAX-26DEC13-B66.5 | 66° to 67° | NO | 61¢ | 27% | 35% | $100 | center 68.05, market mean 67.77, lead 1d |
| +3¢ | KXHIGHTPHX-26DEC13-B64.5 | 64° to 65° | YES | 14¢ | 25% | 17% | $100 | center 62.62, market mean 61.93, lead 1d |
| +3¢ | KXHIGHDEN-26DEC13-B32.5 | 32° to 33° | YES | 12¢ | 24% | 15% | $100 | center 34.3, market mean 34.95, lead 1d |
| +2¢ | KXHIGHTSFO-26DEC13-B55.5 | 55° to 56° | YES | 18¢ | 30% | 20% | $100 | center 56.85, market mean 57.7, lead 1d |
| +2¢ | KXHIGHLAX-26DEC13-B70.5 | 70° to 71° | YES | 11¢ | 20% | 13% | $100 | center 68.05, market mean 67.77, lead 1d |
| +2¢ | KXHIGHNY-26DEC13-T53 | 52° or below | YES | 8¢ | 19% | 10% | $100 | center 54.4, market mean 55.0, lead 1d |
