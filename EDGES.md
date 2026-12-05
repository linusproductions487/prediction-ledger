# Model vs. market

Scanned 2026-12-05 07:37 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXAAAGASW-26DEC07-3.4600 | Above 3.4600 | NO | 3¢ | 76% | 87% | $100 |  |
| +9¢ | KXHIGHLAX-26DEC05-B67.5 | 67° to 68° | NO | 48¢ | 31% | 43% | $100 | center 66.11, market mean 66.83, lead 1d |
| +7¢ | KXAAAGASM-26DEC31-3.50 | Above 3.50 | YES | 28¢ | 45% | 35% | $100 |  |
| +7¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 50¢ | 65% | 57% | $100 |  |
| +6¢ | KXHIGHTLV-26DEC05-B58.5 | 58° to 59° | NO | 54¢ | 31% | 40% | $100 | center 57.39, market mean 57.62, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXHIGHTMIN-26DEC05-B46.5 | 46° to 47° | YES | 9¢ | 32% | 20% | $0 | center 46.61, market mean 44.08, lead 0d |
| +11¢ | KXHIGHMIA-26DEC05-B84.5 | 84° to 85° | NO | 39¢ | 38% | 50% | $0 | center 84.9, market mean 85.19, lead 0d |
| +11¢ | KXHIGHTMIN-26DEC05-B48.5 | 48° to 49° | YES | 2¢ | 25% | 13% | $0 | center 46.61, market mean 44.08, lead 0d |
| +9¢ | KXHIGHTHOU-26DEC05-B79.5 | 79° to 80° | YES | 10¢ | 29% | 19% | $0 | center 80.98, market mean 82.07, lead 0d |
| +9¢ | KXAAAGASW-26DEC07-3.4900 | Above 3.4900 | YES | 3¢ | 42% | 12% | $0 |  |
| +9¢ | KXHIGHAUS-26DEC05-B83.5 | 83° to 84° | NO | 50¢ | 31% | 41% | $0 | center 83.34, market mean 83.21, lead 0d |
| +9¢ | KXHIGHTSEA-26DEC05-B48.5 | 48° to 49° | NO | 39¢ | 25% | 52% | $0 | center 49.68, market mean 48.79, lead 1d |
| +8¢ | KXHIGHTNOLA-26DEC05-T83 | 84° or above | YES | 4¢ | 22% | 13% | $0 | center 79.5, market mean 80.69, lead 0d |
| +8¢ | KXHIGHMIA-26DEC05-B82.5 | 82° to 83° | YES | 3¢ | 20% | 11% | $0 | center 84.9, market mean 85.19, lead 0d |
| +8¢ | KXAAAGASW-26DEC07-3.4800 | Above 3.4800 | YES | 20¢ | 54% | 28% | $0 |  |
| +8¢ | KXHIGHDEN-26DEC05-B39.5 | 39° to 40° | NO | 50¢ | 33% | 42% | $0 | center 40.33, market mean 38.92, lead 0d |
| +8¢ | KXHIGHTOKC-26DEC05-B65.5 | 65° to 66° | YES | 6¢ | 22% | 14% | $0 | center 67.55, market mean 68.98, lead 0d |
| +8¢ | KXHIGHTATL-26DEC05-T73 | 72° or below | YES | 2¢ | 18% | 10% | $0 | center 75.34, market mean 76.49, lead 0d |
| +8¢ | KXHIGHTSATX-26DEC05-B85.5 | 85° to 86° | YES | 2¢ | 18% | 10% | $0 | center 82.7, market mean 82.08, lead 0d |
| +8¢ | KXHIGHTOKC-26DEC05-B69.5 | 69° to 70° | NO | 62¢ | 22% | 30% | $0 | center 67.55, market mean 68.98, lead 0d |
| +7¢ | KXHIGHTMIN-26DEC05-T44 | 43° or below | NO | 61¢ | 7% | 32% | $0 | center 46.61, market mean 44.08, lead 0d |
| +7¢ | KXHIGHTPHX-26DEC05-B60.5 | 60° to 61° | YES | 2¢ | 17% | 9% | $0 | center 63.65, market mean 64.66, lead 0d |
| +7¢ | KXHIGHPHIL-26DEC05-B68.5 | 68° to 69° | NO | 51¢ | 34% | 42% | $0 | center 68.01, market mean 68.06, lead 0d |
| +7¢ | KXHIGHTPHX-26DEC05-B64.5 | 64° to 65° | NO | 45¢ | 25% | 48% | $0 | center 63.65, market mean 64.66, lead 0d |
| +7¢ | KXHIGHTSFO-26DEC05-B60.5 | 60° to 61° | NO | 40¢ | 30% | 53% | $0 | center 58.96, market mean 59.9, lead 1d |
| +7¢ | KXHIGHNY-26DEC05-B65.5 | 65° to 66° | NO | 37¢ | 34% | 56% | $0 | center 66.56, market mean 65.97, lead 0d |
| +6¢ | KXHIGHCHI-26DEC05-B56.5 | 56° to 57° | NO | 18¢ | 67% | 75% | $0 | center 55.61, market mean 56.77, lead 0d |
| +6¢ | KXHIGHTNOLA-26DEC05-B76.5 | 76° to 77° | YES | 3¢ | 16% | 9% | $0 | center 79.5, market mean 80.69, lead 0d |
| +6¢ | KXHIGHTBOS-26DEC05-B64.5 | 64° to 65° | YES | 14¢ | 28% | 20% | $0 | center 62.76, market mean 61.63, lead 0d |
| +6¢ | KXHIGHTNOLA-26DEC05-B80.5 | 80° to 81° | NO | 58¢ | 14% | 36% | $0 | center 79.5, market mean 80.69, lead 0d |
| +6¢ | KXHIGHTATL-26DEC05-B77.5 | 77° to 78° | NO | 63¢ | 24% | 31% | $0 | center 75.34, market mean 76.49, lead 0d |
| +6¢ | KXHIGHTNOLA-26DEC05-B82.5 | 82° to 83° | NO | 74¢ | 13% | 20% | $0 | center 79.5, market mean 80.69, lead 0d |
| +6¢ | KXHIGHDEN-26DEC05-B41.5 | 41° to 42° | YES | 8¢ | 20% | 14% | $0 | center 40.33, market mean 38.92, lead 0d |
| +6¢ | KXHIGHTSATX-26DEC05-B81.5 | 81° to 82° | NO | 61¢ | 23% | 33% | $0 | center 82.7, market mean 82.08, lead 0d |
| +6¢ | KXHIGHCHI-26DEC05-B58.5 | 58° to 59° | YES | 15¢ | 28% | 21% | $0 | center 55.61, market mean 56.77, lead 0d |
| +6¢ | KXHIGHDEN-26DEC05-B43.5 | 43° to 44° | YES | 2¢ | 14% | 8% | $0 | center 40.33, market mean 38.92, lead 0d |
| +5¢ | KXHIGHNY-26DEC05-B69.5 | 69° to 70° | YES | 3¢ | 14% | 8% | $0 | center 66.56, market mean 65.97, lead 0d |
| +5¢ | KXHIGHTHOU-26DEC05-B83.5 | 83° to 84° | NO | 67¢ | 19% | 28% | $0 | center 80.98, market mean 82.07, lead 0d |
| +5¢ | KXHIGHTMIN-26DEC05-B44.5 | 44° to 45° | NO | 49¢ | 26% | 46% | $0 | center 46.61, market mean 44.08, lead 0d |
| +5¢ | KXHIGHTOKC-26DEC05-B71.5 | 71° to 72° | NO | 79¢ | 10% | 16% | $0 | center 67.55, market mean 68.98, lead 0d |
| +4¢ | KXHIGHLAX-26DEC05-B63.5 | 63° to 64° | YES | 5¢ | 17% | 9% | $100 | center 66.11, market mean 66.83, lead 1d |
| +4¢ | KXAAAGASM-26DEC31-3.60 | Above 3.60 | YES | 16¢ | 26% | 20% | $100 |  |
| +0¢ | KXHIGHTSEA-26DEC05-B52.5 | 52° to 53° | YES | 9¢ | 17% | 9% | $100 | center 49.68, market mean 48.79, lead 1d |
| -0¢ | KXHIGHTSFO-26DEC05-B56.5 | 56° to 57° | YES | 11¢ | 19% | 11% | $100 | center 58.96, market mean 59.9, lead 1d |
| -1¢ | KXHIGHTLV-26DEC05-B60.5 | 60° to 61° | YES | 9¢ | 14% | 8% | $100 | center 57.39, market mean 57.62, lead 1d |
