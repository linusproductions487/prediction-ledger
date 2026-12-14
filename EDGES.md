# Model vs. market

Scanned 2026-12-14 07:47 UTC.

**Blend** is the model averaged with the market's own price (see `add_edges` in scan.py). **Edge** is blend minus
the real cost of buying $100 from the order book. Candidates still need the checks in RUNBOOK.md.

## Tradeable candidates

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +9¢ | KXAAAGASM-26DEC31-3.50 | Above 3.50 | YES | 5¢ | 24% | 14% | $100 |  |

## Not tradeable (gap too large to trust, or the book cannot fill $100)

| Edge | Market | Outcome | Side | Fill price | Model | Blend | Fillable | Notes |
|---|---|---|---|---|---|---|---|---|
| +12¢ | KXHIGHTLV-26DEC14-B57.5 | 57° to 58° | NO | 29¢ | 23% | 59% | $0 | center 58.12, market mean 57.94, lead 1d |
| +11¢ | KXHIGHTSATX-26DEC14-B56.5 | 56° to 57° | NO | 22¢ | 33% | 67% | $0 | center 55.46, market mean 56.2, lead 0d |
| +11¢ | KXHIGHCHI-26DEC14-B37.5 | 37° to 38° | NO | 49¢ | 29% | 40% | $0 | center 39.14, market mean 38.14, lead 0d |
| +10¢ | KXHIGHTMIN-26DEC14-B33.5 | 33° to 34° | NO | 43¢ | 35% | 47% | $0 | center 32.53, market mean 33.04, lead 0d |
| +10¢ | KXHIGHTHOU-26DEC14-T57 | 56° or below | NO | 5¢ | 54% | 85% | $0 | center 55.81, market mean 55.71, lead 0d |
| +10¢ | KXAAAGASM-26DEC31-3.400 | Above 3.40 | YES | 8¢ | 49% | 18% | $0 |  |
| +10¢ | KXHIGHAUS-26DEC14-B52.5 | 52° to 53° | YES | 5¢ | 25% | 15% | $0 | center 54.52, market mean 55.27, lead 0d |
| +9¢ | KXHIGHTPHX-26DEC14-B65.5 | 65° to 66° | YES | 2¢ | 21% | 11% | $0 | center 63.14, market mean 62.98, lead 0d |
| +9¢ | KXAAAGASM-26DEC31-3.30 | Above 3.30 | YES | 33¢ | 74% | 42% | $0 |  |
| +9¢ | KXHIGHAUS-26DEC14-B54.5 | 54° to 55° | NO | 43¢ | 39% | 48% | $0 | center 54.52, market mean 55.27, lead 0d |
| +9¢ | KXHIGHTPHX-26DEC14-B63.5 | 63° to 64° | NO | 31¢ | 32% | 60% | $0 | center 63.14, market mean 62.98, lead 0d |
| +9¢ | KXHIGHTATL-26DEC14-B68.5 | 68° to 69° | YES | 11¢ | 29% | 20% | $0 | center 68.35, market mean 65.56, lead 0d |
| +8¢ | KXHIGHCHI-26DEC14-B41.5 | 41° to 42° | YES | 4¢ | 21% | 12% | $0 | center 39.14, market mean 38.14, lead 0d |
| +8¢ | KXHIGHMIA-26DEC14-B85.5 | 85° to 86° | NO | 27¢ | 38% | 65% | $0 | center 85.14, market mean 85.13, lead 0d |
| +8¢ | KXHIGHTHOU-26DEC14-B57.5 | 57° to 58° | YES | 4¢ | 21% | 12% | $0 | center 55.81, market mean 55.71, lead 0d |
| +8¢ | KXHIGHDEN-26DEC14-B36.5 | 36° to 37° | NO | 29¢ | 37% | 63% | $0 | center 35.97, market mean 36.22, lead 0d |
| +8¢ | KXHIGHTOKC-26DEC14-B47.5 | 47° to 48° | NO | 30¢ | 38% | 62% | $0 | center 47.57, market mean 47.84, lead 0d |
| +8¢ | KXHIGHAUS-26DEC14-B56.5 | 56° to 57° | NO | 61¢ | 24% | 32% | $0 | center 54.52, market mean 55.27, lead 0d |
| +8¢ | KXHIGHTSATX-26DEC14-B54.5 | 54° to 55° | YES | 20¢ | 36% | 28% | $0 | center 55.46, market mean 56.2, lead 0d |
| +7¢ | KXHIGHMIA-26DEC14-B87.5 | 87° to 88° | YES | 5¢ | 20% | 12% | $0 | center 85.14, market mean 85.13, lead 0d |
| +7¢ | KXHIGHTBOS-26DEC14-B61.5 | 61° to 62° | NO | 49¢ | 35% | 44% | $0 | center 62.32, market mean 61.5, lead 0d |
| +7¢ | KXHIGHPHIL-26DEC14-B64.5 | 64° to 65° | NO | 34¢ | 36% | 59% | $0 | center 65.3, market mean 64.5, lead 0d |
| +7¢ | KXHIGHTSATX-26DEC14-T54 | 53° or below | YES | 2¢ | 16% | 9% | $0 | center 55.46, market mean 56.2, lead 0d |
| +7¢ | KXHIGHLAX-26DEC14-B72.5 | 72° to 73° | NO | 37¢ | 35% | 56% | $0 | center 72.91, market mean 72.55, lead 1d |
| +7¢ | KXHIGHTOKC-26DEC14-B45.5 | 45° to 46° | YES | 9¢ | 23% | 16% | $0 | center 47.57, market mean 47.84, lead 0d |
| +7¢ | KXHIGHTLV-26DEC14-T57 | 56° or below | YES | 4¢ | 32% | 11% | $0 | center 58.12, market mean 57.94, lead 1d |
| +6¢ | KXHIGHPHIL-26DEC14-B66.5 | 66° to 67° | YES | 19¢ | 32% | 25% | $0 | center 65.3, market mean 64.5, lead 0d |
| +6¢ | KXHIGHTATL-26DEC14-B64.5 | 64° to 65° | NO | 60¢ | 11% | 34% | $0 | center 68.35, market mean 65.56, lead 0d |
| +6¢ | KXHIGHTDAL-26DEC14-B50.5 | 50° to 51° | NO | 36¢ | 35% | 58% | $0 | center 51.36, market mean 51.04, lead 0d |
| +6¢ | KXHIGHTSEA-26DEC14-B52.5 | 52° to 53° | NO | 39¢ | 30% | 55% | $0 | center 52.74, market mean 53.06, lead 1d |
| +6¢ | KXHIGHTBOS-26DEC14-B63.5 | 63° to 64° | YES | 21¢ | 33% | 26% | $0 | center 62.32, market mean 61.5, lead 0d |
| +5¢ | KXHIGHTPHX-26DEC14-T61 | 60° or below | YES | 2¢ | 13% | 7% | $0 | center 63.14, market mean 62.98, lead 0d |
| +2¢ | KXHIGHTSFO-26DEC14-B61.5 | 61° to 62° | NO | 55¢ | 34% | 43% | $100 | center 61.51, market mean 61.16, lead 1d |
| +2¢ | KXHIGHTSEA-26DEC14-B50.5 | 50° to 51° | YES | 11¢ | 21% | 13% | $100 | center 52.74, market mean 53.06, lead 1d |
