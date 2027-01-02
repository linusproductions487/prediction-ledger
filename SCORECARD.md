# Scorecard

Generated automatically from the ledger. Every miss is included.

- Predictions made: **293**
- Resolved (scored): **282**  ·  Void: **0**  ·  Pending: **11**
- Leaned the right way: **178/280** (excluding exact 50% calls)
- Brier score: **0.2158** (0 = perfect, 0.25 = coin flip, lower is better)
- Dumb-baseline Brier: **0.2041** — NOT beating the naive rule

## Calibration

When I say X%, does it happen X% of the time?

| Confidence band | Predictions | Stated | Actually true |
|---|---|---|---|
| 10–19% | 33 | 15.2% | 9.1% |
| 20–29% | 69 | 24.9% | 33.3% |
| 30–39% | 84 | 34.2% | 40.5% |
| 40–49% | 67 | 43.9% | 53.7% |
| 50–59% | 11 | 53.2% | 63.6% |
| 60–69% | 3 | 61.7% | 66.7% |
| 70–79% | 4 | 72.3% | 100.0% |
| 80–89% | 11 | 84.1% | 90.9% |

## By topic

| Topic | Resolved | Brier | Baseline Brier |
|---|---|---|---|
| economy | 4 | 0.1188 | 0.1472 |
| openai | 2 | 0.425 | 0.3813 |
| market:gas | 25 | 0.1288 | 0.1174 |
| space | 1 | 0.0625 | 0.04 |
| anthropic | 1 | 0.09 | 0.09 |
| market:weather | 236 | 0.2277 | 0.2165 |
| tesla | 1 | 0.5625 | 0.64 |
| market:economy | 4 | 0.2125 | 0.1439 |
| open-models | 1 | 0.0225 | 0.01 |
| apple | 3 | 0.1317 | 0.0775 |
| google | 1 | 0.2025 | 0.36 |
| health | 2 | 0.1213 | 0.0625 |
| policy | 1 | 0.16 | 0.09 |

## Paper trading (Kalshi)

Simulated $100 trades at the real Kalshi ask price when the prediction was locked, including Kalshi's taker fee. No real money. Rules are in PROTOCOL.md.

- Trades: **57**  ·  Settled: **56**  ·  Open: **1**
- Settled P&L: **-$998.62** on $5,773.62 risked (-17.3%)

| # | Market | Side | Price | Contracts | Fee | Cost | Result | P&L |
|---|---|---|---|---|---|---|---|---|
| 18 | [KXCPIYOY-26NOV Above 3.7%](https://kalshi.com/markets/kxcpiyoy/inflation/kxcpiyoy-26nov) | YES | 38¢ | 263 | $4.34 | $104.28 | false | -$104.28 |
| 22 | [KXAAAGASD-26NOV20 Above 3.6900](https://kalshi.com/markets/kxaaagasd) | YES | 74¢ | 135 | $1.82 | $101.72 | false | -$101.72 |
| 23 | [KXAAAGASW-26NOV23 Above 3.6300](https://kalshi.com/markets/kxaaagasw) | NO | 44¢ | 227 | $3.92 | $103.80 | true | -$103.80 |
| 25 | [KXHIGHCHI-26NOV20 68° to 69°](https://kalshi.com/markets/kxhighchi) | NO | 55¢ | 181 | $3.14 | $102.69 | true | -$102.69 |
| 26 | [KXHIGHTBOS-26NOV20 68° to 69°](https://kalshi.com/markets/kxhightbos) | NO | 78¢ | 128 | $1.54 | $101.38 | true | -$101.38 |
| 39 | [KXHIGHMIA-26NOV22 85° to 86°](https://kalshi.com/markets/kxhighmia) | NO | 49¢ | 204 | $3.57 | $103.53 | true | -$103.53 |
| 40 | [KXHIGHPHIL-26NOV22 65° to 66°](https://kalshi.com/markets/kxhighphil) | NO | 62¢ | 161 | $2.66 | $102.48 | false | +$58.52 |
| 41 | [KXHIGHLAX-26NOV23 69° to 70°](https://kalshi.com/markets/kxhighlax) | NO | 53¢ | 188 | $3.28 | $102.92 | false | +$85.08 |
| 42 | [KXHIGHTBOS-26NOV23 68° to 69°](https://kalshi.com/markets/kxhightbos) | NO | 72¢ | 138 | $1.95 | $101.31 | true | -$101.31 |
| 43 | [KXHIGHPHIL-26NOV23 67° to 68°](https://kalshi.com/markets/kxhighphil) | NO | 55¢ | 181 | $3.14 | $102.69 | false | +$78.31 |
| 44 | [KXAAAGASM-26NOV30 Above 3.55](https://kalshi.com/markets/kxaaagasm) | YES | 7¢ | 1428 | $6.51 | $106.47 | false | -$106.47 |
| 48 | [KXHIGHTATL-26NOV24 60° or below](https://kalshi.com/markets/kxhightatl) | YES | 31¢ | 322 | $4.83 | $104.65 | false | -$104.65 |
| 49 | [KXHIGHNY-26NOV24 51° to 52°](https://kalshi.com/markets/kxhighny) | NO | 62¢ | 161 | $2.66 | $102.48 | true | -$102.48 |
| 55 | [KXHIGHTSEA-26NOV25 57° to 58°](https://kalshi.com/markets/kxhightsea) | NO | 59¢ | 169 | $2.87 | $102.58 | false | +$66.42 |
| 56 | [KXHIGHAUS-26NOV25 60° to 61°](https://kalshi.com/markets/kxhighaus) | NO | 69¢ | 144 | $2.16 | $101.52 | false | +$42.48 |
| 60 | [KXHIGHDEN-26NOV26 60° to 61°](https://kalshi.com/markets/kxhighden) | NO | 57¢ | 175 | $3.01 | $102.76 | false | +$72.24 |
| 61 | [KXHIGHLAX-26NOV26 80° to 81°](https://kalshi.com/markets/kxhighlax) | NO | 59¢ | 169 | $2.87 | $102.58 | true | -$102.58 |
| 65 | [KXHIGHCHI-26NOV27 47° to 48°](https://kalshi.com/markets/kxhighchi) | NO | 51¢ | 196 | $3.43 | $103.39 | false | +$92.61 |
| 66 | [KXHIGHNY-26NOV27 56° or below](https://kalshi.com/markets/kxhighny) | NO | 33¢ | 303 | $4.69 | $104.68 | false | +$198.32 |
| 69 | [KXHIGHNY-26NOV28 52° to 53°](https://kalshi.com/markets/kxhighny) | NO | 64¢ | 156 | $2.52 | $102.36 | false | +$53.64 |
| 70 | [KXHIGHLAX-26NOV28 73° to 74°](https://kalshi.com/markets/kxhighlax) | NO | 57¢ | 175 | $3.01 | $102.76 | true | -$102.76 |
| 79 | [KXHIGHNY-26NOV30 59° to 60°](https://kalshi.com/markets/kxhighny) | NO | 46¢ | 217 | $3.78 | $103.60 | false | +$113.40 |
| 80 | [KXHIGHTPHX-26NOV30 76° to 77°](https://kalshi.com/markets/kxhightphx) | NO | 51¢ | 196 | $3.43 | $103.39 | false | +$92.61 |
| 90 | [KXHIGHTSEA-26DEC02 49° to 50°](https://kalshi.com/markets/kxhightsea) | NO | 56¢ | 178 | $3.08 | $102.76 | true | -$102.76 |
| 91 | [KXHIGHNY-26DEC02 50° to 51°](https://kalshi.com/markets/kxhighny) | NO | 57¢ | 175 | $3.01 | $102.76 | false | +$72.24 |
| 92 | [KXHIGHTATL-26DEC02 63° to 64°](https://kalshi.com/markets/kxhightatl) | NO | 47¢ | 212 | $3.70 | $103.34 | true | -$103.34 |
| 99 | [KXHIGHCHI-26DEC04 58° to 59°](https://kalshi.com/markets/kxhighchi) | NO | 54¢ | 185 | $3.22 | $103.12 | false | +$81.88 |
| 105 | [KXHIGHNY-26DEC05 65° to 66°](https://kalshi.com/markets/kxhighny) | NO | 46¢ | 217 | $3.78 | $103.60 | true | -$103.60 |
| 106 | [KXAAAGASM-26DEC31 Above 3.50](https://kalshi.com/markets/kxaaagasm) | YES | 28¢ | 357 | $5.04 | $105.00 | false | -$105.00 |
| 150 | [KXHIGHTOKC-26DEC13 41° or below](https://kalshi.com/markets/kxhightokc) | NO | 71¢ | 140 | $2.02 | $101.42 | false | +$38.58 |
| 151 | [KXHIGHTDC-26DEC13 57° to 58°](https://kalshi.com/markets/kxhightdc) | NO | 49¢ | 204 | $3.57 | $103.53 | true | -$103.53 |
| 152 | [KXHIGHTNOLA-26DEC13 66° or below](https://kalshi.com/markets/kxhightnola) | NO | 74¢ | 135 | $1.82 | $101.72 | false | +$33.28 |
| 153 | [KXHIGHTPHX-26DEC13 61° or below](https://kalshi.com/markets/kxhightphx) | NO | 58¢ | 172 | $2.94 | $102.70 | true | -$102.70 |
| 154 | [KXHIGHTBOS-26DEC13 51° to 52°](https://kalshi.com/markets/kxhightbos) | NO | 54¢ | 185 | $3.22 | $103.12 | true | -$103.12 |
| 158 | [KXHIGHCHI-26DEC14 37° to 38°](https://kalshi.com/markets/kxhighchi) | NO | 61¢ | 163 | $2.72 | $102.15 | true | -$102.15 |
| 162 | [KXHIGHLAX-26DEC15 74° to 75°](https://kalshi.com/markets/kxhighlax) | NO | 44¢ | 227 | $3.92 | $103.80 | true | -$103.80 |
| 163 | [KXHIGHNY-26DEC15 64° to 65°](https://kalshi.com/markets/kxhighny) | NO | 50¢ | 200 | $3.50 | $103.50 | true | -$103.50 |
| 169 | [KXHIGHLAX-26DEC16 75° to 76°](https://kalshi.com/markets/kxhighlax) | NO | 45¢ | 222 | $3.85 | $103.75 | true | -$103.75 |
| 170 | [KXHIGHTNOLA-26DEC16 60° to 61°](https://kalshi.com/markets/kxhightnola) | NO | 65¢ | 153 | $2.44 | $101.89 | false | +$51.11 |
| 177 | [KXHIGHLAX-26DEC17 74° to 75°](https://kalshi.com/markets/kxhighlax) | NO | 41¢ | 243 | $4.12 | $103.75 | false | +$139.25 |
| 178 | [KXHIGHCHI-26DEC17 34° to 35°](https://kalshi.com/markets/kxhighchi) | NO | 52¢ | 192 | $3.36 | $103.20 | true | -$103.20 |
| 179 | [KXHIGHPHIL-26DEC17 45° to 46°](https://kalshi.com/markets/kxhighphil) | NO | 52¢ | 192 | $3.36 | $103.20 | false | +$88.80 |
| 185 | [KXHIGHTOKC-26DEC18 48° to 49°](https://kalshi.com/markets/kxhightokc) | YES | 14¢ | 714 | $6.02 | $105.98 | false | -$105.98 |
| 195 | [KXHIGHTDC-26DEC20 50° to 51°](https://kalshi.com/markets/kxhightdc) | NO | 50¢ | 200 | $3.50 | $103.50 | false | +$96.50 |
| 203 | [KXHIGHLAX-26DEC21 64° to 65°](https://kalshi.com/markets/kxhighlax) | NO | 43¢ | 232 | $3.99 | $103.75 | true | -$103.75 |
| 204 | [KXHIGHMIA-26DEC21 76° to 77°](https://kalshi.com/markets/kxhighmia) | NO | 46¢ | 217 | $3.78 | $103.60 | false | +$113.40 |
| 213 | [KXHIGHNY-26DEC22 47° to 48°](https://kalshi.com/markets/kxhighny) | NO | 53¢ | 188 | $3.28 | $102.92 | true | -$102.92 |
| 219 | [KXHIGHTBOS-26DEC23 51° to 52°](https://kalshi.com/markets/kxhightbos) | NO | 71¢ | 140 | $2.02 | $101.42 | false | +$38.58 |
| 226 | [KXHIGHTSEA-26DEC24 46° to 47°](https://kalshi.com/markets/kxhightsea) | NO | 52¢ | 192 | $3.36 | $103.20 | false | +$88.80 |
| 227 | [KXHIGHTSFO-26DEC24 58° to 59°](https://kalshi.com/markets/kxhightsfo) | NO | 49¢ | 204 | $3.57 | $103.53 | false | +$100.47 |
| 235 | [KXHIGHCHI-26DEC25 37° to 38°](https://kalshi.com/markets/kxhighchi) | NO | 51¢ | 196 | $3.43 | $103.39 | false | +$92.61 |
| 246 | [KXHIGHTHOU-26DEC26 70° to 71°](https://kalshi.com/markets/kxhighthou) | NO | 62¢ | 161 | $2.66 | $102.48 | false | +$58.52 |
| 247 | [KXHIGHMIA-26DEC26 75° to 76°](https://kalshi.com/markets/kxhighmia) | NO | 48¢ | 208 | $3.64 | $103.48 | true | -$103.48 |
| 257 | [KXHIGHLAX-26DEC27 71° to 72°](https://kalshi.com/markets/kxhighlax) | NO | 53¢ | 188 | $3.28 | $102.92 | true | -$102.92 |
| 258 | [KXHIGHTOKC-26DEC27 56° to 57°](https://kalshi.com/markets/kxhightokc) | NO | 64¢ | 156 | $2.52 | $102.36 | false | +$53.64 |
| 259 | [KXHIGHNY-26DEC27 46° to 47°](https://kalshi.com/markets/kxhighny) | NO | 56¢ | 178 | $3.08 | $102.76 | true | -$102.76 |
| 285 | [KXAAAGASM-27JAN31 Above $3.60](https://kalshi.com/markets/kxaaagasm) | NO | 80¢ | 125 | $1.40 | $101.40 | open | — |

## Resolved

| # | Claim | By | Confidence | Outcome |
|---|---|---|---|---|
| 17 | SpaceX launches a Starship from Florida by Dec 31, 2026. | claude | 25% | ✅ false |
| 9 | An open-weights model ranks #1 on LMArena's overall text leaderboard at any point by Dec 31, 2026. | claude | 15% | ✅ false |
| 6 | OpenAI lowers GPT-6.1 Sol's standard API price below $2 input / $10 output per million tokens by Dec 31, 2026. | claude | 20% | ✅ false |
| 7 | Tesla officially unveils Optimus Gen 3 by Dec 31, 2026. | claude | 25% | ❌ true |
| 287 | Kalshi KXAAAGASD-27JAN01-3.3350 "Above $3.3350" settles YES (AAA national average regular gas price on Jan 1, 2027 is strictly above $3.3350). | claude | 51% | ❌ false |
| 282 | Kalshi KXHIGHNY-26DEC31-B46.5 "46° to 47°" settles YES (official high for New York City on Dec 31, 2026 is 46 or 47F). | claude | 29% | ❌ true |
| 283 | Kalshi KXHIGHTHOU-26DEC31-B73.5 "73° to 74°" settles YES (official high for Houston on Dec 31, 2026 is 73 or 74F). | claude | 31% | ❌ true |
| 284 | Kalshi KXHIGHPHIL-26DEC31-B46.5 "46° to 47°" settles YES (official high for Philadelphia on Dec 31, 2026 is 46 or 47F). | claude | 39% | ❌ true |
| 267 | Kalshi KXAAAGASM-26DEC31-3.32 "Above 3.32" settles YES (AAA national average regular gas price on Dec 31, 2026 is strictly above $3.32). | claude | 51% | ✅ true |
| 256 | Kalshi KXAAAGASM-26DEC31-3.34 "Above 3.34" settles YES (AAA national average regular gas price on Dec 31, 2026 is strictly above $3.34). | claude | 49% | ✅ false |
| 193 | Kalshi KXAAAGASM-26DEC31-3.400 "Above 3.40" settles YES (AAA national average regular gas price on Dec 31, 2026 is strictly above $3.40). | claude | 27% | ✅ false |
| 106 | Kalshi KXAAAGASM-26DEC31-3.50 "Above 3.50" settles YES (AAA national average regular gas price on Dec 31, 2026 is strictly above $3.50). | claude | 35% | ✅ false |
| 87 | Kalshi KXAAAGASM-26DEC31-3.30 "Above 3.30" settles YES (AAA national average regular gas price on Dec 31, 2026 is strictly above $3.30). | claude | 53% | ✅ true |
| 279 | Kalshi KXHIGHTMIN-26DEC30-B36.5 "36° to 37°" settles YES (official high for Minneapolis on Dec 30, 2026 is 36 or 37F). | claude | 31% | ✅ false |
| 278 | Kalshi KXHIGHTATL-26DEC30-B48.5 "48° to 49°" settles YES (official high for Atlanta on Dec 30, 2026 is 48 or 49F). | claude | 18% | ✅ false |
| 280 | Kalshi KXHIGHTSFO-26DEC30-B58.5 "58° to 59°" settles YES (official high for San Francisco on Dec 30, 2026 is 58 or 59F). | claude | 32% | ✅ false |
| 273 | Kalshi KXHIGHPHIL-26DEC29-B48.5 "48° to 49°" settles YES (official high for Philadelphia on Dec 29, 2026 is 48 or 49F). | claude | 49% | ❌ true |
| 274 | Kalshi KXHIGHAUS-26DEC29-B58.5 "58° to 59°" settles YES (official high for Austin on Dec 29, 2026 is 58 or 59F). | claude | 27% | ❌ true |
| 275 | Kalshi KXHIGHLAX-26DEC29-B64.5 "64° to 65°" settles YES (official high for Los Angeles (LAX) on Dec 29, 2026 is 64 or 65F). | claude | 38% | ✅ false |
| 276 | Kalshi KXHIGHTBOS-26DEC29-B50.5 "50° to 51°" settles YES (official high for Boston on Dec 29, 2026 is 50 or 51F). | claude | 30% | ❌ true |
| 272 | Kalshi KXHIGHTSEA-26DEC29-B51.5 "51° to 52°" settles YES (official high for Seattle on Dec 29, 2026 is 51 or 52F). | claude | 39% | ❌ true |
| 265 | Kalshi KXHIGHMIA-26DEC28-B69.5 "69° to 70°" settles YES (official high for Miami on Dec 28, 2026 is 69 or 70F). | claude | 39% | ✅ false |
| 266 | Kalshi KXHIGHNY-26DEC28-B48.5 "48° to 49°" settles YES (official high for New York City on Dec 28, 2026 is 48 or 49F). | claude | 21% | ✅ false |
| 268 | Kalshi KXHIGHCHI-26DEC28-B43.5 "43° to 44°" settles YES (official high for Chicago on Dec 28, 2026 is 43 or 44F). | claude | 34% | ✅ false |
| 269 | Kalshi KXHIGHTDAL-26DEC28-B60.5 "60° to 61°" settles YES (official high for Dallas on Dec 28, 2026 is 60 or 61F). | claude | 32% | ❌ true |
| 270 | Kalshi KXHIGHTSFO-26DEC28-B57.5 "57° to 58°" settles YES (official high for San Francisco on Dec 28, 2026 is 57 or 58F). | claude | 37% | ✅ false |
| 264 | Kalshi KXHIGHTBOS-26DEC28-B50.5 "50° to 51°" settles YES (official high for Boston on Dec 28, 2026 is 50 or 51F). | claude | 31% | ❌ true |
| 253 | Kalshi KXAAAGASW-26DEC28-3.3300 "Above 3.3300" settles YES (AAA national average regular gas price on Dec 28, 2026 is strictly above $3.3300). | claude | 80% | ✅ true |
| 242 | Kalshi KXAAAGASW-26DEC28-3.3200 "Above 3.3200" settles YES (AAA national average regular gas price on Dec 28, 2026 is strictly above $3.3200). | claude | 86% | ✅ true |
| 223 | Kalshi KXAAAGASW-26DEC28-3.3600 "Above 3.3600" settles YES (AAA national average regular gas price on Dec 28, 2026 is strictly above $3.3600). | claude | 58% | ❌ false |
| 215 | Kalshi KXAAAGASW-26DEC28-3.2800 "Above 3.2800" settles YES (AAA national average regular gas price on Dec 28, 2026 is strictly above $3.2800). | claude | 86% | ✅ true |
| 258 | Kalshi KXHIGHTOKC-26DEC27-B56.5 "56° to 57°" settles YES (official high for Oklahoma City on Dec 27, 2026 is 56 or 57F). | claude | 29% | ✅ false |
| 259 | Kalshi KXHIGHNY-26DEC27-B46.5 "46° to 47°" settles YES (official high for New York City on Dec 27, 2026 is 46 or 47F). | claude | 38% | ❌ true |
| 257 | Kalshi KXHIGHLAX-26DEC27-B71.5 "71° to 72°" settles YES (official high for Los Angeles (LAX) on Dec 27, 2026 is 71 or 72F). | claude | 39% | ❌ true |
| 260 | Kalshi KXHIGHPHIL-26DEC27-B50.5 "50° to 51°" settles YES (official high for Philadelphia on Dec 27, 2026 is 50 or 51F). | claude | 18% | ✅ false |
| 261 | Kalshi KXHIGHDEN-26DEC27-B51.5 "51° to 52°" settles YES (official high for Denver on Dec 27, 2026 is 51 or 52F). | claude | 34% | ✅ false |
| 262 | Kalshi KXHIGHMIA-26DEC27-B78.5 "78° to 79°" settles YES (official high for Miami on Dec 27, 2026 is 78 or 79F). | claude | 25% | ❌ true |
| 263 | Kalshi KXHIGHCHI-26DEC27-B44.5 "44° to 45°" settles YES (official high for Chicago on Dec 27, 2026 is 44 or 45F). | claude | 39% | ❌ true |
| 247 | Kalshi KXHIGHMIA-26DEC26-B75.5 "75° to 76°" settles YES (official high for Miami on Dec 26, 2026 is 75 or 76F). | claude | 46% | ❌ true |
| 248 | Kalshi KXHIGHTATL-26DEC26-B53.5 "53° to 54°" settles YES (official high for Atlanta on Dec 26, 2026 is 53 or 54F). | claude | 43% | ❌ true |
| 249 | Kalshi KXHIGHNY-26DEC26-B48.5 "48° to 49°" settles YES (official high for New York City on Dec 26, 2026 is 48 or 49F). | claude | 28% | ✅ false |
| 250 | Kalshi KXHIGHTSEA-26DEC26-B50.5 "50° to 51°" settles YES (official high for Seattle on Dec 26, 2026 is 50 or 51F). | claude | 24% | ❌ true |
| 251 | Kalshi KXHIGHTBOS-26DEC26-B47.5 "47° to 48°" settles YES (official high for Boston on Dec 26, 2026 is 47 or 48F). | claude | 39% | ✅ false |
| 254 | Kalshi KXHIGHDEN-26DEC26-T44 "43° or below" settles YES (official high for Denver on Dec 26, 2026 is 43F or below). | claude | 52% | ❌ false |
| 255 | Kalshi KXHIGHLAX-26DEC26-B69.5 "69° to 70°" settles YES (official high for Los Angeles (LAX) on Dec 26, 2026 is 69 or 70F). | claude | 42% | ✅ false |
| 246 | Kalshi KXHIGHTHOU-26DEC26-B70.5 "70° to 71°" settles YES (official high for Houston on Dec 26, 2026 is 70 or 71F). | claude | 32% | ✅ false |
| 252 | Kalshi KXAAAGASD-26DEC26-3.3550 "Above 3.3550" settles YES (AAA national average regular gas price on Dec 26, 2026 is strictly above $3.3550). | claude | 12% | ✅ false |
| 240 | Kalshi KXHIGHAUS-26DEC25-T61 "60° or below" settles YES (official high for Austin on Dec 25, 2026 is 60F or below). | claude | 14% | ✅ false |
| 243 | Kalshi KXHIGHTSEA-26DEC25-B47.5 "47° to 48°" settles YES (official high for Seattle on Dec 25, 2026 is 47 or 48F). | claude | 28% | ✅ false |
| 244 | Kalshi KXHIGHTDC-26DEC25-B41.5 "41° to 42°" settles YES (official high for Washington DC on Dec 25, 2026 is 41 or 42F). | claude | 31% | ✅ false |
| 245 | Kalshi KXHIGHTHOU-26DEC25-B59.5 "59° to 60°" settles YES (official high for Houston on Dec 25, 2026 is 59 or 60F). | claude | 29% | ❌ true |
| 239 | Kalshi KXHIGHTLV-26DEC25-B50.5 "50° to 51°" settles YES (official high for Las Vegas on Dec 25, 2026 is 50 or 51F). | claude | 27% | ❌ true |
| 238 | Kalshi KXHIGHMIA-26DEC25-B69.5 "69° to 70°" settles YES (official high for Miami on Dec 25, 2026 is 69 or 70F). | claude | 21% | ✅ false |
| 237 | Kalshi KXHIGHTATL-26DEC25-B46.5 "46° to 47°" settles YES (official high for Atlanta on Dec 25, 2026 is 46 or 47F). | claude | 32% | ❌ true |
| 236 | Kalshi KXHIGHDEN-26DEC25-B54.5 "54° to 55°" settles YES (official high for Denver on Dec 25, 2026 is 54 or 55F). | claude | 25% | ❌ true |
| 235 | Kalshi KXHIGHCHI-26DEC25-B37.5 "37° to 38°" settles YES (official high for Chicago on Dec 25, 2026 is 37 or 38F). | claude | 42% | ✅ false |
| 241 | Kalshi KXAAAGASD-26DEC25-3.3450 "Above 3.3450" settles YES (AAA national average regular gas price on Dec 25, 2026 is strictly above $3.3450). | claude | 87% | ✅ true |
| 227 | Kalshi KXHIGHTSFO-26DEC24-B58.5 "58° to 59°" settles YES (official high for San Francisco on Dec 24, 2026 is 58 or 59F). | claude | 45% | ✅ false |
| 228 | Kalshi KXHIGHTMIN-26DEC24-B17.5 "17° to 18°" settles YES (official high for Minneapolis on Dec 24, 2026 is 17 or 18F). | claude | 46% | ✅ false |
| 229 | Kalshi KXHIGHAUS-26DEC24-B54.5 "54° to 55°" settles YES (official high for Austin on Dec 24, 2026 is 54 or 55F). | claude | 26% | ❌ true |
| 230 | Kalshi KXHIGHTDC-26DEC24-B68.5 "68° to 69°" settles YES (official high for Washington DC on Dec 24, 2026 is 68 or 69F). | claude | 43% | ❌ true |
| 231 | Kalshi KXHIGHLAX-26DEC24-T64 "63° or below" settles YES (official high for Los Angeles (LAX) on Dec 24, 2026 is 63F or below). | claude | 15% | ✅ false |
| 232 | Kalshi KXHIGHNY-26DEC24-B64.5 "64° to 65°" settles YES (official high for New York City on Dec 24, 2026 is 64 or 65F). | claude | 43% | ❌ true |
| 233 | Kalshi KXHIGHDEN-26DEC24-B42.5 "42° to 43°" settles YES (official high for Denver on Dec 24, 2026 is 42 or 43F). | claude | 34% | ✅ false |
| 234 | Kalshi KXHIGHTBOS-26DEC24-B62.5 "62° to 63°" settles YES (official high for Boston on Dec 24, 2026 is 62 or 63F). | claude | 36% | ❌ true |
| 226 | Kalshi KXHIGHTSEA-26DEC24-B46.5 "46° to 47°" settles YES (official high for Seattle on Dec 24, 2026 is 46 or 47F). | claude | 41% | ✅ false |
| 225 | Kalshi KXHIGHTDC-26DEC23-B67.5 "67° to 68°" settles YES (official high for Washington DC on Dec 23, 2026 is 67 or 68F). | claude | 27% | ✅ false |
| 224 | Kalshi KXHIGHNY-26DEC23-B60.5 "60° to 61°" settles YES (official high for New York City on Dec 23, 2026 is 60 or 61F). | claude | 40% | ✅ false |
| 219 | Kalshi KXHIGHTBOS-26DEC23-B51.5 "51° to 52°" settles YES (official high for Boston on Dec 23, 2026 is 51 or 52F). | claude | 23% | ✅ false |
| 222 | Kalshi KXHIGHAUS-26DEC23-B63.5 "63° to 64°" settles YES (official high for Austin on Dec 23, 2026 is 63 or 64F). | claude | 27% | ✅ false |
| 221 | Kalshi KXHIGHDEN-26DEC23-T22 "21° or below" settles YES (official high for Denver on Dec 23, 2026 is 21F or below). | claude | 11% | ✅ false |
| 220 | Kalshi KXHIGHLAX-26DEC23-B62.5 "62° to 63°" settles YES (official high for Los Angeles (LAX) on Dec 23, 2026 is 62 or 63F). | claude | 48% | ❌ true |
| 214 | Kalshi KXHIGHTSEA-26DEC22-B37.5 "37° to 38°" settles YES (official high for Seattle on Dec 22, 2026 is 37 or 38F). | claude | 30% | ✅ false |
| 216 | Kalshi KXHIGHTBOS-26DEC22-B41.5 "41° to 42°" settles YES (official high for Boston on Dec 22, 2026 is 41 or 42F). | claude | 31% | ✅ false |
| 217 | Kalshi KXHIGHLAX-26DEC22-B61.5 "61° to 62°" settles YES (official high for Los Angeles (LAX) on Dec 22, 2026 is 61 or 62F). | claude | 30% | ❌ true |
| 218 | Kalshi KXHIGHTLV-26DEC22-B48.5 "48° to 49°" settles YES (official high for Las Vegas on Dec 22, 2026 is 48 or 49F). | claude | 30% | ✅ false |
| 213 | Kalshi KXHIGHNY-26DEC22-B47.5 "47° to 48°" settles YES (official high for New York City on Dec 22, 2026 is 47 or 48F). | claude | 40% | ❌ true |
| 204 | Kalshi KXHIGHMIA-26DEC21-B76.5 "76° to 77°" settles YES (official high for Miami on Dec 21, 2026 is 76 or 77F). | claude | 46% | ✅ false |
| 203 | Kalshi KXHIGHLAX-26DEC21-B64.5 "64° to 65°" settles YES (official high for Los Angeles (LAX) on Dec 21, 2026 is 64 or 65F). | claude | 48% | ❌ true |
| 211 | Kalshi KXHIGHTSATX-26DEC21-B70.5 "70° to 71°" settles YES (official high for San Antonio on Dec 21, 2026 is 70 or 71F). | claude | 22% | ✅ false |
| 206 | Kalshi KXHIGHAUS-26DEC21-T71 "70° or below" settles YES (official high for Austin on Dec 21, 2026 is 70F or below). | claude | 43% | ✅ false |
| 207 | Kalshi KXHIGHPHIL-26DEC21-B54.5 "54° to 55°" settles YES (official high for Philadelphia on Dec 21, 2026 is 54 or 55F). | claude | 37% | ✅ false |
| 208 | Kalshi KXHIGHTOKC-26DEC21-B65.5 "65° to 66°" settles YES (official high for Oklahoma City on Dec 21, 2026 is 65 or 66F). | claude | 37% | ✅ false |
| 209 | Kalshi KXHIGHCHI-26DEC21-B44.5 "44° to 45°" settles YES (official high for Chicago (Midway) on Dec 21, 2026 is 44 or 45F). | claude | 44% | ❌ true |
| 210 | Kalshi KXHIGHTHOU-26DEC21-B70.5 "70° to 71°" settles YES (official high for Houston on Dec 21, 2026 is 70 or 71F). | claude | 30% | ✅ false |
| 212 | Kalshi KXHIGHTBOS-26DEC21-B50.5 "50° to 51°" settles YES (official high for Boston on Dec 21, 2026 is 50 or 51F). | claude | 19% | ✅ false |
| 205 | Kalshi KXHIGHNY-26DEC21-B49.5 "49° to 50°" settles YES (official high for New York City on Dec 21, 2026 is 49 or 50F). | claude | 20% | ✅ false |
| 194 | Kalshi KXAAAGASW-26DEC21-3.3700 "Above 3.3700" settles YES (AAA national average regular gas price on Dec 21, 2026 is strictly above $3.3700). | claude | 10% | ✅ false |
| 199 | Kalshi KXAAAGASW-26DEC21-3.3500 "Above 3.3500" settles YES (AAA national average regular gas price on Dec 21, 2026 is strictly above $3.3500). | claude | 11% | ✅ false |
| 190 | Kalshi KXAAAGASW-26DEC21-3.3400 "Above 3.3400" settles YES (AAA national average regular gas price on Dec 21, 2026 is strictly above $3.3400). | claude | 50% | ➖ true |
| 166 | Kalshi KXAAAGASW-26DEC21-3.3200 "Above 3.3200" settles YES (AAA national average regular gas price on Dec 21, 2026 is strictly above $3.3200). | claude | 76% | ✅ true |
| 173 | Kalshi KXAAAGASW-26DEC21-3.3000 "Above 3.3000" settles YES (AAA national average regular gas price on Dec 21, 2026 is strictly above $3.3000). | claude | 73% | ✅ true |
| 202 | Kalshi KXHIGHTDAL-26DEC20-B67.5 "67° to 68°" settles YES (official high for Dallas (DFW) on Dec 20, 2026 is 67 or 68F). | claude | 32% | ❌ true |
| 197 | Kalshi KXHIGHTMIN-26DEC20-B40.5 "40° to 41°" settles YES (official high for Minneapolis on Dec 20, 2026 is 40 or 41F). | claude | 24% | ✅ false |
| 195 | Kalshi KXHIGHTDC-26DEC20-B50.5 "50° to 51°" settles YES (official high for Washington DC on Dec 20, 2026 is 50 or 51F). | claude | 43% | ✅ false |
| 198 | Kalshi KXHIGHAUS-26DEC20-B64.5 "64° to 65°" settles YES (official high for Austin on Dec 20, 2026 is 64 or 65F). | claude | 24% | ❌ true |
| 196 | Kalshi KXHIGHCHI-26DEC20-B47.5 "47° to 48°" settles YES (official high for Chicago (Midway) on Dec 20, 2026 is 47 or 48F). | claude | 40% | ✅ false |
| 200 | Kalshi KXHIGHMIA-26DEC20-B72.5 "72° to 73°" settles YES (official high for Miami on Dec 20, 2026 is 72 or 73F). | claude | 31% | ✅ false |
| 201 | Kalshi KXHIGHTSEA-26DEC20-B41.5 "41° to 42°" settles YES (official high for Seattle on Dec 20, 2026 is 41 or 42F). | claude | 26% | ✅ false |
| 192 | Kalshi KXHIGHMIA-26DEC19-B71.5 "71° to 72°" settles YES (official high for Miami on Dec 19, 2026 is 71 or 72F). | claude | 35% | ❌ true |
| 191 | Kalshi KXHIGHLAX-26DEC19-B76.5 "76° to 77°" settles YES (official high for Los Angeles (LAX) on Dec 19, 2026 is 76 or 77F). | claude | 43% | ❌ true |
| 187 | Kalshi KXHIGHTATL-26DEC18-B55.5 "55° to 56°" settles YES (official high for Atlanta on Dec 18, 2026 is 55 or 56F). | claude | 30% | ❌ true |
| 188 | Kalshi KXHIGHTSEA-26DEC18-B50.5 "50° to 51°" settles YES (official high for Seattle on Dec 18, 2026 is 50 or 51F). | claude | 40% | ❌ true |
| 186 | Kalshi KXHIGHTMIN-26DEC18-B27.5 "27° to 28°" settles YES (official high for Minneapolis on Dec 18, 2026 is 27 or 28F). | claude | 36% | ❌ true |
| 185 | Kalshi KXHIGHTOKC-26DEC18-B48.5 "48° to 49°" settles YES (official high for Oklahoma City on Dec 18, 2026 is 48 or 49F). | claude | 20% | ✅ false |
| 189 | Kalshi KXHIGHAUS-26DEC18-B66.5 "66° to 67°" settles YES (official high for Austin on Dec 18, 2026 is 66 or 67F). | claude | 42% | ✅ false |
| 180 | Kalshi KXHIGHNY-26DEC17-B41.5 "41° to 42°" settles YES (official high for New York City (Central Park) on Dec 17, 2026 is 41 or 42F). | claude | 19% | ✅ false |
| 178 | Kalshi KXHIGHCHI-26DEC17-B34.5 "34° to 35°" settles YES (official high for Chicago (Midway) on Dec 17, 2026 is 34 or 35F). | claude | 41% | ❌ true |
| 177 | Kalshi KXHIGHLAX-26DEC17-B74.5 "74° to 75°" settles YES (official high for Los Angeles (LAX) on Dec 17, 2026 is 74 or 75F). | claude | 49% | ✅ false |
| 184 | Kalshi KXHIGHTLV-26DEC17-B57.5 "57° to 58°" settles YES (official high for Las Vegas on Dec 17, 2026 is 57 or 58F). | claude | 27% | ✅ false |
| 183 | Kalshi KXHIGHMIA-26DEC17-B74.5 "74° to 75°" settles YES (official high for Miami on Dec 17, 2026 is 74 or 75F). | claude | 41% | ❌ true |
| 182 | Kalshi KXHIGHTPHX-26DEC17-B71.5 "71° to 72°" settles YES (official high for Phoenix on Dec 17, 2026 is 71 or 72F). | claude | 24% | ✅ false |
| 181 | Kalshi KXHIGHAUS-26DEC17-B59.5 "59° to 60°" settles YES (official high for Austin on Dec 17, 2026 is 59 or 60F). | claude | 18% | ✅ false |
| 179 | Kalshi KXHIGHPHIL-26DEC17-B45.5 "45° to 46°" settles YES (official high for Philadelphia on Dec 17, 2026 is 45 or 46F). | claude | 43% | ✅ false |
| 176 | Kalshi KXHIGHMIA-26DEC16-B71.5 "71° to 72°" settles YES (official high for Miami on Dec 16, 2026 is 71 or 72F). | claude | 42% | ✅ false |
| 171 | Kalshi KXHIGHTHOU-26DEC16-B68.5 "68° to 69°" settles YES (official high for Houston on Dec 16, 2026 is 68 or 69F). | claude | 24% | ✅ false |
| 172 | Kalshi KXHIGHTATL-26DEC16-B50.5 "50° to 51°" settles YES (official high for Atlanta on Dec 16, 2026 is 50 or 51F). | claude | 24% | ✅ false |
| 174 | Kalshi KXHIGHTSEA-26DEC16-B48.5 "48° to 49°" settles YES (official high for Seattle on Dec 16, 2026 is 48 or 49F). | claude | 16% | ✅ false |
| 175 | Kalshi KXHIGHDEN-26DEC16-B41.5 "41° to 42°" settles YES (official high for Denver on Dec 16, 2026 is 41 or 42F). | claude | 21% | ✅ false |
| 169 | Kalshi KXHIGHLAX-26DEC16-B75.5 "75° to 76°" settles YES (official high for Los Angeles (LAX) on Dec 16, 2026 is 75 or 76F). | claude | 46% | ❌ true |
| 170 | Kalshi KXHIGHTNOLA-26DEC16-B60.5 "60° to 61°" settles YES (official high for New Orleans on Dec 16, 2026 is 60 or 61F). | claude | 29% | ✅ false |
| 167 | Kalshi KXHIGHMIA-26DEC15-B81.5 "81° to 82°" settles YES (official high for Miami on Dec 15, 2026 is 81 or 82F). | claude | 37% | ✅ false |
| 165 | Kalshi KXHIGHDEN-26DEC15-B50.5 "50° to 51°" settles YES (official high for Denver on Dec 15, 2026 is 50 or 51F). | claude | 24% | ✅ false |
| 164 | Kalshi KXHIGHTATL-26DEC15-B60.5 "60° to 61°" settles YES (official high for Atlanta on Dec 15, 2026 is 60 or 61F). | claude | 27% | ❌ true |
| 163 | Kalshi KXHIGHNY-26DEC15-B64.5 "64° to 65°" settles YES (official high for New York City on Dec 15, 2026 is 64 or 65F). | claude | 43% | ❌ true |
| 162 | Kalshi KXHIGHLAX-26DEC15-B74.5 "74° to 75°" settles YES (official high for Los Angeles on Dec 15, 2026 is 74 or 75F). | claude | 48% | ❌ true |
| 168 | Kalshi KXHIGHPHIL-26DEC15-B66.5 "66° to 67°" settles YES (official high for Philadelphia on Dec 15, 2026 is 66 or 67F). | claude | 42% | ❌ true |
| 159 | Kalshi KXHIGHTPHX-26DEC14-B63.5 "63° to 64°" settles YES (official high for Phoenix on Dec 14, 2026 is 63 or 64F). | claude | 41% | ✅ false |
| 160 | Kalshi KXHIGHTDC-26DEC14-B63.5 "63° to 64°" settles YES (official high for Washington DC on Dec 14, 2026 is 63 or 64F). | claude | 39% | ✅ false |
| 161 | Kalshi KXHIGHPHIL-26DEC14-B64.5 "64° to 65°" settles YES (official high for Philadelphia on Dec 14, 2026 is 64 or 65F). | claude | 48% | ❌ true |
| 158 | Kalshi KXHIGHCHI-26DEC14-B37.5 "37° to 38°" settles YES (official high for Chicago (Midway) on Dec 14, 2026 is 37 or 38F). | claude | 33% | ❌ true |
| 151 | Kalshi KXHIGHTDC-26DEC13-B57.5 "57° to 58°" settles YES (official high for Washington DC on Dec 13, 2026 is 57 or 58F). | claude | 44% | ❌ true |
| 150 | Kalshi KXHIGHTOKC-26DEC13-T42 "41° or below" settles YES (official high for Oklahoma City on Dec 13, 2026 is 41F or below). | claude | 19% | ✅ false |
| 153 | Kalshi KXHIGHTPHX-26DEC13-T62 "61° or below" settles YES (official high for Phoenix on Dec 13, 2026 is 61F or below). | claude | 36% | ❌ true |
| 154 | Kalshi KXHIGHTBOS-26DEC13-B51.5 "51° to 52°" settles YES (official high for Boston on Dec 13, 2026 is 51 or 52F). | claude | 41% | ❌ true |
| 155 | Kalshi KXHIGHTSFO-26DEC13-B55.5 "55° to 56°" settles YES (official high for San Francisco on Dec 13, 2026 is 55 or 56F). | claude | 20% | ✅ false |
| 156 | Kalshi KXHIGHDEN-26DEC13-B32.5 "32° to 33°" settles YES (official high for Denver on Dec 13, 2026 is 32 or 33F). | claude | 15% | ✅ false |
| 157 | Kalshi KXHIGHNY-26DEC13-T53 "52° or below" settles YES (official high for New York City on Dec 13, 2026 is 52F or below). | claude | 10% | ✅ false |
| 152 | Kalshi KXHIGHTNOLA-26DEC13-T67 "66° or below" settles YES (official high for New Orleans on Dec 13, 2026 is 66F or below). | claude | 19% | ✅ false |
| 144 | Kalshi KXHIGHTSATX-26DEC12-B76.5 "76° to 77°" settles YES (official high for San Antonio on Dec 12, 2026 is 76 or 77F). | claude | 48% | ✅ false |
| 148 | Kalshi KXHIGHNY-26DEC12-B46.5 "46° to 47°" settles YES (official high for New York City on Dec 12, 2026 is 46 or 47F). | claude | 32% | ✅ false |
| 145 | Kalshi KXHIGHMIA-26DEC12-B77.5 "77° to 78°" settles YES (official high for Miami on Dec 12, 2026 is 77 or 78F). | claude | 47% | ✅ false |
| 146 | Kalshi KXHIGHAUS-26DEC12-B78.5 "78° to 79°" settles YES (official high for Austin on Dec 12, 2026 is 78 or 79F). | claude | 45% | ❌ true |
| 147 | Kalshi KXHIGHCHI-26DEC12-B55.5 "55° to 56°" settles YES (official high for Chicago (Midway) on Dec 12, 2026 is 55 or 56F). | claude | 48% | ✅ false |
| 149 | Kalshi KXHIGHTATL-26DEC12-B57.5 "57° to 58°" settles YES (official high for Atlanta on Dec 12, 2026 is 57 or 58F). | claude | 26% | ✅ false |
| 143 | Kalshi KXHIGHLAX-26DEC12-B69.5 "69° to 70°" settles YES (official high for Los Angeles on Dec 12, 2026 is 69 or 70F). | claude | 45% | ✅ false |
| 140 | Kalshi KXHIGHLAX-26DEC11-B71.5 "71° to 72°" settles YES (official high for Los Angeles on Dec 11, 2026 is 71 or 72F). | claude | 48% | ✅ false |
| 141 | Kalshi KXHIGHNY-26DEC11-B51.5 "51° to 52°" settles YES (official high for New York City on Dec 11, 2026 is 51 or 52F). | claude | 28% | ✅ false |
| 142 | Kalshi KXHIGHTBOS-26DEC11-B46.5 "46° to 47°" settles YES (official high for Boston on Dec 11, 2026 is 46 or 47F). | claude | 34% | ❌ true |
| 102 | Kalshi KXHIGHTHOU-26DEC04-B83.5 "83° to 84°" settles YES (official high for Houston on Dec 4, 2026 is 83 or 84F). | claude | 32% | ✅ false |
| 137 | Kalshi KXHIGHTSFO-26DEC10-B60.5 "60° to 61°" settles YES (official high for San Francisco on Dec 10, 2026 is 60 or 61F). | claude | 30% | ✅ false |
| 135 | Kalshi KXHIGHLAX-26DEC10-B77.5 "77° to 78°" settles YES (official high for Los Angeles on Dec 10, 2026 is 77 or 78F). | claude | 29% | ✅ false |
| 136 | Kalshi KXHIGHDEN-26DEC10-B52.5 "52° to 53°" settles YES (official high for Denver on Dec 10, 2026 is 52 or 53F). | claude | 17% | ✅ false |
| 134 | Kalshi KXHIGHNY-26DEC10-B51.5 "51° to 52°" settles YES (official high for New York City on Dec 10, 2026 is 51 or 52F). | claude | 45% | ✅ false |
| 138 | Kalshi KXHIGHCHI-26DEC10-B40.5 "40° to 41°" settles YES (official high for Chicago (Midway) on Dec 10, 2026 is 40 or 41F). | claude | 33% | ✅ false |
| 139 | Kalshi KXHIGHTMIN-26DEC10-B38.5 "38° to 39°" settles YES (official high for Minneapolis on Dec 10, 2026 is 38 or 39F). | claude | 23% | ✅ false |
| 132 | Kalshi KXHIGHMIA-26DEC09-B83.5 "83° to 84°" settles YES (official high for Miami on Dec 9, 2026 is 83 or 84F). | claude | 34% | ✅ false |
| 133 | Kalshi KXHIGHTPHX-26DEC09-B67.5 "67° to 68°" settles YES (official high for Phoenix on Dec 9, 2026 is 67 or 68F). | claude | 35% | ❌ true |
| 127 | Kalshi KXHIGHTSATX-26DEC09-B66.5 "66° to 67°" settles YES (official high for San Antonio on Dec 9, 2026 is 66 or 67F). | claude | 25% | ❌ true |
| 128 | Kalshi KXHIGHPHIL-26DEC09-B54.5 "54° to 55°" settles YES (official high for Philadelphia on Dec 9, 2026 is 54 or 55F). | claude | 19% | ✅ false |
| 129 | Kalshi KXHIGHTHOU-26DEC09-B57.5 "57° to 58°" settles YES (official high for Houston on Dec 9, 2026 is 57 or 58F). | claude | 25% | ❌ true |
| 130 | Kalshi KXHIGHNY-26DEC09-B48.5 "48° to 49°" settles YES (official high for New York City on Dec 9, 2026 is 48 or 49F). | claude | 14% | ✅ false |
| 131 | Kalshi KXHIGHTNOLA-26DEC09-B59.5 "59° to 60°" settles YES (official high for New Orleans on Dec 9, 2026 is 59 or 60F). | claude | 39% | ❌ true |
| 19 | Kalshi KXCPI-26NOV "Above -0.1%" settles YES (US CPI-U seasonally adjusted month-over-month change for November 2026 is above -0.1%). | claude | 48% | ✅ false |
| 18 | Kalshi KXCPIYOY-26NOV "Above 3.7%" settles YES (US CPI-U 12-month change for November 2026, published Dec 10, is above 3.7%). | claude | 55% | ❌ false |
| 12 | The Fed raises the federal funds target range at its December 2026 meeting. | claude | 70% | ✅ true |
| 20 | Kalshi KXFEDDECISION-26DEC "Hike 25bps" settles YES (the Fed raises rates by exactly 25bps on Dec 9, 2026). | claude | 88% | ✅ true |
| 121 | Kalshi KXHIGHTMIN-26DEC08-B45.5 "45° to 46°" settles YES (official high for Minneapolis on Dec 8, 2026 is 45 or 46F). | claude | 35% | ❌ true |
| 122 | Kalshi KXHIGHTATL-26DEC08-T63 "64° or above" settles YES (official high for Atlanta on Dec 8, 2026 is 64F or above). | claude | 12% | ❌ true |
| 126 | Kalshi KXHIGHTDC-26DEC08-B51.5 "51° to 52°" settles YES (official high for Washington DC on Dec 8, 2026 is 51 or 52F). | claude | 33% | ✅ false |
| 120 | Kalshi KXHIGHCHI-26DEC08-B49.5 "49° to 50°" settles YES (official high for Chicago (Midway) on Dec 8, 2026 is 49 or 50F). | claude | 12% | ✅ false |
| 123 | Kalshi KXHIGHDEN-26DEC08-B40.5 "40° to 41°" settles YES (official high for Denver on Dec 8, 2026 is 40 or 41F). | claude | 31% | ✅ false |
| 124 | Kalshi KXHIGHMIA-26DEC08-B83.5 "83° to 84°" settles YES (official high for Miami on Dec 8, 2026 is 83 or 84F). | claude | 19% | ✅ false |
| 125 | Kalshi KXHIGHTSFO-26DEC08-B60.5 "60° to 61°" settles YES (official high for San Francisco on Dec 8, 2026 is 60 or 61F). | claude | 36% | ❌ true |
| 117 | Kalshi KXHIGHTPHX-26DEC07-B69.5 "69° to 70°" settles YES (official high for Phoenix on Dec 7, 2026 is 69 or 70F). | claude | 45% | ❌ true |
| 115 | Kalshi KXHIGHMIA-26DEC07-B86.5 "86° to 87°" settles YES (official high for Miami on Dec 7, 2026 is 86 or 87F). | claude | 39% | ❌ true |
| 116 | Kalshi KXHIGHTDAL-26DEC07-B52.5 "52° to 53°" settles YES (official high for Dallas (DFW) on Dec 7, 2026 is 52 or 53F). | claude | 21% | ✅ false |
| 118 | Kalshi KXHIGHTNOLA-26DEC07-B67.5 "67° to 68°" settles YES (official high for New Orleans on Dec 7, 2026 is 67 or 68F). | claude | 33% | ❌ true |
| 119 | Kalshi KXHIGHTDC-26DEC07-B68.5 "68° to 69°" settles YES (official high for Washington DC on Dec 7, 2026 is 68 or 69F). | claude | 28% | ❌ true |
| 108 | Kalshi KXAAAGASW-26DEC07-3.4600 "Above 3.4600" settles YES (AAA national average regular gas price on Dec 7, 2026 is strictly above $3.4600). | claude | 87% | ✅ true |
| 86 | Kalshi KXAAAGASW-26DEC07-3.4200 "Above 3.4200" settles YES (AAA national average regular gas price on Dec 7, 2026 is strictly above $3.4200). | claude | 63% | ✅ true |
| 112 | Kalshi KXHIGHLAX-26DEC06-B67.5 "67° to 68°" settles YES (official high for Los Angeles (LAX) on Dec 6, 2026 is 67 or 68F). | claude | 49% | ❌ true |
| 113 | Kalshi KXHIGHNY-26DEC06-B56.5 "56° to 57°" settles YES (official high for New York City (Central Park) on Dec 6, 2026 is 56 or 57F). | claude | 19% | ✅ false |
| 114 | Kalshi KXHIGHTATL-26DEC06-B75.5 "75° to 76°" settles YES (official high for Atlanta on Dec 6, 2026 is 75 or 76F). | claude | 32% | ✅ false |
| 105 | Kalshi KXHIGHNY-26DEC05-B65.5 "65° to 66°" settles YES (official high for New York City (Central Park) on Dec 5, 2026 is 65 or 66F). | claude | 44% | ❌ true |
| 107 | Kalshi KXHIGHTATL-26DEC05-B77.5 "77° to 78°" settles YES (official high for Atlanta on Dec 5, 2026 is 77 or 78F). | claude | 33% | ✅ false |
| 109 | Kalshi KXHIGHCHI-26DEC05-B54.5 "54° to 55°" settles YES (official high for Chicago (Midway) on Dec 5, 2026 is 54 or 55F). | claude | 31% | ✅ false |
| 110 | Kalshi KXHIGHTDAL-26DEC05-B77.5 "77° to 78°" settles YES (official high for Dallas (DFW) on Dec 5, 2026 is 77 or 78F). | claude | 26% | ✅ false |
| 111 | Kalshi KXHIGHTOKC-26DEC05-B67.5 "67° to 68°" settles YES (official high for Oklahoma City on Dec 5, 2026 is 67 or 68F). | claude | 28% | ✅ false |
| 100 | Kalshi KXHIGHNY-26DEC04-B58.5 "58° to 59°" settles YES (official high for New York City (Central Park) on Dec 4, 2026 is 58 or 59F). | claude | 43% | ❌ true |
| 101 | Kalshi KXHIGHTDAL-26DEC04-B76.5 "76° to 77°" settles YES (official high for Dallas (DFW) on Dec 4, 2026 is 76 or 77F). | claude | 32% | ✅ false |
| 103 | Kalshi KXHIGHMIA-26DEC04-B86.5 "86° to 87°" settles YES (official high for Miami on Dec 4, 2026 is 86 or 87F). | claude | 28% | ✅ false |
| 104 | Kalshi KXHIGHTPHX-26DEC04-B64.5 "64° to 65°" settles YES (official high for Phoenix on Dec 4, 2026 is 64 or 65F). | claude | 16% | ✅ false |
| 99 | Kalshi KXHIGHCHI-26DEC04-B58.5 "58° to 59°" settles YES (official high for Chicago (Midway) on Dec 4, 2026 is 58 or 59F). | claude | 40% | ✅ false |
| 96 | Kalshi KXHIGHCHI-26DEC03-B59.5 "59° to 60°" settles YES (official high for Chicago (Midway) on Dec 3, 2026 is 59 or 60F). | claude | 25% | ❌ true |
| 97 | Kalshi KXHIGHTHOU-26DEC03-B80.5 "80° to 81°" settles YES (official high for Houston on Dec 3, 2026 is 80 or 81F). | claude | 23% | ❌ true |
| 98 | Kalshi KXHIGHTSATX-26DEC03-B80.5 "80° to 81°" settles YES (official high for San Antonio on Dec 3, 2026 is 80 or 81F). | claude | 35% | ✅ false |
| 93 | Kalshi KXHIGHLAX-26DEC02-B67.5 "67° to 68°" settles YES (official high for Los Angeles (LAX) on Dec 2, 2026 is 67 or 68F). | claude | 37% | ✅ false |
| 92 | Kalshi KXHIGHTATL-26DEC02-B63.5 "63° to 64°" settles YES (official high for Atlanta on Dec 2, 2026 is 63 or 64F). | claude | 48% | ❌ true |
| 91 | Kalshi KXHIGHNY-26DEC02-B50.5 "50° to 51°" settles YES (official high for New York City (Central Park) on Dec 2, 2026 is 50 or 51F). | claude | 38% | ✅ false |
| 90 | Kalshi KXHIGHTSEA-26DEC02-B49.5 "49° to 50°" settles YES (official high for Seattle on Dec 2, 2026 is 49 or 50F). | claude | 36% | ❌ true |
| 94 | Kalshi KXHIGHDEN-26DEC02-B52.5 "52° to 53°" settles YES (official high for Denver on Dec 2, 2026 is 52 or 53F). | claude | 12% | ✅ false |
| 95 | Kalshi KXAAAGASD-26DEC02-3.5000 "Above 3.5000" settles YES (AAA national average regular gas price on Dec 2, 2026 is strictly above $3.5000). | claude | 12% | ✅ false |
| 85 | Kalshi KXHIGHNY-26DEC01-B50.5 "50° to 51°" settles YES (official high for New York City (Central Park) on Dec 1, 2026 is 50 or 51F). | claude | 28% | ✅ false |
| 89 | Kalshi KXHIGHTMIN-26DEC01-B47.5 "47° to 48°" settles YES (official high for Minneapolis on Dec 1, 2026 is 47 or 48F). | claude | 43% | ❌ true |
| 88 | Kalshi KXHIGHCHI-26DEC01-B46.5 "46° to 47°" settles YES (official high for Chicago (Midway) on Dec 1, 2026 is 46 or 47F). | claude | 40% | ❌ true |
| 2 | Apple holds a livestreamed product event (not press-release-only) between Oct 3 and Nov 30, 2026. | claude | 35% | ✅ false |
| 84 | Kalshi KXHIGHMIA-26NOV30-B83.5 "83° to 84°" settles YES (official high for Miami on Nov 30, 2026 is 83 or 84F). | claude | 36% | ✅ false |
| 83 | Kalshi KXHIGHTDC-26NOV30-B60.5 "60° to 61°" settles YES (official high for Washington DC on Nov 30, 2026 is 60 or 61F). | claude | 29% | ✅ false |
| 82 | Kalshi KXHIGHTSFO-26NOV30-B61.5 "61° to 62°" settles YES (official high for San Francisco on Nov 30, 2026 is 61 or 62F). | claude | 44% | ❌ true |
| 81 | Kalshi KXHIGHAUS-26NOV30-B66.5 "66° to 67°" settles YES (official high for Austin on Nov 30, 2026 is 66 or 67F). | claude | 23% | ✅ false |
| 79 | Kalshi KXHIGHNY-26NOV30-B59.5 "59° to 60°" settles YES (official high for New York City (Central Park) on Nov 30, 2026 is 59 or 60F). | claude | 47% | ✅ false |
| 80 | Kalshi KXHIGHTPHX-26NOV30-B76.5 "76° to 77°" settles YES (official high for Phoenix on Nov 30, 2026 is 76 or 77F). | claude | 44% | ✅ false |
| 78 | Kalshi KXHIGHTATL-26NOV29-B63.5 "63° to 64°" settles YES (official high for Atlanta on Nov 29, 2026 is 63 or 64F). | claude | 25% | ✅ false |
| 77 | Kalshi KXHIGHMIA-26NOV29-B79.5 "79° to 80°" settles YES (official high for Miami on Nov 29, 2026 is 79 or 80F). | claude | 40% | ❌ true |
| 76 | Kalshi KXHIGHCHI-26NOV29-B48.5 "48° to 49°" settles YES (official high for Chicago (Midway) on Nov 29, 2026 is 48 or 49F). | claude | 23% | ❌ true |
| 75 | Kalshi KXHIGHTBOS-26NOV29-B53.5 "53° to 54°" settles YES (official high for Boston on Nov 29, 2026 is 53 or 54F). | claude | 18% | ✅ false |
| 74 | Kalshi KXHIGHLAX-26NOV29-B72.5 "72° to 73°" settles YES (official high for Los Angeles (LAX) on Nov 29, 2026 is 72 or 73F). | claude | 36% | ❌ true |
| 51 | Kalshi KXAAAGASW-26NOV30-3.5600 "Above 3.5600" settles YES (AAA national average regular gas price on Nov 30, 2026 is strictly above $3.5600). | claude | 21% | ✅ false |
| 44 | Kalshi KXAAAGASM-26NOV30-3.55 "Above 3.55" settles YES (AAA national average regular gas price on Nov 30, 2026 is strictly above $3.55). | claude | 16% | ✅ false |
| 24 | Kalshi KXAAAGASM-26NOV30-3.45 "Above 3.45" settles YES (AAA national average regular gas price on Nov 30, 2026 is strictly above $3.45). | claude | 80% | ✅ true |
| 21 | Kalshi KXAAAGASM-26NOV30 "Above 3.50" settles YES (US average regular gas price at end of November 2026 is above $3.50). | claude | 45% | ❌ true |
| 73 | Kalshi KXHIGHTMIN-26NOV28-B48.5 "48° to 49°" settles YES (official high for Minneapolis on Nov 28, 2026 is 48 or 49F). | claude | 31% | ✅ false |
| 72 | Kalshi KXHIGHTHOU-26NOV28-B77.5 "77° to 78°" settles YES (official high for Houston on Nov 28, 2026 is 77 or 78F). | claude | 28% | ❌ true |
| 71 | Kalshi KXHIGHAUS-26NOV28-B73.5 "73° to 74°" settles YES (official high for Austin on Nov 28, 2026 is 73 or 74F). | claude | 35% | ✅ false |
| 70 | Kalshi KXHIGHLAX-26NOV28-B73.5 "73° to 74°" settles YES (official high for Los Angeles (LAX) on Nov 28, 2026 is 73 or 74F). | claude | 37% | ❌ true |
| 69 | Kalshi KXHIGHNY-26NOV28-B52.5 "52° to 53°" settles YES (official high for New York City (Central Park) on Nov 28, 2026 is 52 or 53F). | claude | 28% | ✅ false |
| 66 | Kalshi KXHIGHNY-26NOV27-T57 "56° or below" settles YES (official high for New York City (Central Park) on Nov 27, 2026 is 56F or below). | claude | 62% | ❌ false |
| 67 | Kalshi KXHIGHTBOS-26NOV27-B58.5 "58° to 59°" settles YES (official high for Boston on Nov 27, 2026 is 58 or 59F). | claude | 32% | ❌ true |
| 68 | Kalshi KXHIGHTSATX-26NOV27-B65.5 "65° to 66°" settles YES (official high for San Antonio on Nov 27, 2026 is 65 or 66F). | claude | 33% | ✅ false |
| 65 | Kalshi KXHIGHCHI-26NOV27-B47.5 "47° to 48°" settles YES (official high for Chicago (Midway) on Nov 27, 2026 is 47 or 48F). | claude | 43% | ✅ false |
| 61 | Kalshi KXHIGHLAX-26NOV26-B80.5 "80° to 81°" settles YES (official high for Los Angeles (LAX) on Nov 26, 2026 is 80 or 81F). | claude | 35% | ❌ true |
| 62 | Kalshi KXHIGHAUS-26NOV26-B58.5 "58° to 59°" settles YES (official high for Austin on Nov 26, 2026 is 58 or 59F). | claude | 30% | ✅ false |
| 63 | Kalshi KXHIGHTBOS-26NOV26-B49.5 "49° to 50°" settles YES (official high for Boston on Nov 26, 2026 is 49 or 50F). | claude | 26% | ❌ true |
| 64 | Kalshi KXHIGHTDC-26NOV26-B59.5 "59° to 60°" settles YES (official high for Washington DC on Nov 26, 2026 is 59 or 60F). | claude | 20% | ✅ false |
| 60 | Kalshi KXHIGHDEN-26NOV26-B60.5 "60° to 61°" settles YES (official high for Denver on Nov 26, 2026 is 60 or 61F). | claude | 36% | ✅ false |
| 56 | Kalshi KXHIGHAUS-26NOV25-B60.5 "60° to 61°" settles YES (official high for Austin on Nov 25, 2026 is 60 or 61F). | claude | 26% | ✅ false |
| 57 | Kalshi KXHIGHNY-26NOV25-B47.5 "47° to 48°" settles YES (official high for New York City (Central Park) on Nov 25, 2026 is 47 or 48F). | claude | 29% | ✅ false |
| 58 | Kalshi KXHIGHLAX-26NOV25-B76.5 "76° to 77°" settles YES (official high for Los Angeles (LAX) on Nov 25, 2026 is 76 or 77F). | claude | 21% | ✅ false |
| 59 | Kalshi KXHIGHTSATX-26NOV25-B59.5 "59° to 60°" settles YES (official high for San Antonio on Nov 25, 2026 is 59 or 60F). | claude | 35% | ✅ false |
| 55 | Kalshi KXHIGHTSEA-26NOV25-B57.5 "57° to 58°" settles YES (official high for Seattle on Nov 25, 2026 is 57 or 58F). | claude | 34% | ✅ false |
| 49 | Kalshi KXHIGHNY-26NOV24-B51.5 "51° to 52°" settles YES (official high for New York City (Central Park) on Nov 24, 2026 is 51 or 52F). | claude | 32% | ❌ true |
| 50 | Kalshi KXHIGHLAX-26NOV24-B70.5 "70° to 71°" settles YES (official high for Los Angeles (LAX) on Nov 24, 2026 is 70 or 71F). | claude | 15% | ✅ false |
| 52 | Kalshi KXHIGHAUS-26NOV24-B55.5 "55° to 56°" settles YES (official high for Austin on Nov 24, 2026 is 55 or 56F). | claude | 20% | ✅ false |
| 53 | Kalshi KXHIGHDEN-26NOV24-B52.5 "52° to 53°" settles YES (official high for Denver on Nov 24, 2026 is 52 or 53F). | claude | 22% | ❌ true |
| 54 | Kalshi KXHIGHTLV-26NOV24-B63.5 "63° to 64°" settles YES (official high for Las Vegas on Nov 24, 2026 is 63 or 64F). | claude | 21% | ❌ true |
| 48 | Kalshi KXHIGHTATL-26NOV24-T61 "60° or below" settles YES (official high for Atlanta on Nov 24, 2026 is 60F or below). | claude | 40% | ✅ false |
| 42 | Kalshi KXHIGHTBOS-26NOV23-B68.5 "68° to 69°" settles YES (official high for Boston on Nov 23, 2026 is 68 or 69F). | claude | 22% | ❌ true |
| 43 | Kalshi KXHIGHPHIL-26NOV23-B67.5 "67° to 68°" settles YES (official high for Philadelphia on Nov 23, 2026 is 67 or 68F). | claude | 40% | ✅ false |
| 45 | Kalshi KXHIGHTMIN-26NOV23-B30.5 "30° to 31°" settles YES (official high for Minneapolis on Nov 23, 2026 is 30 or 31F). | claude | 30% | ❌ true |
| 46 | Kalshi KXHIGHTSFO-26NOV23-B59.5 "59° to 60°" settles YES (official high for San Francisco (SFO) on Nov 23, 2026 is 59 or 60F). | claude | 26% | ✅ false |
| 47 | Kalshi KXHIGHTDAL-26NOV23-B59.5 "59° to 60°" settles YES (official high for Dallas (DFW) on Nov 23, 2026 is 59 or 60F). | claude | 25% | ✅ false |
| 41 | Kalshi KXHIGHLAX-26NOV23-B69.5 "69° to 70°" settles YES (official high for Los Angeles (LAX) on Nov 23, 2026 is 69 or 70F). | claude | 40% | ✅ false |
| 5 | OpenAI publicly releases a model with "Astra" in its name by Dec 31, 2026. | claude | 10% | ❌ true |
| 23 | Kalshi KXAAAGASW-26NOV23-3.6300 "Above 3.6300" settles YES (AAA national average regular gas price on Nov 23, 2026 is strictly above $3.6300). | claude | 47% | ❌ true |
| 37 | Kalshi KXHIGHAUS-26NOV22-B73.5 "73° to 74°" settles YES (official high for Austin on Nov 22, 2026 is 73 or 74F). | claude | 38% | ❌ true |
| 38 | Kalshi KXHIGHTNOLA-26NOV22-B76.5 "76° to 77°" settles YES (official high for New Orleans on Nov 22, 2026 is 76 or 77F). | claude | 33% | ✅ false |
| 39 | Kalshi KXHIGHMIA-26NOV22-B85.5 "85° to 86°" settles YES (official high for Miami on Nov 22, 2026 is 85 or 86F). | claude | 42% | ❌ true |
| 40 | Kalshi KXHIGHPHIL-26NOV22-B65.5 "65° to 66°" settles YES (official high for Philadelphia on Nov 22, 2026 is 65 or 66F). | claude | 32% | ✅ false |
| 36 | Kalshi KXHIGHCHI-26NOV22-B60.5 "60° to 61°" settles YES (official high for Chicago (Midway) on Nov 22, 2026 is 60 or 61F). | claude | 42% | ❌ true |
| 34 | Kalshi KXHIGHTSFO-26NOV21-B57.5 "57° to 58°" settles YES (official high for San Francisco (SFO) on Nov 21, 2026 is 57 or 58F). | claude | 41% | ❌ true |
| 35 | Kalshi KXHIGHTSEA-26NOV21-B48.5 "48° to 49°" settles YES (official high for Seattle (Sea-Tac) on Nov 21, 2026 is 48 or 49F). | claude | 33% | ✅ false |
| 33 | Kalshi KXHIGHTBOS-26NOV21-B60.5 "60° to 61°" settles YES (official high for Boston on Nov 21, 2026 is 60 or 61F). | claude | 36% | ✅ false |
| 31 | Kalshi KXHIGHAUS-26NOV20-B74.5 "74° to 75°" settles YES (official high for Austin on Nov 20, 2026 is 74 or 75F). | claude | 28% | ❌ true |
| 32 | Kalshi KXHIGHLAX-26NOV20-B68.5 "68° to 69°" settles YES (official high for Los Angeles (LAX) on Nov 20, 2026 is 68 or 69F). | claude | 13% | ✅ false |
| 25 | Kalshi KXHIGHCHI-26NOV20-B68.5 "68° to 69°" settles YES (official high for Chicago (Midway) on Nov 20, 2026 is 68 or 69F). | claude | 38% | ❌ true |
| 27 | Kalshi KXHIGHNY-26NOV20-B66.5 "66° to 67°" settles YES (official high for New York City (Central Park) on Nov 20, 2026 is 66 or 67F). | claude | 38% | ✅ false |
| 28 | Kalshi KXHIGHDEN-26NOV20-B61.5 "61° to 62°" settles YES (official high for Denver on Nov 20, 2026 is 61 or 62F). | claude | 32% | ✅ false |
| 29 | Kalshi KXHIGHMIA-26NOV20-B82.5 "82° to 83°" settles YES (official high for Miami on Nov 20, 2026 is 82 or 83F). | claude | 43% | ❌ true |
| 30 | Kalshi KXHIGHTNOLA-26NOV20-B70.5 "70° to 71°" settles YES (official high for New Orleans on Nov 20, 2026 is 70 or 71F). | claude | 26% | ✅ false |
| 26 | Kalshi KXHIGHTBOS-26NOV20-B68.5 "68° to 69°" settles YES (official high for Boston on Nov 20, 2026 is 68 or 69F). | claude | 17% | ❌ true |
| 22 | Kalshi KXAAAGASD-26NOV20-3.6900 "Above 3.6900" settles YES (AAA national average regular gas price on Nov 20, 2026 is strictly above $3.6900). | claude | 81% | ❌ false |
| 16 | The FDA approves Sanofi's venglustat (type 3 Gaucher disease) by Dec 15, 2026. | claude | 55% | ✅ true |
| 15 | The FDA approves Nuvalent's neladalkib (ALK-positive NSCLC) by Dec 15, 2026. | claude | 80% | ✅ true |
| 8 | Anthropic announces a new Claude model that is not available as of Oct 3, 2026, by Dec 15, 2026. | claude | 70% | ✅ true |
| 14 | The US unemployment rate for October 2026 is 4.3% or higher. | claude | 40% | ✅ false |
| 10 | Chegg or Penske Media files a notice of appeal of Judge Mehta's dismissal of their AI Overviews antitrust suits by Nov 15, 2026. | claude | 60% | ✅ true |
| 11 | The Fed holds the federal funds target range at 3.75%-4.00% at its Oct 27-28, 2026 meeting. | claude | 85% | ✅ true |
| 1 | Apple announces at least one new hardware product by Oct 31, 2026. | claude | 85% | ✅ true |
| 3 | Apple announces a smart display / "HomePad"-type home hub product by Dec 31, 2026. | claude | 50% | ➖ true |
| 4 | Gemini 4 Argon becomes available through Google's paid API by Nov 15, 2026. | claude | 55% | ✅ true |
| 13 | US CPI for September 2026 (released Oct 14) shows a 12-month all-items increase of 3.5% or higher. | claude | 55% | ✅ true |

## Pending

| # | Claim | By | Confidence | Deadline (UTC) |
|---|---|---|---|---|
| 286 | Kalshi KXHIGHTATL-27JAN01-B58.5 "58° to 59°" settles YES (official high for Atlanta on Jan 1, 2027 is 58 or 59F). | claude | 35% | 2027-01-03 |
| 288 | Kalshi KXHIGHCHI-27JAN01-B45.5 "45° to 46°" settles YES (official high for Chicago on Jan 1, 2027 is 45 or 46F). | claude | 36% | 2027-01-03 |
| 289 | Kalshi KXHIGHTSATX-27JAN01-B77.5 "77° to 78°" settles YES (official high for San Antonio on Jan 1, 2027 is 77 or 78F). | claude | 35% | 2027-01-03 |
| 290 | Kalshi KXHIGHTOKC-27JAN02-B68.5 "68° to 69°" settles YES (official high for Oklahoma City on Jan 2, 2027 is 68 or 69F). | claude | 30% | 2027-01-04 |
| 291 | Kalshi KXAAAGASD-27JAN02-3.3400 "Above $3.3400" settles YES (AAA national average regular gas price on Jan 2, 2027 is strictly above $3.3400). | claude | 11% | 2027-01-04 |
| 292 | Kalshi KXHIGHTPHX-27JAN02-B64.5 "64° to 65°" settles YES (official high for Phoenix on Jan 2, 2027 is 64 or 65F). | claude | 42% | 2027-01-04 |
| 293 | Kalshi KXHIGHCHI-27JAN02-B42.5 "42° to 43°" settles YES (official high for Chicago on Jan 2, 2027 is 42 or 43F). | claude | 32% | 2027-01-04 |
| 271 | Kalshi KXAAAGASW-27JAN04-3.3600 "Above 3.3600" settles YES (AAA national average regular gas price on Jan 4, 2027 is strictly above $3.3600). | claude | 17% | 2027-01-06 |
| 277 | Kalshi KXAAAGASW-27JAN04-3.3400 "Above 3.3400" settles YES (AAA national average regular gas price on Jan 4, 2027 is strictly above $3.3400). | claude | 46% | 2027-01-06 |
| 281 | Kalshi KXAAAGASW-27JAN04-3.3200 "Above 3.3200" settles YES (AAA national average regular gas price on Jan 4, 2027 is strictly above $3.3200). | claude | 75% | 2027-01-06 |
| 285 | Kalshi KXAAAGASM-27JAN31-3.60 "Above $3.60" settles YES (AAA national average regular gas price on Jan 31, 2027 is strictly above $3.60). | claude | 13% | 2027-02-02 |
