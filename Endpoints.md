# 🔌 Endpoints

Four endpoints. Full contract: [`openapi.yaml`](https://github.com/Playfair-Technologies/playfair-open-api/blob/main/openapi.yaml) in the repo.

> 🚧 **v0.1:** the live surface today is the public feed — `GET https://www.playfairapp.com/markets/data.json`. The hosted `/v1` endpoints below roll out next with these exact shapes; the playground computes them from the feed in your browser.

## 📋 `GET /v1/predictions`

The latest scored calls.

| Parameter | Meaning |
|---|---|
| `ticker` | Filter by ticker, e.g. `NVDA` |
| `sentiment` | `Bullish` or `Bearish` |
| `limit` | Page size — default 50, max 500 |

Sample: [samples/predictions.json](https://github.com/Playfair-Technologies/playfair-open-api/blob/main/samples/predictions.json)

## 🧑‍💼 `GET /v1/traders/{slug}`

One predictor's full record: `{ slug, name, calls, tickers, predictions }`.

The slug is the predictor's name, lowercased, with every run of non-alphanumerics replaced by one `-` — e.g. `Quoth the Raven` → `quoth-the-raven`. Returns 404 for a slug not in the record.

Sample: [samples/trader.json](https://github.com/Playfair-Technologies/playfair-open-api/blob/main/samples/trader.json)

## 🎯 `GET /v1/stocks/{ticker}`

Every call on one ticker: `{ ticker, company, calls, predictions }`. Tickers are uppercase, e.g. `NVDA`. Returns 404 for a ticker with no calls.

Sample: [samples/stock.json](https://github.com/Playfair-Technologies/playfair-open-api/blob/main/samples/stock.json)

## 🔥 `GET /v1/streaks`

Current streak leaders — hot and cold.

> ⚠️ **Honest v0.1 note:** the public feed does not carry a scored streak field yet. Until the hosted endpoint lands, the playground returns **form leaders ranked by priced calls** and labels them as such — never as scored streaks. How scoring will judge streaks: [[Scoring]].
