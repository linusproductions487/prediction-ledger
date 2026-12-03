# Model vs. market

Scanned 2026-12-03 21:37 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +8¢ | KXHIGHNY-26DEC04-B58.5 | 58° to 59° | NO | 49¢ | 31% | 43% | $100 | center 57.33, market mean 58.42, lead 1d |
| +6¢ | KXHIGHTDAL-26DEC04-B76.5 | 76° to 77° | NO | 62¢ | 21% | 32% | $100 | center 74.5, market mean 75.6, lead 1d |
| +6¢ | KXHIGHCHI-26DEC04-B58.5 | 58° to 59° | NO | 54¢ | 29% | 40% | $100 | center 59.14, market mean 58.51, lead 1d |
| +5¢ | KXHIGHTHOU-26DEC04-B83.5 | 83° to 84° | NO | 63¢ | 20% | 32% | $100 | center 81.48, market mean 83.62, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +14¢ | KXAAAGASD-26DEC04-3.5000 | Above 3.5000 | YES | 14¢ | 73% | 28% | $0 |  |
| +13¢ | KXHIGHTSATX-26DEC03-B82.5 | 82° to 83° | NO | 3¢ | 42% | 84% | $0 | center 81.69, market mean 82.51, lead 0d |
| +13¢ | KXHIGHDEN-26DEC03-B41.5 | 41° to 42° | NO | 14¢ | 30% | 73% | $0 | center 42.98, market mean 41.84, lead 0d |
| +13¢ | KXHIGHTDAL-26DEC03-T71 | 70° or below | NO | 2¢ | 45% | 85% | $0 | center 70.9, market mean 69.67, lead 0d |
| +12¢ | KXHIGHAUS-26DEC03-B83.5 | 83° to 84° | NO | 6¢ | 42% | 82% | $0 | center 84.2, market mean 83.5, lead 0d |
| +12¢ | KXHIGHAUS-26DEC03-T84 | 85° or above | YES | 6¢ | 58% | 18% | $0 | center 84.2, market mean 83.5, lead 0d |
| +12¢ | KXHIGHTOKC-26DEC03-T66 | 65° or below | NO | 5¢ | 39% | 83% | $0 | center 65.65, market mean 64.67, lead 0d |
| +12¢ | KXHIGHTSFO-26DEC03-B57.5 | 57° to 58° | NO | 11¢ | 35% | 77% | $0 | center 58.71, market mean 57.65, lead 0d |
| +12¢ | KXAAAGASW-26DEC07-3.5000 | Above 3.5000 | YES | 5¢ | 53% | 17% | $0 |  |
| +11¢ | KXHIGHTLV-26DEC03-B60.5 | 60° to 61° | NO | 22¢ | 25% | 67% | $0 | center 62.54, market mean 60.37, lead 0d |
| +10¢ | KXHIGHTDAL-26DEC03-B71.5 | 71° to 72° | YES | 2¢ | 23% | 12% | $0 | center 70.9, market mean 69.67, lead 0d |
| +10¢ | KXHIGHDEN-26DEC03-B43.5 | 43° to 44° | YES | 15¢ | 37% | 25% | $0 | center 42.98, market mean 41.84, lead 0d |
| +9¢ | KXHIGHTMIN-26DEC03-B48.5 | 48° to 49° | NO | 4¢ | 55% | 87% | $0 | center 48.89, market mean 48.63, lead 0d |
| +9¢ | KXHIGHTHOU-26DEC03-B80.5 | 80° to 81° | NO | 17¢ | 33% | 74% | $0 | center 80.6, market mean 80.67, lead 0d |
| +8¢ | KXHIGHTLV-26DEC04-B58.5 | 58° to 59° | NO | 31¢ | 32% | 61% | $0 | center 57.69, market mean 58.18, lead 1d |
| +8¢ | KXHIGHTHOU-26DEC03-B82.5 | 82° to 83° | YES | 14¢ | 33% | 22% | $0 | center 80.6, market mean 80.67, lead 0d |
| +8¢ | KXHIGHTOKC-26DEC03-B66.5 | 66° to 67° | YES | 2¢ | 34% | 10% | $0 | center 65.65, market mean 64.67, lead 0d |
| +7¢ | KXHIGHTPHX-26DEC03-B65.5 | 65° to 66° | YES | 3¢ | 34% | 10% | $0 | center 67.01, market mean 67.61, lead 0d |
| +7¢ | KXHIGHTATL-26DEC04-T68 | 67° or below | NO | 59¢ | 9% | 34% | $0 | center 71.48, market mean 68.2, lead 1d |
| +7¢ | KXHIGHTLV-26DEC03-B62.5 | 62° to 63° | YES | 5¢ | 37% | 12% | $0 | center 62.54, market mean 60.37, lead 0d |
| +7¢ | KXHIGHMIA-26DEC04-B84.5 | 84° to 85° | NO | 33¢ | 36% | 60% | $0 | center 84.79, market mean 85.06, lead 1d |
| +7¢ | KXHIGHTMIN-26DEC03-B50.5 | 50° to 51° | YES | 3¢ | 31% | 10% | $0 | center 48.89, market mean 48.63, lead 0d |
| +6¢ | KXHIGHLAX-26DEC03-B71.5 | 71° to 72° | YES | 3¢ | 16% | 9% | $0 | center 66.99, market mean 69.5, lead 0d |
| +6¢ | KXHIGHLAX-26DEC03-B69.5 | 69° to 70° | NO | 4¢ | 82% | 90% | $0 | center 66.99, market mean 69.5, lead 0d |
| +6¢ | KXHIGHTSFO-26DEC03-B61.5 | 61° to 62° | YES | 3¢ | 16% | 9% | $0 | center 58.71, market mean 57.65, lead 0d |
| +6¢ | KXAAAGASW-26DEC07-3.4800 | Above 3.4800 | YES | 58¢ | 85% | 64% | $0 |  |
| +6¢ | KXHIGHTSFO-26DEC03-B59.5 | 59° to 60° | YES | 6¢ | 37% | 12% | $0 | center 58.71, market mean 57.65, lead 0d |
| +6¢ | KXHIGHTSATX-26DEC03-B84.5 | 84° to 85° | YES | 3¢ | 15% | 9% | $0 | center 81.69, market mean 82.51, lead 0d |
| +5¢ | KXHIGHTDAL-26DEC04-T74 | 73° or below | YES | 12¢ | 36% | 17% | $0 | center 74.5, market mean 75.6, lead 1d |
| +5¢ | KXHIGHLAX-26DEC04-B65.5 | 65° to 66° | NO | 43¢ | 28% | 52% | $0 | center 63.94, market mean 65.67, lead 1d |
| +5¢ | KXHIGHTSEA-26DEC04-B48.5 | 48° to 49° | NO | 39¢ | 27% | 56% | $0 | center 48.81, market mean 48.48, lead 1d |
| +3¢ | KXHIGHLAX-26DEC04-B63.5 | 63° to 64° | YES | 23¢ | 34% | 26% | $100 | center 63.94, market mean 65.67, lead 1d |
| +3¢ | KXHIGHNY-26DEC04-T56 | 55° or below | YES | 9¢ | 21% | 12% | $100 | center 57.33, market mean 58.42, lead 1d |
| +3¢ | KXHIGHAUS-26DEC04-B80.5 | 80° to 81° | YES | 11¢ | 23% | 14% | $100 | center 82.51, market mean 83.82, lead 1d |
| +1¢ | KXHIGHTBOS-26DEC04-B50.5 | 50° to 51° | YES | 18¢ | 28% | 19% | $100 | center 51.76, market mean 52.94, lead 1d |
| +0¢ | KXHIGHTPHX-26DEC04-B68.5 | 68° to 69° | NO | 69¢ | 21% | 31% | $100 | center 66.76, market mean 67.33, lead 1d |
| +0¢ | KXHIGHMIA-26DEC04-B82.5 | 82° to 83° | YES | 12¢ | 21% | 12% | $100 | center 84.79, market mean 85.06, lead 1d |
| +0¢ | KXHIGHAUS-26DEC04-B84.5 | 84° to 85° | NO | 65¢ | 23% | 35% | $100 | center 82.51, market mean 83.82, lead 1d |
| -0¢ | KXHIGHTBOS-26DEC04-B52.5 | 52° to 53° | NO | 56¢ | 32% | 44% | $100 | center 51.76, market mean 52.94, lead 1d |
| -0¢ | KXHIGHTNOLA-26DEC04-B78.5 | 78° to 79° | YES | 15¢ | 24% | 15% | $100 | center 80.87, market mean 83.12, lead 1d |
