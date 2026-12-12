# Model vs. market

Scanned 2026-12-12 21:59 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +11¢ | KXAAAGASM-26DEC31-3.50 | Above 3.50 | YES | 4¢ | 27% | 15% | $100 |  |
| +9¢ | KXHIGHTOKC-26DEC13-T42 | 41° or below | NO | 73¢ | 6% | 18% | $100 | center 45.27, market mean 42.63, lead 1d |
| +8¢ | KXHIGHTLV-26DEC13-T50 | 49° or below | NO | 57¢ | 23% | 35% | $100 | center 51.03, market mean 49.78, lead 1d |
| +7¢ | KXHIGHTDC-26DEC13-B57.5 | 57° to 58° | NO | 49¢ | 33% | 44% | $100 | center 57.73, market mean 57.06, lead 1d |
| +7¢ | KXHIGHTPHX-26DEC13-T62 | 61° or below | NO | 58¢ | 28% | 35% | $100 | center 62.62, market mean 61.92, lead 1d |
| +6¢ | KXHIGHTLV-26DEC13-B52.5 | 52° to 53° | YES | 11¢ | 29% | 17% | $100 | center 51.03, market mean 49.78, lead 1d |
| +6¢ | KXHIGHAUS-26DEC13-B62.5 | 62° to 63° | NO | 63¢ | 21% | 31% | $100 | center 63.48, market mean 62.23, lead 1d |
| +6¢ | KXHIGHLAX-26DEC13-B68.5 | 68° to 69° | NO | 54¢ | 31% | 40% | $100 | center 68.05, market mean 67.78, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +15¢ | KXHIGHLAX-26DEC12-B67.5 | 67° to 68° | NO | 5¢ | 32% | 80% | $0 | center 69.05, market mean 67.68, lead 0d |
| +15¢ | KXHIGHTNOLA-26DEC12-B68.5 | 68° to 69° | NO | 9¢ | 21% | 76% | $0 | center 69.8, market mean 68.52, lead 0d |
| +14¢ | KXHIGHTLV-26DEC12-B53.5 | 53° to 54° | NO | 2¢ | 39% | 84% | $0 | center 54.63, market mean 53.63, lead 0d |
| +13¢ | KXHIGHTOKC-26DEC12-B54.5 | 54° to 55° | NO | 11¢ | 25% | 76% | $0 | center 56.32, market mean 54.65, lead 0d |
| +13¢ | KXHIGHTOKC-26DEC12-B56.5 | 56° to 57° | YES | 4¢ | 57% | 17% | $0 | center 56.32, market mean 54.65, lead 0d |
| +11¢ | KXAAAGASD-26DEC13-3.4250 | Above 3.4250 | YES | 5¢ | 50% | 16% | $0 |  |
| +11¢ | KXHIGHTSEA-26DEC12-B43.5 | 43° to 44° | NO | 9¢ | 45% | 80% | $0 | center 43.56, market mean 43.67, lead 0d |
| +10¢ | KXHIGHTSATX-26DEC13-T68 | 67° or below | NO | 16¢ | 41% | 74% | $0 | center 67.91, market mean 66.91, lead 1d |
| +10¢ | KXHIGHTSFO-26DEC12-B57.5 | 57° to 58° | NO | 12¢ | 41% | 78% | $0 | center 56.55, market mean 57.47, lead 0d |
| +10¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 9¢ | 50% | 19% | $0 |  |
| +9¢ | KXHIGHTLV-26DEC12-B55.5 | 55° to 56° | YES | 3¢ | 41% | 12% | $0 | center 54.63, market mean 53.63, lead 0d |
| +9¢ | KXHIGHPHIL-26DEC13-B56.5 | 56° to 57° | NO | 25¢ | 35% | 66% | $0 | center 55.56, market mean 56.69, lead 1d |
| +9¢ | KXAAAGASW-26DEC14-3.4200 | Above 3.4200 | YES | 10¢ | 47% | 19% | $0 |  |
| +9¢ | KXHIGHAUS-26DEC12-B78.5 | 78° to 79° | NO | 6¢ | 55% | 85% | $0 | center 79.0, market mean 78.61, lead 0d |
| +9¢ | KXHIGHTSFO-26DEC13-B57.5 | 57° to 58° | NO | 31¢ | 33% | 60% | $0 | center 56.85, market mean 57.65, lead 1d |
| +8¢ | KXHIGHLAX-26DEC12-B69.5 | 69° to 70° | YES | 6¢ | 42% | 15% | $0 | center 69.05, market mean 67.68, lead 0d |
| +8¢ | KXHIGHTATL-26DEC13-T57 | 56° or below | NO | 33¢ | 23% | 59% | $0 | center 58.89, market mean 56.39, lead 1d |
| +8¢ | KXHIGHTSEA-26DEC12-B45.5 | 45° to 46° | YES | 10¢ | 29% | 18% | $0 | center 43.56, market mean 43.67, lead 0d |
| +8¢ | KXHIGHAUS-26DEC12-B80.5 | 80° to 81° | YES | 5¢ | 39% | 13% | $0 | center 79.0, market mean 78.61, lead 0d |
| +8¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | YES | 36¢ | 73% | 44% | $0 |  |
| +7¢ | KXAAAGASD-26DEC13-3.4200 | Above 3.4200 | NO | 2¢ | 67% | 91% | $0 |  |
| +7¢ | KXHIGHNY-26DEC13-B55.5 | 55° to 56° | NO | 38¢ | 32% | 55% | $0 | center 54.4, market mean 54.98, lead 1d |
| +7¢ | KXHIGHMIA-26DEC13-B81.5 | 81° to 82° | NO | 37¢ | 33% | 56% | $0 | center 82.66, market mean 82.18, lead 1d |
| +7¢ | KXHIGHTNOLA-26DEC12-B70.5 | 70° to 71° | YES | 5¢ | 40% | 12% | $0 | center 69.8, market mean 68.52, lead 0d |
| +7¢ | KXHIGHCHI-26DEC13-B44.5 | 44° to 45° | NO | 51¢ | 20% | 42% | $0 | center 45.82, market mean 44.83, lead 1d |
| +7¢ | KXHIGHTPHX-26DEC12-B66.5 | 66° to 67° | NO | 32¢ | 21% | 61% | $0 | center 68.92, market mean 67.11, lead 0d |
| +7¢ | KXHIGHTSFO-26DEC12-B55.5 | 55° to 56° | YES | 8¢ | 40% | 15% | $0 | center 56.55, market mean 57.47, lead 0d |
| +6¢ | KXHIGHPHIL-26DEC13-B54.5 | 54° to 55° | YES | 7¢ | 33% | 13% | $0 | center 55.56, market mean 56.69, lead 1d |
| +6¢ | KXHIGHTSFO-26DEC12-B59.5 | 59° to 60° | YES | 4¢ | 17% | 10% | $0 | center 56.55, market mean 57.47, lead 0d |
| +6¢ | KXHIGHDEN-26DEC13-B34.5 | 34° to 35° | NO | 36¢ | 34% | 58% | $0 | center 34.3, market mean 34.96, lead 1d |
| +6¢ | KXHIGHTSEA-26DEC13-B47.5 | 47° to 48° | NO | 48¢ | 23% | 46% | $0 | center 49.51, market mean 48.19, lead 1d |
| +6¢ | KXHIGHTSATX-26DEC12-B74.5 | 74° to 75° | NO | 45¢ | 25% | 49% | $0 | center 76.56, market mean 75.39, lead 0d |
| +5¢ | KXHIGHTDAL-26DEC13-B53.5 | 53° to 54° | NO | 71¢ | 13% | 24% | $100 | center 56.96, market mean 53.7, lead 1d |
| +5¢ | KXHIGHTNOLA-26DEC13-T67 | 66° or below | NO | 74¢ | 13% | 21% | $100 | center 70.62, market mean 68.01, lead 1d |
| +4¢ | KXHIGHLAX-26DEC13-B66.5 | 66° to 67° | NO | 61¢ | 27% | 35% | $100 | center 68.05, market mean 67.78, lead 1d |
| +4¢ | KXHIGHDEN-26DEC13-B32.5 | 32° to 33° | YES | 12¢ | 25% | 16% | $100 | center 34.3, market mean 34.96, lead 1d |
| +3¢ | KXHIGHTOKC-26DEC13-B42.5 | 42° to 43° | NO | 66¢ | 20% | 31% | $100 | center 45.27, market mean 42.63, lead 1d |
| +3¢ | KXHIGHTPHX-26DEC13-B64.5 | 64° to 65° | YES | 14¢ | 26% | 17% | $100 | center 62.62, market mean 61.92, lead 1d |
| +3¢ | KXHIGHNY-26DEC13-T53 | 52° or below | YES | 7¢ | 19% | 10% | $100 | center 54.4, market mean 54.98, lead 1d |
| +2¢ | KXHIGHLAX-26DEC13-B70.5 | 70° to 71° | YES | 11¢ | 20% | 13% | $100 | center 68.05, market mean 67.78, lead 1d |
