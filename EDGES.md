# Model vs. market

Scanned 2026-12-23 05:53 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +10¢ | KXAAAGASW-26DEC28-3.3200 | Above 3.3200 | NO | 5¢ | 73% | 85% | $100 |  |
| +9¢ | KXAAAGASW-26DEC28-3.3400 | Above 3.3400 | NO | 21¢ | 60% | 70% | $100 |  |
| +8¢ | KXAAAGASW-26DEC28-3.3800 | Above 3.3800 | YES | 16¢ | 33% | 24% | $100 |  |
| +7¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | NO | 10¢ | 75% | 83% | $100 |  |
| +7¢ | KXHIGHTSEA-26DEC23-B44.5 | 44° to 45° | NO | 60¢ | 23% | 33% | $100 | center 42.51, market mean 44.46, lead 1d |
| +7¢ | KXAAAGASW-26DEC28-3.4000 | Above 3.4000 | YES | 7¢ | 22% | 14% | $100 |  |
| +6¢ | KXHIGHDEN-26DEC23-B26.5 | 26° to 27° | YES | 10¢ | 28% | 16% | $100 | center 25.03, market mean 23.05, lead 1d |
| +6¢ | KXHIGHLAX-26DEC23-T62 | 61° or below | YES | 10¢ | 25% | 16% | $100 | center 62.89, market mean 63.0, lead 1d |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +13¢ | KXHIGHTDAL-26DEC23-B62.5 | 62° to 63° | NO | 34¢ | 12% | 53% | $0 | center 61.97, market mean 61.84, lead 1d |
| +13¢ | KXHIGHTMIN-26DEC23-B33.5 | 33° to 34° | NO | 16¢ | 29% | 71% | $0 | center 33.22, market mean 33.35, lead 1d |
| +10¢ | KXHIGHMIA-26DEC23-B83.5 | 83° to 84° | NO | 42¢ | 35% | 48% | $0 | center 82.63, market mean 82.86, lead 0d |
| +10¢ | KXHIGHTLV-26DEC23-B46.5 | 46° to 47° | NO | 20¢ | 37% | 70% | $0 | center 46.92, market mean 46.59, lead 1d |
| +10¢ | KXHIGHNY-26DEC23-B60.5 | 60° to 61° | NO | 43¢ | 36% | 47% | $0 | center 61.2, market mean 61.3, lead 0d |
| +10¢ | KXHIGHTATL-26DEC23-B69.5 | 69° to 70° | YES | 4¢ | 24% | 14% | $0 | center 67.41, market mean 65.45, lead 0d |
| +10¢ | KXHIGHTOKC-26DEC23-T48 | 47° or below | NO | 6¢ | 50% | 84% | $0 | center 47.53, market mean 46.65, lead 1d |
| +9¢ | KXHIGHPHIL-26DEC23-B63.5 | 63° to 64° | YES | 4¢ | 23% | 13% | $0 | center 65.93, market mean 66.68, lead 0d |
| +9¢ | KXHIGHAUS-26DEC23-B65.5 | 65° to 66° | NO | 44¢ | 13% | 47% | $0 | center 61.79, market mean 65.5, lead 1d |
| +8¢ | KXHIGHTBOS-26DEC23-T51 | 50° or below | NO | 73¢ | 10% | 19% | $0 | center 53.38, market mean 51.93, lead 0d |
| +8¢ | KXHIGHLAX-26DEC23-B62.5 | 62° to 63° | NO | 31¢ | 37% | 61% | $0 | center 62.89, market mean 63.0, lead 1d |
| +8¢ | KXHIGHTSATX-26DEC23-B62.5 | 62° to 63° | NO | 36¢ | 27% | 56% | $0 | center 61.91, market mean 63.16, lead 1d |
| +7¢ | KXHIGHTHOU-26DEC23-B72.5 | 72° to 73° | NO | 45¢ | 19% | 48% | $0 | center 70.9, market mean 72.31, lead 1d |
| +6¢ | KXHIGHCHI-26DEC23-B56.5 | 56° to 57° | NO | 48¢ | 23% | 46% | $0 | center 58.63, market mean 57.41, lead 1d |
| +6¢ | KXHIGHTATL-26DEC23-B67.5 | 67° to 68° | YES | 22¢ | 37% | 28% | $0 | center 67.41, market mean 65.45, lead 0d |
| +6¢ | KXHIGHTBOS-26DEC23-B55.5 | 55° to 56° | YES | 9¢ | 22% | 15% | $0 | center 53.38, market mean 51.93, lead 0d |
| +6¢ | KXHIGHTDC-26DEC23-B67.5 | 67° to 68° | NO | 57¢ | 28% | 37% | $0 | center 66.64, market mean 66.59, lead 0d |
| +6¢ | KXHIGHPHIL-26DEC23-B67.5 | 67° to 68° | NO | 58¢ | 27% | 36% | $0 | center 65.93, market mean 66.68, lead 0d |
| +6¢ | KXHIGHDEN-26DEC23-B22.5 | 22° to 23° | NO | 55¢ | 20% | 39% | $0 | center 25.03, market mean 23.05, lead 1d |
| +5¢ | KXHIGHTATL-26DEC23-T65 | 64° or below | NO | 68¢ | 7% | 27% | $0 | center 67.41, market mean 65.45, lead 0d |
| +5¢ | KXHIGHTSFO-26DEC23-B54.5 | 54° to 55° | NO | 53¢ | 31% | 42% | $100 | center 53.59, market mean 53.98, lead 1d |
| +4¢ | KXHIGHTLV-26DEC23-B48.5 | 48° to 49° | YES | 15¢ | 29% | 19% | $100 | center 46.92, market mean 46.59, lead 1d |
| +4¢ | KXHIGHCHI-26DEC23-B60.5 | 60° to 61° | YES | 12¢ | 25% | 16% | $100 | center 58.63, market mean 57.41, lead 1d |
| +3¢ | KXHIGHTDAL-26DEC23-B60.5 | 60° to 61° | NO | 75¢ | 12% | 22% | $100 | center 61.97, market mean 61.84, lead 1d |
| +3¢ | KXHIGHTPHX-26DEC23-T54 | 53° or below | NO | 65¢ | 26% | 32% | $100 | center 54.69, market mean 53.91, lead 1d |
| +2¢ | KXHIGHTSEA-26DEC23-B40.5 | 40° to 41° | YES | 10¢ | 23% | 12% | $100 | center 42.51, market mean 44.46, lead 1d |
| +2¢ | KXHIGHDEN-26DEC23-T22 | 21° or below | NO | 87¢ | 5% | 11% | $100 | center 25.03, market mean 23.05, lead 1d |
| +2¢ | KXHIGHTPHX-26DEC23-B54.5 | 54° to 55° | NO | 49¢ | 40% | 49% | $100 | center 54.69, market mean 53.91, lead 1d |
| +1¢ | KXHIGHTSFO-26DEC23-T52 | 51° or below | YES | 9¢ | 18% | 10% | $100 | center 53.59, market mean 53.98, lead 1d |
| +0¢ | KXHIGHTLV-26DEC23-T46 | 45° or below | YES | 16¢ | 24% | 16% | $100 | center 46.92, market mean 46.59, lead 1d |
| -1¢ | KXHIGHAUS-26DEC23-B61.5 | 61° to 62° | YES | 11¢ | 18% | 10% | $100 | center 61.79, market mean 65.5, lead 1d |
| -4¢ | KXHIGHTPHX-26DEC23-B56.5 | 56° to 57° | YES | 19¢ | 27% | 15% | $100 | center 54.69, market mean 53.91, lead 1d |
| -5¢ | KXHIGHTMIN-26DEC23-B31.5 | 31° to 32° | YES | 23¢ | 24% | 18% | $100 | center 33.22, market mean 33.35, lead 1d |
| -9¢ | KXHIGHTMIN-26DEC23-B35.5 | 35° to 36° | YES | 21¢ | 21% | 12% | $100 | center 33.22, market mean 33.35, lead 1d |
